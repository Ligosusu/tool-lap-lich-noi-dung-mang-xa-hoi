# Nếp — Lập lịch nội dung mạng xã hội 30 ngày

Ứng dụng nhỏ để lập và theo dõi lịch biên tập thủ công cho Facebook, TikTok và Zalo. Toàn bộ ứng dụng nằm trong `index.html`; không cần cài đặt, máy chủ, tài khoản, kết nối mạng, dịch vụ backend, CDN hay bước build.

> **Lưu ý quan trọng:** Đây chỉ là bảng lịch biên tập thủ công. Ứng dụng **không tự đăng bài**, không kết nối và không gọi API của Facebook, TikTok hoặc Zalo. Bạn tự chuẩn bị nội dung, đăng trên nền tảng tương ứng rồi cập nhật trạng thái ở đây.

## 1. Mở ứng dụng trực tiếp bằng `file://`

1. Tải hoặc sao chép nguyên thư mục dự án về máy tính. Trong thư mục cần có hai file `index.html` và `README.md`.
2. Mở thư mục bằng File Explorer (Windows), Finder (macOS) hoặc trình quản lý tệp tương ứng.
3. Nhấp đúp vào **`index.html`**. Nếu máy hỏi ứng dụng mở file, chọn một trình duyệt hiện đại như Chrome, Edge, Firefox hoặc Safari.
4. Ứng dụng chạy ngay trong tab trình duyệt từ địa chỉ dạng `file:///.../index.html`. Không cần mở terminal và không cần chạy lệnh.
5. Để mở lại lịch, hãy dùng cùng file `index.html` và cùng trình duyệt trên cùng hồ sơ người dùng như lần trước.

Bạn cũng có thể kéo thả `index.html` vào cửa sổ trình duyệt. Không mở `README.md` thay cho trang ứng dụng.

## 2. Bắt đầu lập lịch

1. Trang mở lịch 30 ngày tính từ hôm nay. Dùng ô **Bắt đầu từ** để đổi ngày đầu kỳ; lịch luôn hiển thị 30 ngày liên tiếp kể từ ngày đã chọn.
2. Chọn **Thêm nội dung** ở đầu trang hoặc **＋ Thêm nội dung** tại một ngày cụ thể.
3. Nhập ngày đăng, chủ đề, ngành, nền tảng và định dạng. Các ngành có khung gợi ý riêng: **Quán ăn**, **Bán lẻ**, **Dịch vụ** và **Lưu trú**.
4. Khi đổi ngành trong biểu mẫu, ứng dụng tự điền khung caption, CTA và hashtag gợi ý vào các trường còn trống. Bạn có thể sửa tất cả nội dung cho đúng thương hiệu; gợi ý không tự được đăng.
5. Chọn trạng thái: **Ý tưởng**, **Đã chuẩn bị** hoặc **Đã đăng**, rồi bấm **Lưu nội dung**.
6. Bấm **Sửa** trên thẻ để cập nhật nội dung. Bấm **Xóa** nếu muốn gỡ một mục; ứng dụng sẽ hỏi xác nhận.
7. Bấm **▣ Sao chép caption** để chép khung caption, CTA và hashtag vào clipboard rồi dán vào nơi bạn cần.

Nền tảng có thể chọn là Facebook, TikTok hoặc Zalo. Định dạng gợi ý gồm ảnh đơn, album/carousel, video ngắn, bài viết, story, livestream và ưu đãi.

## 3. Tạo lịch mẫu

Bấm **Tạo lịch mẫu 30 ngày** để thêm gợi ý cho những ngày chưa có nội dung trong khoảng 30 ngày đang xem. Mẫu luân phiên qua bốn ngành, ba nền tảng, một số định dạng và các chủ đề gợi ý. Nội dung mẫu bắt đầu ở trạng thái **Ý tưởng**.

Lệnh này **không xóa hoặc ghi đè các ngày đang có nội dung**; nếu lịch đã kín, ứng dụng báo không còn ngày trống. Các gợi ý là khung tự soạn để bạn chỉnh sửa, không phải lịch tự động xuất bản.

## 4. Lọc và xuất dữ liệu

