# Trọ sinh viên Huế

Ứng dụng web cộng đồng giúp tân sinh viên tìm trọ gần trường ở Huế, và để sinh viên đang ở trọ xác nhận thông tin cho khóa sau.

- Chấm đỏ: nhà trọ chưa xác nhận. Xanh: đã được sinh viên, chủ trọ hoặc Đội Cờ đỏ xác nhận.
- Chủ trọ báo còn chỗ hoặc hết chỗ.
- Lọc theo trường, giá, phường, tiện ích; lưu và so sánh nhà trọ.
- Cài được lên màn hình chính điện thoại.

## Bật GitHub Pages

**Settings > Pages > Build and deployment**: chọn *Deploy from a branch*, nhánh `main`, thư mục `/ (root)`, rồi **Save**. Sau vài phút trang chạy tại `https://<tên-tài-khoản>.github.io/<tên-kho>/`.

## Mở đăng nhập và xác nhận

Trang cần một máy chủ Google Apps Script (mã và hướng dẫn nằm trong bộ cài đặt riêng, không có ở kho này). Khi có địa chỉ `/exec`, dán vào `cauhinh.js`.

## Các tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện |
| `cauhinh.js` | Địa chỉ máy chủ |
| `nhatro.json` | Địa chỉ, số phòng, giá tham khảo |
| `diadiem.json` | Trường học, ký túc xá |
| `hue.json`, `moc.json`, `phuong.json` | Đường, mốc số nhà, ranh giới phường |
| `logo.svg`, `dau.svg`, `icon/` | Logo và tranh minh họa |

## Quyền riêng tư

Kho này công khai. **Không đưa lên đây** họ tên, số điện thoại chủ trọ hay thông tin sinh viên. Chủ trọ muốn gỡ địa chỉ: mở một Issue, không ghi số điện thoại trong đó.

## Ghi nguồn

Dữ liệu bản đồ © những người đóng góp OpenStreetMap, giấy phép ODbL. Chữ Be Vietnam Pro, Lora, Dancing Script theo giấy phép SIL OFL. Thư viện bản đồ Leaflet, giấy phép BSD-2.
