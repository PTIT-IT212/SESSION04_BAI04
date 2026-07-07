# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn: **Phương án B**

> "Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

---

## 1. Lý do lựa chọn Phương án B

Trong kỹ thuật **Iterative Prompting (Prompt lặp)**, mục đích của lượt phản hồi thứ hai là **thu hẹp không gian giải pháp (solution space)** dựa trên những gì đã quan sát được từ kết quả lượt đầu, thay vì lặp lại một yêu cầu mơ hồ khác. Phương án B làm rất tốt điều này nhờ tính **cụ thể về mặt thông số kỹ thuật**:

| Yếu tố | Nội dung trong Phương án B | Giá trị mang lại |
|---|---|---|
| **Chỉ rõ vấn đề đo lường được** | "độ phức tạp O(2^N), gây treo hệ thống khi n = 50" | Xác nhận rõ nguyên nhân gốc rễ (đệ quy không lưu kết quả trung gian → số lời gọi hàm tăng theo cấp số mũ), giúp AI hiểu chính xác *tại sao* cần tối ưu chứ không chỉ *cần* tối ưu. |
| **Chỉ định đúng nhóm kỹ thuật** | "Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization)" | Đây chính xác là kỹ thuật phù hợp để giải quyết bài toán Fibonacci có cấu trúc **overlapping subproblems** (bài toán con lặp lại) — tránh việc AI chọn nhầm hướng tối ưu không phù hợp bản chất bài toán. |
| **Ràng buộc định lượng rõ ràng** | "độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N)" | Đưa ra tiêu chí thành công cụ thể, có thể kiểm chứng được (verifiable), giúp AI biết chính xác mục tiêu cần đạt thay vì tối ưu tùy tiện theo cảm tính "nhanh hơn". |
| **Ràng buộc tương thích hệ thống** | "Giữ nguyên kiểu trả về long" | Đảm bảo mã mới tương thích ngược (backward compatible) với các phần code khác đang gọi hàm `fib()`, tránh gây lỗi biên dịch (compile error) ở nơi khác trong dự án. |

→ Phương án B hội tụ đầy đủ tính chất của một phản hồi Iterative Prompting chất lượng: **cụ thể, đo lường được, đúng kỹ thuật, và có ràng buộc tương thích** — giúp AI đưa ra chính xác một hàm Fibonacci dạng tabulation/memoization đạt O(N) mà không phá vỡ phần còn lại của hệ thống.

---

## 2. Phân tích nhược điểm của 2 phương án còn lại

### ❌ Phương án A: "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

- **Không chỉ rõ độ phức tạp hiện tại và độ phức tạp mục tiêu** → AI không có tiêu chí cụ thể để đánh giá "tối ưu hơn" là tối ưu đến mức nào (O(N)? O(log N)? chỉ cần nhanh hơn một chút cũng được?).
- **Không chỉ định kỹ thuật cần dùng** → AI có thể chọn bất kỳ hướng nào: từ vòng lặp thường, memoization, tabulation, cho đến các công thức toán học phức tạp như ma trận nhân (matrix exponentiation, O(log N)) hoặc công thức Binet (dùng số thực, có sai số) — kết quả không thể đoán trước và có thể vượt quá/khác với chuẩn kiến thức đang học (Quy hoạch động).
- **Nguy cơ:** dễ nhận về giải pháp không phù hợp với ngữ cảnh học tập/dự án hiện tại, hoặc giải pháp dùng kiểu dữ liệu khác (double, BigInteger...) làm thay đổi hành vi hàm gốc.

### ❌ Phương án C: "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

- **Sai bản chất vấn đề:** Nguyên nhân hàm bị treo ở n = 50 là do **thuật toán có độ phức tạp hàm mũ O(2^N)** (số lượng lời gọi đệ quy tăng theo cấp số nhân), **không phải do thiếu xử lý song song**. Dù có chạy song song (parallel) trên nhiều luồng, tổng số phép tính vẫn giữ nguyên ở mức O(2^N) — chỉ chia đều công việc ra nhiều CPU core, **không hề giảm độ phức tạp thuật toán**, và với n = 50 thì số lượng lời gọi đệ quy là quá lớn (~hàng tỷ tỷ lời gọi) đến mức không phần cứng song song nào xử lý nổi trong thời gian hợp lý.
- **Fibonacci vốn có tính chất tuần tự (sequential dependency):** giá trị `fib(n)` phụ thuộc vào `fib(n-1)` và `fib(n-2)`, đây là bài toán có **overlapping subproblems** cần lưu trữ kết quả trung gian để tái sử dụng — hoàn toàn không phù hợp với mô hình Stream API (vốn thiết kế cho các phép biến đổi độc lập trên tập hợp dữ liệu như `map`, `filter`, `reduce`).
- **Nguy cơ:** Nếu AI cố "ép" dùng Stream API song song cho bài toán tuần tự này, code sinh ra thường **vẫn giữ bản chất đệ quy** bên trong hoặc phải "lách" bằng cách tính tuần tự rồi đưa vào stream một cách hình thức — không giải quyết được vấn đề gốc, đồng thời làm code khó đọc, khó bảo trì hơn.

---

## 3. Tổng kết

| Tiêu chí | A | B | C |
|---|:---:|:---:|:---:|
| Xác định đúng nguyên nhân (độ phức tạp hàm mũ) | ❌ | ✅ | ❌ |
| Chỉ định đúng kỹ thuật (Dynamic Programming) | ❌ | ✅ | ❌ (sai kỹ thuật) |
| Có tiêu chí thành công đo lường được (O(N)) | ❌ | ✅ | ❌ |
| Đảm bảo tương thích ngược (giữ kiểu trả về) | ❌ | ✅ | ❌ |
| Phù hợp bản chất bài toán (sequential dependency) | ⚠️ | ✅ | ❌ |

**→ Phương án B là lựa chọn tối ưu nhất** vì cung cấp đầy đủ thông số kỹ thuật cụ thể (độ phức tạp hiện tại, kỹ thuật cần áp dụng, mục tiêu độ phức tạp mới, và ràng buộc tương thích), giúp AI sinh ra chính xác giải pháp Dynamic Programming phù hợp với bản chất bài toán Fibonacci.
