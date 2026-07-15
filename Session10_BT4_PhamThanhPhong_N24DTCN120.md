# BÀI 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Tình huống nghiệp vụ

Hệ thống Shop AI (Guai-api) cần chuẩn bị hạ tầng cho các sự kiện traffic lớn (flash sale, khuyến mãi). Khách hàng yêu cầu bổ sung phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) vào tài liệu hệ thống để đảm bảo chất lượng vận hành khi lượng truy cập tăng đột biến.

---

## 2. Prompt thiết kế đưa vào Antigravity

```text
[Vai trò - Role]
Hãy đóng vai trò là một System Architect / Performance Engineer có kinh nghiệm thiết kế hạ tầng chịu tải cao (high-traffic architecture) cho các hệ thống thương mại điện tử sử dụng Spring Boot và MySQL.

[Mục tiêu - Goal]
Xây dựng phần Đặc tả Yêu cầu Phi chức năng (NFR) cho hệ thống Guai-api của dự án Shop AI, nhằm đảm bảo hệ thống vẫn hoạt động ổn định, phản hồi nhanh và an toàn khi xảy ra các sự kiện traffic lớn (flash sale, giờ cao điểm), đủ chi tiết để đội DevOps và Backend triển khai trực tiếp.

[Ngữ cảnh - Context]
- Dự án: Shop AI — nền tảng thương mại điện tử tích hợp AI, backend Guai-api.
- Công nghệ: Spring Boot 3.x, Spring Security, MySQL 8.x, JWT (Access Token 15 phút, Refresh Token 7 ngày).
- Kịch bản tải: Trong sự kiện flash sale, lượng truy cập vào các endpoint tra cứu sản phẩm (`/api/v1/products`, `/api/v1/products/{id}`, `/api/v1/products/search`) có thể tăng gấp 20–30 lần so với ngày thường.
- Bảng dữ liệu chính liên quan hiệu năng: `products` (hàng triệu bản ghi), `categories`, `users`, `refresh_tokens`.
- Hạ tầng dự kiến: có thể mở rộng theo chiều ngang (horizontal scaling), có tầng cache (Redis) và load balancer.

[Ràng buộc - Constraints]
Tài liệu NFR bắt buộc phải đưa ra chỉ tiêu kỹ thuật (metric) rõ ràng, đo lường được cho đúng 3 khía cạnh sau, mỗi khía cạnh phải có con số cụ thể kèm chiến lược đạt được:

1. THỜI GIAN PHẢN HỒI (Response Time): Quy định ngưỡng thời gian phản hồi tối đa (ví dụ theo p95/p99) cho các endpoint tra cứu sản phẩm, phân biệt rõ giữa điều kiện tải bình thường và điều kiện tải cao (flash sale). Nêu rõ ngưỡng nào bị coi là vi phạm SLA.

2. HIỆU SUẤT CƠ SỞ DỮ LIỆU MYSQL: Đề xuất chiến lược Indexing cụ thể (loại index, cột áp dụng, lý do) cho các truy vấn tra cứu/tìm kiếm sản phẩm phổ biến, đồng thời nêu chỉ tiêu về thời gian thực thi truy vấn (query execution time) và số lượng connection pool tối đa.

3. ĐỘ TRỄ VÀ AN TOÀN BẢO MẬT CỦA LUỒNG JWT: Quy định độ trễ tối đa cho thao tác sinh (issue) và xác thực (verify) JWT, đồng thời nêu các yêu cầu bảo mật bắt buộc (thuật toán ký, nơi lưu trữ, cơ chế thu hồi token) để đảm bảo an toàn khi lưu lượng xác thực tăng cao.

[Định dạng - Format]
Trình bày toàn bộ kết quả dưới dạng MỘT bảng Markdown duy nhất (Markdown Table) với các cột:
| Mã NFR | Khía cạnh | Chỉ tiêu kỹ thuật (Metric) | Điều kiện đo | Chiến lược/Giải pháp đề xuất | Ngưỡng vi phạm (SLA Violation) |

Mã hóa các dòng theo định dạng NFR-PERF-XXX (hiệu năng), NFR-DB-XXX (database), NFR-SEC-XXX (bảo mật JWT). Không viết văn xuôi giải thích thêm ngoài bảng, ngoại trừ 1 dòng ghi chú ngắn ở cuối nếu cần.
```

---

## 3. Bảng NFR do AI sinh ra

```text
# ĐẶC TẢ YÊU CẦU PHI CHỨC NĂNG (NFR) — HỆ THỐNG GUAI-API
## Dự án: Shop AI | Phiên bản: 1.0 | Ngày: 2026-07-15
```

