# Kẻ Lưu Đày – Sinh Tồn (bản mẫu Android)

## Tính năng đã có trong bản mẫu
- Chơi offline, góc nhìn từ trên xuống, điều khiển bằng joystick cảm ứng.
- Nhân vật tự động bắn mục tiêu gần nhất.
- Có danh sách kỹ năng chủ động và bị động; không khóa số lượng kỹ năng đã học.
- Mỗi lần lên cấp, người chơi chọn thêm một kỹ năng trong 3 lựa chọn.
- Kỹ năng chủ động đã học tự thi triển theo thời gian hồi.
- Cây kỹ năng tự động phân bổ một điểm mỗi lần lên cấp, ưu tiên luân phiên sinh lực, sức mạnh, nhanh nhẹn, chí mạng và giáp.
- Có quái thường, trùm, EXP, cấp độ và màn hình gục ngã.

## Mở và biên dịch APK
1. Giải nén project.
2. Mở thư mục bằng Android Studio (bản hỗ trợ Android Gradle Plugin 8.7.3).
3. Chờ Gradle đồng bộ; cần JDK 17 và Android SDK 35.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug thường nằm ở `app/build/outputs/apk/debug/app-debug.apk`.

## Ghi chú
Đây là bản prototype 0.2.0, chưa phải bản phát hành hoàn chỉnh. Hình ảnh hiện dùng hình khối 2D vẽ trực tiếp, chưa có âm thanh, lưu tiến trình, menu cài đặt hoặc hệ thống trang bị hoàn chỉnh. Tên và nội dung là nguyên bản, lấy cảm hứng từ thể loại survivors/dark fantasy.

## Cập nhật 0.3.0 — người chơi tự chọn kỹ năng
- Khi lên cấp, trò chơi đưa ra 3 lựa chọn kỹ năng chủ động/bị động; người chơi tự chạm chọn.
- Rương báu xuất hiện theo mốc hạ quái. Chạm vào rương để mở bảng 3 phần thưởng kỹ năng; người chơi tự chọn.
- Không tự động học kỹ năng từ bảng chọn. Cây nội tại vẫn tự phân bổ điểm theo thiết lập hiện tại.

## Cập nhật 0.4.0 — Cài đặt ngoại hình miễn phí
- Có nút CÀI ĐẶT ngay trên HUD.
- Có 3 mục: Thời trang, Hiệu ứng, Thú cưng.
- Mỗi mục có 6 lựa chọn nguyên bản; tất cả đều mở sẵn và miễn phí trong game offline.
- Chạm để trang bị, thay đổi màu nhân vật/hiệu ứng/thú cưng ngay trong trận.
- Đây là ngoại hình tự thiết kế cho Kẻ Lưu Đày, không phải vật phẩm MTX hay tệp đồ họa độc quyền của Path of Exile.

## Tạo APK tự động bằng GitHub Actions
Máy tạo project trong phiên làm việc này không có Android SDK hoặc Gradle, nên không thể biên dịch và xác minh APK ngay tại đây. Project đã kèm workflow `.github/workflows/build-apk.yml` để GitHub biên dịch giúp:
1. Tạo một repository GitHub mới và tải toàn bộ nội dung thư mục project lên (giữ nguyên thư mục `.github`).
2. Mở thẻ Actions của repository.
3. Chạy workflow `Build Android APK` bằng nút `Run workflow` (hoặc push lên nhánh `main`).
4. Khi workflow chạy thành công, mở kết quả chạy và tải artifact `Ke-Luu-Day-debug-apk`.
5. Giải nén artifact để lấy `app-debug.apk`, chép sang điện thoại rồi cài đặt. Nếu Android hỏi, cho phép cài ứng dụng từ nguồn này.
APK debug dùng để thử nghiệm; chưa phải bản phát hành ký số.
