Nội dung Prompt sau khi tối ưu:
Hãy đóng vai một Giảng viên Java có nhiều năm kinh nghiệm và giải thích nội dung dưới đây theo cách dễ hiểu, trực quan cho sinh viên. Từ đoạn văn đã cho, hãy:

1. Tóm tắt thành bảng so sánh giữa **Young Generation** và **Old Generation** theo các tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC và Tốc độ thực thi của GC.
2. Vẽ thêm một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa `new`, qua Eden Space, Survivor và được thăng cấp lên Old Generation.
3. Chỉ sử dụng thông tin có trong đoạn văn, trình bày ngắn gọn, dễ nhớ và rõ ràng.
Phản hồi từ AI sau khi chạy thử prompt:
## Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|----------|------------------|----------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không chia thành Eden hay Survivor |
| Loại đối tượng lưu trữ | Đối tượng mới tạo và có thời gian sống ngắn | Đối tượng đã tồn tại lâu và sống qua nhiều lần Minor GC |
| Điều kiện kích hoạt GC | Khi Eden Space đầy sẽ kích hoạt Minor GC | Khi Old Generation đầy sẽ kích hoạt Major GC (hoặc Full GC) |
| Tốc độ thực thi của GC | Nhanh hơn | Chậm hơn vì phải quét nhiều bộ nhớ và có thể Stop-the-world |

---

## Sơ đồ ASCII đường đi của đối tượng

          new
           │
           ▼
     +-------------+
     | Eden Space  |
     +-------------+
           │
   (Minor GC xảy ra)
           │
           ▼
     +-------------+
     | Survivor S0 |
     +-------------+
           │
     (Sống sót nhiều lần)
           │
           ▼
     +-------------+
     | Survivor S1 |
     +-------------+
           │
    (Đủ tuổi để Promote)
           │
           ▼
     +-----------------+
     | Old Generation  |
     +-----------------+
           │
 (Đầy bộ nhớ → Major/Full GC)
 Phản hồi trên giúp phân biệt rõ hai vùng bộ nhớ bằng bảng so sánh và trực quan hóa quá trình di chuyển của đối tượng bằng sơ đồ ASCII, giúp việc ghi nhớ cơ chế Garbage Collection dễ dàng hơn.
