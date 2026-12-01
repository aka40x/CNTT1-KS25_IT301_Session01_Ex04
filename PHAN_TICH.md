# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng `prices.sort(reverse=True)` sắp xếp tại chỗ nên đổi luôn list niêm yết.

Cách sửa: `return sorted(prices, reverse=True)[:k]`

Bộ nhớ phụ sau khi sửa là O(n), vì `sorted()` tạo một list mới n phần tử.

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

`sort()` trả về `None`, nên `ranked` là `None` và `ranked[:k]` gây lỗi
`TypeError: 'NoneType' object is not subscriptable`.
Trước khi lỗi xảy ra, `prices` đã bị sắp xếp lại.

## 3. Bản sao trong average_price

`copy = prices[:]` tạo một list mới 100.000 phần tử (100.000 tham chiếu).
Hàm không cần bản sao vì chỉ đọc dữ liệu để tính tổng và đếm số phần tử.
Bộ nhớ phụ trước khi sửa là O(n), sau khi sửa là O(1).

## 4. ZeroDivisionError và cách sửa

Với list rỗng, `total = 0` và số phần tử bằng 0, nên phép `0 / 0` gây
`ZeroDivisionError`.
Cách sửa: kiểm tra `if not prices: return None` trước khi tính.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

Không. `discounted` và `prices` là hai tên của cùng một list.
Lệnh `discounted[i] = discounted[i] * (100 - percent) // 100` ghi giá đã giảm
đè lên giá niêm yết.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

`return min(price * (100 - percent) // 100 for price in prices)`

Không cần list giá sau giảm vì chỉ cần giá nhỏ nhất. Generator tính từng giá,
`min()` chỉ giữ giá nhỏ nhất tính đến thời điểm đó.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |