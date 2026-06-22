# BÀI 4: Phân tích & Lựa chọn

## Prompt học kiến thức kỹ thuật nâng cao

### 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B tốt nhất vì không chỉ yêu cầu AI đưa ra định nghĩa và code, mà còn thiết kế một lộ trình học gồm ba tầng bổ trợ nhau: giải thích theo cấp độ, so sánh với kiến thức đã biết và áp dụng vào ví dụ thực tế. Cấu trúc này giúp người học đi từ trực giác đến thuật ngữ chuyên môn rồi mới chuyển sang triển khai.

### 2. Lý do phương án B tối ưu

#### 2.1. Level-based Explanation

Ở cấp độ người mới, phép ẩn dụ giúp tạo mô hình tinh thần trước khi tiếp xúc với thuật ngữ trừu tượng. Có thể hình dung AOP giống một **trạm kiểm soát** được đặt trên nhiều tuyến đường: mọi xe đi qua đều được kiểm tra theo cùng một quy tắc mà không cần từng tài xế tự viết logic kiểm tra trong xe của mình.

Trong dự án Spring Boot, các Service là những tuyến đường, lời gọi phương thức là xe đi qua, còn logging là hoạt động của trạm kiểm soát. Logic nghiệp vụ trong Service không cần chứa các dòng log lặp lại.

Ở cấp độ Senior Developer, phép ẩn dụ được ánh xạ sang các khái niệm chính xác:

- **Aspect:** mô-đun đóng gói một cross-cutting concern, ví dụ logging, security hoặc transaction.
- **JoinPoint:** một điểm trong quá trình chạy chương trình có thể được can thiệp. Với Spring AOP, trường hợp chủ yếu là lúc một phương thức trên Spring bean được gọi qua proxy.
- **Pointcut:** biểu thức chọn những JoinPoint cần áp dụng, ví dụ toàn bộ phương thức trong các lớp có `@Service`.
- **Advice:** hành vi chạy tại JoinPoint đã chọn, chẳng hạn chạy trước (`@Before`), sau (`@After`) hoặc bao quanh (`@Around`) phương thức.

Cách giải thích hai cấp độ tránh hai cực đoan: chỉ dùng ví dụ đời thường nhưng thiếu chính xác kỹ thuật, hoặc đưa ngay một loạt thuật ngữ khiến người mới khó hình dung.

#### 2.2. Comparative Analysis

So sánh AOP với OOP giúp người học gắn kiến thức mới với nền tảng đã có và hiểu rằng hai cách tiếp cận bổ sung cho nhau, không phải thay thế nhau.

| Tiêu chí | OOP | AOP |
|---|---|---|
| Đơn vị mô-đun chính | Class và object | Aspect |
| Trọng tâm | Mô hình hóa thực thể và hành vi nghiệp vụ | Tách các mối quan tâm cắt ngang |
| Cơ chế tổ chức | Encapsulation, inheritance, polymorphism, composition | Pointcut chọn JoinPoint và Advice áp dụng hành vi |
| Phù hợp với | `Order`, `User`, `PaymentService` và logic miền | Logging, security, transaction, metric, audit |
| Vấn đề giải quyết | Gom dữ liệu và hành vi liên quan vào class | Tránh lặp cùng một logic kỹ thuật ở nhiều class |
| Rủi ro khi lạm dụng | Class quá lớn hoặc quan hệ kế thừa phức tạp | Luồng chạy khó quan sát vì hành vi được áp dụng gián tiếp qua proxy |

OOP vẫn chịu trách nhiệm chính cho nghiệp vụ. AOP chỉ tách những hành vi xuất hiện ở nhiều mô-đun và không nên được dùng để che giấu logic miền quan trọng.

#### 2.3. Practical Examples

Phương án B yêu cầu ví dụ ngắn bằng `@Aspect`, `@Before` và `@After`, giúp người học thấy rõ quan hệ giữa lý thuyết và code:

- `@Aspect` đánh dấu class chứa concern logging.
- `@Pointcut` chọn các Spring bean có `@Service`.
- `@Before` ghi nhận thời điểm bắt đầu.
- `@After` chạy khi phương thức kết thúc, kể cả kết thúc bằng exception, rồi tính thời gian đã trôi qua.

Ví dụ thực tế cũng làm lộ ra các câu hỏi cần học tiếp như cách proxy hoạt động, self-invocation, logging bất đồng bộ và nguy cơ ghi dữ liệu nhạy cảm.

### 3. Mã nguồn Java ví dụ Aspect ghi log

Dependency cần có trong dự án Spring Boot là `spring-boot-starter-aop`. Ví dụ dưới đây sử dụng Java 17 và SLF4J qua Lombok.

