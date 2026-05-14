# Numpy

> Sources: docs/python/numpy.md, Unknown
> Raw: [numpy](../../raw/python/2026-05-11-numpy.md)

## Tổng quan
Numpy (Numerical Python) là thư viện cốt lõi trong Python hỗ trợ tính toán khoa học, cung cấp các cấu trúc dữ liệu mảng đa chiều (ndarray) hiệu suất cao và các công cụ để làm việc với mảng.

## Khởi tạo mảng và Kích thước
- **Khởi tạo mảng:** Sử dụng `np.array()` để tạo mảng 1 chiều, 2 chiều, hoặc nhiều chiều.
- **Kích thước (Shape):** `arr.shape` trả về tuple thể hiện số lượng phần tử dọc theo mỗi chiều.
- **Thay đổi kích thước (Reshape):** `arr.reshape(m, n)` cấu trúc lại mảng theo một chiều và kích thước khác nhưng không làm thay đổi dữ liệu gốc.

## Tham chiếu: Copy, View, =
- Dấu `=`: Trỏ chung vào địa chỉ bộ nhớ, không tạo đối tượng mới (sửa một bên thì bên kia đổi theo).
- `copy()`: Tạo mảng mới độc lập (deep copy).
- `view()`: Tạo mảng mới nhưng chia sẻ chung dữ liệu với mảng gốc (sửa một bên thì bên kia đổi theo).

## Sinh số ngẫu nhiên (numpy.random)
`numpy.random` cung cấp các hàm tạo mảng số ngẫu nhiên theo các phân phối (distributions) thông dụng:
- **Phân phối chuẩn (Normal):** `random.normal(loc, scale, size)` (hay còn gọi là đường cong hình chuông).
- **Phân phối nhị thức (Binomial):** `random.binomial(n, p, size)` (dành cho kết quả rời rạc, ví dụ tung đồng xu).
- **Phân phối Poisson:** `random.poisson(lam, size)` (ước lượng số lần sự kiện xảy ra).
- **Phân phối đều (Uniform):** `random.uniform(low, high, size)` (mỗi sự kiện có xác suất như nhau).
- **Phân phối Logistic:** `random.logistic(loc, scale, size)` (thường dùng trong Machine Learning).
- **Phân phối Multinomial:** `random.multinomial(n, pvals, size)` (mở rộng của Binomial).
- **Phân phối Exponential (Mũ):** `random.exponential(scale, size)` (thời gian tính đến sự kiện tiếp theo).

## Universal Functions (ufunc)
`ufunc` là các hàm hoạt động trên từng phần tử của mảng NumPy. Nó thực thi cực kỳ nhanh nhờ cơ chế vector hóa (vectorization), thay thế hoàn toàn cho vòng lặp `for` thông thường.
- **Số học cơ bản:** `np.add`, `np.subtract`, `np.multiply`, `np.divide`, `np.power`, `np.mod` (`np.remainder`), `np.absolute` (`np.abs`).
- **Làm tròn thập phân:** `np.trunc`, `np.fix` (bỏ thập phân), `np.around` (làm tròn tới chữ số cụ thể), `np.floor` (làm tròn xuống), `np.ceil` (làm tròn lên).
- **Logarit:** `np.log2`, `np.log10`, `np.log` (log tự nhiên).
- **Tính toán mảng:** 
  - `np.sum(arr)`: Cộng tất cả các phần tử (hỗ trợ `axis`).
  - `np.prod(arr)`: Nhân tất cả các phần tử.
  - `np.diff(arr)`: Tính độ lệch/hiệu số giữa các phần tử liên tiếp.
- **Ước số / Bội số chung:** `np.gcd.reduce(arr)`, `np.lcm.reduce(arr)`.
- **Lượng giác:** `np.sin()`, `np.cos()`, `np.tan()`, `np.deg2rad()`, `np.rad2deg()`, `np.hypot(base, perp)`.
- **Tạo ufunc tuỳ chỉnh:** Sử dụng hàm `np.frompyfunc(function, inputs, outputs)` để chuyển đổi một hàm Python thành `ufunc` cực nhanh.

## Xem thêm
- [Python Cơ Bản](python-basics.md)
