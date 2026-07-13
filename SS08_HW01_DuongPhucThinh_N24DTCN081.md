# BÀI 1: Thực hành Tích hợp & Sinh Code

## Import giao dịch JSON

# 1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống cũ

Khi nhập dữ liệu giao dịch từ hệ thống Core Banking cũ, chuỗi JSON có thể chứa nhiều lỗi dữ liệu khác nhau. Nếu parser xử lý không cẩn thận, toàn bộ tiến trình import có thể bị dừng chỉ vì một dòng dữ liệu lỗi.

Các trường hợp biên có thể xảy ra:

* Chuỗi JSON đầu vào bị `null`, rỗng hoặc chỉ chứa khoảng trắng.
* JSON sai cấu trúc, không parse được.
* JSON không phải dạng mảng giao dịch.
* Một dòng giao dịch bị thiếu trường `id`.
* `id` bị rỗng hoặc chỉ chứa khoảng trắng.
* `amount` bị thiếu.
* `amount` là chuỗi chữ như `"abc"`.
* `amount` chứa ký tự đặc biệt như `"10@00"`.
* `amount` nhỏ hơn hoặc bằng 0.
* `status` bị thiếu.
* `status` không thuộc hai giá trị hợp lệ `SUCCESS` hoặc `FAILED`.
* `transactionDate` bị thiếu.
* `transactionDate` sai định dạng, ví dụ `"2026/07/13"` thay vì `"2026-07-13T10:30:00"`.
* Một phần tử trong mảng không phải object JSON hợp lệ.
* Dữ liệu có thêm trường thừa nhưng không ảnh hưởng đến nghiệp vụ.

Với bài toán import dữ liệu, cách xử lý phù hợp là: dòng nào hợp lệ thì parse thành `TransactionDTO`, dòng nào lỗi thì bỏ qua và ghi log cảnh báo. Không nên để một dòng lỗi làm hỏng toàn bộ quá trình đọc file JSON.

---

# 2. Nội dung Prompt tối ưu

```text id="fzv3v8"
[ROLE - VAI TRÒ]

Hãy đóng vai trò là một Senior Java Developer có kinh nghiệm xử lý dữ liệu ngân hàng, import dữ liệu lỗi từ hệ thống cũ và xây dựng parser an toàn trong Spring Boot.

[CONTEXT - BỐI CẢNH]

SecureBank cần nhập danh sách giao dịch từ hệ thống Core Banking cũ dưới dạng một chuỗi Raw JSON. JSON đầu vào là một mảng các giao dịch, mỗi giao dịch có các trường: id, amount, status, transactionDate. Dữ liệu có thể chứa nhiều dòng lỗi như thiếu id, id rỗng, amount là chuỗi chữ "abc", amount âm, amount chứa ký tự đặc biệt, status không hợp lệ hoặc transactionDate sai định dạng.

[TASK - NHIỆM VỤ]

Hãy thiết kế class Java 17 tên TransactionParser để parse chuỗi JSON thô thành List<TransactionDTO>. TransactionDTO là Java record gồm các trường: id, amount, status, localDateTime.

Trước khi viết code, hãy trình bày luồng suy luận từng bước ở mức thuật toán:
1. Kiểm tra JSON đầu vào.
2. Parse JSON bằng Jackson ObjectMapper.
3. Kiểm tra JSON có phải mảng hay không.
4. Duyệt từng phần tử giao dịch.
5. Validate id, amount, status và transactionDate.
6. Dòng hợp lệ thì chuyển thành TransactionDTO.
7. Dòng không hợp lệ thì bỏ qua và ghi log lỗi.
8. Trả về danh sách các giao dịch hợp lệ.

[RÀNG BUỘC KỸ THUẬT]

- Sử dụng Java 17.
- Sử dụng Jackson ObjectMapper của Spring Boot.
- Có thể dùng JsonNode để kiểm tra từng dòng dữ liệu.
- amount phải là BigDecimal và bắt buộc > 0.
- Không dùng double hoặc float cho amount.
- status chỉ hợp lệ nếu là "SUCCESS" hoặc "FAILED".
- transactionDate parse thành LocalDateTime.
- Nếu một dòng dữ liệu lỗi thì bỏ qua dòng đó, ghi log cảnh báo, không làm sập toàn bộ tiến trình đọc.
- Nếu toàn bộ JSON sai định dạng thì ghi log lỗi và trả về danh sách rỗng.
- Không hardcode dữ liệu nhạy cảm.
- Code phải dễ đọc, dễ bảo trì và có tách hàm validate nhỏ.

[OUTPUT FORMAT - ĐỊNH DẠNG ĐẦU RA]

Trả lời theo đúng thứ tự:
1. Phác thảo thuật toán từng bước.
2. Ví dụ Raw JSON đầu vào có cả dòng hợp lệ và dòng lỗi.
3. Giải thích cách xử lý từng dòng trong ví dụ.
4. Mã nguồn Java hoàn chỉnh gồm TransactionParser, TransactionDTO record và TransactionStatus enum.
5. Kết luận ngắn gọn.

Chỉ viết code sau khi hoàn tất phần phác thảo thuật toán.
```

