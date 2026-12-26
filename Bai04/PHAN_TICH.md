# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Input | Output hợp lệ | Bẫy |
|---|---|---|---|
| Quét vé | Mã vé (str) | Ghế (str) | Vé lạ, vé quét rồi |
| Hoàn vé | Mã vé (str) | Ghế được mở bán lại | Vé lạ, vé đã quét |
| Thống kê | Lựa chọn (str) | Số khách đã vào, danh sách chưa vào | Lựa chọn sai |
| Thoát | Lựa chọn (str) | Số khách đã vào | - |

## 2. Luồng chương trình

- Tạo dict tickets và set scanned
- Hiển thị menu, nhập lựa chọn
- Dùng match case xử lý chức năng
- Quét vé: kiểm tra vé, kiểm tra trùng, thêm vào scanned
- Hoàn vé: kiểm tra vé, xóa khỏi tickets
- Thống kê: in số khách và vé chưa vào
- Nhập sai thì báo lỗi, thoát thì kết thúc

## 3. Sau từng thao tác

| Thao tác | scanned | Số vé của suất | Kết quả |
|---|---|---:|---|
| Ban đầu | set() | 8 | Khởi tạo |
| Quét LT1001 | {LT1001} | 8 | Ghế F07 |
| Quét LT1001 | {LT1001} | 8 | Báo vé đã quét |
| Quét LT2001 | {LT1001} | 8 | Vé không hợp lệ |
| Quét LT1003 | {LT1001, LT1003} | 8 | Ghế G01 |
| Hoàn LT1005 | {LT1001, LT1003} | 7 | Trả ghế H10 |
| Hoàn LT1003 | {LT1001, LT1003} | 7 | Không cho hoàn |
| Thống kê | {LT1001, LT1003} | 7 | Đã vào 2/7 khách |
| Quét LT1005 | {LT1001, LT1003} | 7 | Vé không thuộc suất |
| Thoát | {LT1001, LT1003} | 7 | Đã vào 2/7 khách |

## 4. Dict, set và Big-O

- Dict tickets: lưu mã vé và ghế, tra cứu và xóa O(1)
- Set scanned: lưu vé đã quét, kiểm tra trùng O(1)
- scan: O(1)
- refund: O(1)
- arrived_line: O(1)
- not_arrived: O(n) do phải duyệt dict để giữ thứ tự bán