- Dùng bộ lọc **Nền tảng**, **Trạng thái** và ô **Tìm nội dung** để thu hẹp các thẻ đang xem. Tìm kiếm xét chủ đề, caption, ngành, nền tảng, định dạng, CTA và hashtag.
- Các số tổng quan đếm toàn bộ nội dung thuộc kỳ 30 ngày, không bị thay đổi bởi bộ lọc. Dòng “Hiển thị … / … nội dung” cho biết số mục đang khớp bộ lọc.
- **CSV** tải file bảng tính UTF-8, thuận tiện để mở bằng ứng dụng bảng tính.
- **JSON** tải dữ liệu có thông tin thời điểm xuất và khoảng ngày.
- Hai nút xuất chỉ đưa ra **các mục hiện đang khớp bộ lọc trong kỳ 30 ngày**. Nếu không có mục phù hợp, trước hết hãy xóa bộ lọc hoặc chọn ngày bắt đầu phù hợp.

## 5. Lưu trữ và riêng tư

Dữ liệu được ghi vào `localStorage` của trình duyệt trên thiết bị hiện tại sau mỗi lần thêm, sửa hoặc xóa. Ứng dụng không gửi nội dung đi đâu và không cần mạng. Dữ liệu không được đồng bộ tự động giữa thiết bị hoặc giữa các trình duyệt.

Để giảm nguy cơ mất dữ liệu, hãy xuất JSON định kỳ và giữ bản sao ở nơi an toàn. File xuất là bản dữ liệu để lưu trữ hoặc xử lý riêng; ứng dụng hiện không có chức năng nhập/khôi phục từ JSON.

Nếu thay đổi ngày bắt đầu, các mục nằm ngoài khoảng 30 ngày mới vẫn được giữ trong bộ nhớ, nhưng không hiện trong lịch, số tổng quan hoặc file xuất hiện tại. Chọn lại ngày bắt đầu có chứa những ngày đó để xem chúng.

## 6. Giới hạn

- Đây là công cụ lập kế hoạch cá nhân trên một trình duyệt, không có tài khoản, phân quyền, cộng tác nhiều người hay đồng bộ đám mây.
- Trạng thái “Đã đăng” chỉ là nhãn do bạn tự cập nhật, không được xác minh với nền tảng.
- Ứng dụng không cung cấp phân tích hiệu quả bài đăng, nhắc lịch, thông báo, đăng tự động, xuất ảnh hay lịch nhập ngược.
- Clipboard và tải file phụ thuộc khả năng của trình duyệt/hệ điều hành. Có cách sao chép dự phòng trong một số trình duyệt, nhưng quyền trình duyệt vẫn có thể ảnh hưởng.
- `localStorage` có thể bị xóa khi bạn xóa dữ liệu trang/trình duyệt, dùng chế độ riêng tư, đổi hồ sơ trình duyệt, đổi trình duyệt hoặc thiết bị; dung lượng cũng có giới hạn do trình duyệt quy định.
- Vì ngày đăng mới được chọn trong biểu mẫu bị giới hạn ở khoảng 30 ngày hiện tại, hãy đổi **Bắt đầu từ** trước khi tạo mục ở một kỳ khác.

## 7. Xử lý sự cố

**Trang trắng hoặc báo lỗi khi mở:** Mở lại `index.html` bằng trình duyệt cập nhật. Kiểm tra file đã tải đầy đủ và có phần mở rộng `.html`, không phải file văn bản bị đổi tên. Không cần chạy máy chủ.

**Mục vừa tạo không còn thấy:** Kiểm tra bộ lọc nền tảng/trạng thái/từ khóa và ngày bắt đầu. Mục ở ngoài kỳ hiện tại không hiện trong lưới; đổi ngày bắt đầu để tìm lại.

**Dữ liệu không được lưu:** Trình duyệt có thể đang ở chế độ riêng tư hoặc chặn lưu trữ cục bộ. Dùng hồ sơ trình duyệt thông thường, thử lại và xuất JSON ngay nếu nút xuất còn hoạt động. Không xóa dữ liệu trang nếu chưa có bản sao lưu.

**Không sao chép được caption:** Cho phép quyền clipboard nếu trình duyệt hỏi. Nếu vẫn lỗi, bấm **Sửa** và sao chép caption, CTA, hashtag từ các ô tương ứng.

**File CSV hiển thị lỗi font:** Mở bằng ứng dụng bảng tính hỗ trợ UTF-8; khi nhập file, chọn mã hóa **UTF-8** nếu ứng dụng có hỏi.

**Lịch mẫu không thêm được nội dung:** Có thể 30 ngày hiện tại đã có ít nhất một mục cho mỗi ngày. Chọn một khoảng ngày còn trống, hoặc xóa mục không cần rồi thử lại.

## 8. Tệp trong dự án

- `index.html` — giao diện, CSS và JavaScript của ứng dụng trong cùng một file.
- `README.md` — hướng dẫn này.