---

# 3. Minh chứng chạy thực tế – Phản hồi của AI

## 3.1. Phác thảo thuật toán từng bước

Thuật toán xử lý như sau:

```text id="z5idgq"
Bước 1: Nhận chuỗi Raw JSON đầu vào.
        |
        v
Bước 2: Nếu JSON null hoặc rỗng thì log warning và trả về List rỗng.
        |
        v
Bước 3: Dùng ObjectMapper.readTree(rawJson) để parse JSON thành JsonNode.
        |
        v
Bước 4: Kiểm tra root node có phải Array hay không.
        |
        v
Bước 5: Duyệt từng phần tử trong mảng.
        |
        v
Bước 6: Với mỗi phần tử:
        - Kiểm tra id.
        - Kiểm tra amount.
        - Kiểm tra status.
        - Kiểm tra transactionDate.
        |
        v
Bước 7: Nếu dòng hợp lệ, tạo TransactionDTO.
        |
        v
Bước 8: Nếu dòng lỗi, log warning và bỏ qua.
        |
        v
Bước 9: Trả về List<TransactionDTO> hợp lệ.
```

Nguyên tắc quan trọng: lỗi ở một dòng dữ liệu không được làm dừng toàn bộ tiến trình import.

---

## 3.2. Ví dụ Raw JSON đầu vào

```json id="29xmbc"
[
  {
    "id": "TXN001",
    "amount": "1500000.50",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:30:00"
  },
  {
    "id": "",
    "amount": "200000",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T11:00:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "FAILED",
    "transactionDate": "2026-07-13T11:15:00"
  },
  {
    "id": "TXN004",
    "amount": "-50000",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T12:00:00"
  },
  {
    "id": "TXN005",
    "amount": "700000",
    "status": "PENDING",
    "transactionDate": "2026-07-13T12:30:00"
  },
  {
    "id": "TXN006",
    "amount": "900000",
    "status": "SUCCESS",
    "transactionDate": "13/07/2026"
  }
]
```

---

## 3.3. Giải thích cách xử lý từng dòng

```text id="eyzp9c"
Dòng 1:
id = TXN001
amount = 1500000.50
status = SUCCESS
transactionDate đúng định dạng
=> Hợp lệ, thêm vào List<TransactionDTO>.

Dòng 2:
id rỗng
=> Không hợp lệ, bỏ qua và ghi log warning.

Dòng 3:
amount = abc
=> Không chuyển được sang BigDecimal, bỏ qua và ghi log warning.

Dòng 4:
amount = -50000
=> amount <= 0, bỏ qua và ghi log warning.

Dòng 5:
status = PENDING
=> Không thuộc SUCCESS hoặc FAILED, bỏ qua và ghi log warning.

Dòng 6:
transactionDate = 13/07/2026
=> Sai định dạng LocalDateTime ISO, bỏ qua và ghi log warning.
```

Kết quả cuối cùng chỉ còn một giao dịch hợp lệ là `TXN001`.

---

# 4. Mã nguồn Java hoàn chỉnh

## 4.1. `TransactionStatus.java`

```java id="qem5uf"
public enum TransactionStatus {
    SUCCESS,
    FAILED
}
```

---

