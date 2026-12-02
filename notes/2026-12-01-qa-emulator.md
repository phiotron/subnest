# [A001-subnest] QA trên emulator — 2026-12-01

Phiên QA cuối cho bản 1.0.0 (sau khi đồng bộ pháp lý/store). Kiểm app trên máy ảo Android,
không đụng điện thoại thật. Ảnh/không cần ảnh; ghi lại kết quả + lỗi phát hiện.

## Môi trường
- Emulator `emulator-5554` — `sdk_gphone64_x86_64`, Android 17 (SDK 37), 1080 × 2400, density 420
  (~411dp), font scale 1.0, gói `com.phiotron.subnest`.
- Bản **release** (`flutter build apk --release`, ký bằng debug key — chỉ để QA, không upload được),
  cài đè lên bản trước.
- **Airplane mode BẬT** trong suốt phiên (không mạng): kiểm luôn hành vi offline của app.
- Điều khiển bằng `adb shell input` + đọc `uiautomator dump`; toạ độ lấy từ `bounds` (device px),
  **không** dùng ảnh screenshot đã bị scale.

## Đã kiểm và đạt
- **Tổng quan**: tổng tháng, banner nhắc nhở đang tắt, thẻ chi phí, "3 khoản cần xác nhận",
  "Thanh toán sắp tới", logo thật trên từng dòng.
- **Thống kê**: tab Tháng/Năm, thanh 12 tháng (chạm cột), vòng donut theo danh mục,
  "Đắt nhất", "Tăng giá", "12 tháng tới" (kèm ghi chú tương đối khi dữ liệu chưa đủ 12 tháng).
- **Thư viện**: tìm "net" → 10 kết quả, logo thật, nhãn "Giá tham khảo" cho dịch vụ chưa có giá
  vùng, dòng "Không phải? Tạo “net”" cho dịch vụ tự tạo.
- **Chọn gói**: sheet Netflix (Standard with ads / Standard / Premium), giá US, "Tiếp tục với …".
- **Form**: giá sửa trực tiếp + tính lại "Phần của bạn" ($25,50 ÷ 2 = $12,75), bật chia sẻ + stepper,
  bật dùng thử + chọn ngày, đổi tiền tệ, chip danh mục, đóng form quay lại Thư viện **giữ nguyên
  từ khoá tìm**.
- **Cài đặt**: đủ các mục (tiền, nhắc nhở, giao diện/ngôn ngữ, sắp xếp gói, tự động, dữ liệu,
  bảo mật, giới thiệu); "Giới thiệu" không còn dòng Logo.dev, "500 dịch vụ"; mở được Điều khoản /
  Chính sách (xem lỗi bên dưới), Giấy phép, Đánh giá, Góp ý.
- **Lịch**: xem Tháng (lưới, chấm ngày có khoản) và Danh sách (nhóm "Cuối tháng 12", "Tháng 1").
- **Quét ảnh chụp**: màn giới thiệu 3 bước, các nút mở Google Play/App Store, công tắc tự thêm/tự
  xác nhận, primer quyền ảnh → Android Photo Picker (chỉ thấy ảnh người dùng chọn).
- **Khoá PIN**: đặt 4 số (1234) → force-stop → mở lại bị hỏi PIN; nhập sai báo "Sai mã PIN. Thử lại.";
  nhập đúng vào app; tắt khoá thành công.
- **Che nội dung**: bật → screenshot ra ảnh đen hoàn toàn, thẻ recents của app cũng đen, nút chụp
  màn hình bị vô hiệu; tắt → chụp lại bình thường.

## Lỗi phát hiện & xử lý

### 1. Nút "Đổi biểu tượng" vô nghĩa với dịch vụ có logo đóng gói — ĐÃ SỬA
- **Hiện tượng**: ở form, dịch vụ Catalog có logo (Netflix, Spotify, …) vẫn hiện bút chì + mở sheet
  "Đổi biểu tượng"; chọn màu/chữ xong lưu, ô hiển thị **không đổi** vì `ServiceTile` luôn ưu tiên
  logo đóng gói (`serviceId` → logo) hơn màu/chữ.
