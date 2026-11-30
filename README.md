# Chợ Phú Thịnh

Chợ trực tuyến cho sinh viên và mọi người. Có bốn khu gồm Đồ second hand, Nhà & phòng cho thuê, Sách & tài liệu và Việc làm.

## Mở trên máy

Cần Node.js 24 trở lên. Trên Windows, bấm đúp `Mo-Cho-Phu-Thinh.cmd` để chạy máy chủ và mở chợ trong trình duyệt. Giữ cửa sổ lệnh mở khi dùng chợ.

Bạn cũng có thể mở PowerShell trong thư mục chứa `server.cjs` và chạy:

```powershell
node server.cjs
```

Mở [Chợ Phú Thịnh](http://127.0.0.1:8000/) trong khi cửa sổ PowerShell vẫn đang chạy. Tạo tài khoản qua nút hình người trên thanh menu. Mở cửa sổ riêng tư và tạo tài khoản thứ hai để xem tin và gửi lời nhắn cho tài khoản đầu tiên.

Tin đăng, ảnh, tài khoản, tin đã lưu và tin nhắn được lưu trong `.market-data/market.sqlite`. Các tài khoản dùng chung địa chỉ máy chủ sẽ xem cùng một danh sách tin. Khi sao lưu, dừng máy chủ rồi sao chép toàn bộ thư mục `.market-data`.

## Đăng ký và đăng nhập

Tài khoản mới cần tên hiển thị, tên tài khoản, mật khẩu và ít nhất một thông tin liên hệ gồm email hoặc số điện thoại. Thông tin liên hệ trong hồ sơ được giữ riêng. Có thể đăng nhập bằng tên tài khoản, email hoặc số điện thoại cùng mật khẩu. Nếu nhiều tài khoản dùng chung thông tin liên hệ, hãy dùng tên tài khoản.

Vào **Tài khoản → Hồ sơ** để sửa thông tin, đổi mật khẩu và tạo mã khôi phục. Cất mã ở nơi riêng để dùng ở mục **Quên mật khẩu?**. Mã chỉ dùng được một lần. Nếu từng dùng đăng nhập mạng xã hội và vẫn còn phiên đăng nhập, mở hồ sơ để đặt tên tài khoản và mật khẩu.

## Bộ lọc khu vực

Cả bốn khu dùng Tỉnh/thành và Phường/xã. Danh sách lấy từ hai cột tên trong tệp `mã xã phường, tỉnh, tp.xlsx`, gồm 34 tỉnh/thành và 3.321 phường, xã, đặc khu. Khi đăng Đồ second hand hoặc Sách & tài liệu, người đăng có thể chọn Nhận trực tiếp, Giao hàng theo thỏa thuận hoặc Chấp nhận cả hai. Tin việc làm có lựa chọn Làm từ xa.

## Số lượng và gợi ý

Tin Đồ second hand và Sách & tài liệu có số lượng còn. Người bán chỉnh trong **Tin của tôi**. Số lượng 0 hiện **Hết hàng · Sold out**, số lượng lớn hơn 0 mở bán lại. Tin cũ chưa có số lượng sẽ hiển thị số lượng sau khi người bán cập nhật.

Trong **Tin của tôi**, có thể tìm tin theo tên hoặc danh mục, lọc theo trạng thái, sửa nội dung và ảnh hoặc tạm ẩn rồi hiện lại. Tạm ẩn giữ đường dẫn và các cuộc trò chuyện cũ, đồng thời gỡ tin và ảnh khỏi phần công khai.

Biểu mẫu đăng tin mới giữ phần chữ và ảnh khi tải lại trong cùng tab. Có thể chọn tối đa năm ảnh JPG, PNG hoặc WebP. Ảnh trên 1 MB, tối đa 24 MB mỗi tệp, được trình duyệt thử thu nhỏ xuống dưới 1 MB trước khi gửi. Tin nhà và phòng cho thuê có thể thêm diện tích và tiện ích. Trong **Tin của tôi**, người đăng có thể chuyển tin sang khu khác và giữ ảnh đã đăng.

Trang chủ gợi ý tối đa bốn tin dựa trên những danh mục bạn xem từ hai lượt. Lịch sử lưu 60 lượt gần nhất trong vòng 30 ngày trên trình duyệt. Dùng **Xóa lịch sử xem** để đặt lại gợi ý.

## Đưa lên mạng

Để cấp quyền quản trị, đăng nhập bằng tài khoản được chỉ định và lấy giá trị `user.id` tại `/api/state`. Đặt biến môi trường `MARKET_ADMIN_IDS` bằng ID đó, hoặc danh sách ID cách nhau bằng dấu phẩy, rồi khởi động lại. Quyền đi theo ID của tài khoản đã tạo. Menu **Tài khoản → Quản trị báo cáo** hiện các báo cáo mới, quyết định tạm ẩn hoặc hiện lại và lịch sử xử lý. Mỗi lần khách đăng nhập báo cáo tin, chợ kiểm tra tin còn công khai và tránh tạo trùng báo cáo đang chờ.

GitHub Pages phục vụ tệp tĩnh. Chợ cần máy chủ chạy Node.js và lưu cơ sở dữ liệu SQLite trên ổ đĩa bền vững. Khi triển khai, đặt `MARKET_HOST=0.0.0.0`, `PORT` theo cấu hình của máy chủ, `MARKET_DATA_DIR` vào thư mục lưu dữ liệu bền vững và `MARKET_ORIGIN` bằng địa chỉ HTTPS công khai của chợ.

Ảnh banner `Images/DSC_4753.jpg` do người dùng cung cấp. Ảnh tin đăng được người đăng tải lên từ biểu mẫu. Danh mục các khu nằm trong `Scripts/market-data.js`.

