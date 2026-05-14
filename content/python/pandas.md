# Pandas

> Sources: docs/python/pandas.md, Unknown
> Raw: [pandas](../../raw/python/2026-05-11-pandas.md)

## Tổng quan
Pandas là một thư viện Python chuyên biệt được sử dụng phổ biến để xử lý, phân tích và thao tác với dữ liệu dạng bảng.

## Cấu trúc dữ liệu cốt lõi
- **Series:** Cấu trúc dữ liệu mảng một chiều, có thể hình dung nó giống như một cột đơn lẻ trong một bảng dữ liệu.
- **DataFrame:** Cấu trúc dữ liệu hai chiều có gắn nhãn, rất giống với một bảng tính Excel hay một bảng trong cơ sở dữ liệu quan hệ (chứa nhiều hàng và cột).

## Thao tác Đọc/Ghi dữ liệu (I/O)
Pandas cung cấp các hàm cực kỳ tiện lợi để tương tác với dữ liệu bên ngoài:
- **Đọc dữ liệu:** Phổ biến nhất là đọc từ file CSV bằng lệnh `pd.read_csv('data.csv')`. Hỗ trợ cả Excel, SQL, JSON,...
- **Ghi dữ liệu:** Bạn có thể xuất một DataFrame ra file CSV bằng `to_csv()`, ra Excel bằng `to_excel()`, v.v.

## Làm sạch dữ liệu (Data Cleaning)
Dữ liệu thu thập được thường chứa nhiều lỗi (dữ liệu xấu). Pandas có các công cụ mạnh mẽ để "làm sạch" (clean) chúng:
- **Ô trống (Missing/Null Values):** Sử dụng `dropna()` để loại bỏ các dòng chứa ô trống, hoặc `fillna()` để điền giá trị mặc định.
- **Sai định dạng (Wrong Format):** Dùng `pd.to_numeric()`, `pd.to_datetime()` để ép kiểu dữ liệu cột về đúng chuẩn số hoặc thời gian.
- **Dữ liệu sai lệch (Wrong Data):** Sử dụng hàm `replace()` để thay thế những giá trị phi lý.
- **Bản sao trùng lặp (Duplicates):** Gọi `drop_duplicates()` để loại bỏ các hàng dữ liệu bị lặp lại hoàn toàn.

## Xem thêm
- [Numpy](numpy.md)
- [Matplotlib](matplotlib.md)
- [Python Cơ Bản](python-basics.md)
