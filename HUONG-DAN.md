# Đưa QuảnLý lên CH Play

Thư mục này là một ứng dụng web hoàn chỉnh (PWA). Dữ liệu được lưu ngay trên thiết bị của người dùng, không cần máy chủ.

Các file:
- `index.html`: toàn bộ ứng dụng
- `manifest.webmanifest`: thông tin app (tên, màu, biểu tượng)
- `sw.js`: giúp app mở được khi mất mạng
- `icons/`: biểu tượng 192px và 512px

## Bước 1. Đưa trang lên internet (miễn phí, 5 phút)

Google Play cần một địa chỉ web công khai có HTTPS. Chọn một cách:

- **Netlify Drop** (dễ nhất): vào app.netlify.com/drop, kéo cả thư mục này vào trang. Bạn nhận được địa chỉ dạng `ten-gi-do.netlify.app`.
- **Firebase Hosting** hoặc **GitHub Pages**: cũng được, làm theo hướng dẫn của họ.

Mở địa chỉ vừa có trên điện thoại Android, bấm menu của Chrome rồi chọn "Cài đặt ứng dụng" / "Thêm vào màn hình chính". Nếu cài được và mở ra như một app, trang đã đạt yêu cầu.

## Bước 2. Tạo file .aab cho Google Play

1. Vào **pwabuilder.com**, dán địa chỉ trang ở bước 1, bấm Start.
2. Kiểm tra mục Manifest và Service Worker đều báo đạt.
3. Chọn **Package for stores**, rồi **Android**, rồi **Google Play**.
4. Điền:
   - **Package ID**: tên duy nhất, ví dụ `com.tencuaban.quanly`. Đặt xong thì không đổi được sau khi đã đăng.
   - **App version**: `1`, version name `1.0.0`.
   - **Signing key**: chọn để PWABuilder tạo mới.
5. Tải file zip về. Trong đó có file `.aab`, file khóa ký (`.keystore`) và file `assetlinks.json`.

**Giữ kỹ file khóa ký và mật khẩu.** Mất chúng thì khó cập nhật app sau này.

## Bước 3. Gắn xác thực tên miền (để app không hiện thanh địa chỉ)

Đặt file `assetlinks.json` vào thư mục `.well-known` trên trang của bạn, sao cho mở được địa chỉ:

`https://ten-trang-cua-ban/.well-known/assetlinks.json`

Nếu bạn bật Play App Signing (Google mặc định bật), cần thêm mã SHA-256 của khóa ký do Google cấp (xem trong Play Console, mục App integrity) vào file này.

## Bước 4. Đăng lên Google Play

1. Tạo tài khoản nhà phát triển tại play.google.com/console (có phí đăng ký một lần, kiểm tra mức phí hiện hành khi đăng ký).
2. Tạo ứng dụng mới, ngôn ngữ Tiếng Việt.
3. Điền **Store listing**: tên, mô tả ngắn, mô tả đầy đủ, biểu tượng 512x512 (dùng `icons/icon-512.png`), ảnh bìa 1024x500, ít nhất 2 ảnh chụp màn hình điện thoại.
4. Điền các mục bắt buộc: **chính sách quyền riêng tư** (cần một địa chỉ web, có thể là trang đơn giản nói rõ app lưu dữ liệu trên thiết bị), phân loại nội dung, khai báo an toàn dữ liệu, đối tượng người dùng.
5. Tải file `.aab` lên một bản phát hành (ban đầu nên chọn thử nghiệm kín). Tài khoản cá nhân mới thường phải chạy thử nghiệm kín với một số người thử trong một thời gian trước khi được lên bản chính thức; xem quy định hiện hành tại support.google.com/googleplay/android-developer/answer/14151465.
6. Gửi duyệt. Việc duyệt thường mất vài ngày.

## Lưu ý về dữ liệu

- Dữ liệu nằm trên chính điện thoại. Gỡ app hoặc xóa dữ liệu app là mất hết.
- Trong mục **Báo cáo** có nút **Xuất sao lưu** và **Nhập sao lưu**. Hãy xuất sao lưu định kỳ.
- Muốn dùng trên nhiều máy hoặc nhiều nhân viên cùng xem, cần chuyển phần lưu trữ sang Firebase hoặc Supabase. Việc này làm thêm sau được.

## Cập nhật app

Sửa `index.html`, đưa lại lên hosting. Với kiểu đóng gói này, người dùng nhận bản mới mà không cần cập nhật trên CH Play (đổi `V` trong `sw.js` từ `quanly-v1` thành `quanly-v2` để buộc làm mới bộ nhớ đệm).
