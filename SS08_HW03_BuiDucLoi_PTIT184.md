# Bài 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code

Đoạn mã ban đầu có một số vấn đề rõ ràng:

- Biến tên thiếu rõ nghĩa: `list`, `a`, `branch`, `activeOnly` chưa thể hiện ý nghĩa nghiệp vụ.
- Cấu trúc lồng nhau quá sâu, gây khó đọc và khó bảo trì.
- Logic kiểm tra điều kiện bị rải rác, khó theo dõi.
- Thiếu logging, nên khó giám sát khi xử lý dữ liệu.
- Không dùng kiểu dữ liệu và cấu trúc tối ưu cho Java 17.
- Chưa phù hợp với phong cách production-ready vì thiếu tính rõ ràng và dễ mở rộng.

## 2. Chuỗi Prompt cải tiến 3 vòng

### Vòng 1: Robustness & Clean Code

Prompt:

Hãy refactor đoạn mã Java sau theo nguyên tắc Clean Code và Robustness. Loại bỏ các cấu trúc if-else lồng nhau sâu bằng kỹ thuật Return Early hoặc Guard Clauses. Đổi tên biến cho rõ nghĩa. Giữ nguyên chức năng tính tổng số dư tài khoản của một chi nhánh. Trả về mã Java sạch, dễ đọc và dễ bảo trì.

Mã gốc:

```java
import java.util.List;

public class LedgerBalanceCalculator {

    public double calc(List<Account> list, String branch, boolean activeOnly) {

        double total = 0;

        if (list != null) {

            for (Account a : list) {

                if (a != null) {

                    if (a.getBranch().equals(branch)) {

                        if (activeOnly) {

                            if (a.getStatus().equals("ACTIVE")) {

                                if (a.getBalance() > 0) {

                                    total += a.getBalance();

                                }

                            }

                        } else {

                            if (a.getBalance() > 0) {

                                total += a.getBalance();

                            }

                        }

                    }

                }

            }

        }

        return total;
    }
}
```

### Vòng 2: Maintainability & OOP

Prompt:

Tiếp tục refactor đoạn mã ở vòng 1 theo hướng Maintainability và OOP. Hãy dùng Java 17 Stream API để làm ngắn gọn, rõ ràng và dễ đọc hơn. Nếu class này chạy trong môi trường Spring Boot, hãy thêm annotation @Transactional(readOnly = true). Giữ nguyên logic nghiệp vụ và tối ưu cấu trúc code.

### Vòng 3: Logging & Context Tuning

Prompt:

Hãy tiếp tục nâng cấp phiên bản ở vòng 2 bằng cách tích hợp Lombok @Slf4j. Thêm log info để ghi nhận số lượng tài khoản đã duyệt và tổng tiền đã tính được. Đảm bảo code vẫn sạch, production-ready và dễ theo dõi trong môi trường thực tế.

## 3. Minh chứng chạy thực tế (phản hồi mẫu của AI)

Phản hồi mẫu:

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Slf4j
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String branchCode, boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            log.info("No accounts provided for branch {}", branchCode);
            return 0.0;
        }

        long processedAccountCount = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> branchCode.equals(account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .count();

        double totalBalance = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> branchCode.equals(account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Processed {} accounts for branch {}. Total balance = {}", processedAccountCount, branchCode, totalBalance);
        return totalBalance;
    }
}
```
