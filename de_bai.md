# S04-B04 [Trung bình] Biểu mẫu đặt mua: các ô lựa chọn của Ba Lô Mây Trắng

- Mức độ: Trung bình (MEDIUM) · Thời gian dự kiến: 25 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: Session 03 Lesson 02 (`radio`, `checkbox`, `select`, `textarea`, nút `reset`)

Tệp phát: `S04_B04.zip`, giải nén rồi mở thư mục `S04_B04/bai_04` (link tải gắn trên LMS)

## 1. Bối cảnh

Cửa hàng Ba Lô Mây Trắng muốn khách đặt hàng qua biểu mẫu, không phải nhắn tin. Những gì khách chỉ được chọn trong số cửa hàng cho sẵn thì khách chọn, không phải gõ. Bài này thêm các ô lựa chọn vào biểu mẫu đặt mua.

Cửa hàng, sản phẩm, người trong bài đều là hư cấu. Tên sáu tỉnh, thành phố là tên thật, chỉ dùng làm lựa chọn.

## 2. Bạn nhận được

- `starter/index.html`: trang đã có khung thẻ ngữ nghĩa đủ năm vùng và biểu mẫu gửi tới `/dat-mua` bằng `post` với sáu ô chữ (Họ tên, Email, Mật khẩu, Số điện thoại, Số lượng, Ngày nhận hàng) và nút "Đặt mua". Chưa có thuộc tính xác thực.
- `starter/noi_dung.txt`: chữ của trang.
- `kiem_tra.py`, ảnh mẫu `mau/chang_4_390.png`. Thư mục `cong_cu` nằm cạnh thư mục `bai_04`, giữ nguyên.

## 3. Việc cần làm

Thêm bốn phần dưới đây vào biểu mẫu, sau ô Ngày nhận hàng và trước nút Đặt mua, theo đúng thứ tự.

1. **Phương thức thanh toán**: khách chọn đúng một trong hai. Tên trường `thanh_toan`.

   | Nhãn của lựa chọn | `id` | Giá trị gửi đi |
   |---|---|---|
   | Trả tiền mặt khi nhận hàng | `tien-mat` | `tien_mat` |
   | Chuyển khoản trước khi giao | `chuyen-khoan` | `chuyen_khoan` |

2. **Dịch vụ kèm theo**: khách chọn được nhiều hoặc không chọn gì. Tên trường `dich_vu`.

   | Nhãn của lựa chọn | `id` | Giá trị gửi đi |
   |---|---|---|
   | Thêu tên lên ba lô (thêm 30.000 đồng) | `theu-ten` | `theu_ten` |
   | Gói quà (thêm 10.000 đồng) | `goi-qua` | `goi_qua` |
   | Kèm áo mưa trùm ba lô (thêm 25.000 đồng) | `ao-trum` | `ao_trum` |

   Câu "Phương thức thanh toán:" và "Dịch vụ kèm theo:" đứng đầu đoạn văn chứa các lựa chọn.

3. **Tỉnh thành** (nhãn "Tỉnh thành", `id="tinh-thanh"`, `name="tinh_thanh"`): khách chọn trong danh sách thả xuống, theo thứ tự: Hà Nội (`ha_noi`), Hải Phòng (`hai_phong`), Huế (`hue`), Đà Nẵng (`da_nang`), Thành phố Hồ Chí Minh (`ho_chi_minh`), Cần Thơ (`can_tho`). Chữ trong ngoặc là giá trị gửi đi.
4. **Ghi chú giao hàng** (nhãn "Ghi chú giao hàng", `id="ghi-chu"`, `name="ghi_chu"`): khách viết được nhiều dòng.
5. Sau nút Đặt mua thêm nút "Nhập lại" đưa mọi ô về giá trị ban đầu.

Không dùng thẻ và thuộc tính chưa học (`fieldset`, `legend`, `checked`, `selected`...).

## 4. Kết quả mong đợi

Bấm lần lượt hai nút thanh toán: chọn nút này thì nút kia tự bỏ. Đánh dấu cả ba dịch vụ: cả ba cùng được chọn. Điền vài ô, chọn Đà Nẵng rồi bấm Nhập lại: mọi ô về ban đầu, danh sách về Hà Nội, không có gì được gửi. Script báo mọi mục đạt.

![Kết quả mong đợi ở 390 px](mau/chang_4_390.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script:

1. VS Code: File, Open Folder, mở thư mục `bai_04`.
2. Menu Terminal, New Terminal.
3. Gõ `python kiem_tra.py 4` rồi Enter. Windows báo không có lệnh `python` thì thử `py kiem_tra.py 4`; macOS thử `python3 kiem_tra.py 4`.

Sửa tới khi mọi mục đạt. Gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload"): không lỗi, không cảnh báo.

Lỗi thường gặp:

- Hai nút thanh toán khác `name`: thành hai nhóm riêng, chọn được cả hai.
- `option` thiếu `value`, hoặc `value` viết có dấu: giá trị gửi đi không theo quy ước của cửa hàng.
- Viết `<textarea ... />`: trình duyệt coi mọi thứ phía sau là chữ trong ô; trang mất luôn nội dung phụ và chân trang.
- Nút Nhập lại để kiểu gửi: bấm vào là gửi đơn.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S04_B04` (ví dụ `CNTT1_IT104_S04_B04`). Gốc kho là nội dung thư mục `starter` sau khi làm: `index.html`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
