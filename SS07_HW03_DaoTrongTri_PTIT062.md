# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu
Đoạn mã `ReportGenerator` kế thừa nhiều "khoản nợ kỹ thuật" nghiêm trọng:
*   **Vi phạm nguyên tắc SRP (Single Responsibility Principle):** Lớp này kiêm nhiệm quá nhiều việc (đọc file IO, bóc tách chuỗi, tính toán nghiệp vụ lọc đơn hàng, và ghi file ra đĩa). Nếu định dạng file thay đổi hoặc logic tính toán thay đổi, toàn bộ lớp sẽ bị ảnh hưởng.
*   **Arrow Anti-Pattern (Vòng lặp/if lồng nhau sâu):** `while` lồng `if (COMPLETED)` lồng `if (amt > 100)`. Gây khó đọc, khó bảo trì.
*   **Đặt tên vô nghĩa, viết tắt:** `f` (tên file?), `out` (đầu ra?), `r` (reader?), `l` (line?), `t` (total?), `p` (parts?), `w` (writer?). Biến không lột tả được ý nghĩa nghiệp vụ.
*   **Hardcode logic nghiệp vụ:** Magic string `"COMPLETED"` và magic number `100` bị "đóng đinh" cứng trong mã nguồn, không thể tái sử dụng cho điều kiện lọc khác.
*   **Xử lý ngoại lệ qua loa:** Ném `throws Exception` bừa bãi ở chữ ký phương thức thay vì bắt và xử lý cụ thể (`IOException`, `NumberFormatException`), dễ gây sập chương trình khi dòng dữ liệu bị lỗi.
*   **Thiếu Logging chuẩn:** Dùng `System.out.println()` không có cấp độ log (INFO, ERROR, WARN), không thể quản lý qua file log trên production.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain)

**Lượt Prompt Vòng 1 (Robustness):**
```text
Tôi có một đoạn mã Java vi phạm Clean Code (lớp ReportGenerator).
[Chèn mã nguồn gốc tại đây]
Hãy thực hiện cải tiến Vòng 1 (Tập trung vào tính An toàn - Robustness): 
- Hãy bổ sung việc kiểm tra null, rỗng cho đầu vào.
- Thay vì ném `throws Exception` ở hàm, hãy bắt và xử lý ngoại lệ an toàn `IOException` (khi mở/đóng/đọc file) và `NumberFormatException` (khi ép kiểu số).
- Nếu phát sinh lỗi dòng dữ liệu `NumberFormatException`, hãy báo lỗi in ra console dòng đó và bỏ qua dòng đó, KHÔNG làm sập toàn bộ luồng đọc file.
- Hãy sử dụng Try-with-resources để tự động đóng luồng dữ liệu (reader, writer).
- Giữ nguyên cấu trúc logic tổng thể ở vòng này, tập trung làm mã nguồn không thể bị "crash".
```

**Lượt Prompt Vòng 2 (Clean Code & SRP):**
```text
Dựa vào mã nguồn an toàn vừa sinh ra ở Vòng 1, hãy thực hiện cải tiến Vòng 2 (Clean Code & SRP):
- Chia nhỏ lớp ReportGenerator bằng cách trích xuất (extract method) thành các phương thức private riêng biệt đảm nhận các nhiệm vụ đơn nhất: Đọc file (`readFileData`), Xử lý tính toán (`processLine`), và Ghi file (`writeReportToFile`).
- Đổi toàn bộ tên biến đang viết tắt (`f, out, r, l, t, p, w`) thành tên rõ nghĩa theo quy ước CamelCase (ví dụ: `inputFilePath`, `outputFilePath`, `reader`, `line`, `totalAmount`, `parts`, `writer`).
- Đảo ngược điều kiện (Guard Clause) bên trong các vòng lặp để loại bỏ "Arrow Anti-Pattern" (giảm độ sâu của các khối if lồng nhau).
```