## 4.2. `TransactionDTO.java`

```java id="khqchg"
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        TransactionStatus status,
        LocalDateTime localDateTime
) {
}
```

---

## 4.3. `TransactionParser.java`

```java id="8g3wqx"
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Component
public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    /**
     * Parse chuỗi Raw JSON thành danh sách TransactionDTO hợp lệ.
     *
     * Nếu toàn bộ JSON lỗi, trả về danh sách rỗng.
     * Nếu một dòng giao dịch lỗi, bỏ qua dòng đó và tiếp tục dòng tiếp theo.
     */
    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> transactions =
                new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn(
                    "Raw JSON is null or blank. Return empty transaction list."
            );
            return transactions;
        }

        JsonNode rootNode;

        try {
            rootNode = objectMapper.readTree(rawJson);

        } catch (JsonProcessingException ex) {
            log.error(
                    "Cannot parse raw JSON. Return empty transaction list.",
                    ex
            );
            return transactions;
        }

        if (!rootNode.isArray()) {
            log.error(
                    "Invalid JSON structure. Expected an array of transactions."
            );
            return transactions;
        }

        int rowIndex = 0;

        for (JsonNode transactionNode : rootNode) {

            rowIndex++;

            Optional<TransactionDTO> transaction =
                    parseSingleTransaction(
                            transactionNode,
                            rowIndex
                    );

            transaction.ifPresent(transactions::add);
        }

        log.info(
                "Finished parsing transactions. validCount={}, totalRows={}",
                transactions.size(),
                rowIndex
        );

        return transactions;
    }

    /**
     * Parse một dòng giao dịch.
     * Nếu lỗi dữ liệu thì trả về Optional.empty().
     */
    private Optional<TransactionDTO> parseSingleTransaction(
            JsonNode node,
            int rowIndex
    ) {
        if (node == null || !node.isObject()) {
            log.warn(
                    "Skip row {} because it is not a JSON object.",
                    rowIndex
            );
            return Optional.empty();
        }

        String id = extractText(node, "id");

        if (id == null || id.isBlank()) {
            log.warn(
                    "Skip row {} because transaction id is missing or blank.",
                    rowIndex
            );
            return Optional.empty();
        }

        Optional<BigDecimal> amount =
                parseAmount(node, rowIndex, id);

        if (amount.isEmpty()) {
            return Optional.empty();
        }

        Optional<TransactionStatus> status =
                parseStatus(node, rowIndex, id);

        if (status.isEmpty()) {
            return Optional.empty();
        }

        Optional<LocalDateTime> localDateTime =
                parseTransactionDate(node, rowIndex, id);

        if (localDateTime.isEmpty()) {
            return Optional.empty();
        }

        return Optional.of(
                new TransactionDTO(
                        id,
                        amount.get(),
                        status.get(),
                        localDateTime.get()
                )
        );
    }

    /**
     * Lấy text từ field.
     */
    private String extractText(
            JsonNode node,
            String fieldName
    ) {
        JsonNode valueNode = node.get(fieldName);

        if (valueNode == null || valueNode.isNull()) {
            return null;
        }

        return valueNode.asText();
    }

    /**
     * Parse amount thành BigDecimal.
     */
    private Optional<BigDecimal> parseAmount(
            JsonNode node,
            int rowIndex,
            String transactionId
    ) {
        JsonNode amountNode = node.get("amount");

        if (amountNode == null || amountNode.isNull()) {
            log.warn(
                    "Skip row {} transactionId={} because amount is missing.",
                    rowIndex,
                    transactionId
            );
            return Optional.empty();
        }

        String rawAmount = amountNode.asText();

        if (rawAmount == null || rawAmount.isBlank()) {
            log.warn(
                    "Skip row {} transactionId={} because amount is blank.",
                    rowIndex,
                    transactionId
            );
            return Optional.empty();
        }

        BigDecimal amount;

        try {
            amount = new BigDecimal(rawAmount.trim());

        } catch (NumberFormatException ex) {
            log.warn(
                    "Skip row {} transactionId={} because amount is invalid: {}",
                    rowIndex,
                    transactionId,
                    rawAmount
            );
            return Optional.empty();
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn(
                    "Skip row {} transactionId={} because amount must be greater than 0: {}",
                    rowIndex,
                    transactionId,
                    amount
            );
            return Optional.empty();
        }

        return Optional.of(amount);
    }

    /**
     * Parse status.
     */
    private Optional<TransactionStatus> parseStatus(
            JsonNode node,
            int rowIndex,
            String transactionId
    ) {
        String rawStatus = extractText(node, "status");

        if (rawStatus == null || rawStatus.isBlank()) {
            log.warn(
                    "Skip row {} transactionId={} because status is missing or blank.",
                    rowIndex,
                    transactionId
            );
            return Optional.empty();
        }

        try {
            return Optional.of(
                    TransactionStatus.valueOf(
                            rawStatus.trim().toUpperCase()
                    )
            );

        } catch (IllegalArgumentException ex) {
            log.warn(
                    "Skip row {} transactionId={} because status is invalid: {}",
                    rowIndex,
                    transactionId,
                    rawStatus
            );
            return Optional.empty();
        }
    }

    /**
     * Parse transactionDate thành LocalDateTime.
     *
     * Định dạng hợp lệ ví dụ:
     * 2026-07-13T10:30:00
     */
    private Optional<LocalDateTime> parseTransactionDate(
            JsonNode node,
            int rowIndex,
            String transactionId
    ) {
        String rawDate = extractText(
                node,
                "transactionDate"
        );

        if (rawDate == null || rawDate.isBlank()) {
            log.warn(
                    "Skip row {} transactionId={} because transactionDate is missing or blank.",
                    rowIndex,
                    transactionId
            );
            return Optional.empty();
        }

        try {
            return Optional.of(
                    LocalDateTime.parse(rawDate.trim())
            );

        } catch (DateTimeParseException ex) {
            log.warn(
                    "Skip row {} transactionId={} because transactionDate has invalid format: {}",
                    rowIndex,
                    transactionId,
                    rawDate
            );
            return Optional.empty();
        }
    }
}
```

