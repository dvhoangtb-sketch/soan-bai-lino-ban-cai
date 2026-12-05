# Soạn Bài Lino — file cài

App soạn **giáo án tiếng Anh chuẩn TESOL 250h** theo mẫu giáo án của trung tâm: thả sách / tài liệu (PDF, Word,
PowerPoint, ảnh) vào, chọn bài, app soạn đủ 13 mục và xuất **Word + PDF**.

## Tải về

👉 **[Tải bản mới nhất](https://github.com/dvhoangtb-sketch/soan-bai-lino-ban-cai/releases/latest)** — chọn file
`SoanBaiLino-Setup-<ngày>.exe` trong mục *Assets*.

Các bản cũ (đặt tên theo ngày cập nhật): [tất cả các bản](https://github.com/dvhoangtb-sketch/soan-bai-lino-ban-cai/releases).

## Cài đặt (Windows 10/11)

1. Bấm đúp file `SoanBaiLino-Setup-….exe` → **Install**. Không cần quyền quản trị máy.
   Nếu Windows hiện "Windows protected your PC", bấm **More info → Run anyway**.
2. App tự mở trong trình duyệt. Lần đầu: **tạo mật khẩu admin**.
3. Vào **Quản trị → Khoá Claude API**, dán khoá API (xem bên dưới) rồi bấm **Lưu**.
4. Giáo viên đăng ký bằng số điện thoại; admin duyệt và cấp quyền.

Muốn có file PDF và ảnh xem trước giáo án thì máy cần cài **Microsoft Word** (không có Word vẫn ra file .docx).

## Khoá Claude API (bắt buộc để app tự soạn)

- **Không cần** gói Claude Pro, **không cần** cài Claude Code.
- Tạo tài khoản ở [platform.claude.com](https://platform.claude.com), nạp tiền, vào **API Keys → Create Key**, chép khoá
  `sk-ant-…` dán vào app. Khoá chỉ lưu trên máy của anh/chị.
- Chi phí ước tính: khoảng **0,2–0,4 USD mỗi giáo án** (Claude Opus 5.5); chọn Sonnet 5.5 trong Quản trị để rẻ khoảng một nửa.

## Cập nhật

App tự kiểm tra bản mới: **Quản trị → Phiên bản → Kiểm tra bản mới → Cập nhật ngay**. App tự tải, cài và mở lại;
dữ liệu, mật khẩu, danh sách số điện thoại giữ nguyên. Hoặc tải file cài mới ở trên và cài đè.

## Dữ liệu nằm ở đâu

- Bài đã soạn, mẫu giáo án, tài liệu: `Documents\Soạn Bài Lino` (đổi được trong Quản trị → Thư mục làm việc).
- Tài khoản, quyền, khoá API, nhật ký: `%APPDATA%\SoanBaiLino`.
- Quên mật khẩu admin: xoá file `%APPDATA%\SoanBaiLino\admin.json` rồi mở lại app để tạo mật khẩu mới.
