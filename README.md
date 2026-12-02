# Virtual Master — bản đã cài và kho lưu trữ

## Bản cài cuối cùng đã được xác nhận

**Bản cần chọn là `VirtualMaster-3.2.91-noads-r2.apk`, bản chốt có SHA-256 bắt đầu bằng `c9601197`.** Đây là APK khớp hoàn toàn với `final-installed.apk` đã lấy lại từ điện thoại và với hash `base.apk` trong bản ghi cài đặt cuối cùng.

**[Tải trực tiếp APK chốt](https://github.com/hoafff/virtual-master-archive/releases/download/archive-2026-12-02/VirtualMaster-3.2.91-noads-r2.apk)** · **[Tải bộ APKS chứa APK chốt và split ROM](https://github.com/hoafff/virtual-master-archive/releases/download/archive-2026-12-02/VirtualMaster-3.2.91-noads-r2.apks)** · **[Mở release bộ cài](https://github.com/hoafff/virtual-master-archive/releases/tag/archive-2026-12-02)**

| Thông tin | Giá trị đã đối chiếu |
| --- | --- |
| Bản mod | **Virtual Master 3.2.91 NoAds r2 — bản chốt** |
| Tệp APK | `VirtualMaster-3.2.91-noads-r2.apk` |
| Mã gói Android | `com.clone.android.dual.space` |
| Phiên bản ứng dụng | `3.2.91`, `versionCode=3291` |
| Kích thước APK | `164344619` byte, khoảng 156,73 MiB |
| Thiết bị ghi trong bằng chứng | iQOO Z9 / V2361A; Android host 16; guest Android 11, ROM 1037 |
| Mốc xác nhận cài thành công | Nhật ký công việc ngày **01/12/2026, 18:59 giờ Việt Nam** ghi bản chốt đã cài thành công và đối chiếu hash; đây là mốc ghi nhận, không phải thời điểm cài đặt chính xác đến giây |
| Mốc bàn giao cuối | **01/12/2026, 21:00:09 giờ Việt Nam**, theo `handoff-vm0.json` |

SHA-256 đầy đủ của APK chốt:

```text
c9601197cb6958cfb56b899a18cd7ed0639bb5930ff16f3a513150abcf8da8e8
```

Kết luận trên dựa vào bằng chứng cài đặt và bàn giao đã lưu ngày 01/12/2026. Lần cập nhật tài liệu ngày 02/12/2026 không có thiết bị ADB kết nối, nên không khẳng định điện thoại chưa được thay đổi hoặc cài lại sau mốc bàn giao đó.

## Phân biệt các bản để tránh chọn nhầm

| Bản | Hash APK để nhận diện | Trạng thái trong nhật ký |
| --- | --- | --- |
| **r2 chốt — bản cần chọn** | **`c9601197…f8da8e8`** | Đã cài, đọc lại hash từ Android và chép bộ cài vào Download; khớp `final-installed.apk` |
| r2 ứng viên trước khi sửa chuẩn hóa URI | `89934999…df13fe9` | Từng được cài trước đó; `installed-r2.apk` trong workspace là bản này, đã được thay bằng bản chốt |
| r1 / NoAds ban đầu | `bdc59db5…4c11ec2` | Bản cũ làm nền cho r2; không phải bản cài cuối cùng |

Bản chốt r2 sửa chuẩn hóa URI khi khôi phục ZIP để tránh tạo hai mục overlay trỏ tới cùng dữ liệu. Vì có nhiều APK mang cùng phiên bản ứng dụng `3.2.91`, cần nhận diện bằng **hash**, không chỉ bằng tên phiên bản hoặc hậu tố `r2`.

## Bằng chứng xác nhận

- [Bảng đối chiếu APK](docs/doi-chieu-apk.vi.md): APK bàn giao và `final-installed.apk` có cùng số byte và SHA-256; `installed-r2.apk` là ứng viên cũ có hash khác.
- [Tóm tắt định danh bản cài](docs/ban-cai-cuoi.json): tên file, hash, mốc xác nhận cài đặt và nguồn bằng chứng.
- Trong gói workspace, `outputs/VirtualMaster-3.2.91-noads-r2/evidence/installed-final-hashes.txt` ghi `base.apk` đã cài có hash `c9601197…`; `work/virtual-master-r2/evidence/install-final.log` ghi `Success`.
- `outputs/VirtualMaster-3.2.91-noads-r2/evidence/phone-delivery-hashes.json` đối chiếu APK trên máy tính, APK trong Download trên điện thoại và `base.apk` bên trong APKS cùng hash `c9601197…`.
- `verification.json`, `runtime-verification.json` và `evidence/handoff-vm0.json` trong thư mục r2 của gói workspace giữ bản ghi gốc. Các đường dẫn này nằm dưới `Documents/ChatGPT/brocook/` khi giải nén.

Ngày 02/12/2026, APK chốt được lấy nguyên trạng từ gói workspace đã xác minh; hash của nó được đối chiếu với `final-installed.apk` và các bản ghi trên. APK tải trực tiếp trong release không được dựng lại hay sửa byte.

## Tải và kiểm tra

Bạn có thể dùng các liên kết trực tiếp ở đầu trang hoặc tải bằng GitHub CLI.

Chỉ tải APK chốt và file kiểm tra hash:

```sh
gh release download archive-2026-12-02 --repo hoafff/virtual-master-archive \
  --pattern 'VirtualMaster-3.2.91-noads-r2.apk' \
  --pattern 'VirtualMaster-3.2.91-noads-r2.apk.sha256'
sha256sum -c VirtualMaster-3.2.91-noads-r2.apk.sha256
```

Tệp `.apk` là APK host của bộ split đang cài. Tệp `.apks` là ZIP chứa `base.apk` của bản chốt và `split_rom_7_1_2.apk` cùng chứng thư. Khi cần bộ split, chọn APKS r2; không coi `.apk` riêng là toàn bộ bộ cài split. Hướng dẫn cài cập nhật và hoàn nguyên gốc nằm trong README bên trong thư mục r2 của gói workspace.

| Tệp | SHA-256 |
| --- | --- |
| `VirtualMaster-3.2.91-noads-r2.apk` — bản chốt | `c9601197cb6958cfb56b899a18cd7ed0639bb5930ff16f3a513150abcf8da8e8` |
| `VirtualMaster-3.2.91-noads-r2.apks` — bộ split chứa bản chốt | `f6b063687ddc143987ede58f6cae7d9f1c215c8975281dd39df89e8940d3a3c6` |
| `VirtualMaster-3.2.91-noads.apks` — bộ r1 cũ | `dc938fcab90310bcf8e80885d33d160ee2e367f9d07c1e499c4a342f781319b5` |

## Gói workspace và cách khôi phục

[Release workspace-2026-12-02](https://github.com/hoafff/virtual-master-archive/releases/tag/workspace-2026-12-02) chứa mã nguồn, APK riêng, dữ liệu build và bằng chứng. Đây là gói lưu trữ dự án; tên hoặc ngày của release workspace không biểu thị một bản Android mới hơn bản chốt đã nêu.

Gói `virtualmaster-2026-12-02.tar.zst` giữ các đường dẫn tương đối với `/home/hoaff`:

- `Documents/ChatGPT/brocook/work/virtual-master-r2`
- `Documents/ChatGPT/brocook/outputs/VirtualMaster-3.2.91-noads`
- `Documents/ChatGPT/brocook/outputs/VirtualMaster-3.2.91-noads-r2`

Gói lưu giữ file ẩn, quyền tệp, ACL, thuộc tính mở rộng và liên kết mềm trong phạm vi trên. Đích bên ngoài của liên kết mềm không được sao chép. Danh sách và SHA-256 từng file nằm trong `MANIFEST-virtualmaster.json` bên trong gói.

```sh
gh release download workspace-2026-12-02 --repo hoafff/virtual-master-archive \
  --pattern 'virtualmaster-2026-12-02.tar.zst*'
sha256sum -c virtualmaster-2026-12-02.tar.zst.sha256
mkdir -p restored
tar --zstd --acls --xattrs -xpf virtualmaster-2026-12-02.tar.zst -C restored
```

SHA-256 của gói workspace:

```text
45fa9d14bdfbb1a871d9928bd6adb4afd4ac438521e740ddde27bcc76453355a
```

## Phạm vi kiểm chứng chức năng

Việc cài APK chốt và đối chiếu hash đã được xác nhận. Trạng thái kiểm chứng khi chạy vẫn là **`PARTIAL_VALIDATION`** theo [tóm tắt tiếng Việt](docs/kiem-chung.vi.md): chưa xác minh toàn bộ ma trận nghiệm thu, gồm thực thi liên tục khi khóa màn hình và việc chạy lại đủ chuỗi 5 lần khởi động nguội/20 lượt chuyển tab trên đúng APK chốt. Kết quả của ứng viên `89934999…` được ghi riêng, không chuyển thành kết quả đã chạy trên bản `c9601197…`.
