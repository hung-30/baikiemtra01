# BÁO CÁO BÀI TẬP

## THÔNG TIN SINH VIÊN
- **Họ và tên:** Phạm Hữu hưng
- **Mã số sinh viên:** 24810310239
- **Lớp:** D19CNPM3
- **Tên môn học:** Lập trình .NET
- **Tên bài tập:** Bài kiểm tra số 01

---

## PHẦN LÝ THUYẾT
### Câu 1: Trình bày sự khác nhau giữa Value Types (Kiểu giá trị) và Reference Types (Kiểu tham chiếu) trong C# về cơ chế lưu trữ vùng nhớ (Stack vs Heap).
Sự khác biệt cốt lõi nằm ở cách bộ nhớ được cấp phát và lưu trữ dữ liệu:

- Value Types (Kiểu giá trị):

Cơ chế: Lưu trữ trực tiếp giá trị của dữ liệu.

Vùng nhớ: Thường được cấp phát trên bộ nhớ Stack (nếu là biến cục bộ). Stack hoạt động theo cơ chế LIFO (Vào sau ra trước), có tốc độ truy xuất cực nhanh.

Giải phóng: Bộ nhớ tự động được giải phóng ngay khi biến ra khỏi phạm vi (scope) của hàm.

Đại diện: int, float, double, bool, char, struct, enum.

- Reference Types (Kiểu tham chiếu):

Cơ chế: Lưu trữ địa chỉ (tham chiếu) trỏ tới vị trí bộ nhớ chứa dữ liệu thực sự, không lưu trực tiếp dữ liệu.

Vùng nhớ: Dữ liệu thực sự được cấp phát trên bộ nhớ Heap. Biến tham chiếu (chứa địa chỉ bộ nhớ) thì vẫn nằm trên Stack.

Giải phóng: Phụ thuộc vào Garbage Collector (GC). Khi không còn biến nào trỏ tới vùng nhớ trên Heap, GC sẽ dọn dẹp nó trong tương lai, gây tốn tài nguyên xử lý hơn so với Stack.

Đại diện: class, string, array, delegate, object, interface.

### Câu 2: Tính năng Init-only Properties (init) trong C# 9/10 khác gì so với thuộc tính có set thông thường? Nêu trường hợp sử dụng thực tế.
- set thông thường: Có thể đọc và thay đổi giá trị bất kỳ lúc nào trong suốt vòng đời của đối tượng (miễn là đúng phạm vi truy cập như public, private).
- init: Chỉ cho phép gán giá trị trong giai đoạn khởi tạo đối tượng, bao gồm:
   - Bên trong Constructor.
   - Trong Object Initializer (new User { Name = "An" }).
   - Trong biểu thức with (với record hoặc struct). Sau khi khởi tạo xong, thuộc tính trở thành chỉ đọc (read-only); mọi nỗ lực gán lại giá trị sẽ gây lỗi biên dịch (compile-time error).
- Trường hợp sử dụng thực tế:
   - DTO / Request / Response Models / record: Khi cần dữ liệu bất biến (immutable) để đảm bảo an toàn trong đa luồng (thread-safe) hoặc tránh bị sửa đổi ngoài ý muốn sau khi nhận dữ liệu, nhưng vẫn muốn cú pháp khởi tạo gọn gàng bằng { ... } thay vì phải viết constructor có hàng chục tham số.
   - Đối tượng cấu hình (Configuration/Options): Đọc từ file config lúc khởi động ứng dụng, sau đó khóa không cho code khác sửa đổi trong lúc chạy.
### Câu 3: Phân biệt sự khác nhau giữa phương thức virtual ở lớp cha và phương thức override ở lớp con khi triển khai tính Đa hình (Polymorphism).
Hai từ khóa này là cặp bài trùng để triển khai tính Đa hình động (Dynamic Polymorphism) tại thời điểm chạy (Runtime):

- virtual (Nằm ở Lớp Cha):

Được sử dụng khi khai báo một phương thức ở lớp cơ sở (Base class). Nó báo hiệu cho trình biên dịch rằng: "Phương thức này có một hành vi mặc định, nhưng tôi cho phép các lớp con thay đổi hành vi này nếu chúng muốn".

- override (Nằm ở Lớp Con):

Được sử dụng ở lớp kế thừa (Derived class) để ghi đè lại phương thức virtual (hoặc abstract) của lớp cha. Nó cung cấp một logic hoàn toàn mới hoặc bổ sung thêm logic cho phương thức cũ.

Sự khác biệt khi thực thi: Khi bạn gọi một phương thức thông qua con trỏ kiểu Lớp Cha đang trỏ tới đối tượng Lớp Con, C# sẽ tự động dò tìm xem phương thức đó có bị override không. Nếu có, nó sẽ chạy code của Lớp Con (Late Binding).

### Câu 4: Tại sao một thành phần được khai báo là static trong Lớp (Class) lại không thể truy xuất thông qua một thể hiện (Object Instance) được tạo bằng toán tử new?
Một thành phần khai báo là static (biến, phương thức) thuộc về chính bản thân Lớp (Class) đó, chứ không thuộc về bất kỳ một phiên bản (Object Instance) cụ thể nào.

C# không cho phép dùng toán tử new tạo object rồi gọi thành viên static (như myObject.MyStaticMethod()) vì:

Bản chất lưu trữ: Thành phần static chỉ được cấp phát bộ nhớ duy nhất một lần trong vùng nhớ đặc biệt (High-Frequency Heap) khi ứng dụng nạp Class đó. Tất cả các object đều dùng chung vùng nhớ này.

Thiết kế ngôn ngữ chặt chẽ: C# ép buộc bạn phải gọi qua tên Lớp (ví dụ: ClassName.MyStaticMethod()) để mã nguồn phản ánh đúng ý nghĩa logic. Nếu cho phép gọi qua myObject, lập trình viên có thể hiểu nhầm rằng họ đang tương tác với một trạng thái riêng của object đó, gây ra lỗi logic nghiêm trọng khi trạng thái này bị thay đổi và ảnh hưởng chéo đến toàn bộ ứng dụng. (Lưu ý: Ngôn ngữ Java có cho phép gọi static qua object kèm cảnh báo, nhưng C# cấm hoàn toàn ở mức compiler để bảo vệ tính tường minh).



---

## PHẦN BÀI TẬP THỰC HÀNH LẬP TRÌNH OPP
## PHẦN BÀI TẬP THỰC HÀNH WINFORMS GUI
