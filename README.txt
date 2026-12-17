# MyCaRu Mobile – bản prototype đã cập nhật

## Có gì trong bản này
- Giao diện web co giãn cho điện thoại.
- Đăng ký/đăng nhập Email & Mật khẩu qua Firebase Authentication.
- Tạo phòng và chia sẻ mã mời.
- Người tham gia nhập mã để gửi yêu cầu; chủ phòng duyệt và chọn Khách hàng/Người bán.
- Vai trò được lưu trong thành viên của từng phòng, không lấy từ lựa chọn lúc đăng ký.
- Người chơi trong cùng phòng đồng bộ vị trí qua Realtime Database.
- Chat, gọi món, đánh giá 1–5 sao, quầy nguyên liệu và pha chế 3–5 giây.
- Khách NPC và âm thanh nền tự tạo.

## Cấu hình Firebase
1. Authentication > Sign-in method: bật Email/Password.
2. Realtime Database > Rules: thay toàn bộ bằng `database.rules.json`, kiểm tra rồi Publish.
3. Kiểm tra URL Database trong `index.html` đúng dự án/khu vực.
4. Dùng Firebase Hosting hoặc máy chủ HTTPS để chạy.

## Quy trình phòng
1. Chủ phòng tạo quán; chủ phòng mặc định có vai trò Người bán.
2. Người chơi nhập mã mời; ứng dụng ghi yêu cầu tham gia.
3. Chủ phòng chọn Khách hàng hoặc Người bán rồi nhấn Duyệt.
4. Sau khi được duyệt, người chơi mới đọc được dữ liệu phòng và tham gia.

## Lưu ý bảo mật quan trọng
- Đây vẫn là MVP/prototype. Các quy tắc Realtime Database giới hạn quyền truy cập cơ bản nhưng chưa thay thế backend tin cậy cho xử lý thanh toán, kiểm duyệt chat, chống spam, chống gian lận đơn hàng hoặc kiểm chứng giao dịch.
- Cấu hình rules phải được thử bằng Firebase Rules Playground/Emulator trước khi mở công khai.
- Mã mời là bí mật truy cập; chỉ chia sẻ với người mong muốn.
- Không dùng dữ liệu này để lưu thông tin nhạy cảm.

## Chạy thử
- Giải nén thư mục.
- Đưa nội dung thư mục `MyCaRu_Mobile` lên Firebase Hosting.
- Đăng ký 2 tài khoản trên 2 thiết bị. Tài khoản thứ nhất tạo phòng; tài khoản thứ hai nhập mã. Chủ phòng duyệt yêu cầu.

## Deploy Hosting
Cần Firebase CLI trên máy tính:
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# chọn project: mycaru-711de
# public directory: thư mục chứa index.html
firebase deploy --only hosting
```


Bản Cozy Cafe v3:
- Đã thay cảnh trong game bằng hình quán cà phê góc nhìn từ phía sau quầy bán hàng.
- Góc nhìn cố định, người chơi không cần di chuyển; quầy phục vụ luôn ở tiền cảnh.
- Khi tải lên GitHub, nhớ tải cả thư mục assets/cafe_counter_view.jpg cùng index.html.
