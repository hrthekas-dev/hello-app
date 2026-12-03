# Hello App — Flutter

App Hello đơn giản: hiện chữ "Hello, Eric!" + nút bấm đếm số lần.

## Cách cài lên iPhone khi chỉ có PC (không có Mac)

PC không build được file iOS, nên mình build qua GitHub Actions (máy Mac trên cloud, miễn phí cho repo public), rồi cài file IPA vào iPhone bằng Sideloadly.

### Bước 1 — Đưa code lên GitHub
1. Tạo repo mới trên github.com, để Public, tên ví dụ `hello-app`.
2. Tải file zip của project này về PC, giải nén.
3. Upload toàn bộ file trong thư mục giải nén lên repo (nút Add file > Upload files), Commit.

### Bước 2 — Build file IPA trên cloud
1. Vào repo vừa tạo > tab Actions > chọn workflow "Build iOS IPA (no codesign)" > Run workflow.
2. Đợi khoảng 5-10 phút cho tới khi job chạy xong (màu xanh).
3. Kéo xuống cuối trang job, mục Artifacts, tải `Hello-ipa` về, giải nén ra được file `Hello.ipa`.

### Bước 3 — Cài IPA vào iPhone bằng Sideloadly (PC Windows)
1. Tải Sideloadly tại https://sideloadly.io, cài trên PC.
2. Cắm iPhone vào PC bằng dây, bấm "Tin cậy" trên iPhone nếu nó hỏi.
3. Mở Sideloadly, chọn đúng iPhone ở ô iDevice, chọn file `Hello.ipa` ở ô IPA.
4. Nhập Apple ID của bạn (tài khoản Apple miễn phí là được), bấm Start. Nhập mật khẩu Apple ID khi nó hỏi.
   - Nếu Apple ID bật xác thực 2 lớp, Sideloadly sẽ hỏi mã xác thực gửi về iPhone, nhập mã đó vào.
5. Đợi cài xong, rút dây.

### Bước 4 — Tin cậy nhà phát triển trên iPhone
1. iPhone > Cài đặt > Cài đặt chung > Quản lý VPN & Thiết bị (VPN & Device Management).
2. Bấm vào Apple ID của bạn > Tin cậy.
3. Nếu iOS 16 trở lên và máy hỏi Developer Mode: Cài đặt > Quyền riêng tư & Bảo mật > Chế độ nhà phát triển (Developer Mode) > Bật, khởi động lại máy.
4. Mở app Hello trên màn hình chính.

## Hết hạn
Tài khoản Apple miễn phí thì app chạy được 7 ngày. Hết 7 ngày thì làm lại từ Bước 3 (cắm dây, cài lại file IPA cũ là được, không cần build lại).

## Sửa app
Sửa file `lib/main.dart` rồi làm lại Bước 1-2-3.
