# Python Cơ Bản

> Sources: e:\llm-wiki\docs\Python\python.md, 2026-05-11
> Raw: [python-co-ban](../../raw/python/2026-05-11-python-co-ban.md)

## Overview

Tổng hợp các kiến thức cơ bản cốt lõi của ngôn ngữ lập trình Python, từ kiểu dữ liệu, cấu trúc điều khiển, cấu trúc dữ liệu, cho đến lập trình hướng đối tượng và xử lý ngoại lệ. Đây là một ngôn ngữ bậc cao, dễ học và linh hoạt nhờ cơ chế dynamically typed.

## Kiểu Dữ Liệu và Biến

Python sử dụng kiểu dữ liệu động (không cần khai báo kiểu trước). Các kiểu cơ bản gồm:
- **Số nguyên (`int`)**
- **Số thực (`float`)**
- **Chuỗi (`str`)**
- **Logic (`bool`)**

## Cấu Trúc Điều Khiển

- **Rẽ nhánh**: Sử dụng các từ khóa `if`, `elif`, và `else` để xử lý logic theo điều kiện.
- **Vòng lặp**: Cung cấp vòng lặp `for` để duyệt qua tập hợp và vòng lặp `while` lặp khi thỏa mãn điều kiện.

## Cấu Trúc Dữ Liệu Tích Hợp

Python có sẵn các cấu trúc dữ liệu mạnh mẽ:
- **List**: Mảng lưu nhiều phần tử, có thể thay đổi kích thước và nội dung.
- **Tuple**: Giống list nhưng bất biến (không thể sửa đổi sau khi tạo).
- **Set**: Tập hợp các phần tử không trùng lặp và không có thứ tự.
- **Dictionary**: Lưu trữ dữ liệu dạng cặp Khóa - Giá trị (Key-Value).

## Hàm và Lập Trình Hướng Đối Tượng (OOP)

- **Hàm (`def`)**: Dùng để gom nhóm các đoạn mã thực thi chức năng riêng biệt, hỗ trợ tái sử dụng.
- **OOP (`class`)**: Python hỗ trợ OOP triệt để. Mỗi phương thức bên trong class bắt buộc nhận một tham số đầu tiên (thường gọi là `self`) để tham chiếu tới thuộc tính của đối tượng được tạo ra từ class đó.

## Xử Lý Ngoại Lệ

Sử dụng cấu trúc `try...except` để dự đoán và xử lý lỗi phát sinh (ví dụ: `ZeroDivisionError`), giúp ứng dụng hoạt động ổn định và không bị dừng đột ngột.

## Xem thêm
- [Numpy](numpy.md)
- [Matplotlib](matplotlib.md)
- [Pandas](pandas.md)