---

# 5. Ví dụ chạy thử đơn giản

```java id="x33c43"
import com.fasterxml.jackson.databind.ObjectMapper;

import java.util.List;

public class TransactionParserDemo {

    public static void main(String[] args) {

        ObjectMapper objectMapper = new ObjectMapper();

        TransactionParser parser =
                new TransactionParser(objectMapper);

        String rawJson = """
                [
                  {
                    "id": "TXN001",
                    "amount": "1500000.50",
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T10:30:00"
                  },
                  {
                    "id": "",
                    "amount": "200000",
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T11:00:00"
                  },
                  {
                    "id": "TXN003",
                    "amount": "abc",
                    "status": "FAILED",
                    "transactionDate": "2026-07-13T11:15:00"
                  },
                  {
                    "id": "TXN004",
                    "amount": "-50000",
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T12:00:00"
                  },
                  {
                    "id": "TXN005",
                    "amount": "700000",
                    "status": "PENDING",
                    "transactionDate": "2026-07-13T12:30:00"
                  },
                  {
                    "id": "TXN006",
                    "amount": "900000",
                    "status": "SUCCESS",
                    "transactionDate": "13/07/2026"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(rawJson);

        result.forEach(System.out::println);
    }
}
```

Kết quả mong đợi:

```text id="e5a82r"
TransactionDTO[
  id=TXN001,
  amount=1500000.50,
  status=SUCCESS,
  localDateTime=2026-07-13T10:30
]
```

Các dòng còn lại bị bỏ qua và được ghi log cảnh báo.

---

# 6. Kết luận

Prompt trên giúp AI không viết code ngay mà phải đi theo quy trình:

```text id="fo4o22"
Phân tích dữ liệu lỗi
        ↓
Phác thảo thuật toán
        ↓
Xác định rule validate
        ↓
Thiết kế parser an toàn
        ↓
Sinh code Java 17
```

Cách làm này phù hợp với bài toán import dữ liệu từ hệ thống cũ vì dữ liệu đầu vào không đáng tin cậy. Parser cuối cùng có thể đọc nhiều dòng giao dịch, bỏ qua dòng lỗi, ghi log và vẫn trả về danh sách `TransactionDTO` hợp lệ.
