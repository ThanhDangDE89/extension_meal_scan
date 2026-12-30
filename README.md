# Báo cơm - Quét màn hình Base

Extension Chrome cho HR: đọc bảng phân ca, đơn nghỉ và đơn làm thêm trên Base Schedule và Base Timeoff, rồi tạo file Excel suất ăn cho khoảng ngày bạn chọn.

**[Tải bản mới nhất (bao-com.zip)](https://github.com/ThanhDangDE89/extension_meal_scan/releases/latest/download/bao-com.zip)**

## Cài đặt
Cần Chrome 116 trở lên.

1. Tải `bao-com.zip`, bấm chuột phải vào file > **Extract All** (Giải nén tất cả).
2. Mở thư mục vừa giải nén, trong đó có `HUONG-DAN.docx` (bản Word của hướng dẫn này) và thư mục `bao-com`. Chuyển thư mục `bao-com` vào nơi cố định, ví dụ `Documents`. Không xoá hay dời thư mục này sau khi cài, vì Chrome chạy extension từ đó.
3. Mở Chrome, gõ `chrome://extensions` vào thanh địa chỉ.
4. Bật **Chế độ dành cho nhà phát triển** (Developer mode) ở góc trên bên phải. Luôn để bật: tắt đi thì Chrome tắt luôn extension.
5. Bấm **Tải tiện ích đã giải nén** (Load unpacked), chọn thư mục `bao-com` có chứa file `manifest.json`.

   ![Vị trí công tắc và nút tải tiện ích](anh/cai-1-nap-tien-ich.png)
6. Bấm biểu tượng mảnh ghép trên thanh công cụ Chrome, ghim **Báo cơm**.
7. Tải lại các tab Base đang mở.

## Cách dùng
Đăng nhập Base, rồi bấm biểu tượng Báo cơm. Bảng điều khiển mở ở cạnh phải trình duyệt.

**1. Chọn ngày và lịch.** Chọn **Từ ngày**, **Đến ngày** và tick các lịch cần lấy, có nút **Chọn tất cả** và **Bỏ chọn tất cả**. Lần đầu dùng, nếu chưa thấy danh sách lịch thì bấm **Tải danh sách lịch**. Extension nhớ các lịch bạn đã bỏ chọn.

![Chọn ngày và lịch](anh/dung-1-chon-ngay-lich.png)

| Bạn chọn | Khoảng ngày được lấy |
|---|---|
| Không chọn ngày | Tuần này, từ thứ Hai đến Chủ nhật |
| Chỉ chọn Từ ngày | Từ ngày đó đến Chủ nhật của tuần đó |
| Chỉ chọn Đến ngày | Từ thứ Hai của tuần đó đến ngày đó |
| Cả hai ô | Đúng khoảng đã chọn, tối đa 30 ngày. Lấy một ngày thì chọn hai ô cùng ngày |

**2. Xác nhận.** Bấm **Xác nhận và lấy dữ liệu**. Extension mở một tab riêng, lần lượt đọc bảng phân ca của từng lịch, đơn nghỉ và đơn làm thêm trong khoảng ngày đã chọn, đọc xong tự đóng tab. Trong lúc chạy, bạn giữ nguyên tab đó và bảng điều khiển. Lấy 15 lịch trong một tuần mất khoảng 2 đến 3 phút. Muốn ngừng thì bấm **Dừng**.

![Extension đang tự lấy dữ liệu](anh/dung-2-tu-lay.png)

**3. File Excel.** Nếu đã lấy đủ và không có gì cần kiểm tra, file tự lưu vào `Downloads/Suat an`. Nếu có cảnh báo, bạn xem mục **Kiểm tra dữ liệu** rồi bấm **Xuất Excel**. Cả khoảng ngày nằm trong một file, mỗi ngày một cột. Xuất lại cùng khoảng ngày sẽ ghi đè file cũ.

![Số suất và file đã tự xuất](anh/dung-3-so-suat.png)

![File Excel](anh/dung-4-file-excel.png)

*Ảnh dùng dữ liệu minh hoạ.*

## Cách tính suất
| Trường hợp | Cách tính |
|---|---|
| Đơn nghỉ duyệt trước giờ chốt | Trừ suất. Giờ chốt trong ngày nghỉ: sáng 0h, trưa 6h, chiều và tối 11h |
| Đơn nghỉ duyệt sau giờ chốt | Không trừ, có liệt kê để bạn kiểm tra |
| Đơn làm thêm đã duyệt | Cộng suất nếu làm từ 30 phút trong khung giờ bữa: sáng 6h-7h30, trưa 11h-13h, chiều 17h-19h, tối 22h-24h |
| Đơn chờ duyệt, bị từ chối | Không tính |
| Một người có nhiều ca | Tối đa 1 suất mỗi bữa |

## Cập nhật
1. Tải `bao-com.zip` mới và giải nén.
2. Chép đè nội dung thư mục `bao-com` mới vào đúng thư mục `bao-com` cũ.
3. Vào `chrome://extensions`, bấm nút tải lại trên thẻ Báo cơm. Dữ liệu đã quét vẫn còn.

   ![Nút tải lại](anh/cai-2-tai-lai.png)

Số phiên bản nằm ở cuối bảng điều khiển.

## Lỗi thường gặp
| Hiện tượng | Cách xử lý |
|---|---|
| Chrome báo thiếu file manifest | Chọn lại đúng thư mục `bao-com` có `manifest.json` ngay bên trong |
| Không bật được chế độ dành cho nhà phát triển | Máy do công ty quản lý đang chặn, liên hệ bộ phận IT |
| Biểu tượng Báo cơm biến mất, thẻ extension bị tắt | Vào `chrome://extensions`, bật lại chế độ dành cho nhà phát triển, rồi bật công tắc trên thẻ Báo cơm |
| Extension biến mất hoặc báo lỗi | Thư mục `bao-com` đã bị xoá hoặc dời, làm lại từ bước 5 |
| Quét tay báo không thấy bảng | Kiểm tra trang đang mở là `schedule.base.vn` hoặc `timeoff.base.vn`, tải lại trang rồi thử lại |
| Chưa đọc được trang nào đó của Base | Kiểm tra đã đăng nhập Base và có quyền xem trang đó, rồi bấm **Xác nhận và lấy dữ liệu** lại |
| Báo "Chưa lấy đủ" | Bấm **Lấy lại phần còn thiếu**. Vẫn thiếu thì mở mục **Quét tay trên tab đang mở** |
| Lấy xong nhưng không tự xuất file | Có mục cần kiểm tra. Xem xong thì bấm **Xuất Excel** |
| Luôn báo một lịch chưa có ca nào | Lịch đó chưa xếp ca trên Base. Nếu không dùng lịch này thì bỏ tick |
| Chưa lưu được file | Đóng file Excel đang mở rồi xuất lại |

## Dữ liệu
Extension chỉ chạy trên `schedule.base.vn` và `timeoff.base.vn`. Dữ liệu lưu trên máy của bạn, không gửi đi nơi khác. Gỡ extension sẽ xoá dữ liệu đã quét; file Excel đã xuất vẫn còn.
