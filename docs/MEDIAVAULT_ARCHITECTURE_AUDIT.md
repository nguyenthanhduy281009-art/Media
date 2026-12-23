# MediaVault — audit kiến trúc và ghi chú nâng cấp

## Phạm vi đã kiểm tra

- Repository: `nguyenthanhduy281009-art/Media`.
- Branch nền: `mediavault-reliability-2026-12-20`, là branch đang chứa PR #3.
- Ứng dụng hiện gồm `home.html` và `index.html`, dùng Firebase JavaScript SDK 8.10.0.
- `home.html` tải Firebase App, Authentication và Realtime Database; không tải Firebase Storage SDK.
- Nội dung media hiện nằm tại `media/{uid}/{mediaId}`. Trường `url` đang chứa Data URL/Base64; các trường hiện có như `type`, `name`, `size`, `mode`, `createdAt` được giữ nguyên.
- Không tìm thấy tính năng album, yêu thích, lưu trữ hoặc thùng rác trong mã nguồn nền trước thay đổi.

## Thay đổi trong nhánh nâng cấp

## Giao diện mới trong nhánh nâng cấp

- Chuyển bố cục trang chính sang dashboard hai vùng: thanh điều hướng bên trái và workspace nội dung.
- Thêm khu vực chào mừng, năm thẻ thống kê lấy từ thư viện thực tế, vùng upload riêng và tiêu đề thư viện theo danh mục đang chọn.
- Bố cục desktop dùng lưới nội dung nhiều cột; trên màn hình nhỏ, sidebar chuyển thành thanh danh mục ngang và các thao tác được sắp xếp lại.
- Thumbnail ảnh/video dùng `object-fit: contain` để không cắt nội dung; trình xem lớn vẫn giữ tỷ lệ gốc.
- Giữ nguyên các ID và handler chính của upload, Auth, tìm kiếm, sắp xếp, trình xem, trình chỉnh sửa và trình phát.

Các trường metadata mới là tùy chọn và tương thích với bản ghi cũ:

| Trường | Ý nghĩa |
| --- | --- |
| `favorite` | Boolean đánh dấu mục yêu thích. |
| `archivedAt` | Timestamp khi lưu trữ; `null` hoặc không tồn tại nghĩa là chưa lưu trữ. |
| `deletedAt` | Timestamp khi chuyển vào thùng rác; `null` hoặc không tồn tại nghĩa là chưa xóa mềm. |

- Bản ghi cũ không có ba trường trên vẫn xuất hiện trong thư viện như trước.
- Xóa thông thường là xóa mềm; dữ liệu media vẫn nằm trong Realtime Database và có thể khôi phục.
- Xóa vĩnh viễn chỉ xuất hiện trong thùng rác và yêu cầu xác nhận riêng.
- Thêm bộ lọc theo ảnh, video và âm thanh; nội dung âm thanh có thẻ xem riêng và trình phát không tự phát khi mở.
- Thư viện chính vẫn có dashboard, tìm kiếm, sắp xếp và thứ tự thủ công hiện có.
- Không thay đổi UID, đường dẫn `media/{uid}`, cấu trúc Base64 cũ, Firebase Rules hoặc cấu hình dự án.

## Giới hạn lưu trữ hiện tại

Data URL làm phình kích thước nhị phân khoảng một phần ba do Base64. Realtime Database giới hạn mỗi chuỗi ở 10 MB và mỗi lần ghi từ SDK ở 16 MB. Vì vậy nhánh này giới hạn tệp tải mới ở 7.000.000 byte và kiểm tra thêm độ dài Data URL trước khi ghi. Đây chỉ là biện pháp giảm rủi ro cho thiết kế hiện tại, không biến Realtime Database thành kho lưu trữ media tối ưu.

Firebase Storage phù hợp hơn cho byte hình ảnh, video và âm thanh. SDK hỗ trợ upload có thể tạm dừng, tiếp tục, hủy và theo dõi tiến trình. Tuy nhiên, theo tài liệu Firebase hiện hành, dự án cần gói Blaze để tạo và tiếp tục sử dụng Cloud Storage for Firebase; việc dùng mức miễn phí vẫn yêu cầu liên kết tài khoản thanh toán. Do chưa xác minh gói thanh toán và trạng thái bucket của dự án, nhánh này không bật Storage và không thực hiện migration.

## Lộ trình Storage đề xuất — chưa triển khai

1. Xác minh gói Firebase, bucket hiện có, dung lượng và quy tắc Storage đang áp dụng.
2. Thiết kế Storage Rules giới hạn quyền theo `request.auth.uid`, loại MIME và dung lượng; kiểm thử ở môi trường staging.
3. Bổ sung lớp truy cập media có thể đọc cả Data URL cũ lẫn đối tượng Storage mới.
4. Với upload mới, tải đối tượng lên Storage trước; chỉ ghi metadata Realtime Database sau khi upload thành công. Lưu `storagePath` để có thể xóa đối tượng đúng quyền.
5. Viết công cụ migration theo từng lô có thể chạy lại, có backup, checksum, đối chiếu số bản ghi và quy trình rollback. Không xóa Base64 cũ cho tới khi bản sao Storage đã được xác minh.
6. Chỉ chuyển dữ liệu cũ sau khi chủ dự án phê duyệt chi phí, Rules và kế hoạch rollback.

## Kiểm tra đã thực hiện

- Biên dịch cú pháp JavaScript của script ứng dụng bằng JavaScript engine: đạt.
- Kiểm tra ID HTML trùng lặp: không phát hiện.
- Kiểm tra các ID được truy cập bằng helper DOM có tồn tại: không phát hiện tham chiếu thiếu.
- Kiểm tra trực tiếp Firebase, giao diện trên trình duyệt thật, upload thực tế, quy tắc bảo mật production và dữ liệu người dùng: chưa thực hiện.

## Tham khảo chính thức

- Realtime Database limits: https://firebase.google.com/docs/database/usage/limits
- Cloud Storage upload resumable: https://firebase.google.com/docs/storage/web/upload-files
- Cloud Storage billing requirements: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
