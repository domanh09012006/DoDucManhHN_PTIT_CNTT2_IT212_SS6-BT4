# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```text
Role:
Bạn là một Senior Java Developer kiêm Giảng viên Spring Boot có nhiều năm kinh nghiệm.

Goal:
Giúp tôi học và triển khai việc gọi API vận chuyển bất đồng bộ bằng Spring WebClient trong Spring Boot.

Context:
Tôi đang phát triển hệ thống thương mại điện tử. Sau khi đơn hàng được tạo thành công, hệ thống cần gửi thông tin đơn hàng sang API của đơn vị vận chuyển (ví dụ: Giao Hàng Nhanh hoặc Viettel Post). Việc gọi API phải thực hiện bất đồng bộ để không làm chậm quá trình đặt hàng của người dùng.

Constraint:
1. Giải thích cơ chế hoạt động của WebClient theo 2 cấp độ:
   - Cấp độ 1: Dành cho người mới, sử dụng ví dụ đời sống (ví dụ: gọi món tại nhà hàng).
   - Cấp độ 2: Dành cho Senior Developer với các khái niệm Event Loop, Reactive Streams, Mono và Flux.

2. Lập bảng so sánh giữa RestTemplate và WebClient theo các tiêu chí:
   - Cơ chế Blocking / Non-blocking
   - Thread sử dụng
   - RAM tiêu thụ
   - Khả năng xử lý khoảng 10.000 request đồng thời
   - Trường hợp nên sử dụng

3. Viết class DeliveryIntegrationService bằng Spring Boot sử dụng WebClient để gửi POST request sang hệ thống vận chuyển.

4. Ràng buộc kỹ thuật:
   - Connection Timeout = 5 giây.
   - Retry tối đa 3 lần nếu Timeout hoặc lỗi mạng.
   - Ghi log bằng @Slf4j.
   - Nếu retry thất bại thì ném RuntimeException.

Format:
- Phần 1: Giải thích đa cấp độ.
- Phần 2: Bảng so sánh.
- Phần 3: Mã nguồn Java hoàn chỉnh có chú thích.
```

---

# 2. Minh chứng chạy thực tế

## Phần 1. Giải thích đa cấp độ

### Cấp độ 1 (Người mới)

Hãy tưởng tượng bạn vào một nhà hàng.

- **RestTemplate** giống như bạn gọi món rồi đứng chờ ngay tại quầy cho đến khi đầu bếp làm xong mới được làm việc khác.
- **WebClient** giống như bạn gọi món, lấy số thứ tự rồi quay lại làm việc khác. Khi món ăn hoàn thành, nhà hàng sẽ gọi bạn đến nhận.

Nhờ vậy, WebClient giúp chương trình không phải chờ đợi trong lúc gọi API và có thể xử lý nhiều yêu cầu cùng lúc.

---

### Cấp độ 2 (Senior Developer)

WebClient thuộc Spring WebFlux và hoạt động theo mô hình **Reactive Programming**.

- **Event Loop** quản lý các kết nối mà không cần tạo một Thread cho mỗi request.
- **Reactive Streams** xử lý dữ liệu theo luồng bất đồng bộ.
- **Mono** biểu diễn 0 hoặc 1 kết quả.
- **Flux** biểu diễn nhiều kết quả.

Nhờ cơ chế Non-blocking, WebClient có thể xử lý số lượng lớn request với ít Thread hơn so với RestTemplate.

---

## Phần 2. Bảng so sánh

| Tiêu chí | RestTemplate | WebClient |
|----------|--------------|-----------|
| Cơ chế | Blocking | Non-blocking |
| Thread sử dụng | 1 Thread / Request | Event Loop |
| RAM tiêu thụ | Cao | Thấp |
| 10.000 request đồng thời | Khó đáp ứng | Xử lý tốt |
| Hiệu năng | Trung bình | Cao |
| Khuyến nghị | Dự án cũ | Dự án mới |

---

## Phần 3. DeliveryIntegrationService

```java
@Service
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService(WebClient.Builder builder) {

        HttpClient httpClient = HttpClient.create()
                .responseTimeout(Duration.ofSeconds(5));

        this.webClient = builder
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .baseUrl("https://api.shipping.com")
                .build();
    }

    public Mono<String> sendOrder(Order order) {

        return webClient.post()
                .uri("/orders")
                .bodyValue(order)
                .retrieve()
                .bodyToMono(String.class)
                .retry(3)
                .doOnSuccess(response ->
                        log.info("Send order successfully"))
                .doOnError(error ->
                        log.error("Delivery API failed", error))
                .onErrorResume(error ->
                        Mono.error(new RuntimeException(
                                "Cannot connect to Delivery API")));
    }
}
```

### Kết quả

- Gửi POST request bất đồng bộ bằng WebClient.
- Timeout kết nối 5 giây.
- Tự động retry 3 lần nếu lỗi mạng hoặc timeout.
- Ghi log bằng `@Slf4j`.
- Nếu vẫn thất bại sẽ ném ngoại lệ để hệ thống xử lý tiếp.