Chào bạn,

Bạn đã chỉ ra một vấn đề rất chính xác và phổ biến. Tôi xin lỗi, hướng dẫn của tôi đã thiếu một bước quan trọng. Đúng là một số phiên bản cài đặt Tesseract không hiển thị sẵn tất cả các ngôn ngữ trong danh sách để giữ cho bộ cài đặt được gọn nhẹ.

**Không sao cả!** Chúng ta có thể thêm ngôn ngữ tiếng Việt vào một cách thủ công rất dễ dàng. Đây là cách làm đảm bảo thành công.

---

### **Giải pháp: Tải và thêm file ngôn ngữ Tiếng Việt (`vie.traineddata`) thủ công**

Bạn chỉ cần làm theo 3 bước đơn giản sau:

#### **Bước 1: Tìm thư mục `tessdata`**

Đây là thư mục mà Tesseract lưu trữ tất cả các file ngôn ngữ của nó.

1.  Mở File Explorer của Windows.
2.  Nếu bạn đã cài đặt Tesseract ở vị trí mặc định, hãy dán đường dẫn sau vào thanh địa chỉ và nhấn Enter:
    `C:\Program Files\Tesseract-OCR`
3.  Bên trong thư mục này, bạn sẽ thấy một thư mục con có tên là **`tessdata`**. Hãy mở nó ra. Đây chính là nơi chúng ta cần.

    *(Toàn bộ đường dẫn sẽ là: `C:\Program Files\Tesseract-OCR\tessdata`)*

#### **Bước 2: Tải file ngôn ngữ Tiếng Việt**

1.  Hãy truy cập vào trang GitHub chính thức chứa các file ngôn ngữ của Tesseract bằng link sau:
    [**Bấm vào đây để tải file `vie.traineddata`**](https://github.com/tesseract-ocr/tessdata_fast/raw/main/vie.traineddata)

2.  Trình duyệt sẽ tự động tải về một file có tên là `vie.traineddata`.

#### **Bước 3: Sao chép file vào thư mục `tessdata`**

1.  Mở thư mục `Downloads` của bạn để tìm file `vie.traineddata` vừa tải về.
2.  **Copy** hoặc **Cut** file này.
3.  Quay trở lại thư mục `tessdata` mà bạn đã tìm thấy ở Bước 1.
4.  **Paste** file `vie.traineddata` vào bên trong thư mục `tessdata`.

Vậy là xong! Tesseract của bạn giờ đã có "bộ não" để đọc tiếng Việt.

---

### **Kiểm tra lại (Không bắt buộc nhưng nên làm)**

Để chắc chắn 100% là Tesseract đã nhận ngôn ngữ mới, bạn có thể:

1.  Mở Command Prompt (gõ `cmd` vào Start Menu).
2.  Gõ lệnh sau và nhấn Enter:
    `tesseract --list-langs`
3.  Một danh sách các ngôn ngữ sẽ hiện ra. Nếu bạn thấy **`vie`** trong danh sách đó, nghĩa là bạn đã thành công.

### **Về phía code Python**

Bạn **không cần thay đổi bất cứ điều gì** trong file `main.py`. Dòng code sau đã được viết sẵn để sử dụng tiếng Việt một khi nó được cài đặt:

```python
# Dòng này trong code đã đúng, không cần sửa
text = pytesseract.image_to_string(Image.open(image_path), lang='vie+eng')
```

Sau khi bạn đã thêm file `vie.traineddata` vào đúng thư mục, chương trình sẽ hoạt động hoàn hảo. Hãy chạy lại chương trình và thử xem nhé
