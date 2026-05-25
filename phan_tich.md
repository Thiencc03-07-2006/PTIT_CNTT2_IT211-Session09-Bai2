* Thành công (VIP) → INFO: Đây là luồng xử lý bình thường, hệ thống hoạt động đúng kỳ vọng.
* Mã hết hạn (EXPIRED) → WARN: Đây là lỗi nghiệp vụ do dữ liệu đầu vào của người dùng, không phải lỗi hệ thống nhưng cần theo dõi.
* Lỗi DB / logic hệ thống → ERROR: Đây là lỗi nghiêm trọng từ hệ thống, ảnh hưởng đến khả năng xử lý và cần fix ngay.