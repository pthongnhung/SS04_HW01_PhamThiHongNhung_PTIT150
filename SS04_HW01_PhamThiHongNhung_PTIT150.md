# BÀI TẬP: Phân tích & Lựa chọn Prompt Tối ưu Hóa Mã Nguồn

**Sinh viên:** Nguyễn Văn Anh  
**Mã số:** PTIT150  
**Lớp:** IT212_Session4  
**Ngày:** 19/06/2026

---

## I. PHƯƠNG ÁN LỰA CHỌN

### ĐÁP ÁN: PHƯƠNG ÁN B

---

## II. PHÂN TÍCH CHI TIẾT TẠI SAO PHƯƠNG ÁN B TỐI ƯU NHẤT

### Theo 5 Thành Phần Prompt Tối ưu:

#### 1. VAI TRÒ (Role) - CÓ
- **Phương án B:** "Đóng vai trò là một Java Senior Developer"
- **Giải thích:** Xác định rõ ràng vai trò của AI, giúp AI hiểu ngữ cảnh và tiêu chuẩn chuyên nghiệp cần áp dụng.
- **Lợi ích:** AI sẽ áp dụng các best practices và chuẩn code của một senior developer.

#### 2. MỤC TIÊU (Goal/Task) - CÓ VÀ RỎ RÀNG
- **Phương án B:** "Tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp thành câu lệnh điều kiện bảo vệ (guard clauses / return sớm)"
- **Mục tiêu cụ thể:** Không chỉ "đẹp hơn" mà chỉ rõ kỹ thuật cần sử dụng.
- **Lợi ích:** Kết quả sẽ tuân theo phương pháp xác định thay vì tùy tiện.

#### 3. NGỮ CẢNH (Context) - CÓ
- **Phương án B:** Đề cập đầy đủ:
  - Class DiscountService xử lý tính toán chiết khấu
  - Vấn đề cụ thể: nested conditions phức tạp
  - Logic nghiệp vụ cần bảo toàn
- **Lợi ích:** AI hiểu rõ bối cảnh kinh doanh và vấn đề cần giải quyết.

#### 4. RÀNG BUỘC (Constraints) - CÓ VÀ RỎ RÀNG
- **Phương án B có 3 ràng buộc quan trọng:**
  1. **Giữ nguyên logic nghiệp vụ** → Tránh thay đổi logic tính chiết khấu
  2. **Không thay đổi kiểu dữ liệu** → Input/output phải giống cũ
  3. **Sử dụng Java 11** → Xác định phiên bản ngôn ngữ rõ ràng
- **Lợi ích:** Đảm bảo kết quả tương thích với hệ thống hiện tại, không có side effects.

#### 5. ĐỊNH DẠNG (Format) - CÓ
- **Phương án B:** "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt"
- **Chi tiết:** Xác định ngôn ngữ, định dạng output, loại giải thích cần có.
- **Lợi ích:** Kết quả dễ sử dụng ngay lập tức, không cần xử lý thêm.

---

## III. BẢNG SO SÁNH 5 THÀNH PHẦN PROMPT

| Thành Phần | Phương án A | Phương án B | Phương án C |
|-----------|-----------|-----------|-----------|
| Vai trò | Không | Có (Java Senior Developer) | Không |
| Mục tiêu | Mơ hồ ("đẹp hơn") | Cụ thể (Guard clauses) | Rõ nhưng sai hướng (Stream API) |
| Ngữ cảnh | Không | Chi tiết | Ngầm hiểu |
| Ràng buộc | Không | Đầy đủ (3 ràng buộc) | Không rõ |
| Định dạng | Không | Cụ thể | Không rõ |
| Tổng điểm | 0/5 | 5/5 | 1/5 |

---

## IV. PHÂN TÍCH LÝ DO LOẠI TRỪ CÁC PHƯƠNG ÁN CÒN LẠI

### PHƯƠNG ÁN A - "Tái cấu trúc code Java trên để nó đẹp hơn."

#### Nhược điểm:

1. Mục tiêu quá mơ hồ
- Từ "đẹp hơn" không có định nghĩa rõ ràng trong lập trình
- AI không biết cần sử dụng kỹ thuật gì: guard clauses? refactor pattern? simplify logic?
- Nguy cơ: AI có thể đưa ra giải pháp không phù hợp (vd: dùng Switch expression, Strategy pattern, hoặc các cách khác)

2. Thiếu vai trò
- Không xác định AI nên đóng vai trò gì → Kết quả có thể không chuyên nghiệp
- Ví dụ: AI có thể tạo code theo kinh nghiệm của "junior developer" thay vì "senior"

