# Phạm vi kiểm chứng đã lưu

Nguồn là `RUNTIME.vi.md`, `runtime-verification.json`, `verification.json` và thư mục `evidence/` trong `outputs/VirtualMaster-3.2.91-noads-r2/` của gói workspace ngày 02/12/2026.

- **Định danh và cài đặt:** APK chốt có SHA-256 `c9601197cb6958cfb56b899a18cd7ed0639bb5930ff16f3a513150abcf8da8e8`; trạng thái cài đặt `PASS`. APK đã cài, APK bàn giao và thành viên `base.apk` trong APKS được ghi nhận khớp hash.
- **Bản chốt:** có bằng chứng khởi động VM, khôi phục hai luồng riêng, kiểm tra URI overlay đơn, khôi phục dấu kiểm dữ liệu và quay lại VM sau mở khóa.
- **Ứng viên cũ `89934999…`:** chuỗi 5 lần khởi động nguội, 20 lượt chuyển tab và phép thử video được ghi riêng cho ứng viên này. Không coi các kết quả đó là chuỗi đã chạy lại đầy đủ trên APK chốt.
- **Trạng thái tổng thể:** `PARTIAL_VALIDATION`. Chưa xác minh tiến độ chạy liên tục khi khóa màn hình, toàn bộ chuỗi khởi động/chuyển tab trên APK chốt, cửa sổ VM thu nhỏ, dữ liệu ảnh/âm thanh thực tế và các trường hợp còn thiếu được liệt kê trong báo cáo gốc.

Kết luận về bản đã cài cuối cùng dựa vào bằng chứng bàn giao ngày 01/12/2026. Lượt đối chiếu tài liệu ngày 02/12/2026 không có thiết bị ADB kết nối, nên không kiểm tra được việc cài lại hoặc cập nhật diễn ra sau mốc bàn giao.
