# Đối chiếu bản APK đã cài cuối cùng

Ngày đối chiếu: 02/12/2026. Các file được đọc từ gói workspace có SHA-256 `45fa9d14bdfbb1a871d9928bd6adb4afd4ac438521e740ddde27bcc76453355a`. Gói tải lại khớp bản lưu đã xác minh trước khi dọn máy.

| File trong workspace | Số byte | SHA-256 |
| --- | ---: | --- |
| `outputs/VirtualMaster-3.2.91-noads-r2/VirtualMaster-3.2.91-noads-r2.apk` | 164344619 | `c9601197cb6958cfb56b899a18cd7ed0639bb5930ff16f3a513150abcf8da8e8` |
| `work/virtual-master-r2/final-installed.apk` | 164344619 | `c9601197cb6958cfb56b899a18cd7ed0639bb5930ff16f3a513150abcf8da8e8` |
| `work/virtual-master-r2/installed-r2.apk` | 164344619 | `8993499942e1e13c053bcfabb68aabc8605a27075650dbbffdf8a6244df13fe9` |
| `outputs/VirtualMaster-3.2.91-noads/VirtualMaster-3.2.91-noads.apk` | 164246179 | `bdc59db540a8a3abd3e55d558ad3698c3cd9353274ff25d3016a968f74c11ec2` |

Các đường dẫn trên nằm dưới `Documents/ChatGPT/brocook/` trong gói lưu. Hash được tính từ nội dung các APK, đồng thời đối chiếu với danh sách file đã lập khi lưu trữ.

Bản ghi `installed-final-hashes.txt` xác nhận `base.apk` đã cài có hash `c9601197…`. `phone-delivery-hashes.json` ghi APK trên máy tính, bản chép vào Download trên điện thoại và `base.apk` trong APKS cùng hash này. `install-final.log` có kết quả `Success`; `verification.json` có `device_installation=PASS`.

Nhật ký `work/virtual-master-r2/STATUS.md` ghi ứng viên `89934999…` được cài trước, sau đó bản chốt `c9601197…` được xác nhận cài thành công ở mốc 18:59 ngày 01/12/2026. Bản ghi bàn giao cuối có thời gian `2026-12-01T14:00:09.960766+00:00`, tương ứng 21:00:09 giờ Việt Nam.

Vì vậy, **bản cần chọn là APK r2 chốt có hash `c9601197…`**. Hai file có cùng kích thước hoặc cùng phiên bản `3.2.91` vẫn có thể là hai bản khác nhau; không dùng kích thước hay tên `installed-r2.apk` để suy ra bản cuối.
