1. Phân tích các vi phạm Clean Code trong mã nguồn ban đầu

Đoạn mã ReportGenerator chứa nhiều vấn đề thường gặp trong các dự án legacy.

1. Vi phạm Single Responsibility Principle (SRP)

Phương thức gen() đang đảm nhiệm quá nhiều trách nhiệm:

Đọc file input
Parse dữ liệu CSV
Kiểm tra điều kiện nghiệp vụ
Tính tổng tiền
Thu thập Order ID
Ghi file output
Ghi log ra console

=> Một thay đổi nhỏ ở bất kỳ bước nào cũng có thể ảnh hưởng toàn bộ phương thức.

2. Tên biến không có ý nghĩa
Tên hiện tại	Vấn đề
f	Không biết là input file hay output file
out	Không rõ output report hay gì khác
r	Reader viết tắt
w	Writer viết tắt
l	Line
t	Total Amount
p	Parsed Data

Ví dụ:

double t = 0;
String l;
String[] p = l.split(",");

Người đọc phải suy luận ý nghĩa.

3. Thiếu kiểm tra dữ liệu đầu vào

Nếu:

gen(null, "report.txt");

hoặc

gen("", "");

sẽ phát sinh lỗi.

Không có validation:

if (inputFile == null || inputFile.isBlank())
4. Có thể gây ArrayIndexOutOfBoundsException

Giả sử file chứa:

ORD001,150

thì:

p[2]

sẽ lỗi.

Không kiểm tra số lượng cột:

if (parts.length < 3)
5. Có thể gây NumberFormatException

Ví dụ:

ORD001,ABC,COMPLETED

thì:

Double.parseDouble("ABC")

làm chương trình sập.

6. Xử lý Exception kém
throws Exception

Là anti-pattern.

Không phân loại:

IOException
NumberFormatException
IllegalArgumentException
7. Resource Management chưa tối ưu

Đang dùng:

BufferedReader r = ...
...
r.close();

Nếu lỗi xảy ra giữa chừng:

r.close();

không được gọi.

Nên dùng:

try-with-resources
8. Hardcode nghiệp vụ
if (amt > 100)

Ngưỡng 100 bị hardcode.

Nếu nghiệp vụ đổi thành:

amt > 200

phải sửa code.

9. Không có Logging Framework
System.out.println(...)

Không phù hợp môi trường Production.

Thiếu:

INFO
WARN
ERROR
DEBUG
10. Khó mở rộng

Nếu tương lai cần:

Xuất PDF
Xuất Excel
Đọc Database
Đọc API

thì toàn bộ phương thức phải sửa.

2. Refinement Chain – Vòng 1 (Robustness)

Mục tiêu: tăng độ ổn định, tránh chương trình bị sập.

Prompt Vòng 1
Bạn là Senior Java Developer.

Hãy refactor đoạn mã Java dưới đây theo hướng Robustness First.

Yêu cầu:

Không thay đổi nghiệp vụ hiện tại.
Bổ sung kiểm tra:
inputFilePath null
outputFilePath null
chuỗi rỗng hoặc blank
Sử dụng try-with-resources cho:
BufferedReader
PrintWriter
Khi đọc từng dòng:
kiểm tra số lượng cột hợp lệ
nếu dữ liệu thiếu cột thì bỏ qua dòng
Xử lý NumberFormatException:
không làm dừng chương trình
bỏ qua dòng lỗi
tiếp tục xử lý các dòng còn lại
Xử lý IOException riêng biệt.
Không sử dụng throws Exception.
Giữ nguyên cấu trúc lớp hiện tại.
Trả về:
mã nguồn hoàn chỉnh
giải thích các cải tiến về độ ổn định
danh sách các lỗi runtime đã được loại bỏ

Mã nguồn chưa tối ưu (Java):
import java.io.*;

import java.util.*;

public class ReportGenerator {

public void gen(String f, String out) throws Exception {

    BufferedReader r = new BufferedReader(new FileReader(f));

    String l;

    double t = 0;

    List<String> list = new ArrayList<>();

    while ((l = r.readLine()) != null) {

        String[] p = l.split(",");

        if (p[2].equals("COMPLETED")) {

            double amt = Double.parseDouble(p[1]);

            if (amt > 100) {

                t += amt;

                list.add(p[0]);

            }

        }

    }

    r.close();

    PrintWriter w = new PrintWriter(new FileWriter(out));

    w.println("Total: " + t);

    for (String id : list) {

        w.println("Order ID: " + id);

    }

    w.close();

    System.out.println("Done processing " + f);

}


}

Refactored Code (Robustness First)
import java.io.*;
import java.util.*;

public class ReportGenerator {

    public void gen(String inputFilePath, String outputFilePath) {

        // Validate input file path
        if (inputFilePath == null || inputFilePath.isBlank()) {
            System.err.println("Input file path must not be null or blank.");
            return;
        }

        // Validate output file path
        if (outputFilePath == null || outputFilePath.isBlank()) {
            System.err.println("Output file path must not be null or blank.");
            return;
        }

        double totalAmount = 0;
        List<String> orderIds = new ArrayList<>();

        try (BufferedReader reader =
                     new BufferedReader(new FileReader(inputFilePath))) {

            String line;

            while ((line = reader.readLine()) != null) {

                // Skip blank lines
                if (line.isBlank()) {
                    continue;
                }

                String[] parts = line.split(",");

                // Validate column count
                if (parts.length < 3) {
                    System.err.println(
                            "Skipping invalid row (missing columns): " + line);
                    continue;
                }

                try {
                    String orderId = parts[0].trim();
                    String amountText = parts[1].trim();
                    String status = parts[2].trim();

                    if ("COMPLETED".equals(status)) {

                        double amount = Double.parseDouble(amountText);

                        if (amount > 100) {
                            totalAmount += amount;
                            orderIds.add(orderId);
                        }
                    }

                } catch (NumberFormatException ex) {
                    System.err.println(
                            "Skipping invalid amount value: " + line);
                }
            }

        } catch (IOException ex) {
            System.err.println(
                    "Error reading input file: " + inputFilePath);
            ex.printStackTrace();
            return;
        }

        try (PrintWriter writer =
                     new PrintWriter(new FileWriter(outputFilePath))) {

            writer.println("Total: " + totalAmount);

            for (String orderId : orderIds) {
                writer.println("Order ID: " + orderId);
            }

        } catch (IOException ex) {
            System.err.println(
                    "Error writing output file: " + outputFilePath);
            ex.printStackTrace();
            return;
        }

        System.out.println("Done processing " + inputFilePath);
    }
}
Các cải tiến về độ ổn định (Robustness Improvements)
1. Kiểm tra tham số đầu vào

Trước đây:

new FileReader(f);
new FileWriter(out);

Nếu:

f == null
out == null

sẽ phát sinh:

NullPointerException

Đã bổ sung:

if (inputFilePath == null || inputFilePath.isBlank())
if (outputFilePath == null || outputFilePath.isBlank())
2. Sử dụng try-with-resources

Trước đây:

BufferedReader r = ...
...
r.close();

Nếu exception xảy ra giữa chừng:

r.close();

không được gọi → rò rỉ tài nguyên.

Đã thay bằng:

try (BufferedReader reader = ...)

và

try (PrintWriter writer = ...)

Java tự động đóng tài nguyên.

3. Kiểm tra số lượng cột

Trước đây:

String[] p = l.split(",");
p[2]

Nếu dòng:

ORD001,200

thì:

ArrayIndexOutOfBoundsException

Đã bổ sung:

if (parts.length < 3)

→ bỏ qua dòng lỗi.

4. Xử lý NumberFormatException riêng

Trước đây:

Double.parseDouble(p[1]);

Nếu:

ORD001,ABC,COMPLETED

→ chương trình dừng ngay.

Đã bổ sung:

catch (NumberFormatException ex)

Kết quả:

Bỏ qua dòng lỗi
Tiếp tục xử lý các dòng còn lại

Ví dụ:

ORD001,200,COMPLETED
ORD002,ABC,COMPLETED
ORD003,300,COMPLETED

Vẫn xử lý được:

ORD001
ORD003
5. Xử lý IOException riêng biệt

Yêu cầu:

Không dùng throws Exception

Đã thay:

public void gen(...) throws Exception

bằng:

public void gen(...)

và xử lý riêng:

catch (IOException ex)

cho:

đọc file
ghi file
6. Tránh NullPointerException khi so sánh trạng thái

Trước đây:

p[2].equals("COMPLETED")

Nếu dữ liệu lỗi:

p[2] == null

có thể gây NPE.

Đã đổi:

"COMPLETED".equals(status)

là cách so sánh an toàn hơn.

7. Bỏ qua dòng rỗng

Đã bổ sung:

if (line.isBlank()) {
    continue;
}

Tránh xử lý dữ liệu vô nghĩa.

Các lỗi Runtime đã được loại bỏ
Runtime Error	Nguyên nhân cũ	Đã xử lý
NullPointerException	inputFilePath = null	✅
NullPointerException	outputFilePath = null	✅
FileNotFoundException	File không tồn tại	✅ (IOException)
IOException	Lỗi đọc file	✅
IOException	Lỗi ghi file	✅
ArrayIndexOutOfBoundsException	Thiếu cột dữ liệu	✅
NumberFormatException	amount không phải số	✅
Resource Leak	Không đóng Reader/Writer khi exception xảy ra	✅
Invalid Blank Path	" " hoặc ""	✅
Kết quả

Phiên bản refactor vẫn giữ nguyên nghiệp vụ:

Chỉ xử lý các đơn hàng có trạng thái COMPLETED
Chỉ cộng các đơn hàng có amount > 100
Ghi tổng tiền và danh sách Order ID

nhưng đã tăng đáng kể khả năng chịu lỗi (fault tolerance), tránh crash chương trình do dữ liệu đầu vào hoặc lỗi I/O không mong muốn.
3. Refinement Chain – Vòng 2 (Clean Code & SRP)

Mục tiêu: chuẩn hóa thiết kế và tách trách nhiệm.

Prompt Vòng 2
Tiếp tục cải tiến phiên bản đã refactor ở vòng trước.

Mục tiêu:
Áp dụng Clean Code và Single Responsibility Principle (SRP).

Yêu cầu:

1. Tách chức năng thành các thành phần riêng:

   FileReaderService
   ReportProcessor
   ReportWriterService

2. ReportGenerator chỉ đóng vai trò điều phối (orchestrator).

3. Tạo các model rõ ràng:

   OrderRecord
   ReportResult

4. Đổi tên toàn bộ biến theo chuẩn CamelCase:

   f -> inputFilePath
   out -> outputFilePath
   r -> reader
   w -> writer
   l -> line
   p -> columns
   t -> totalAmount

5. Không để business logic nằm trong vòng lặp đọc file.

6. Tách các magic number:

   100

thành:

   MIN_COMPLETED_AMOUNT

7. Viết JavaDoc cho:
   - class
   - public method

8. Áp dụng Clean Code:
   - Method ngắn
   - Meaningful Name
   - No duplicated code

9. Trả về:
   - sơ đồ lớp ngắn gọn
   - mã nguồn hoàn chỉnh
   - giải thích cách áp dụng SRP
1. Sơ đồ lớp (SRP Version)
+------------------+
| ReportGenerator  |
+------------------+
| generateReport() |
+--------+---------+
         |
         v
+--------------------+
| FileReaderService  |
+--------------------+
| readOrders()       |
+--------------------+

         |
         v

+--------------------+
| ReportProcessor    |
+--------------------+
| process()          |
+--------------------+

         |
         v

+--------------------+
| ReportWriterService|
+--------------------+
| writeReport()      |
+--------------------+

+--------------------+
| OrderRecord        |
+--------------------+
| orderId            |
| amount             |
| status             |
+--------------------+

+--------------------+
| ReportResult       |
+--------------------+
| totalAmount        |
| orderIds           |
+--------------------+
2. Model: OrderRecord
/**
 * Represents an order record read from the input file.
 */
public class OrderRecord {

    private final String orderId;
    private final double amount;
    private final String status;

    public OrderRecord(String orderId, double amount, String status) {
        this.orderId = orderId;
        this.amount = amount;
        this.status = status;
    }

    public String getOrderId() {
        return orderId;
    }

    public double getAmount() {
        return amount;
    }

    public String getStatus() {
        return status;
    }
}
3. Model: ReportResult
import java.util.List;

/**
 * Contains report calculation result.
 */
public class ReportResult {

    private final double totalAmount;
    private final List<String> orderIds;

    public ReportResult(double totalAmount, List<String> orderIds) {
        this.totalAmount = totalAmount;
        this.orderIds = orderIds;
    }

    public double getTotalAmount() {
        return totalAmount;
    }

    public List<String> getOrderIds() {
        return orderIds;
    }
}
4. FileReaderService
import java.io.*;
import java.util.ArrayList;
import java.util.List;

/**
 * Responsible for reading and parsing order data from file.
 */
public class FileReaderService {

    private static final int REQUIRED_COLUMN_COUNT = 3;

    /**
     * Reads order records from file.
     *
     * @param inputFilePath input file path
     * @return list of valid OrderRecord
     */
    public List<OrderRecord> readOrders(String inputFilePath) {

        List<OrderRecord> orders = new ArrayList<>();

        if (inputFilePath == null || inputFilePath.isBlank()) {
            System.err.println("Input file path must not be null or blank.");
            return orders;
        }

        try (BufferedReader reader =
                     new BufferedReader(new FileReader(inputFilePath))) {

            String line;

            while ((line = reader.readLine()) != null) {

                OrderRecord orderRecord = parseLine(line);

                if (orderRecord != null) {
                    orders.add(orderRecord);
                }
            }

        } catch (IOException exception) {
            System.err.println("Error reading file: " + inputFilePath);
            exception.printStackTrace();
        }

        return orders;
    }

    private OrderRecord parseLine(String line) {

        if (line == null || line.isBlank()) {
            return null;
        }

        String[] columns = line.split(",");

        if (columns.length < REQUIRED_COLUMN_COUNT) {
            return null;
        }

        try {

            String orderId = columns[0].trim();
            double amount = Double.parseDouble(columns[1].trim());
            String status = columns[2].trim();

            return new OrderRecord(orderId, amount, status);

        } catch (NumberFormatException exception) {

            System.err.println("Invalid amount. Skipping line: " + line);
            return null;
        }
    }
}
5. ReportProcessor
import java.util.ArrayList;
import java.util.List;

/**
 * Responsible for processing report business rules.
 */
public class ReportProcessor {

    private static final double MIN_COMPLETED_AMOUNT = 100.0;

    /**
     * Processes order records and generates report result.
     *
     * @param orders order list
     * @return report result
     */
    public ReportResult process(List<OrderRecord> orders) {

        double totalAmount = 0;
        List<String> completedOrderIds = new ArrayList<>();

        for (OrderRecord order : orders) {

            if (isQualifiedOrder(order)) {

                totalAmount += order.getAmount();
                completedOrderIds.add(order.getOrderId());
            }
        }

        return new ReportResult(totalAmount, completedOrderIds);
    }

    private boolean isQualifiedOrder(OrderRecord order) {

        return "COMPLETED".equals(order.getStatus())
                && order.getAmount() > MIN_COMPLETED_AMOUNT;
    }
}
6. ReportWriterService
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;

/**
 * Responsible for writing report output.
 */
public class ReportWriterService {

    /**
     * Writes report result to output file.
     *
     * @param outputFilePath output file path
     * @param reportResult report result
     */
    public void writeReport(
            String outputFilePath,
            ReportResult reportResult) {

        if (outputFilePath == null || outputFilePath.isBlank()) {
            System.err.println("Output file path must not be null or blank.");
            return;
        }

        try (PrintWriter writer =
                     new PrintWriter(new FileWriter(outputFilePath))) {

            writer.println("Total: " + reportResult.getTotalAmount());

            for (String orderId : reportResult.getOrderIds()) {
                writer.println("Order ID: " + orderId);
            }

        } catch (IOException exception) {

            System.err.println(
                    "Error writing file: " + outputFilePath);

            exception.printStackTrace();
        }
    }
}
7. ReportGenerator (Orchestrator)
import java.util.List;