**Lượt Prompt Vòng 3 (Logging & Context Tuning):**
```text
Tuyệt vời. Bây giờ tiếp tục sử dụng kết quả của Vòng 2, thực hiện cải tiến Vòng 3 (Logging & Context Tuning) để đạt chuẩn doanh nghiệp:
- Tích hợp thư viện Lombok, thêm annotation `@Slf4j` vào lớp. Thay thế toàn bộ các lệnh `System.out.println` hoặc `System.err` bằng các hàm log tiêu chuẩn (ví dụ: `log.info`, `log.error`, `log.warn`).
- Trích xuất các tham số bị hardcode (chuỗi `"COMPLETED"` và số `100`) ra ngoài và truyền động qua tham số của phương thức chính (ví dụ: thêm `String targetStatus`, `double thresholdAmount` vào hàm generate).
- Cung cấp mã nguồn Java hoàn chỉnh cuối cùng (được gộp chung trong 1 class file).
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu (Kết quả Vòng 3)

```java
import lombok.extern.slf4j.Slf4j;
import java.io.*;
import java.util.*;

@Slf4j
public class ReportGenerator {

    /**
     * Phương thức chính điều phối quá trình sinh báo cáo
     */
    public void generateReport(String inputFilePath, String outputFilePath, String targetStatus, double thresholdAmount) {
        if (inputFilePath == null || outputFilePath == null) {
            log.error("File paths cannot be null. Input: {}, Output: {}", inputFilePath, outputFilePath);
            return;
        }

        List<String> validOrderIds = new ArrayList<>();
        double totalAmount = processInputData(inputFilePath, validOrderIds, targetStatus, thresholdAmount);

        if (totalAmount > 0 || !validOrderIds.isEmpty()) {
            writeReportToFile(outputFilePath, validOrderIds, totalAmount);
            log.info("Successfully generated report at {}", outputFilePath);
        } else {
            log.warn("No valid orders matched the criteria. No report generated.");
        }
    }

    /**
     * Tách logic đọc file (SRP)
     */
    private double processInputData(String inputFilePath, List<String> validOrderIds, String targetStatus, double thresholdAmount) {
        double totalAmount = 0;
        
        // Sử dụng Try-with-resources để tự động dọn dẹp bộ nhớ
        try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                totalAmount += processLine(line, validOrderIds, targetStatus, thresholdAmount);
            }
        } catch (FileNotFoundException e) {
            log.error("File not found: {}", inputFilePath, e);
        } catch (IOException e) {
            log.error("An IO error occurred while reading the file: {}", inputFilePath, e);
        }
        
        return totalAmount;
    }

    /**
     * Tách logic xử lý tính toán và sử dụng Guard Clause để giảm if lồng nhau
     */
    private double processLine(String line, List<String> validOrderIds, String targetStatus, double thresholdAmount) {
        if (line == null || line.trim().isEmpty()) {
            return 0; // Bỏ qua dòng rỗng
        }

        String[] parts = line.split(",");
        
        // Guard Clause: Đảm bảo format csv chuẩn
        if (parts.length < 3) {
            log.warn("Invalid line format, skipped: {}", line);
            return 0;
        }

        String orderId = parts[0];
        String amountString = parts[1];
        String status = parts[2];

        // Guard Clause: Lọc theo status
        if (!targetStatus.equalsIgnoreCase(status)) {
            return 0; 
        }

        try {
            double amount = Double.parseDouble(amountString);
            
            // Guard Clause: Lọc theo threshold
            if (amount <= thresholdAmount) {
                return 0;
            }

            validOrderIds.add(orderId);
            return amount;

        } catch (NumberFormatException e) {
            log.warn("Number format error on line, skipping amount parsing for orderId: {}", orderId, e);
            return 0;
        }
    }

    /**
     * Tách logic ghi file (SRP)
     */
    private void writeReportToFile(String outputFilePath, List<String> validOrderIds, double totalAmount) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
            writer.println("Total: " + totalAmount);
            for (String orderId : validOrderIds) {
                writer.println("Order ID: " + orderId);
            }
        } catch (IOException e) {
            log.error("Failed to write report to file: {}", outputFilePath, e);
        }
    }
}
```