```java
package com.example.logging;

import java.util.ArrayDeque;
import java.util.Deque;
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

@Aspect
@Component
@Slf4j
public class ServiceLoggingAspect {

    private final ThreadLocal<Deque<TimedCall>> callStack =
            ThreadLocal.withInitial(ArrayDeque::new);

    // Chọn mọi phương thức của bean được đánh dấu bằng @Service.
    @Pointcut("@within(org.springframework.stereotype.Service)")
    public void serviceMethods() {
    }

    // Lưu thời điểm bắt đầu riêng cho từng thread và từng lời gọi lồng nhau.
    @Before("serviceMethods()")
    public void logBefore(JoinPoint joinPoint) {
        String method = joinPoint.getSignature().toShortString();
        callStack.get().push(new TimedCall(method, System.nanoTime()));
        log.info("Service started: method={}", method);
    }

    // @After luôn chạy khi method thoát, dù thành công hay ném exception.
    @After("serviceMethods()")
    public void logAfter() {
        Deque<TimedCall> calls = callStack.get();
        TimedCall call = calls.poll();

        if (call == null) {
            return;
        }

        long elapsedNanos = System.nanoTime() - call.startedAtNanos();
        double elapsedMillis = elapsedNanos / 1_000_000.0;

        log.info(
                "Service finished: method={}, durationMs={}",
                call.method(),
                String.format("%.3f", elapsedMillis));

        if (calls.isEmpty()) {
            callStack.remove();
        }
    }

    private record TimedCall(String method, long startedAtNanos) {
    }
}
```

`System.nanoTime()` phù hợp để đo khoảng thời gian đã trôi qua vì không phụ thuộc vào việc đồng hồ hệ thống bị điều chỉnh. `ThreadLocal` ngăn các request chạy đồng thời ghi đè thời điểm bắt đầu của nhau; cấu trúc stack còn xử lý được các lời gọi được AOP chặn lồng nhau trên cùng thread. `callStack.remove()` tránh giữ dữ liệu lâu hơn vòng đời xử lý.

Trong code production, `@Around` với `ProceedingJoinPoint` thường gọn và tự nhiên hơn để đo thời gian vì thời điểm trước và sau nằm trong cùng một advice. Tuy nhiên, ví dụ trên cố ý dùng `@Before` và `@After` để minh họa đúng yêu cầu của phương án B.

### 4. Giới hạn cần hiểu khi áp dụng

- Spring AOP hoạt động qua proxy, nên lời gọi từ bean khác đi qua proxy mới được chặn như mong đợi.
- Một method trong Service gọi method khác của chính đối tượng đó (`self-invocation`) thường không đi lại qua proxy, vì vậy advice có thể không chạy cho lời gọi nội bộ.
- Không nên log toàn bộ argument hoặc kết quả nếu có mật khẩu, token, dữ liệu cá nhân hay thông tin tài chính.
- Logging đồng bộ quá nhiều có thể làm tăng latency; hệ thống lớn cần cấu hình mức log, sampling hoặc appender bất đồng bộ phù hợp.
- Pointcut quá rộng có thể chặn cả method không cần thiết. Nên giới hạn theo annotation hoặc package của dự án.
- Đo thời gian một method trả về `CompletableFuture` chỉ phản ánh thời gian tạo future, không nhất thiết là thời gian công việc bất đồng bộ hoàn tất.

### 5. Lý do loại phương án A

Phương án A không sai, nhưng chưa tối ưu cho việc học một chủ đề nâng cao:

- Không chỉ định vai trò sư phạm hoặc đối tượng người học.
- Chỉ yêu cầu một lời giải thích chung, nên AI có thể quá đơn giản hoặc quá hàn lâm.
- Không yêu cầu ánh xạ từ ẩn dụ sang các thuật ngữ Aspect, JoinPoint, Pointcut và Advice.
- Không có phép so sánh AOP với OOP để làm rõ mục đích và phạm vi sử dụng.
- Có ví dụ thực tế nhưng không quy định cấu trúc, chú thích hoặc các giới hạn cần cảnh báo.

Vì vậy, người học có thể sao chép được code nhưng chưa chắc hiểu tại sao AOP giải quyết cross-cutting concern và khi nào không nên dùng.

### 6. Lý do loại phương án C

Phương án C tập trung gần như hoàn toàn vào sản phẩm triển khai:

- Yêu cầu viết class và cấu hình Maven nhưng không yêu cầu giải thích bản chất AOP.
- Không có level-based explanation hoặc phép ẩn dụ cho người mới.
- Không so sánh AOP với OOP và không giải thích cross-cutting concern.
- Không bắt buộc làm rõ Aspect, JoinPoint, Pointcut và Advice.
- Cụm "ghi log khi chạy ứng dụng" còn mơ hồ: ghi lúc khởi động, trước method, sau method hay khi có exception.
- Người học dễ biết cách thêm dependency và annotation nhưng không hiểu proxy, pointcut hoặc self-invocation.

### 7. Kết luận

Phương án B tạo ra lộ trình học hoàn chỉnh: xây trực giác bằng phép ẩn dụ, chuẩn hóa bằng thuật ngữ chuyên môn, so sánh với OOP rồi củng cố bằng mã nguồn. Phương án A phù hợp cho câu trả lời nhanh nhưng thiếu chiều sâu có cấu trúc; phương án C thiên về sao chép triển khai và chưa giúp người học làm chủ khái niệm.
