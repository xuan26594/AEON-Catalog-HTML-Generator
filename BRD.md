# BUSINESS REQUIREMENTS DOCUMENT (BRD)
## AEON Catalog HTML Generator
**Phiên bản:** 1.0 – Hợp nhất quy trình V1/V2/V3 và các nâng cấp đã thống nhất  
**Ngày:** 20/12/2026  
**Cơ sở:** Source `aeon_catalog_html_tool_v3_open_sans.zip` (`app.py`, `README.md`, `requirements.txt`, `render.yaml`) và các quyết định nghiệp vụ đã xác nhận.

## 1. Tổng quan nghiệp vụ
### 1.1 Bối cảnh
Catalog Excel chứa thuộc tính sản phẩm theo dạng cột. Việc chuyển dữ liệu thành HTML mô tả sản phẩm thủ công cho từng SKU mất thời gian, dễ sai khác về nội dung, cấu trúc và định dạng. Tool tự động tạo HTML hàng loạt, cho phép rà soát/chỉnh sửa riêng từng SKU, rồi xuất lại Excel.
### 1.2 Mục tiêu
- Tạo HTML theo template AEON từ dữ liệu Catalog.
- Giữ nguyên workbook và 43 cột theo yêu cầu; chỉ cập nhật `long_description`.
- Cho phép preview, sửa mã HTML và lưu độc lập theo từng SKU.
- Chuẩn hóa font Open Sans, cảnh báo dữ liệu thiếu và giảm thao tác thủ công.
### 1.3 Giá trị kỳ vọng
Tăng tốc xử lý catalog; đồng nhất mô tả; giảm lỗi copy/paste; tạo điểm kiểm tra trước khi bàn giao file.

## 2. Phạm vi
### 2.1 Trong phạm vi
- Upload `.xlsx`, giới hạn hiện tại 30 MB.
- Tìm header trong 10 dòng đầu của worksheet; yêu cầu `product_name`, `sku`, `long_description`.
- Đọc dòng có dữ liệu, bỏ dòng trống, map field và sinh HTML.
- Dùng tối đa hai URL ảnh từ `image_links`; thiếu URL thì bỏ thẻ ảnh tương ứng.
- Hiển thị thống kê, SKU, cảnh báo và preview.
- Chỉnh sửa HTML theo từng SKU; preview cập nhật khi nhập; lưu theo SKU.
- Tải workbook `.xlsx` có HTML mới.
### 2.2 Ngoài phạm vi hiện tại
- Tự sửa hoặc tự suy luận dữ liệu nguồn sai/thiếu.
- Trình soạn thảo WYSIWYG như Word; hiện tại chỉnh sửa mã HTML.
- Đẩy HTML trực tiếp lên AEONESHOP/API/PIM.
- Tài khoản, phân quyền, phê duyệt nhiều cấp, lịch sử phiên bản.
- Lưu trữ kết quả lâu dài; hiện tại dữ liệu phiên được giữ trong RAM.

## 3. Vai trò
| Vai trò | Trách nhiệm |
|---|---|
| Catalog Operator | Chuẩn bị file, upload, rà soát SKU, chỉnh HTML, save và download. |
| Business Owner | Phê duyệt template, wording, mapping và quy tắc dữ liệu. |
| Developer/IT | Duy trì Flask, mapping, template, xử lý file và deployment. |
| QA/UAT | Kiểm thử mapping, preview, save, file đầu ra và tình huống lỗi. |

## 4. Quy trình nghiệp vụ end-to-end
1. **Upload:** người dùng chọn Catalog `.xlsx`.
2. **Validate:** kiểm tra định dạng, dung lượng, tìm header bắt buộc trong 10 dòng đầu.
3. **Read & map:** đọc các dòng sản phẩm không trống và ánh xạ theo tên cột.
4. **Generate:** tạo HTML theo template; escape text; chèn tối đa hai ảnh; áp dụng CSS và Open Sans.
5. **Write initial HTML:** ghi HTML sinh tự động vào `long_description` trong workbook đang xử lý.
6. **Select SKU:** người dùng chọn từng sản phẩm trong danh sách.
7. **Edit & preview:** chỉnh mã HTML; iframe preview cập nhật trực tiếp.
8. **Save SKU:** bấm “Lưu HTML sản phẩm này”; server cập nhật đúng worksheet, dòng và cột `long_description`.
9. **Repeat & download:** lặp lại với SKU cần sửa; tải `*_HTML_READY.xlsx`. Chỉ nội dung đã save được bảo đảm có trong file tải.

![Data flow](assets/data-flow.svg)

