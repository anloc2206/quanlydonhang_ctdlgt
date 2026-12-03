# 🛒 Hệ Thống Quản Lý Đơn Hàng Trực Tuyến (C++17)

![C++17](https://img.shields.io/badge/Language-C%2B%2B17-blue.svg)
![Data Structure](https://img.shields.io/badge/Data%20Structure-Linked%20List%20Queue-green.svg)
![Memory](https://img.shields.io/badge/Valgrind-0%20Leaks-brightgreen.svg)

Dự án Bài tập lớn học phần **Cấu trúc dữ liệu và Giải thuật** (`012012400214`) – Trường Đại học Giao thông Vận tải TP. Hồ Chí Minh (UTH), Viện Công nghệ Thông tin, Điện - Điện tử.

Chương trình mô phỏng hệ thống quản lý đơn hàng thương mại điện tử trên giao diện dòng lệnh (Console), ứng dụng cấu trúc dữ liệu **Hàng đợi (Queue)** tự cài đặt bằng danh sách liên kết đơn để xử lý đơn hàng theo nguyên tắc **FIFO (First-In, First-Out)**.

---

## 👨‍🏫 Thông tin học phần & Nhóm thực hiện

* **Giảng viên hướng dẫn:** Bùi Văn Thượng
* **Nhóm thực hiện:** Nhóm 2 (TP.HCM, 11/2026)

| STT | Họ và tên | MSSV | Vai trò & Nhiệm vụ chính |
| :---: | :--- | :---: | :--- |
| 1 | **Hồ An Lộc** | `082207006118` | Quản lý tiến độ, review & ghép code, kịch bản demo; Module `dulieu`, `nhapxuat`, `hethong`, `main`. |
| 2 | **Lê Tấn Khang** | `066207015044` | Thiết kế giải pháp, CTDL & độ phức tạp; Module `hangdoi` & `tests/test_hangdoi.cpp`. |
| 3 | **Phạm Thị Hoàng Quyên** | `068307004196` | Module `ngay`, `timkiem` & `tests/test_ngay.cpp`; Tổng hợp kết quả, hạn chế & hướng phát triển. |
| 4 | **Trần Vũ Hà My** | `064307010808` | Cài đặt, cấu trúc source code & tài liệu giao diện. |
| 5 | **Lê Đình Minh Hưng** | `045207004732` | Điều phối kiểm thử chung (bảng test & log lỗi), đo hiệu năng & vẽ biểu đồ. |
| 6 | **Nghiêm Thành Lộc** | `060207013212` | Phân tích bài toán, đầu vào/đầu ra và các trường hợp đặc biệt. |

---

## ✨ Tính năng chính

Chương trình cung cấp giao diện menu Console với **10 chức năng** cùng cơ chế nhập liệu an toàn (chống treo khi nhập sai định dạng, ký tự thừa, ngày không hợp lệ):

1. **Tạo đơn hàng mới (`taoDon`):** Kiểm tra mã đơn duy nhất trên toàn hệ thống, tự động gán trạng thái `CHO_PHE_DUYET` và thêm vào cuối hàng chờ.
2. **Xem tất cả đơn hàng (`xemTatCaDon`):** Hiển thị danh sách đầy đủ các đơn đang chờ và đã xử lý dưới dạng bảng.
3. **Xóa đơn hàng (`xoaDon`):** Xóa đơn ở vị trí bất kỳ (đầu, giữa, cuối) trên cả hai hàng đợi có xác nhận, đảm bảo giữ nguyên thứ tự FIFO của các đơn còn lại.
4. **Xử lý đơn hàng (`xuLyDon`):** Lấy đơn ở đầu hàng chờ theo đúng thứ tự FIFO để **Duyệt** (`DA_DUYET`) hoặc **Hủy** (`HUY`), sau đó chuyển sang hàng đã xử lý.
5. **Hoàn thành đơn hàng (`hoanThanhDon`):** Chuyển trạng thái đơn từ `DA_DUYET` sang `HOAN_THANH` (từ chối nếu đơn đang chờ, đã hủy hoặc đã hoàn thành).
6. **Thống kê (`thongKe`):** Thống kê tổng số đơn, tổng giá trị toàn hệ thống (dùng `long long` tránh tràn số) và chi tiết theo từng trạng thái.
7. **Tìm đơn hàng theo ngày tạo (`giaoDienTimDonTheoNgay`):** Tra cứu đơn hàng theo ngày `dd/mm/yyyy` (hỗ trợ kiểm tra năm nhuận theo quy tắc chia hết cho 4, 100, 400).
8. **Xem đơn hàng theo trạng thái (`xemDonTheoTrangThai`):** Lọc và hiển thị danh sách đơn theo 1 trong 4 trạng thái.
9. **Tạo dữ liệu mẫu (`taoDuLieuMau`):** Sinh tự động từ $1$ đến $100.000$ đơn hàng mẫu (`MAU00001`, ...) phục vụ kiểm thử.
10. **Đánh giá hiệu năng (`danhGiaHieuNang`):** Tự động đo thời gian thực thi của các thao tác cốt lõi ở các mức $N = 1.000$, $10.000$ và $100.000$ đơn trên hệ thống tạm (không ảnh hưởng dữ liệu thật).

---

## 🏗️ Kiến trúc & Cấu trúc dữ liệu

* **Ràng buộc kỹ thuật:** Tự cài đặt `Queue` bằng danh sách liên kết đơn, **không** sử dụng `std::queue`, `std::list`, `std::vector` hay biến toàn cục để lưu đơn hàng.
* **Cấu trúc `HangDoi`:** Gồm con trỏ `head`, `tail` và biến `size`, đảm bảo thao tác thêm cuối (`enqueue`) và lấy đầu (`dequeue`) đạt độ phức tạp $O(1)$.
* **Mô hình hai hàng đợi (`HeThong`):**
  * `hangCho`: Chứa các đơn ở trạng thái `CHO_PHE_DUYET`.
  * `daXuLy`: Chứa các đơn ở trạng thái `DA_DUYET`, `HUY`, `HOAN_THANH` theo thứ tự được xử lý.

### Độ phức tạp thuật toán

| Thao tác / Chức năng | Độ phức tạp thời gian | Ghi chú |
| :--- | :---: | :--- |
| `khoiTao`, `laRong`, `kichThuoc` | $O(1)$ | Truy cập trực tiếp `head`, `tail`, `size` |
| `enqueue`, `dequeue`, `xuLyDon` | $O(1)$ | Thêm cuối qua `tail`, lấy đầu qua `head` |
| `tongSoDon` | $O(1)$ | Cộng `size` của hai hàng đợi |
| `timTheoMa`, `xoaTheoMa`, `giaiPhong` | $O(n)$ | Duyệt danh sách liên kết từ `head` |
| `taoDon`, `xoaDon`, `hoanThanhDon` | $O(n)$ | Cần duyệt để kiểm tra trùng mã / tìm đơn |
| `thongKe`, `timDonTheoNgay`, `xemTatCaDon` | $O(n)$ | Duyệt qua cả `hangCho` và `daXuLy` |

---

## 📂 Cấu trúc thư mục

```text
quanlydonhang_ctdlgt/
├── dulieu.h                # Định nghĩa mô hình dữ liệu chung (DonHang, Ngay, TrangThai)
├── nhapxuat.h / .cpp       # Các hàm nhập liệu an toàn (nhapChuoi, nhapSoNguyen, nhapSoLon)
├── hangdoi.h / .cpp        # Cài đặt Queue bằng danh sách liên kết đơn
├── hethong.h / .cpp        # Cấu trúc HeThong, luồng xuLyDon và hoanThanhDon
├── donhang.h / .cpp        # Chức năng taoDon, xoaDon, xemTatCaDon, inDon
├── thongke.h / .cpp        # Chức năng thongKe và xemDonTheoTrangThai
├── ngay.h / .cpp           # Kiểm tra năm nhuận, ngày hợp lệ, đọc/nhập/định dạng ngày
├── timkiem.h / .cpp        # Tìm kiếm đơn hàng theo ngày tạo
├── dulieumau.h / .cpp      # Sinh dữ liệu mẫu và đo hiệu năng thực nghiệm
├── main.cpp                # Menu chính và vòng lặp chương trình
├── tests/
│   ├── test_hangdoi.cpp    # Kiểm thử đơn vị độc lập cho Queue
│   └── test_ngay.cpp       # Kiểm thử đơn vị độc lập cho xử lý ngày tháng
├── QA_test_template.csv    # Mẫu bảng kiểm thử tổng hợp
└── README.md               # Tài liệu dự án
```

---

## 🚀 Hướng dẫn biên dịch và chạy

### Yêu cầu môi trường
* Trình biên dịch C++ hỗ trợ chuẩn **C++17** (khuyến nghị `g++` 13.x trở lên).
* Hệ điều hành: Linux, macOS hoặc Windows (MinGW/MSYS2).

### 1. Biên dịch và chạy chương trình chính
Mở terminal tại thư mục gốc của dự án và chạy lệnh:

```bash
g++ -std=c++17 -Wall -o quanlydon *.cpp
```

Chạy chương trình:
* **Trên Linux / macOS:**
  ```bash
  ./quanlydon
  ```
* **Trên Windows:**
  ```bash
  quanlydon.exe
  ```

### 2. Biên dịch và chạy kiểm thử đơn vị (Unit Tests)
* **Kiểm thử Queue (`hangdoi`):**
  ```bash
  g++ -std=c++17 -Wall -o test_hangdoi tests/test_hangdoi.cpp hangdoi.cpp
  ./test_hangdoi
  ```
* **Kiểm thử ngày tháng (`ngay`):**
  ```bash
  g++ -std=c++17 -Wall -o test_ngay tests/test_ngay.cpp ngay.cpp
  ./test_ngay
  ```

---

## 📊 Kết quả kiểm thử & Đánh giá hiệu năng

### Tổng hợp kiểm thử (5 lớp)
* **Kiểm thử đơn vị:** Đạt $11/11$ điều kiện với `test_hangdoi.cpp` và $100\%$ `assert` với `test_ngay.cpp`.
* **Kiểm thử chức năng:** Đạt $45/46$ test case (ghi nhận 1 lỗi tích hợp `BUG-01` ở chức năng tạo dữ liệu mẫu khi hệ thống đang có sẵn đơn thủ công).
* **Kiểm thử tích hợp:** Đạt $12/12$ bước theo kịch bản chuẩn.
* **Kiểm thử bộ nhớ:** Đạt **0 lỗi, 0 rò rỉ bộ nhớ** trên cả `AddressSanitizer`, `UBSanitizer` và `Valgrind` (`112,755 allocs, 112,755 frees`).

### Hiệu năng thực nghiệm (Trung bình 3 lần chạy trên Linux, g++ 13.3.0)

| Số lượng đơn ($N$) | Enqueue $N$ lần (ms) | Tìm đơn cuối hàng ($\mu\text{s}$) | `tongGiaTri` ($\mu\text{s}$) | `demTheoTrangThai` ($\mu\text{s}$) |
| :---: | :---: | :---: | :---: | :---: |
| **1.000** | 0,122 | 2,33 | 3,56 | 3,24 |
| **10.000** | 1,70 | 24,2 | 34,9 | 33,1 |
| **100.000** | 10,5 | 662 | 946 | 985 |

---

## ⚠️ Hạn chế & Hướng phát triển

### Hạn chế hiện tại
* Dữ liệu chỉ lưu trên RAM, sẽ mất khi thoát chương trình.
* Các thao tác tìm kiếm theo mã, ngày và lọc trạng thái có độ phức tạp $O(n)$.
* **BUG-01:** Gọi `taoDuLieuMau` khi `hangCho` đã có đơn thủ công có thể vô tình `dequeue` và đổi trạng thái các đơn thủ công đó.

### Hướng phát triển
* Khắc phục `BUG-01` để `taoDuLieuMau` chỉ xử lý các đơn mẫu vừa sinh ra.
* Bổ sung tính năng lưu/đọc dữ liệu từ tệp (CSV/JSON) hoặc cơ sở dữ liệu.
* Kết hợp thêm Bảng băm (Hash Table) theo `maDon` để tối ưu tìm kiếm xuống $O(1)$ khi quy mô lên hàng triệu đơn.
* Tối ưu hàm `thongKe` xuống còn 1 lượt duyệt duy nhất.
* Phát triển giao diện đồ họa (GUI/Web) và phân quyền người dùng.
