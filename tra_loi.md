# Kết quả kiểm tra S09-N4
## 1. Kích thước ở màn hình 390px

|Thẻ|Rộng|Cao|
|---|---|---|
|Thẻ 1|171px|109,2px|
|Thẻ 2|171px|109,2px|
|Thẻ 3|358px|86,8px|

Hai thẻ đầu nằm cùng một hàng, thẻ thứ ba tự động xuống hàng.

## 2. Kích thước ở màn hình 1280px

|Thẻ|Rộng|Cao|
|---|---|---|
|Thẻ 1|405,3px|86,8px|
|Thẻ 2|405,3px|86,8px|
|Thẻ 3|405,3px|86,8px|

Cả ba thẻ nằm trên cùng một hàng và có chiều rộng bằng nhau.

## 3. Giải thích

**- Nhận xét:** Các thẻ trong cùng một hàng có chiều cao bằng nhau nhờ thuộc tính `align-items: stretch` mặc định của Flexbox. Thuộc tính này tự động kéo giãn các thẻ theo chiều cao của thẻ cao nhất trong hàng. Vì vậy, không cần đặt `height` riêng cho từng thẻ.