- **Sửa tối thiểu (không đổi schema, không cần migration Drift)**: ẩn hẳn bút chì + semantics "Đổi
  biểu tượng" khi dịch vụ đã có logo đóng gói (`_canUsePhoto(context) == false`). Sheet vẫn còn cho
  dịch vụ tự tạo và dịch vụ Catalog chưa có logo. `ServiceTile` giữ nguyên, không thêm cờ override.
- **Code**: `lib/features/subscription_form/subscription_form_screen.dart` (`_header`).
- **Test**: thêm `S4 bundled logo: no Change tile affordance…` (bơm `ServiceLogoScope` giả qua
  `pumpAdd(logoSource: …)`) — có logo thì không còn "Change tile", chạm ô không mở sheet; dịch vụ tự
  tạo vẫn còn nút. `pumpAdd` thêm tham số `logoSource` (`test/features/catalog/add_harness.dart`).
- `flutter analyze`: no issues. Test đích (form + custom logo): 45 passed.

### 2. OCR trên emulator không chạy (giới hạn môi trường, không phải lỗi code)
- Chọn ảnh tổng hợp kiểu trang Google Play → kết quả "Không tìm thấy gói nào".
- Logcat: `dl-VisionOcr.optional_…apk has no usable artifacts`, `dl-MlkitOcrCommon… has no usable
  artifacts` — ML Kit chưa có model OCR trên emulator này (offline). Đây là **giới hạn môi trường**;
  parser `ScanRows`/`scan_parser` đã có unit test riêng.
- **Cần làm**: xác minh độ chính xác OCR trên máy thật hoặc emulator có mạng (tải model ML Kit).

### 3. Link pháp lý khi offline mở Chrome trắng (đã ghi nhận, chưa sửa)
- Airplane mode bật: chạm "Chính sách quyền riêng tư" → mở Chrome tới URL GitHub Pages → trang trắng
  (không tải được). `SettingsActions.openLegal` chỉ mở bản đóng gói khi `openExternal` trả về `false`,
  nhưng intent Chrome vẫn "thành công" dù trang không tải được.
- **Đề xuất**: kiểm tra mạng trước khi mở URL; offline thì mở thẳng `LegalScreen` (bản đóng gói). Chưa
  làm trong phiên này để giữ phạm vi sửa nhỏ.

### 4. Khác (cosmetic / theo locale, không chặn)
- Date picker bắt đầu cột **Thứ Hai** khi locale `vi` (MaterialLocalizations) — khác mockup nhưng đúng
  chuẩn locale; không coi là lỗi.
- Lịch tháng: nút tháng trước/sau nằm cùng hàng tiêu đề, lệch nhẹ so với design — chỉ thẩm mỹ.
- Một lần lỡ chạm recents mở app khác (`com.maglobal.balshift`) đang cài sẵn trên emulator; đã
  `force-stop`, không đụng dữ liệu. Tránh dùng recents khi QA.

## Dọn dẹp sau phiên
- PIN **tắt**, "Che nội dung" **tắt** (để lại trạng thái dùng bình thường).
- Xoá ảnh test `/sdcard/Pictures/scan_test.png`.
- Không commit các thư mục `notes/img/2026-11-11-*` (ảnh cũ, cố ý để ngoài git).

## Việc còn lại
- Chạy `flutter test` toàn bộ (nếu cần xác nhận lần cuối) và commit trên `dev`.
- Xác minh OCR trên máy thật/có mạng.
- Cân nhắc sửa lỗi link pháp lý offline (mục 3).
- iOS CI (Swift widget) chỉ chạy được trên GitHub Actions, không chạy trên Windows.
- AAB/upload store cần chốt version + ký thật.