/**
 * Orchestrates the report generation workflow.
 */
public class ReportGenerator {

    private final FileReaderService fileReaderService;
    private final ReportProcessor reportProcessor;
    private final ReportWriterService reportWriterService;

    public ReportGenerator() {

        this.fileReaderService = new FileReaderService();
        this.reportProcessor = new ReportProcessor();
        this.reportWriterService = new ReportWriterService();
    }

    /**
     * Generates report from input file and writes to output file.
     *
     * @param inputFilePath input file path
     * @param outputFilePath output file path
     */
    public void generateReport(
            String inputFilePath,
            String outputFilePath) {

        List<OrderRecord> orders =
                fileReaderService.readOrders(inputFilePath);

        ReportResult reportResult =
                reportProcessor.process(orders);

        reportWriterService.writeReport(
                outputFilePath,
                reportResult);

        System.out.println(
                "Done processing " + inputFilePath);
    }
}
8. Cách áp dụng SRP (Single Responsibility Principle)

Theo SRP, mỗi class chỉ có một lý do để thay đổi.

Trước khi refactor

ReportGenerator

- Validate input
- Đọc file
- Parse CSV
- Validate dữ liệu
- Xử lý nghiệp vụ
- Tính tổng tiền
- Ghi file
- Logging

=> Vi phạm SRP nghiêm trọng.

Sau khi refactor
FileReaderService
Trách nhiệm duy nhất:
Đọc file và chuyển dữ liệu thành OrderRecord

Nếu sau này:

CSV -> Excel
CSV -> Database

chỉ sửa FileReaderService.

ReportProcessor
Trách nhiệm duy nhất:
Xử lý nghiệp vụ báo cáo

Nếu business đổi:

100 -> 200
COMPLETED -> SUCCESS

chỉ sửa ReportProcessor.

ReportWriterService
Trách nhiệm duy nhất:
Xuất báo cáo

Nếu sau này:

TXT -> PDF
TXT -> Excel

chỉ sửa ReportWriterService.

ReportGenerator
Trách nhiệm duy nhất:
Điều phối luồng xử lý
read -> process -> write

Không chứa business logic.

Kết quả đạt được

✅ SRP hoàn chỉnh

✅ Business logic tách khỏi vòng lặp đọc file

✅ Không còn magic number (MIN_COMPLETED_AMOUNT)

✅ Tên biến chuẩn CamelCase

✅ JavaDoc cho tất cả class và public method

✅ Method ngắn, dễ đọc

✅ Dễ unit test từng thành phần độc lập

✅ Dễ mở rộng theo hướng SOLID và Clean Architecture trong các bước tiếp theo (Dependency Injection, Interface, Strategy Pattern, Spring Boot Bean hóa các service).
4. Refinement Chain – Vòng 3 (Logging & Context Tuning)

Mục tiêu: đạt chuẩn doanh nghiệp Spring Boot/Java Enterprise.

Prompt Vòng 3
Tiếp tục cải tiến phiên bản ở vòng 2 để đạt chuẩn Enterprise Java.

Yêu cầu:

1. Tích hợp Lombok.

2. Sử dụng:

   @Slf4j

thay cho:

   System.out.println()

3. Logging phải có các mức:

   log.info()
   log.warn()
   log.error()

4. Ghi log cho:

   - bắt đầu xử lý file
   - số lượng dòng đọc được
   - dòng dữ liệu lỗi
   - NumberFormatException
   - IOException
   - hoàn thành xuất báo cáo

5. Loại bỏ toàn bộ hardcode:

   MIN_COMPLETED_AMOUNT
   file path

6. Chuyển các giá trị cấu hình thành:

   constructor parameter
   hoặc application.properties (nếu theo Spring Boot)

7. Thiết kế theo Dependency Injection:

   ReportGenerator
      -> FileReaderService
      -> ReportProcessor
      -> ReportWriterService

8. Đảm bảo code:
   - testable
   - maintainable
   - production-ready

