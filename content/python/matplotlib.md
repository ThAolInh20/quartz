# Matplotlib

> Sources: docs/python/Matplotlib.md, e:\llm-wiki\docs\python\matplotlib.md, Unknown
> Raw: [matplotlib](../../raw/python/2026-05-11-matplotlib.md); [matplotlib-update](../../raw/python/2026-05-13-matplotlib.md)

## Tổng quan
Matplotlib là một thư viện cốt lõi hỗ trợ vẽ biểu đồ và trực quan hóa dữ liệu mạnh mẽ trong Python.

## Cú pháp khai báo (Import)
Để sử dụng Matplotlib, thông thường chúng ta sẽ import module `pyplot` với bí danh `plt`:
```python
import matplotlib.pyplot as plt
```

## Vẽ đồ thị cơ bản (Plotting)
Các thao tác cấu hình đồ thị cơ bản:
- `plt.plot()`: Hàm cốt lõi dùng để vẽ đồ thị đường (line plot) hoặc các điểm.
- **Điểm đánh dấu (Marker):** Cấu hình hình dáng các điểm dữ liệu bằng tham số `marker`. Ví dụ: `plt.plot(x, y, marker='o')`. Có nhiều loại ký hiệu khác nhau (`*`, `s`, `.`, v.v.).
- **Kiểu đường (Linestyle):** Thay đổi nét vẽ bằng tham số `linestyle` (nét đứt `--`, nét liền `-`, nét chấm đứt `-.`). Ví dụ: `plt.plot(x, y, linestyle='--')`.
- **Biểu đồ con (Subplots):** `plt.subplot()` được dùng để bố cục nhiều đồ thị nhỏ (subplots) bên trong cùng một biểu đồ lớn (figure).

## Các loại biểu đồ nâng cao
Ngoài biểu đồ đường, Matplotlib cung cấp đa dạng các biểu đồ phục vụ trực quan hoá thống kê:
- **Biểu đồ phân tán (Scatter Plot):** `plt.scatter()`, dùng để quan sát sự phân bố dữ liệu và mối tương quan giữa các biến.
- **Biểu đồ cột (Bar Plot):** `plt.bar()`, dùng để so sánh các hạng mục dữ liệu khác nhau.
- **Biểu đồ tần suất (Histogram):** `plt.hist()`, dùng để biểu diễn sự phân bố mật độ của một tập dữ liệu liên tục.
- **Biểu đồ tròn (Pie Chart):** `plt.pie()`, dùng để thể hiện tỷ lệ phần trăm của từng thành phần so với tổng thể.

## Xem thêm
- [Numpy](numpy.md)
- [Python Cơ Bản](python-basics.md)
