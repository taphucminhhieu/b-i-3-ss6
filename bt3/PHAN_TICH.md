# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác        | Nội dung hàng sau thao tác | Kết quả trả về  |
| ---------------- | ----------------------------- | ------------------- |
| join YC01..YC04  | YC01, YC02, YC03, YC04        | không trả về gì |
| serve() lần 1   | YC01, YC02, YC03              | YC04                |
| serve() lần 2   | YC01, YC02                    | YC03                |
| position("YC04") | YC01, YC02                    | 3                   |
| position("YC09") | YC01, YC02                    | lỗi valuError      |
| cancel("YC03")   | [YC01, YC02]                  | True                |
| cancel("YC09")   | [YC01, YC02]                  | Lỗi ValuError      |
|                  |                               |                     |

Thao tác làm sai thứ tự:  Do server()) dùng POP() thành ra lấy cuối danh sách , thành ra YC04 được phục vụ trước YC01 . position() đang chỉ index() thànnh ra nó lấy từ vị trí 0 mà đầu bài ép là từ vị trí 1 . index() sẽ xảy ra lỗi valuError nếu trống .

## 2. serve đúng; Big-O; hàng 300 và 200.000 người



```python
    def serve(self):
        if len(self._items) == 0:
            return
        return self._items.pop(0)
```

sửa lại  là thêm vòng lặp check rỗng trả lại , sửa pop(0) để nó chọn index là ngay vị trí đầu 

Với 300 người thi nếu phục vụ người đầu thì là dịch 299 người còn lại sang trái sau khi xoá vị trí đầu tiên vừa roiof

với 200000 người thi nếu phục vụ người đầu thì là dịch 199999 người còn lại sang trái sau khi xoá vị trí đầu tiên vừa roiof

## 3. position: vì sao nhỏ hơn một; mã không có

Đề yêu cầu là  index > 1 nên position không thể < 1 thành ra mã không có

## 4. cancel

luồng sau khi sửa lại sẽ là : tìm kiếm xem mã đó có tồn tại hay không nếu không tồn tại thì trả về False để chương trình hoạt động tiếp . Còn nếu mã mà có tồn tại thì sẽ được xoá và trả về True để chương trình chạy tiếp 

## 5. Số phần tử phải xét trong trường hợp xấu nhất



| Hàm           | Công việc                                              | Độ phức tạp |
| -------------- | -------------------------------------------------------- | --------------- |
| join(code)     | Thêm vào cuối danh sách                              | O(1)           |
| serve()        | Lấy đầu danh sách và dịch các phần tử còn lại | O(n)            |
| position(code) | Tìm mã trong danh sách                                | O(n)            |
| cancel(code)   | Tìm mã và xóa khỏi danh sách                       | O(n)            |
| size()         | Lấy số lượng phần tử                               | O(1)            |

## 6. Bộ dữ liệu thử

| Dữ liệu                                         | Kết quả mong đợi      | Sau khi sửa |
| ------------------------------------------------- | ------------------------- | ------------ |
| Hàng có YC01, YC02, YC03; gọi serve() 3 lần   | YC01, YC02, YC03          | Đạt        |
| Hàng rỗng; gọi serve()                         | None                      | Đạt        |
| Hàng có YC01, YC02, YC03; hỏi vị trí YC01    | 1                         | Đạt        |
| Hàng có YC01, YC02, YC03; hỏi vị trí YC03    | 3                         | Đạt        |
| Hỏi vị trí YC09 không tồn tại               | None                      | Đạt        |
| Hủy YC02 đang có trong hàng                   | True; YC02 bị xóa       | Đạt        |
| Hủy YC09 không tồn tại                        | False; hàng không đổi | Đạt        |
| Hủy YC02 rồi phục vụ các yêu cầu còn lại | YC01 trước, YC03 sau    | Đạt        |
| Phục vụ hết hàng rồi gọi serve() tiếp      | None                      | Đạt        |
