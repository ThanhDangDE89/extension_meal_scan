# Báo cơm - Quét màn hình Base

Extension Chrome cho HR: đọc bảng phân ca, đơn nghỉ và đơn làm thêm trên Base Schedule và Base Timeoff, rồi tạo file Excel suất ăn theo ngày.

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
Bấm biểu tượng Báo cơm, bảng điều khiển mở cạnh trang Base.

**1. Bảng phân ca.** Mở Base Schedule, chọn bộ phận, dạng bảng và "Phân theo nhân sự". Chọn thời gian ở phía trên bảng: chế độ **Tuần** hoặc **Tháng**, rồi bấm ô ngày để chọn ngày cần báo cơm. Bấm **Xác định bảng phân ca**, kiểm tra vùng được khoanh và tên bộ phận, rồi bấm **Lấy dữ liệu**. Bộ phận trên 30 người được Base chia thành nhiều trang, extension tự chuyển và đọc hết. Làm lại cho từng bộ phận.

![Khoanh vùng bảng phân ca](anh/dung-1-phan-ca.png)

**2. Đơn nghỉ và làm thêm.** Kiểm tra ngày rồi bấm **Lấy đơn**. Extension tự mở Base Timeoff, Xin nghỉ và Làm thêm trong một tab riêng, đọc xong tự đóng. Bạn không cần lọc trước. Nếu không tự lấy được, mở Base Timeoff, tab Danh sách, rồi dùng mục **Đọc từ trang Timeoff đang mở**; cách này không có đơn làm thêm.

![Tự lấy đơn nghỉ và làm thêm](anh/dung-2-don-nghi.png)

**3. File Excel.** Xem số suất và các mục cần kiểm tra, rồi bấm **Xuất Excel**. Mỗi ngày một file trong `Downloads/Suat an`. Xuất lại cùng ngày sẽ ghi đè file cũ.

![Số suất trước khi xuất](anh/dung-3-so-suat.png)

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
| Không thấy bảng trên tab này | Kiểm tra trang đang mở là `schedule.base.vn` hoặc `timeoff.base.vn`, tải lại trang rồi thử lại |
| Chưa đọc được trang Xin nghỉ, Làm thêm hoặc Timeoff | Kiểm tra đã đăng nhập Base và có quyền xem trang đó, rồi bấm **Lấy đơn** lại |
| Chưa lưu được file | Đóng file Excel đang mở rồi xuất lại |

## Dữ liệu
Extension chỉ chạy trên `schedule.base.vn` và `timeoff.base.vn`. Dữ liệu lưu trên máy của bạn, không gửi đi nơi khác. Gỡ extension sẽ xoá dữ liệu đã quét; file Excel đã xuất vẫn còn.