3. Thiếu ràng buộc
- Không nói rõ có được thay đổi logic không → Nguy cơ lỗi logic
- Không xác định phiên bản Java → Có thể dùng features Java 17+ không tương thích
- Ví dụ: Kết quả có thể thay đổi giá trị return, gây bug lớn

4. Thiếu định dạng output
- Không biết cần kèm giải thích hay không
- Có thể AI chỉ return code mà không có comment
- Nguy cơ: Khó bảo trì sau này

5. Thiếu ngữ cảnh
- AI không hiểu đây là tính chiết khấu hóa đơn (domain knowledge)
- Có thể miss một số trường hợp edge case

Kết luận: Prompt quá yếu, khả năng AI không thực hiện đúng yêu cầu cao

---

### PHƯƠNG ÁN C - "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

#### Nhược điểm:

1. Mục tiêu sai lạc
- Stream API không phù hợp cho logic này!
- Stream API dùng cho xử lý collections (filter, map, reduce)
- Logic tính chiết khấu là imperative (if-else), không phải functional
- Kết quả: Code sẽ trở nên khó đọc hơn, không phải giải pháp tốt

2. Thiếu vai trò rõ ràng
- Không xác định tiêu chuẩn code cần áp dụng
- Nguy cơ: Kết quả có thể rối rắm, không theo chuẩn clean code

3. Ràng buộc không cụ thể
- Không nói rõ giữ logic hay không
- Không xác định phiên bản Java
- Nguy cơ lớn: Code có thể đột biến logic (vd: thay đổi giá trị return)

4. Định dạng không rõ
- Không nói cần giải thích hay comment gì

5. Ngữ cảnh ngầm hiểu
- Không xác định rõ ràng bối cảnh kinh doanh

#### Ví dụ lỗi có thể xảy ra với Stream API:

Kết luận: Prompt dẫn đến giải pháp sai lạc, có thể gây hại cho code quality

---

## V. TÓM TẮT LỰA CHỌN

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|---------|-----------|-----------|-----------|
| Độ chính xác của mục tiêu | 20% | 100% | 30% |
| Rủi ro lỗi logic | Cao | Thấp | Rất cao |
| Chất lượng code sau refactor | Không đảm bảo | Đảm bảo | Xấu đi |
| Khả năng bảo trì | Kém | Tốt | Rất kém |
| Đánh giá chung | FAIL | PASS | FAIL |

---

## VI. KẾT LUẬN

### Phương án B là tối ưu nhất vì:

1. Đầy đủ 5 thành phần Prompt:
   - Vai trò: Java Senior Developer
   - Mục tiêu: Tái cấu trúc thành guard clauses
   - Ngữ cảnh: Chi tiết, cụ thể
   - Ràng buộc: 3 ràng buộc rõ ràng
   - Định dạng: Output rõ ràng

2. Giảm thiểu rủi ro:
   - Không thay đổi logic → Không gây bug
   - Xác định phiên bản Java → Tương thích
   - Giữ kiểu dữ liệu → Không break interface

3. Kết quả dễ sử dụng ngay:
   - Code hoàn chỉnh + giải thích tiếng Việt
   - Dễ hiểu, dễ bảo trì

4. Best Practice về Prompt Engineering:
   - Tuân theo framework CRRFD (Context, Role, Request, Format, Details)
   - Đảm bảo AI hiểu đúng ý định

---

## PHẦN BỔ SUNG: KÊT QUẢ MONG ĐỢI TỪ PHƯƠNG ÁN B

Khi sử dụng prompt B, AI sẽ trả về code tương tự:

```java
public class DiscountService {

    public double calculateDiscount(String type, double amount, boolean isHoliday) {
        // Guard clause 1: Kiểm tra type không phải VIP
        if (!type.equals("VIP")) {
            return handleNormalCustomer(amount, isHoliday);
        }

        // Guard clause 2: Kiểm tra VIP với amount > 1000
        if (amount > 1000) {
            return isHoliday ? amount * 0.25 : amount * 0.20;
        }

        // VIP với amount <= 1000
        return amount * 0.15;
    }

    private double handleNormalCustomer(double amount, boolean isHoliday) {
        if (amount <= 500) {
            return 0;
        }
        return isHoliday ? amount * 0.10 : amount * 0.05;
    }
}
```

**Lợi ích rõ ràng:**
- Không nested if-else
- Early return (guard clauses)
- Logic rõ ràng, dễ đọc
- Bảo toàn logic cũ
- Dễ bảo trì, mở rộng

---

**Tài liệu tham khảo:**
- Clean Code - Robert C. Martin
- Refactoring: Improving the Design of Existing Code - Martin Fowler
- Prompt Engineering Best Practices - OpenAI Documentation








