
| Bản | Phông của h1/ đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau style.css |
|---|---|---|---|
| ban-link | Merriweather 700 / Source Sans 3 / Source Sans 3| 4 tệp | Trước style.css |
| ban-import | Merriweather 700 / Source Sans 3 / Source Sans 3| 4 tệp | Sau style.css |
| ban-import-sau | Georgia / Arial / Arial | 0 tệp | Không tải|
| ban-moi-kieu | Merriweather 700 / Source Sans 3 / Source Sans 3 | 6 tệp | Trước style.css |

Thông báo từ trình kiểm CSS cho ban-import-sau/css/style.css`:

```text
Line : 8
       @import are not allowed after any valid statement other than @charset and @import.
       @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');
```

Chọn ban-link vì
1. Ít tệp phông nhất mà vẫn đủ phông thiết kế
2. Thứ tự tải (Waterfall) tối ưu hơn ban-import
