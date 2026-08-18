BÀI 4: Tích hợp - Thiết kế ChatMemory bền vững (Persistent Memory) cho Booking Agent (Mức độ Giỏi)

Khung làm bài của sinh viên

1. Giải pháp thiết kế và phân tách phiên chat

a. Thách thức trên môi trường Production (Multi-Pod Load Balancing):
- Khi triển khai hệ thống AI Agent trên Kubernetes Pods phân tán sau Load Balancer, môi trường sử dụng InMemoryChatMemory gặp phải vấn đề mất trạng thái (Stateless Disconnect):
  + Lượt chat 1 của khách hàng A được Load Balancer chuyển tới Pod 1: Lịch sử được lưu ở bộ nhớ RAM JVM của Pod 1.
  + Lượt chat 2 của khách hàng A được chuyển tới Pod 2: RAM của Pod 2 không có lịch sử lượt 1, dẫn đến việc AI quên ngữ cảnh cũ và tự đưa ra phản hồi sai lệch.
  + Khi Kubernetes tự động Restart Pod hoặc Rolling Update code mới, RAM của JVM bị xóa hoàn toàn, dẫn tới mất 100% lịch sử các cuộc trò chuyện đang diễn ra.

b. Giải pháp thiết kế Persistent Chat Memory với JdbcChatMemory:
- Thay thế hoàn toàn InMemoryChatMemory bằng JdbcChatMemory được tích hợp sẵn trong Spring AI.
- Tập trung hóa lưu trữ dữ liệu hội thoại vào cơ sở dữ liệu quan hệ MySQL. Mỗi khi cuộc chat diễn ra, các tin nhắn User và Assistant sẽ tự động được Spring AI lưu vào bảng cơ sở dữ liệu (ví dụ: bảng SPRING_AI_CHAT_MEMORY_MESSAGES).
- Bất kể Request gửi tới Pod nào trong cụm Kubernetes cluster, Pod đó đều truy vấn tới cùng một CSDL MySQL trung tâm để tải lại chính xác lịch sử trò chuyện.

c. Phân tách phiên chat an toàn (Session-Safety with Dynamic Conversation ID):
- Đóng gói phản hồi REST API với đối tượng BookingChatResponse gồm 2 thuộc tính: conversationId và content.
- Ở lượt chat đầu tiên: Client không truyền conversationId. Controller chủ động khởi tạo một mã UUID ngẫu nhiên duy nhất (UUID.randomUUID().toString()) để đại diện cho Session ID của phiên chat đó và trả về lại cho Client.
- Ở các lượt chat tiếp theo: Client gửi kèm conversationId này trong query parameter. Controller gắn conversationId vào tham số CHAT_MEMORY_CONVERSATION_ID_KEY của MessageChatMemoryAdvisor, bảo đảm dữ liệu của các khách hàng khác nhau hoàn toàn cô lập và an toàn (Session Isolation).

---

2. Mã nguồn Java cấu hình và Controller (đã tích hợp JdbcChatMemory)

package com.rhotels.booking.config;

import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.JdbcChatMemory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

// Lớp cấu hình khởi tạo Bean JdbcChatMemory kết nối MySQL thông qua JdbcTemplate
@Configuration
public class DatabaseChatMemoryConfig {

    @Bean
    public ChatMemory chatMemory(JdbcTemplate jdbcTemplate) {
        return new JdbcChatMemory(jdbcTemplate);
    }
}


package com.rhotels.booking.controller;

import com.rhotels.booking.service.BookingService;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;
import java.util.UUID;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;

    // DTO đóng gói phản hồi cho Client để trả về conversationId và nội dung câu trả lời
    public record BookingChatResponse(
        String conversationId,
        String content
    ) {}

    public BookingController(ChatClient.Builder builder, BookingService bookingService, ChatMemory chatMemory) {
        // Tích hợp MessageChatMemoryAdvisor gắn liền với JdbcChatMemory Bean
        this.chatClient = builder
                .defaultTools(bookingService)
                .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
                .build();
    }

    @GetMapping("/chat")
    public BookingChatResponse chat(
            @RequestParam String message,
            @RequestParam(required = false) String conversationId) {

        // Logic xử lý phòng thủ: Tự động khởi tạo UUID ngẫu nhiên nếu là lượt chat đầu tiên
        String activeConversationId = (conversationId == null || conversationId.isBlank())
                ? UUID.randomUUID().toString()
                : conversationId.trim();

        // Tiêm mốc thời gian hệ thống động
        String currentDate = LocalDate.now().toString();
        String systemPrompt = String.format("""
                Bạn là trợ lý đặt phòng khách sạn thông minh của R-Hotels.
                NGỮ CẢNH VÀ THỜI GIAN THỰC TẾ:
                - Ngày hiện tại của hệ thống: %s (định dạng yyyy-MM-dd).
                """, currentDate);

        // Gọi ChatClient với tham số conversationId được gắn vào advisor
        String responseContent = this.chatClient.prompt()
                .system(systemPrompt)
                .user(message)
                .advisors(a -> a.param(MessageChatMemoryAdvisor.CHAT_MEMORY_CONVERSATION_ID_KEY, activeConversationId))
                .call()
                .content();

        // Trả về kết quả bao gồm conversationId để Client tiếp tục sử dụng cho lượt chat sau
        return new BookingChatResponse(activeConversationId, responseContent);
    }
}

---

3. Thuyết minh kiến trúc đồng bộ dữ liệu

a. Nguyên lý hoạt động của JdbcChatMemory trong Spring AI:
- Khi một request tới REST Controller, MessageChatMemoryAdvisor sẽ can thiệp vào trước quá trình gửi prompt tới LLM.
- Advisor sử dụng conversationId được truyền vào để thực hiện câu lệnh SQL SELECT từ bảng MySQL trung tâm, lấy toàn bộ danh sách N tin nhắn gần nhất của phiên chat đó và tự động nối vào ngữ cảnh gửi tới LLM.
- Sau khi LLM phản hồi, Advisor tự động nén câu thoại mới của User và phản hồi của Assistant thành các bản ghi SQL INSERT và lưu ngược lại vào MySQL DB.

b. Lý do kiến trúc đáp ứng mở rộng đa máy chủ (Scale-out Horizontal Scaling):
- Đạt chuẩn Stateless Backend Application: Việc loại bỏ lưu trữ dữ liệu phiên chat trong RAM biến các Pod backend thành ứng dụng phi trạng thái (stateless). Các container chỉ đảm nhận vai trò xử lý logic và tính toán.
- Tính nhất quán dữ liệu cao (Data Consistency): Dữ liệu bộ nhớ hội thoại được tập trung hóa tại cơ sở dữ liệu quan hệ MySQL. Bất kỳ Pod nào xử lý request đều nhìn thấy cùng một lịch sử trò chuyện nhất quán thông qua giao dịch CSDL (Database Transactions).
- Độ tin cậy và khả năng chịu lỗi (High Availability & Fault Tolerance): Khi một Pod bị sập hoặc Kubernetes hạ tầng tự động Scale-up / Scale-down số lượng Pod theo lưu lượng truy cập, không có bất kỳ dữ liệu hội thoại nào của khách hàng bị thất thoát.
- Phân tách đa người dùng an toàn (Multi-tenancy Isolation): Nhờ khóa chính (conversation_id, message_id) trong bảng MySQL, dữ liệu của người dùng này hoàn toàn độc lập và không bao giờ bị ghi đè hay rò rỉ sang phiên chat của người dùng khác.
