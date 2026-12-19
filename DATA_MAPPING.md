# Data Mapping & Business Rules

![Data mapping](assets/data-mapping.svg)

| Excel source | HTML destination | Rule |
|---|---|---|
| `product_name` | Tên sản phẩm; heading trong nội dung chi tiết | Giữ nguyên giá trị sau trim; HTML-escape |
| `sku` | SKU trong bảng thông tin | Giữ nguyên giá trị sau trim; HTML-escape |
| `brand_name` | Thương hiệu | Giữ nguyên giá trị sau trim; HTML-escape |
| `product_origin` | Xuất xứ thương hiệu; Nước sản xuất | Cùng một cột nguồn dùng cho hai nhãn theo quyết định nghiệp vụ |
| `extended_name` | Thể tích/Khối lượng; Quy cách đóng gói | Cùng một cột nguồn dùng cho hai nhãn theo quyết định nghiệp vụ |
| `long_description` | Đặc điểm nổi bật | Đọc mô tả gốc, đưa vào HTML mới; sau đó HTML mới ghi đè chính cột này |
| `image_links` | Tối đa 2 hình ảnh trong HTML | Trích URL http/https; loại URL trùng; lấy tối đa 2 URL đầu tiên |
| `Không có cột nguồn riêng trong mapping` | Hạn sử dụng | Giá trị tĩnh “Xem trên bao bì sản phẩm.” |
| `Không có cột nguồn riêng trong mapping` | Hướng dẫn sử dụng / bảo quản | Giữ placeholder “......” và “.......” trong template |

## Data processing rules
- Header keys are trimmed and lowercased.
- Blank rows are skipped.
- Null becomes empty text; integral floats display without `.0`; text is trimmed.
- Dynamic text is HTML-escaped.
- Image URLs are extracted from HTTP(S), duplicates removed, first two retained.
- Missing SKU/name triggers a warning but may not block generation when other product fields exist.
- Missing original description is not filled with invented content.
- Only the `long_description` cell is intended to be overwritten.

## Important mapping decisions
- `product_origin` → both “Xuất xứ thương hiệu” and “Nước sản xuất”.
- `extended_name` → both “Thể tích/Khối lượng” and “Quy cách đóng gói”.
- This is intentional per Business Owner instruction; revisit if source catalog definitions change.
