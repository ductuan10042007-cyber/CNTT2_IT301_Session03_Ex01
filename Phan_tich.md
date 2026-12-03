
PHÂN TÍCH LỖI HÀM MONTHS_TO_GOAL

1. Phân tích lỗi đệ quy hiện tại

Hàm ban đầu:

```python
def months_to_goal(balance, goal, monthly):
    if balance == goal:
        return 0
    months_to_goal(balance + monthly, goal, monthly) + 1
```

Hàm có 3 lỗi chính:

- Thiếu return ở lời gọi đệ quy.
- Điều kiện cơ sở chỉ kiểm tra balance == goal, bỏ sót trường hợp balance > goal.
- Không kiểm tra monthly <= 0 khiến hàm đệ quy vô hạn.

2. Chạy tay lời gọi đệ quy

Dữ liệu:
- balance = 1.000.000
- goal = 5.000.000
- monthly = 800.000

| Tầng | Số dư | Giá trị trả về |
|---|---:|---|
| 1 | 1.000.000 | None |
| 2 | 1.800.000 | None |
| 3 | 2.600.000 | None |
| 4 | 3.400.000 | None |
| 5 | 4.200.000 | None |
| 6 | 5.000.000 | 0 |

Tầng cuối cùng trả về 0 vì đã đạt mục tiêu.

Các tầng phía trên không có từ khóa return nên mặc định trả về None.

Khi thực hiện None + 1, Python phát sinh lỗi TypeError vì không thể cộng NoneType với int.

3. Sửa điều kiện cơ sở

Với balance = 0, goal = 1.000.000 và monthly = 300.000:

Số dư qua từng tháng:

- Tháng 0: 0đ
- Tháng 1: 300.000đ
- Tháng 2: 600.000đ
- Tháng 3: 900.000đ
- Tháng 4: 1.200.000đ

Điều kiện balance == goal không bao giờ đúng.

Nguyên nhân là số dư tăng từ 900.000đ lên 1.200.000đ và vượt qua mục tiêu.

Cách sửa:

```python
if balance >= goal:
    return 0
```

4. Kiểm tra mức góp bằng 0 hoặc âm

Khi monthly = 0, số dư không thay đổi sau mỗi lần gọi đệ quy.

Khi monthly < 0, số dư còn giảm xuống.

Cả hai trường hợp đều không thể đạt mục tiêu.

Cách sửa:

```python
if monthly <= 0:
    return None
```

Cần đặt điều kiện này ở đầu hàm, sau khi kiểm tra đã đạt mục tiêu hay chưa.

5. Vì sao mục tiêu 100 triệu vẫn bị RecursionError?

Dữ liệu:
- Mục tiêu: 100.000.000đ
- Số dư: 0đ
- Góp mỗi tháng: 50.000đ

Số tháng cần thiết:

100.000.000 / 50.000 = 2.000 tháng.

Hàm đệ quy cần khoảng 2.001 tầng gọi hàm, vượt quá giới hạn đệ quy mặc định khoảng 1.000 tầng của Python.

Do đó chương trình phát sinh RecursionError.

6. Viết lại bằng vòng lặp

```python
def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0

    if monthly <= 0:
        return None

    months = 0

    while balance < goal:
        balance += monthly
        months += 1

    return months
```

Vòng lặp while tiếp tục cộng tiền góp mỗi tháng cho đến khi số dư bằng hoặc vượt mục tiêu.

7. So sánh độ phức tạp bộ nhớ

| Tiêu chí | Đệ quy | Vòng lặp |
|---|---|---|
| Thời gian | O(n) | O(n) |
| Bộ nhớ phụ | O(n) | O(1) |
| Call Stack | Tăng theo số tầng | Không tăng theo số tháng |
| Nguy cơ RecursionError | Có | Không |

Với n là số tháng cần đạt mục tiêu.

Vòng lặp sử dụng O(1) bộ nhớ phụ, trong khi đệ quy sử dụng O(n) do phải lưu các khung gọi hàm trên Call Stack.

8. Vì sao không nên dùng sys.setrecursionlimit(100000)?

Không nên tăng giới hạn đệ quy lên 100.000 vì:

- Không sửa được lỗi logic.
- Tiêu tốn nhiều bộ nhớ Call Stack.
- Có nguy cơ tràn ngăn xếp.
- Không cần thiết vì có thể giải quyết bằng vòng lặp.

Nên sử dụng vòng lặp while để xử lý mục tiêu dài hạn.

9. Bốn bộ dữ liệu kiểm thử

| STT | Số dư | Mục tiêu | Góp/tháng | Kết quả |
|---|---:|---:|---:|---|
| 1 | 6.000.000 | 5.000.000 | 800.000 | 0 tháng |
| 2 | 4.200.000 | 5.000.000 | 800.000 | 1 tháng |
| 3 | 1.000.000 | 5.000.000 | 0 | None |
| 4 | 0 | 20.000.000 | 1.000 | 20.000 tháng |

10. Kết quả chạy chương trình

Vừa đủ tiền: 0 tháng
Mục tiêu 5.000.000đ, đang có 1.000.000đ, góp 800.000đ/tháng: 5 tháng
Đã đủ tiền: 0 tháng
Góp 0đ mỗi tháng: None
Mục tiêu 100 triệu, góp 50.000đ/tháng: 2000 tháng

11. Kết luận

Đã xác định và khắc phục ba lỗi trong hàm đệ quy:

1. Bổ sung điều kiện cơ sở balance >= goal.
2. Kiểm tra monthly <= 0 và trả về None.
3. Bổ sung return khi sử dụng đệ quy.

Đối với bài toán thực tế, sử dụng vòng lặp while là giải pháp phù hợp hơn vì tiết kiệm bộ nhớ, không phụ thuộc giới hạn đệ quy và xử lý tốt các mục tiêu dài hạn.
