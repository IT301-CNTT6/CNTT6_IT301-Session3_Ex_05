
# PHÂN TÍCH VÀ SỬA LỖI ĐỆ QUY

## 1. Liệt kê các cách đi

Bản đồ 2 ô có 2 cách:
- 1 - 1
- 2

Bản đồ 3 ô có 3 cách:
- 1 - 1 - 1
- 1 - 2
- 2 - 1

Bản đồ 4 ô có 5 cách:
- 1 - 1 - 1 - 1
- 1 - 1 - 2
- 1 - 2 - 1
- 2 - 1 - 1
- 2 - 2

Trường hợp cơ sở đúng:
- route_count(0) = 1 vì đã ở đích, không cần di chuyển.
- route_count(1) = 1 vì chỉ có một cách tiến 1 ô.
- route_count(cells) = 0 nếu cells âm.

Lệnh return cells sai vì khi cells = 0, hàm trả về 0
thay vì 1. Khi cells âm, hàm trả về số âm thay vì 0.

## 2. Trả lời ba câu hỏi kiểm tra đệ quy

### Câu 1: Trường hợp cơ sở trả đúng chưa?

Chưa đúng.

- cells = 1: trả về 1, đúng.
- cells = 0: trả về 0, sai.
- cells âm: trả về số âm, sai.

### Câu 2: Phần ghép kết quả có đúng không?

Đúng.

Công thức:
route_count(cells - 1) + route_count(cells - 2)

Vì mỗi lượt người chơi chỉ được tiến 1 ô hoặc 2 ô.
Tổng số cách đi bằng tổng số cách của hai bài toán con.

Tuy nhiên, trường hợp cơ sở sai nên kết quả cuối cùng sai.

### Câu 3: Mỗi lần gọi có tiến về trường hợp cơ sở không?

Có.

Mỗi lần gọi, cells giảm đi 1 hoặc 2.
Do đó hàm sẽ tiến về trường hợp cơ sở và kết thúc.

Ví dụ: route_count(-3) trong mã cũ trả về -3,
trong khi kết quả đúng phải là 0.

## 3. Cây lời gọi route_count(5)

route_count(5)
├── route_count(4)
│   ├── route_count(3)
│   │   ├── route_count(2)
│   │   │   ├── route_count(1)
│   │   │   └── route_count(0)
│   │   └── route_count(1)
│   └── route_count(2)
│       ├── route_count(1)
│       └── route_count(0)
└── route_count(3)
    ├── route_count(2)
    │   ├── route_count(1)
    │   └── route_count(0)
    └── route_count(1)

Nhận xét:
- route_count(3) xuất hiện 2 lần.
- route_count(2) xuất hiện 3 lần.
- Tổng số lời gọi là 15 lần.

Các bài toán con bị tính toán nhiều lần gây lãng phí
thời gian và làm giảm hiệu năng chương trình.

## 4. Đếm số lời gọi của hàm ban đầu

Sử dụng biến đếm toàn cục call_count.
Mỗi lần hàm được gọi, tăng call_count lên 1.
Đặt lại biến đếm về 0 trước mỗi lần thử.

| Số ô (n) | Số lời gọi |
| -------- | ---------- |
| 10       | 177        |
| 20       | 21.891     |
| 25       | 242.785    |

Độ phức tạp thời gian: O(2^n).
Độ phức tạp bộ nhớ: O(n).

Bản đồ 40 ô làm màn hình đứng yên vì hàm đệ quy
phải thực hiện hàng trăm triệu lời gọi.

Các bài toán con chồng lấn nhau nhưng không được
lưu lại kết quả, khiến chương trình phải tính lại
nhiều lần.

Chương trình không bị vòng lặp vô hạn mà đang
mất quá nhiều thời gian để tính toán.

## 5. Phương pháp cải thiện

Sử dụng kỹ thuật ghi nhớ kết quả (Memoization)
bằng @lru_cache(maxsize=None) từ thư viện functools.

Khi hàm được gọi với một tham số đã tính trước đó,
Python sẽ lấy kết quả từ bộ nhớ đệm thay vì tính lại.

Đối với route_count(80), khi bộ nhớ đệm ban đầu rỗng:

- Có 81 giá trị cần tính, từ 0 đến 80.
- Có 79 phép cộng để tính các trường hợp từ 2 đến 80.
- Mỗi giá trị chỉ được tính một lần.

Kết quả: 37889062373143906 cách đi.

Độ phức tạp sau khi tối ưu:
- Thời gian: O(n).
- Bộ nhớ: O(n).

Phương pháp này giúp chương trình chạy nhanh hơn,
đồng thời vẫn giữ được cấu trúc đệ quy ban đầu.

## 6. Bộ dữ liệu kiểm thử

| Đầu vào | Kết quả mong đợi | Giải thích |
| ------- | ---------------- | ---------- |
| 0       | 1                | Đã ở đích |
| 4       | 5                | Có 5 cách đi |
| -3      | 0                | Số ô không hợp lệ |

## 7. Kết luận

Chương trình ban đầu có hai vấn đề chính:

- Sai trường hợp cơ sở.
- Tính toán lặp lại các bài toán con.

Sau khi sửa trường hợp cơ sở và sử dụng lru_cache,
chương trình trả về kết quả chính xác và giảm
độ phức tạp thời gian từ O(2^n) xuống O(n).
