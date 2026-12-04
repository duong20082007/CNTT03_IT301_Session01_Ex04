# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
<!-- Dòng lệnh làm đổi thứ tự niêm yết: dòng prices.sort(reverse=True) phương thức sort thực hiện sắp xếp tại chỗ làm thay đổi trực tiếp thứ tự phần tử bên trong danh sách gốc  -->
<!-- Viết lại  -->
def top_prices(prices, k):
    ranked = sorted(prices, reverse=True)
    return ranked[:k]

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
<!-- Chương trình sẽ báo lỗi TypeError: 'NoneType' object is not subscriptable tại dòng return ranked[:k] vì sort sắp xếp trực tiếp trên danh sách hiện tại và luôn trả về None do đó thay ranked nhận giá trị None và không thể thực hiện thao tác cắt None[:k] -->

## 3. Bản sao trong average_price
<!-- Với gian hàng có 100.000 sản phẩm, dòng copy = prices[:] tạo thêm một danh sách bản sao gồm 100000 phần tử trong bộ nhớ -->
<!-- Bộ nhớ phụ trước và sau khi sửa:
Trước khi sửa: O(n)
Sau khi sửa: O(1) -->

## 4. ZeroDivisionError và cách sửa
<!-- Nguyên nhân: Khi truyền danh sách rỗng, độ dài bằng 0, dẫn đến phép tính total / len(copy) thực hiện phép chia cho 0 và gây lỗi ZeroDivisionError -->
<!-- Sửa -->
def average_price(prices):
    if len(prices) == 0:
        return None
    total = 0
    for p in prices:
        total += p
    return total / len(prices)

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
<!-- discounted và prices không phải hai list khác nhau. Đây chỉ là hai tên biến cùng trỏ tới một danh sách duy nhất trong bộ nhớ -->
<!-- Lệnh làm giá niêm yết bị giảm vì tại dòng discounted[i] = discounted[i] * (100 - percent) // 100, discounted và prices là cùng một danh sách, việc gán đè lên từng phần tử discounted[i] cũng chính là sửa trực tiếp giá niêm yết trên prices -->

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
<!-- Yêu cầu của hàm chỉ là tìm một giá trị thấp nhất sau khi giảm giá chứ không cần lưu lại toàn bộ danh sách giá mới, chỉ cần duyệt qua từng mức giá trong prices, tính giá sau giảm tạm thời vào một biến đơn rồi cập nhật giá trị nhỏ nhất -->
<!-- Mã nguồn viết lại -->
def cheapest_after_discount(prices, percent):
    if len(prices) == 0:
        return None
    lowest = prices[0] * (100 - percent) // 100
    for p in prices:
        discounted_price = p * (100 - percent) // 100
        if discounted_price < lowest:
            lowest = discounted_price
    return lowest

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` |O(nlogn) |O(n) |sorted tốn O(nlogn) thời gian để sắp xếp và tạo danh sách tốn O(n) bộ nhớ
| `average_price` |O(n) |O(1) |Duyệt một vòng lặp qua n phần tử, chỉ dùng thêm biến total
| `cheapest_after_discount` |O(n) |O(1) |Duyệt một vòng lặp qua n phần tử, chỉ dùng các biến đơn