## 5. Yêu cầu chức năng
| ID | Yêu cầu | Mức độ |
|---|---|---|
| FR-01 | Upload file `.xlsx` tối đa 30 MB. | Must |
| FR-02 | Nhận diện worksheet có đủ 3 header bắt buộc trong 10 dòng đầu. | Must |
| FR-03 | Bỏ dòng trống; đọc dữ liệu theo tên cột. | Must |
| FR-04 | Sinh HTML theo template AEON và ghi vào `long_description`. | Must |
| FR-05 | Thống kê số dòng, số HTML tạo, thiếu SKU/tên, thiếu mô tả gốc. | Should |
| FR-06 | Hiển thị danh sách SKU, cảnh báo và số ảnh. | Should |
| FR-07 | Chọn SKU và sửa HTML độc lập theo SKU. | Must |
| FR-08 | Preview cập nhật khi người dùng nhập HTML. | Must |
| FR-09 | Lưu HTML vào đúng ô của SKU được chọn. | Must |
| FR-10 | Tải workbook kết quả `.xlsx`. | Must |

## 6. Phân tích Data Mapping
Mapping chi tiết nằm trong trang **Data Mapping** và bảng dưới đây.

![Data mapping](assets/data-mapping.svg)

| Cột Excel nguồn | Trường HTML đích | Quy tắc |
|---|---|---|
| `product_name` | Tên sản phẩm, heading | Text được trim và HTML-escape. |
| `sku` | SKU | Text được trim và HTML-escape. |
| `brand_name` | Thương hiệu | Text được trim và HTML-escape. |
| `product_origin` | Xuất xứ thương hiệu; Nước sản xuất | Một cột nguồn được dùng cho hai nhãn. |
| `extended_name` | Thể tích/Khối lượng; Quy cách đóng gói | Một cột nguồn được dùng cho hai nhãn. |
| `long_description` | Đặc điểm nổi bật | Lấy mô tả gốc, sau đó bị thay bằng HTML mới. |
| `image_links` | Tối đa 2 thẻ ảnh | Trích URL HTTP(S), loại trùng, lấy 2 URL đầu. |

**Trường tĩnh/placeholder:** Hạn sử dụng hiển thị “Xem trên bao bì sản phẩm.”; hướng dẫn sử dụng và bảo quản vẫn là `......` / `.......`; các lưu ý và nội dung lý do mua tại AEONESHOP được viết cố định trong template.

### 6.1 Quy tắc chuẩn hóa
- Header được trim và chuyển chữ thường để dò key.
- `None` thành chuỗi rỗng; số thực có phần thập phân bằng 0 hiển thị như số nguyên; chuỗi được trim.
- Text động được HTML-escape trước khi chèn vào HTML.
- Dòng không có SKU hoặc tên vẫn có thể tạo HTML nếu còn dữ liệu khác, đồng thời được cảnh báo.
- Thiếu mô tả gốc không được tự bịa; phần đặc điểm nổi bật có thể rỗng và được thống kê.

## 7. Quy tắc nghiệp vụ & kiểm soát
- Không thêm/xóa cột; mục tiêu cập nhật duy nhất là `long_description`.
- `product_origin` và `extended_name` là mapping 1 nguồn → 2 nhãn theo xác nhận của Business Owner.
- Mỗi SKU cần save sau khi chỉnh; nếu chuyển SKU trước khi save, thay đổi chưa lưu có thể mất.
- Tối đa 2 ảnh; không tạo thẻ ảnh khi thiếu URL.
- HTML editor chấp nhận tối đa 2 MB mỗi SKU theo endpoint hiện tại.

## 8. Kiến trúc hiện tại
Flask xử lý request; `openpyxl` đọc/ghi workbook; HTML template được render từ `app.py`; JavaScript phía trình duyệt điều khiển SKU selector, textarea editor, iframe preview và API save; dictionary `OUTPUTS` giữ bytes và metadata phiên trong RAM; deployment hiện tại dùng Render/Gunicorn. Open Sans tải từ Google Fonts, có fallback Arial/Helvetica.

## 9. Ngoại lệ và xử lý lỗi
| Tình huống | Hành vi hiện tại / lưu ý |
|---|---|
| File không phải `.xlsx` | Báo chọn file hợp lệ. |
| Không tìm thấy header bắt buộc | Báo không nhận diện sheet. |
| Không có dòng sản phẩm có thể tạo HTML | Báo không tìm thấy dữ liệu phù hợp. |
| Thiếu SKU/tên | Có thể tạo HTML nhưng đánh dấu cảnh báo. |
| Thiếu mô tả gốc | Vẫn tạo HTML; cảnh báo, nội dung đặc điểm có thể rỗng. |
| Thiếu ảnh | Bỏ thẻ ảnh tương ứng. |
| Token phiên không còn | Save trả lỗi; cần upload lại. |
| HTML trên 2 MB | Save từ chối. |

