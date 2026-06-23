# BÀI 4: Prompt học WebClient – Tích hợp API vận chuyển bất đồng bộ

---

## 1. Phân tích mục tiêu bài toán

Bài toán yêu cầu tích hợp API bên thứ ba (GHN / Viettel Post) nhưng:
- Không được block luồng xử lý chính
- Phải xử lý **asynchronous / non-blocking**
- Có retry + timeout + logging
- Cần hiểu cả **lý thuyết + thực hành + so sánh kiến trúc**

➡️ Vì vậy prompt cần:
- Học theo tầng (beginner → senior)
- Có so sánh kiến trúc blocking vs non-blocking
- Có code production (WebClient + Reactor)

---

## 2. Prompt học tập kỹ thuật tối ưu

```text
Bạn là một Senior Spring Boot Architect chuyên về Reactive Systems.

Tôi muốn học và triển khai tích hợp API vận chuyển bất đồng bộ bằng Spring WebClient.

Hãy trả lời theo cấu trúc sau:

---

1. LEVEL-BASED EXPLANATION

a) Beginner level:
- Giải thích WebClient và Non-blocking bằng ẩn dụ đời sống
- Ví dụ: nhà hàng / đặt món / không phải chờ đứng quầy

b) Senior level:
- Giải thích cơ chế:
  + Event Loop
  + Non-blocking IO (NIO)
  + Reactor pattern
  + Mono vs Flux
- Giải thích vì sao WebClient scale tốt hơn RestTemplate

---

2. COMPARATIVE ANALYSIS

Tạo bảng so sánh giữa RestTemplate và WebClient theo:
- Blocking vs Non-blocking
- Thread usage
- RAM consumption
- Latency under load
- Scalability với 10,000 concurrent requests
- Connection handling

---

3. PRACTICAL IMPLEMENTATION

Viết Java Spring Boot class:

DeliveryIntegrationService

Yêu cầu:
- Dùng WebClient
- Method: sendOrderToCarrier(Order order)
- HTTP POST tới endpoint giả lập
- Timeout: 5 giây
- Retry: 3 lần khi gặp:
  + TimeoutException
  + IOException
- Logging với @Slf4j:
  + INFO: request sent / success
  + ERROR: failure + retry attempt
- Trả về Mono<DeliveryResponse>

---

4. OUTPUT FORMAT:
- Có explanation rõ ràng theo từng phần
- Có bảng markdown
- Có code Java hoàn chỉnh production-ready