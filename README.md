# Trạng Về Làng: từ project này đến App Store và Google Play

Project này gói bản web của game bằng Capacitor, dùng chung một mã nguồn (thư mục www) cho cả iOS và Android. Bạn không cần Mac: GitHub dựng sẵn máy Mac và máy Linux trên đám mây để build.

## Thứ tự nên làm (đường găng là 14 ngày thử nghiệm của Google)

**Bước 1. Mở tài khoản Google Play trước (ngày 1).**
Phí một lần 25 USD, cần thẻ Visa hoặc Mastercard đứng tên bạn, và giấy tờ tùy thân để xác minh. Tài khoản cá nhân mới phải chạy thử nghiệm kín với ít nhất 12 người, mỗi người ở lại tối thiểu 14 ngày liên tục, rồi mới xin được quyền đăng chính thức. Vì vậy hãy mở sớm và nhờ 12 người thân quen (cài app bằng link thử nghiệm) ngay khi có bản đầu.

**Bước 2. Cùng lúc, đăng ký Apple Developer Program.**
99 USD mỗi năm. Cần Apple ID bật xác thực hai lớp, họ tên pháp lý thật, địa chỉ và số điện thoại. Apple có thể mất vài ngày để duyệt tài khoản. Tại bước đăng ký, hệ thống sẽ cho biết bạn có đăng ký được từ Việt Nam không.

**Bước 3. Tạo tài khoản GitHub và một repository.**
Đẩy toàn bộ thư mục này lên. Repository công khai build miễn phí không giới hạn. Repository riêng có hạn mức phút miễn phí hàng tháng, và máy Mac bị tính phút nhiều hơn máy Linux, nên kiểm tra mức hiện hành tại trang giá của GitHub.

**Bước 4. Bật trang chính sách quyền riêng tư.**
Sửa email trong docs/privacy.html. Vào Settings, Pages, chọn nhánh main và thư mục /docs. Địa chỉ trang sẽ có dạng https://TÊN-GITHUB.github.io/TÊN-REPO/privacy.html. Cả hai cửa hàng đều đòi địa chỉ này.

**Bước 5. Android.**
1. Tạo khóa ký (giữ file và mật khẩu cẩn thận, đừng đưa lên GitHub):
   keytool -genkeypair -v -keystore upload.keystore -alias upload -keyalg RSA -keysize 2048 -validity 10000
2. Đổi khóa thành chuỗi base64 (Linux và Mac: base64 -w0 upload.keystore, Windows PowerShell: [Convert]::ToBase64String([IO.File]::ReadAllBytes("upload.keystore"))).
3. Vào Settings, Secrets and variables, Actions của repository, thêm: ANDROID_KEYSTORE_BASE64, ANDROID_KEYSTORE_PASSWORD, ANDROID_KEY_ALIAS, ANDROID_KEY_PASSWORD.
4. Tab Actions, chọn "Android (AAB)", bấm Run workflow. Tải file .aab về từ phần Artifacts.
5. Trong Play Console, tạo app, bật Play App Signing, tải .aab đầu tiên lên nhánh Kiểm thử kín và mời 12 người thử. Lần tải đầu phải làm bằng tay.
6. Muốn tự động hóa các lần sau: tạo service account trong Google Cloud, cấp quyền trong Play Console, lưu file JSON vào secret PLAY_SERVICE_ACCOUNT_JSON, rồi chạy workflow với ô "Tải thẳng lên Google Play" được tích.

**Bước 6. iOS.**
1. Trong App Store Connect, vào Users and Access, Integrations, tạo khóa API (vai trò App Manager). Tải file .p8 (chỉ tải được một lần), ghi lại Key ID và Issuer ID.
2. Trong tài khoản developer, ghi lại Team ID.
3. Thêm secrets: ASC_KEY_ID, ASC_ISSUER_ID, ASC_KEY_P8_BASE64 (file .p8 đổi sang base64), APPLE_TEAM_ID.
4. Trong App Store Connect, tạo app mới với bundle ID vn.trangvelang.app (đăng ký bundle ID này trước ở mục Identifiers).
5. Chạy workflow "iOS (TestFlight)". Bản build sẽ xuất hiện trong TestFlight sau vài phút xử lý. Cài thử bằng ứng dụng TestFlight trên iPhone.

**Bước 7. Điền hồ sơ và nộp duyệt.**
Dùng nội dung trong store/listing.md. Đừng quên khai báo quyền riêng tư (không thu thập dữ liệu) và độ tuổi.

## Cập nhật liên tục
Sửa www/index.html, đẩy lên GitHub, chạy lại workflow. Số phiên bản tự tăng theo số lần chạy nên không bao giờ trùng. Mỗi bản mới vẫn phải qua duyệt của Apple và Google (thường từ vài giờ đến vài ngày).

## Lưu ý
- Hai file workflow chưa được chạy thử trong môi trường thật, nên lần đầu có thể phải chỉnh nhỏ theo thông báo lỗi. Cứ gửi nguyên văn lỗi cho Claude để sửa.
- Mã gói vn.trangvelang.app là vĩnh viễn sau khi đăng. Nếu muốn đổi, hãy sửa capacitor.config.json, android/app/build.gradle và ios/App/App.xcodeproj trước khi tạo app trên cửa hàng.
- Phông chữ đang tải từ Google Fonts, nên khi không có mạng game dùng phông thay thế. Có thể nhúng phông vào app ở bản sau.
- Tiến trình chơi lưu trong bộ nhớ của WebView. Nên chuyển sang plugin lưu trữ bền của Capacitor trước khi ra bản chính thức.