## 10. Yêu cầu phi chức năng
- Upload tối đa 30 MB; HTML mỗi SKU tối đa 2 MB.
- Responsive; editor hai cột trên desktop, một cột trên màn hình hẹp.
- Open Sans; fallback Arial/Helvetica/sans-serif. Google Fonts cần Internet.
- Preview iframe có sandbox; tuy nhiên HTML xuất ra cần được kiểm tra theo quy định nền tảng đích.
- Workbook cần UAT để xác nhận định dạng, công thức và thành phần Excel đặc thù.
- Chưa có SLA hiệu năng được xác nhận.

## 11. Rủi ro và đề xuất
| Rủi ro | Tác động | Đề xuất |
|---|---|---|
| Phiên lưu trong RAM | Restart/deploy có thể mất file và token. | Dùng storage/Redis/DB có TTL. |
| Chưa save khi đổi SKU | Mất nội dung vừa sửa. | Cảnh báo unsaved changes, autosave hoặc chặn chuyển SKU. |
| HTML không sanitize | Có thể chứa tag/attribute nguy hiểm khi đưa lên hệ thống đích. | Allowlist tag/attribute; loại script, event handler và javascript URL. |
| Mapping dùng chung nguồn | Dữ liệu hiển thị sai nếu semantics cột thay đổi. | Duyệt mapping và quản lý version. |
| Placeholder còn tồn tại | Nội dung sản phẩm chưa hoàn chỉnh. | Xác nhận nguồn dữ liệu hoặc quy trình điền thủ công. |
| Chưa có xác thực | Rủi ro nếu app public. | Bổ sung authentication/authorization hoặc giới hạn truy cập. |
| Workbook có cấu trúc đặc thù | Có thể ảnh hưởng định dạng/đối tượng. | UAT bằng file Catalog thực tế. |

## 12. UAT / Tiêu chí nghiệm thu
| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| UAT-01 | Upload `.xlsx` hợp lệ dưới 30 MB. | Hiển thị trang kết quả. |
| UAT-02 | Header hợp lệ nằm trong 10 dòng đầu. | Sheet được nhận diện và đọc dòng. |
| UAT-03 | Thiếu một header bắt buộc. | Báo lỗi nhận diện. |
| UAT-04 | Kiểm tra `product_origin`, `extended_name`. | Hai mapping kép hiển thị đúng như quy ước. |
| UAT-05 | 0, 1, 2 hoặc hơn 2 URL ảnh. | Chỉ tối đa 2 ảnh, không lặp URL. |
| UAT-06 | Sửa SKU A và save. | Chỉ ô `long_description` của SKU A thay đổi. |
| UAT-07 | Download sau khi save. | File mở được, cột khác giữ nguyên theo yêu cầu. |
| UAT-08 | Chỉnh nhưng không save rồi đổi SKU. | Xác nhận giới hạn hiện tại; đề xuất cảnh báo. |
| UAT-09 | Kiểm tra font. | Open Sans hoặc fallback hiển thị đúng. |
| UAT-10 | So sánh workbook đầu vào/đầu ra. | Không thêm/xóa cột; dữ liệu ngoài phạm vi không đổi. |

## 13. KPI đề xuất
Tỷ lệ dòng tạo HTML; tỷ lệ SKU thiếu dữ liệu; tỷ lệ SKU đã save/đã QA; thời gian xử lý mỗi Catalog; thời gian hoàn tất rà soát; tỷ lệ file xuất qua UAT. Một số KPI cần bổ sung tracking trước khi đo tự động.

## 14. Giả định và quyết định đã xác nhận
- Catalog mục tiêu có 43 cột; tool không thêm/xóa cột.
- `product_origin` dùng cho cả xuất xứ thương hiệu và nước sản xuất.
- `extended_name` dùng cho cả thể tích/khối lượng và quy cách đóng gói.
- `long_description` gốc dùng cho đặc điểm nổi bật trước khi được thay bằng HTML mới.
- Chỉnh sửa HTML riêng từng SKU; Open Sans; save rồi download.
- Hướng dẫn sử dụng/bảo quản vẫn là placeholder trong template hiện tại.

## 15. Triển khai tài liệu trên GitHub Pages
Website tài liệu trong bộ này là static site, có thể host bằng GitHub Pages. **Ứng dụng xử lý Excel hiện tại là Flask backend và không thể chạy trực tiếp trên GitHub Pages**; tiếp tục deploy app trên Render hoặc một server Python phù hợp. GitHub Pages chỉ host BRD, mapping, diagrams và hướng dẫn.

## 16. Thuật ngữ
| Thuật ngữ | Định nghĩa |
|---|---|
| Catalog | File Excel nguồn chứa dữ liệu sản phẩm. |
| SKU | Mã định danh sản phẩm. |
| HTML | Nội dung đánh dấu mô tả sản phẩm. |
| Workbook | Tập tin Excel gồm một hoặc nhiều worksheet. |
| Preview | Bản render HTML để kiểm tra. |
| Token | Mã phiên dùng tra cứu kết quả tạm trên server. |
| DFD | Data Flow Diagram – sơ đồ luồng dữ liệu. |