| Mã NFR | Khía cạnh | Chỉ tiêu kỹ thuật (Metric) | Điều kiện đo | Chiến lược/Giải pháp đề xuất | Ngưỡng vi phạm (SLA Violation) |
|---|---|---|---|---|---|
| NFR-PERF-001 | Response Time - Tải bình thường | p95 ≤ 200ms, p99 ≤ 350ms cho `GET /api/v1/products` và `GET /api/v1/products/{id}` | Ngày thường, < 500 request/phút | Cache kết quả tra cứu tại tầng Redis (TTL 5 phút) cho các sản phẩm truy cập nhiều | p99 > 500ms trong 5 phút liên tiếp |
| NFR-PERF-002 | Response Time - Flash Sale (tải cao) | p95 ≤ 500ms, p99 ≤ 800ms cho toàn bộ endpoint tra cứu sản phẩm | Traffic tăng 20–30 lần so với ngày thường | Bật CDN/edge cache cho dữ liệu sản phẩm tĩnh; auto-scale pod theo CPU > 70%; giới hạn rate-limit theo IP/user | p99 > 1200ms trong 3 phút liên tiếp, hoặc tỷ lệ lỗi 5xx > 1% |
| NFR-PERF-003 | Response Time - Tìm kiếm sản phẩm (search) | p95 ≤ 400ms cho `GET /api/v1/products/search` với bộ lọc kết hợp | Cả tải thường và tải cao | Tách search sang Elasticsearch/OpenSearch thay vì query trực tiếp MySQL khi dữ liệu > 1 triệu bản ghi | p95 > 900ms |
| NFR-DB-001 | Indexing - Tra cứu theo khóa chính/khóa ngoại | Composite Index trên `products(category_id, status)`; Index đơn trên `products(created_at)` | Truy vấn danh sách sản phẩm theo danh mục, lọc trạng thái ACTIVE | Sử dụng B-Tree Index mặc định của InnoDB; review execution plan bằng `EXPLAIN` định kỳ | Query dùng full table scan (`type = ALL` trong EXPLAIN) |
| NFR-DB-002 | Indexing - Tìm kiếm theo tên/mô tả sản phẩm | Fulltext Index trên `products(name, description)` | Truy vấn `LIKE '%keyword%'` hoặc tìm kiếm từ khóa | Thay `LIKE` bằng `MATCH...AGAINST` với Fulltext Index, hoặc chuyển hẳn sang search engine ngoài (NFR-PERF-003) | Query search trung bình > 300ms trên tập dữ liệu > 500K bản ghi |
| NFR-DB-003 | Query Execution Time | Thời gian thực thi truy vấn đơn lẻ ≤ 100ms (P95) trên MySQL | Cả tải thường và tải cao | Chuẩn hoá schema, tránh SELECT *, dùng pagination (LIMIT/OFFSET hoặc keyset pagination) cho danh sách sản phẩm | Query > 300ms bị ghi vào Slow Query Log |
| NFR-DB-004 | Connection Pool | Tối đa 50 connection/instance (HikariCP), connection timeout ≤ 3s | Khi số lượng pod backend scale ngang trong flash sale | Cấu hình HikariCP `maximumPoolSize`, kết hợp Read Replica MySQL để tách read/write | Connection pool đạt 100% trong > 30s liên tiếp |
| NFR-SEC-001 | Độ trễ sinh (issue) JWT | Thời gian sinh Access Token + Refresh Token ≤ 50ms (p95) | Luồng đăng nhập, kể cả khi traffic cao | Dùng thuật toán ký bất đối xứng RS256 với key được cache trong bộ nhớ, tránh đọc key từ file mỗi request | Thời gian sinh token > 150ms |
| NFR-SEC-002 | Độ trễ xác thực (verify) JWT | Thời gian xác thực chữ ký + kiểm tra hạn token ≤ 20ms (p95) mỗi request | Mọi API request có kèm `Authorization: Bearer` | Xác thực chữ ký JWT tại tầng API Gateway/Filter trước khi vào Service, không gọi DB để verify chữ ký (chỉ gọi DB khi cần kiểm tra revoke) | Thời gian xác thực > 80ms hoặc gây nghẽn tại Gateway |
| NFR-SEC-003 | An toàn lưu trữ & thu hồi token | Refresh Token phải được lưu dạng hash (không lưu plain text) trong bảng `refresh_tokens`; hỗ trợ thu hồi (revoke) tức thời | Toàn bộ vòng đời token | Lưu Refresh Token qua HttpOnly + Secure Cookie phía client; hash bằng SHA-256 trước khi lưu DB; endpoint `/auth/logout` set `revoked = true` | Refresh Token bị lộ dưới dạng plain text, hoặc thao tác revoke không có hiệu lực ngay (delay > 1s) |
| NFR-SEC-004 | Chịu tải luồng xác thực khi traffic cao | Hệ thống xác thực JWT chịu được tối thiểu 5.000 request/giây mà không tăng tỷ lệ lỗi | Giờ cao điểm/flash sale | Stateless JWT giúp scale ngang không cần sticky session; đặt rate-limit riêng cho endpoint `/auth/login` và `/auth/refresh` để chống brute-force | Tỷ lệ lỗi xác thực (401/500 ngoài mong đợi) > 1% trong 5 phút |

**Ghi chú:** Các ngưỡng trên là chỉ tiêu tối thiểu để đảm bảo SLA vận hành mùa cao điểm; cần được kiểm chứng lại bằng load-test (JMeter/k6) trước khi đưa vào production.