9. Trả về:

   - sơ đồ kiến trúc cuối cùng
   - mã nguồn hoàn chỉnh
   - giải thích chiến lược logging
   - các lợi ích vận hành Production
Kiến trúc Enterprise Java (Production Ready)

Ở vòng này, mục tiêu không chỉ là SRP mà còn là:

Dependency Injection (DI)
Externalized Configuration
Structured Logging
Testability
Maintainability
Production Observability
1. Sơ đồ kiến trúc cuối cùng
┌─────────────────────┐
│ ReportGenerator     │
│ (Orchestrator)      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ FileReaderService   │
│ Read + Parse File   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ ReportProcessor     │
│ Business Rules      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ ReportWriterService │
│ Write Report        │
└─────────────────────┘


      ▲
      │
      │ Inject
      │

┌─────────────────────┐
│ ReportProperties    │
│ Configuration       │
└─────────────────────┘


Models:
- OrderRecord
- ReportResult
2. Maven Dependencies
<dependencies>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>

</dependencies>
3. application.properties

Không hardcode bất kỳ giá trị nghiệp vụ nào.

report.min-completed-amount=100

report.input-file=orders.csv
report.output-file=report.txt
4. ReportProperties
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

/**
 * External configuration holder.
 */
@Getter
@Component
@RequiredArgsConstructor
public class ReportProperties {

    @Value("${report.min-completed-amount}")
    private double minCompletedAmount;

    @Value("${report.input-file}")
    private String inputFilePath;

    @Value("${report.output-file}")
    private String outputFilePath;
}
5. OrderRecord
import lombok.Value;

/**
 * Order data model.
 */
@Value
public class OrderRecord {

    String orderId;

    double amount;

    String status;
}
6. ReportResult
import lombok.Value;

import java.util.List;

/**
 * Processing result.
 */
@Value
public class ReportResult {

    double totalAmount;

    List<String> orderIds;
}
7. FileReaderService
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
@Service
public class FileReaderService {

    private static final int REQUIRED_COLUMN_COUNT = 3;

    public List<OrderRecord> readOrders(String inputFilePath) {

        List<OrderRecord> orders = new ArrayList<>();

        log.info("Started reading file: {}", inputFilePath);

        try (BufferedReader reader =
                     new BufferedReader(new FileReader(inputFilePath))) {

            String line;
            int totalLines = 0;

            while ((line = reader.readLine()) != null) {

                totalLines++;

                OrderRecord orderRecord = parseLine(line);

                if (orderRecord != null) {
                    orders.add(orderRecord);
                }
            }

            log.info(
                    "Finished reading file. Total lines={}, Valid records={}",
                    totalLines,
                    orders.size());

        } catch (IOException exception) {

            log.error(
                    "IOException while reading file: {}",
                    inputFilePath,
                    exception);
        }

        return orders;
    }

    private OrderRecord parseLine(String line) {

        if (line == null || line.isBlank()) {
            return null;
        }

        String[] columns = line.split(",");

        if (columns.length < REQUIRED_COLUMN_COUNT) {

            log.warn(
                    "Invalid column count. Skipping line: {}",
                    line);

            return null;
        }

        try {

            return new OrderRecord(
                    columns[0].trim(),
                    Double.parseDouble(columns[1].trim()),
                    columns[2].trim());

        } catch (NumberFormatException exception) {

            log.warn(
                    "Invalid amount value. Line={}",
                    line,
                    exception);

            return null;
        }
    }
}
8. ReportProcessor
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@Slf4j
@Service
@RequiredArgsConstructor
public class ReportProcessor {

    private final ReportProperties reportProperties;

    public ReportResult process(List<OrderRecord> orders) {

        double totalAmount = 0;

        List<String> qualifiedOrderIds =
                new ArrayList<>();

        for (OrderRecord order : orders) {

            if (isQualified(order)) {

                totalAmount += order.getAmount();

                qualifiedOrderIds.add(
                        order.getOrderId());
            }
        }

        log.info(
                "Report processing completed. QualifiedOrders={}, TotalAmount={}",
                qualifiedOrderIds.size(),
                totalAmount);

        return new ReportResult(
                totalAmount,
                qualifiedOrderIds);
    }

