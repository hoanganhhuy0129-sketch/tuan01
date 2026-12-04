# Bài Tập Về Nhà - Buổi 1 (C++ Cơ Bản)

Tổng hợp 20 bài tập thực hành C++ cơ bản (Chương 1 - Khoa Công nghệ thông tin, Đại học Đại Nam), được tổ chức tách file theo chuẩn header/source và điều khiển qua menu `switch-case` kết hợp vòng lặp `do-while`.

## Cấu trúc thư mục

```text
CodesLesson1/
├── baitap/
│   ├── bai01.cpp
│   ├── bai02.cpp
│   ├── ...
│   └── bai20.cpp
├── baitap.h        # Khai báo nguyên mẫu (prototype) 20 hàm bài tập
├── main.cpp        # Chương trình chính chứa menu chọn bài
└── README.md       # Hướng dẫn sử dụng
```

## Yêu cầu hệ thống

* Trình biên dịch C++ (`g++` / MinGW / GCC).

## Hướng dẫn biên dịch và chạy

1. Mở **Terminal** tại thư mục gốc `tuan01(Lession01)`.
2. Chạy lệnh sau để biên dịch toàn bộ file và thực thi chương trình:

```bash
g++ main.cpp baitap/*.cpp -o app && ./app
```

*(Nếu dùng Windows Command Prompt/PowerShell, thay `./app` bằng `app.exe` hoặc `.\app.exe`)*

3. Khi menu hiện ra:
   * Nhập số từ **`1`** đến **`20`** để chạy bài tập tương ứng.
   * Nhập **`0`** để thoát chương trình.

## Danh sách 20 bài tập

| STT | Tên bài tập | STT | Tên bài tập |
| :-: | :--- | :-: | :--- |
| 01 | Tổng của hai số | 11 | Quãng đường với mỗi bình xăng |
| 02 | Dự đoán sale (East Coast) | 12 | Tính toán mẫu đất |
| 03 | Thuế bán hàng | 13 | Giá một bo mạch |
| 04 | Hóa đơn nhà hàng (Thuế & Tip) | 14 | Hiển thị thông tin cá nhân |
| 05 | Giá trị trung bình | 15 | Mẫu hình tam giác |
| 06 | Thanh toán hàng năm | 16 | Mẫu hình kim cương |
| 07 | Mức nước biển dâng | 17 | Hoa hồng chứng khoán |
| 08 | Tổng tiền mua hàng (5 món) | 18 | Tiêu thụ nước tăng lực |
| 09 | Kích thước kiểu dữ liệu (`sizeof`) | 19 | Nhiệt độ cao hàng năm |
| 10 | Số dặm trên mỗi gallon (MPG) | 20 | Tính lượng sơn hàng rào |
