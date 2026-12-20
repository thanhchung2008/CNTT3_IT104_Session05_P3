| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|:---:|:---:|:---:|:---:|:---:|
| A | 0, vì toàn div | 0 vùng|Gửi file lên W3C không thấy lỗi hay cảnh báo gì  | Giống nhau |
| B | Có banner,main,nevigation,complementary,contentinfo | đo được 5 vùng như dự đoán | Gửi file trên W3C không có lỗi | Gốc để so |
| C | Có banner,main,nevigation | đo được 3 vùng như dự đoán| Không thấy báo lỗi | giống nhau |

Bản C ít vùng hơn bản B vì aside nằm trong article và footer nằm trong main nên mất vai trò complementary, contentinfo.
Trình kiểm không chọn vì nó chỉ kiểm tra xem file HTML có hợp lệ hay không chứ không đánh giá được cấu trúc của file.
Chọn bản B giữ lại .