    private boolean isQualified(OrderRecord order) {

        return "COMPLETED".equals(order.getStatus())
                && order.getAmount()
                > reportProperties.getMinCompletedAmount();
    }
}
9. ReportWriterService
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;

@Slf4j
@Service
public class ReportWriterService {

    public void writeReport(
            String outputFilePath,
            ReportResult reportResult) {

        log.info(
                "Started writing report: {}",
                outputFilePath);

        try (PrintWriter writer =
                     new PrintWriter(
                             new FileWriter(outputFilePath))) {

            writer.println(
                    "Total: "
                            + reportResult.getTotalAmount());

            for (String orderId :
                    reportResult.getOrderIds()) {

                writer.println(
                        "Order ID: " + orderId);
            }

            log.info(
                    "Report successfully written. Orders={}",
                    reportResult.getOrderIds().size());

        } catch (IOException exception) {

            log.error(
                    "IOException while writing report: {}",
                    outputFilePath,
                    exception);
        }
    }
}
10. ReportGenerator

Orchestrator thuần túy.

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * Report workflow orchestrator.
 */
@Slf4j
@Component
@RequiredArgsConstructor
public class ReportGenerator {

    private final FileReaderService fileReaderService;

    private final ReportProcessor reportProcessor;

    private final ReportWriterService reportWriterService;

    private final ReportProperties reportProperties;

    public void generateReport() {

        log.info("Starting report generation workflow");

        List<OrderRecord> orders =
                fileReaderService.readOrders(
                        reportProperties.getInputFilePath());

        ReportResult reportResult =
                reportProcessor.process(orders);

        reportWriterService.writeReport(
                reportProperties.getOutputFilePath(),
                reportResult);

        log.info("Report generation completed");
    }
}
11. Logging Strategy
INFO

Dùng cho các business milestone.

log.info("Starting report generation workflow");

log.info("Started reading file: {}", inputFilePath);

log.info(
    "Finished reading file. Total lines={}, Valid records={}",
    totalLines,
    orders.size());

log.info(
    "Report successfully written. Orders={}",
    reportResult.getOrderIds().size());

Giúp:

theo dõi luồng xử lý
audit
troubleshooting
WARN

Dữ liệu xấu nhưng hệ thống vẫn hoạt động.

log.warn(
    "Invalid column count. Skipping line: {}",
    line);
log.warn(
    "Invalid amount value. Line={}",
    line,
    exception);

Giúp:

phát hiện dữ liệu nguồn bị lỗi
không làm fail batch job
ERROR

Lỗi hệ thống.

log.error(
    "IOException while reading file",
    exception);
log.error(
    "IOException while writing report",
    exception);

Giúp:

Alerting
Monitoring
Incident Investigation
12. Lợi ích vận hành Production
Observability

Có log đầy đủ:

START
READ
PROCESS
WRITE
END

dễ trace lỗi.

Configurable

Không còn:

100
orders.csv
report.txt

Hardcode.

Có thể thay đổi qua:

report.min-completed-amount
report.input-file
report.output-file

không cần build lại ứng dụng.

Testability

Mock dễ dàng:

@Mock
FileReaderService

@Mock
ReportProcessor

@Mock
ReportWriterService

Unit test:

ReportGenerator

không cần file thật.

Maintainability

Thay đổi:

CSV -> Excel
TXT -> PDF

không ảnh hưởng business layer.

Production Readiness

Đã đạt các tiêu chí nền tảng:

SRP
Dependency Injection
Externalized Configuration
Structured Logging
Immutable Models (Lombok @Value)
Constructor Injection (@RequiredArgsConstructor)
Try-With-Resources
Fault Tolerance
Testability

Bước tiếp theo trong môi trường Enterprise thực tế sẽ là bổ sung Interface cho từng service, Validation Layer (Jakarta Validation), Custom Exception Hierarchy, Micrometer Metrics, OpenTelemetry Tracing, và Batch Processing bằng Spring Batch để xử lý file lớn hàng triệu bản ghi.