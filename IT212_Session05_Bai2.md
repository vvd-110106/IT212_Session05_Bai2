# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs & Phân tích Giả định)

### 1. Nội dung Prompt sau khi tối ưu
"Bạn hãy đóng vai là một System Architect chuyên về hệ thống phân tán. Tôi cần xây dựng Notification Service để gửi email/SMS cho 1 triệu người dùng. Hệ thống hiện tại bị nghẽn (Timeout) do xử lý đồng bộ.

Nhiệm vụ của bạn:
1. **Multiple Options:** Đề xuất ít nhất 3 phương án kiến trúc bất đồng bộ (ví dụ: Spring @Async, Message Queue như RabbitMQ/Kafka, hoặc Event-Driven Architecture).
2. **Trade-offs:** Lập bảng so sánh 3 phương án đó dựa trên các tiêu chí: Độ phức tạp triển khai, Khả năng mở rộng (Scalability), Độ tin cậy (Reliability - tránh mất tin nhắn), và Chi phí vận hành.
3. **What-if Scenario:** Phân tích giả định: 'Điều gì xảy ra nếu hệ thống cần gửi 1 triệu tin nhắn trong vòng 5 phút thay vì gửi dàn trải? Phương án nào giữ được hệ thống ổn định nhất và tại sao?'
4. **Output:** Cung cấp bảng so sánh và một đoạn mã nguồn demo đơn giản cho phương án tối ưu nhất."

---

### 2. Minh chứng thực nghiệm (Kết quả từ AI)

#### Bảng so sánh kiến trúc (Trade-offs)

| Tiêu chí | Spring @Async | Message Queue (RabbitMQ) | Event-Driven (Kafka) |
| :--- | :--- | :--- | :--- |
| **Độ phức tạp** | Rất thấp | Trung bình | Cao |
| **Khả năng mở rộng** | Thấp (giới hạn RAM) | Rất cao | Rất cao |
| **Độ tin cậy** | Thấp (mất khi crash) | Cao (dữ liệu bền vững) | Rất cao (replay được) |
| **Phù hợp** | Task nhẹ, ít quan trọng | Hệ thống vừa & lớn | Big Data, Real-time |

#### Phân tích giả định (What-if Scenario)
Với giả định gửi 1 triệu tin nhắn trong 5 phút (High-throughput):
* **Spring @Async:** Sẽ bị crash do tràn bộ nhớ (Memory Heap) hoặc đầy Thread Pool.
* **Message Queue (RabbitMQ):** Là lựa chọn **tối ưu nhất**. Nó đóng vai trò "vùng đệm" (Buffer), cho phép các Worker xử lý dần dần mà không làm sập Database hay Service chính.

#### Mã nguồn demo: Message Queue (Phương án tối ưu)
Sử dụng Spring Boot với cấu trúc gửi tin vào RabbitMQ:

```java
@Service
public class NotificationService {
    @Autowired
    private RabbitTemplate rabbitTemplate;

    // Gửi yêu cầu vào hàng đợi thay vì thực thi trực tiếp
    public void sendNotification(NotificationRequest request) {
        rabbitTemplate.convertAndSend("notification_exchange", "email_key", request);
    }
}

@Component
public class NotificationWorker {
    // Worker sẽ xử lý bất đồng bộ từ hàng đợi
    @RabbitListener(queues = "notification_queue")
    public void process(NotificationRequest request) {
        // Thực hiện gửi Email thực tế tại đây
        System.out.println("Processing email for: " + request.getEmail());
    }
}