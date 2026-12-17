# Phiếu ghi kết quả kiểm

Họ tên: Võ Thị Thanh Thùy
Lớp: HCM-KS26-CNTT2
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Google Chrome 

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | Cần chạy `python kiem_tra.py` trên máy để ghi kết quả chính xác. |
| Trình kiểm W3C: số lỗi, số cảnh báo | Chưa xác minh; cần đưa `index.html` lên https://validator.w3.org/ để lấy số liệu thực tế. |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Họ tên (ô bắt buộc đầu tiên trong biểu mẫu). |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Chưa thể xác nhận theo code hiện tại: ô mật khẩu chưa có `minlength`, nên 7 ký tự vẫn có thể được chấp nhận nếu các trường bắt buộc khác hợp lệ. |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | Biểu mẫu gửi bằng `POST` đến đường dẫn `/dat-mua`; kết quả hiển thị phụ thuộc máy chủ xử lý đường dẫn này. |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | Địa chỉ sẽ có chuỗi tham số sau dấu `?`; mật khẩu được đưa vào URL dưới dạng tham số `mat_khau` (không an toàn). |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: banner (`header`), navigation (`nav`), main (`main`), complementary (`aside`), contentinfo (`footer`). |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Cần kiểm tra trực tiếp ở hai kích thước trên trình duyệt; không nên ghi kết quả khi chưa thử. |

Một điều tôi phải sửa sau khi kiểm (nếu có): Thêm `minlength="8"` cho ô mật khẩu nếu yêu cầu bài kiểm tra mật khẩu tối thiểu 8 ký tự; sau đó chạy lại các bước kiểm tra. Đồng thời ghi lại số liệu thực tế của script và W3C trước khi nộp.
