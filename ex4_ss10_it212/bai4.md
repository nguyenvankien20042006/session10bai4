# BÀI 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)

## Prompt chi tiết
"Hãy đóng vai trò là một **System Architect**. Dựa trên hệ thống Guai-api đã được index, hãy sinh ra phần **Đặc tả Yêu cầu Phi chức năng (NFR)** cho dự án Shop AI.  
Ràng buộc:  
1. Phân tích và đưa ra chỉ tiêu kỹ thuật rõ ràng cho **thời gian phản hồi (Response Time)** tối đa của các endpoint tra cứu sản phẩm.  
2. Đề xuất chiến lược **Indexing** để tối ưu hiệu suất cơ sở dữ liệu MySQL.  
3. Đặc tả yêu cầu về **độ trễ và an toàn bảo mật** của luồng cấp phát/xác thực JWT.  
Định dạng đầu ra: Xuất bản dưới dạng **Markdown Table**, có cột: Khía cạnh, Chỉ tiêu kỹ thuật, Giải pháp/Chiến lược."

---

## Bảng tài liệu NFR (do AI sinh ra)

| Khía cạnh                          | Chỉ tiêu kỹ thuật                                                                 | Giải pháp/Chiến lược                                                                 |
|-----------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Response Time (Tra cứu sản phẩm)  | Thời gian phản hồi tối đa **< 200ms** cho mỗi request tra cứu sản phẩm.            | - Sử dụng caching (Redis) cho dữ liệu sản phẩm phổ biến.<br>- Tối ưu truy vấn SQL.<br>- Triển khai load balancing cho API. |
| Hiệu suất MySQL (Indexing)        | Truy vấn SELECT/WHERE/ORDER BY phải trả kết quả trong **< 100ms** với dataset lớn. | - Tạo composite index cho các cột thường xuyên lọc (`category_id`, `price`).<br>- Sử dụng covering index cho các truy vấn phổ biến.<br>- Thực hiện phân tích query plan định kỳ. |
| JWT Authentication & Security     | Độ trễ xác thực JWT **< 50ms**.<br>Token phải có cơ chế refresh an toàn.           | - Sử dụng thuật toán ký hiệu quả (HS256 hoặc RS256).<br>- Triển khai refresh token với TTL ngắn.<br>- Ghi log toàn bộ sự kiện xác thực.<br>- Bảo vệ chống replay attack bằng nonce hoặc jti claim. |

---

## Kết luận
- Prompt đã được thiết kế chi tiết, tuân thủ cấu trúc yêu cầu.  
- Bảng NFR sinh ra có chỉ tiêu kỹ thuật rõ ràng, gắn với giải pháp cụ thể cho từng khía cạnh.  
- Đảm bảo hệ thống Shop AI có khả năng chịu tải cao, phản hồi nhanh, và bảo mật an toàn trong môi trường thực tế.  
