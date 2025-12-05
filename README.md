# Pokegallery

## Giới thiệu

Pokegallery là một trang web tĩnh hiển thị bộ sưu tập các Pokémon với giao diện hiện đại và thân thiện. Dự án sử dụng HTML, CSS và JavaScript để tạo trải nghiệm tương tác mượt mà, cho phép người dùng khám phá thông tin chi tiết về các Pokémon khác nhau.

## Nội dung

Pokegallery bao gồm:

- **Trang chính (index.html)**: Hiển thị danh sách các Pokémon dưới dạng thẻ có hình ảnh, loại và ID
- **Trang chi tiết**: Mỗi Pokémon có trang riêng với mô tả chi tiết
- **Giao diện hiện đại**: Sử dụng gradient, glassmorphism và hiệu ứng hover để tạo trải nghiệm người dùng đẹp
- **Modal tương tác**: Click vào "View Details" để xem thông tin trong modal mà không cần chuyển trang
- **Menu điều hướng**: Menu mobile thân thiện với các tùy chọn điều hướng
- **Spinner Pokéball**: Hiệu ứng loading động với hình dạng Pokéball khi tải dữ liệu
- **Carousel ảnh**: Nếu trang chi tiết có nhiều ảnh, có thể chuyển đổi giữa chúng

## Cách dùng

### 1. Mở trang web

**Cách đơn giản:**
- Mở file `index.html` bằng trình duyệt (nhấp đôi hoặc sử dụng lệnh `open index.html`)

**Cách sử dụng máy chủ cục bộ (khuyến nghị):**
```bash
python3 -m http.server 8000
```
Sau đó mở trình duyệt và truy cập: `http://localhost:8000/index.html`

### 2. Khám phá Pokémon

- Cuộn xuống trang chính để xem danh sách tất cả các Pokémon
- Mỗi Pokémon được hiển thị dưới dạng thẻ với:
  - Hình ảnh
  - Tên
  - Loại (Type)
  - ID Pokémon

### 3. Xem thông tin chi tiết

- Click vào nút **"View Details"** trên bất kỳ thẻ Pokémon nào
- Thông tin chi tiết sẽ hiển thị trong modal (cửa sổ bật lên)
- Nút **"Back"** để đóng modal và quay lại danh sách

### 4. Sử dụng Menu

- Click vào nút ☰ ở góc trên cùng để mở menu điều hướng
- Tùy chọn:
  - 🧑‍💻 About Us - Về chúng tôi
  - ❓ Why - Tại sao
  - 📚 All Pokémon - Xem tất cả Pokémon
  - ⚖️ Compare - So sánh hai Pokémon
  - 💬 Question - Câu hỏi

### 5. So sánh Pokémon

- Click **"Compare"** từ menu
- Chọn hai Pokémon từ danh sách
- Click **"Compare"** để xem thông tin song song

### Ghi chú

- Dự án sử dụng `fetch()` để tải dữ liệu từ HTML. Trên một số trình duyệt, nếu mở file trực tiếp qua `file://` có thể bị chặn do CORS. Nếu gặp lỗi, hãy sử dụng máy chủ cục bộ.
- Trang web tương thích với cả thiết bị desktop và mobile
