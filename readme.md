# Bài 5: Thiết kế quy trình Prompt cho Rate Limiter phân tán

## 1. Ý đồ thiết kế quy trình ba bước

Quy trình được chia thành ba lượt để AI không nhảy thẳng vào code khi các quyết định kiến trúc chưa rõ:

1. Mở rộng không gian giải pháp bằng nhiều thuật toán và so sánh trade-off.
2. Thay đổi giả định từ một máy sang ba máy, từ đó phát hiện giới hạn của local memory và thiết kế Redis tập trung.
3. Chốt yêu cầu đã được kiểm chứng rồi mới sinh mã, đồng thời xử lý tính nguyên tử, HTTP 429, logging và Redis failure.

Việc tách ba lượt còn giúp người dùng phản biện từng tầng. Kết quả của lượt trước trở thành bối cảnh có kiểm soát cho lượt sau thay vì tạo một prompt rất dài nhưng khó xác minh.

## 2. Minh chứng toàn bộ log chat ba lượt

### Lượt chat 1: Multiple Options và Trade-offs

```text
Người dùng:
Hãy đóng vai trò kỹ sư hệ thống Java. Tôi đang thiết kế Rate Limiter cho API Gateway của ứng dụng tài chính SafePay. Mỗi API Key được gửi tối đa 100 request trong 1 phút; request vượt giới hạn phải nhận HTTP 429.

Chưa viết code. Hãy đề xuất ít nhất hai thuật toán, bắt buộc gồm Fixed Window và Token Bucket; có thể bổ sung Sliding Window. Với mỗi thuật toán, hãy:
1. Mô tả trạng thái cần lưu và quy trình quyết định cho phép/từ chối.
2. Lập bảng so sánh độ chính xác tại ranh giới cửa sổ, khả năng cho phép burst, bộ nhớ, độ phức tạp triển khai Java và mức phù hợp với API tài chính.
3. Minh họa tình huống 100 request ở cuối phút và 100 request ở đầu phút kế tiếp.
4. Đề xuất thuật toán cho phiên bản đầu tiên, nêu rõ giả định và nhược điểm còn chấp nhận.

Đầu ra bằng tiếng Việt, ngắn gọn nhưng đủ cơ sở kỹ thuật để lựa chọn.

Trợ lý AI:
Các giả định:
- Giới hạn được áp dụng độc lập theo API Key.
- Quy tắc 100 request/phút là yêu cầu chính; chưa có yêu cầu cho phép tích lũy quota.
- HTTP 429 nên kèm Retry-After để client biết thời điểm thử lại.

So sánh thuật toán:

| Tiêu chí | Fixed Window | Token Bucket | Sliding Window Log/Counter |
|---|---|---|---|
| Trạng thái | Khóa theo apiKey + số thứ tự phút, biến đếm và TTL | Số token còn lại, thời điểm refill gần nhất | Timestamp từng request hoặc các bucket thời gian nhỏ |
| Quyết định | Tăng count; cho phép khi count <= 100 | Nạp token theo thời gian; lấy 1 token nếu còn | Đếm request trong đúng 60 giây gần nhất |
| Ranh giới cửa sổ | Có thể lọt burst gấp đôi quanh ranh giới | Mượt hơn, giới hạn theo tốc độ refill và sức chứa bucket | Chính xác nhất theo cửa sổ trượt |
| Burst | Có, đặc biệt tại ranh giới | Có kiểm soát theo bucket capacity | Hạn chế theo đúng 60 giây |
| Bộ nhớ | O(1) cho mỗi key/cửa sổ | O(1) cho mỗi key | O(n) với log hoặc O(k) với counter chia nhỏ |
| Độ phức tạp Java | Thấp | Trung bình | Trung bình đến cao |
| Phù hợp | MVP, quota đơn giản | API cần lưu lượng mượt và burst có kiểm soát | Endpoint nhạy cảm cần độ chính xác cao |

Fixed Window:
- Tạo windowId = epochSecond / 60.
- Tăng bộ đếm của apiKey:windowId.
- Nếu giá trị sau khi tăng không quá 100 thì cho phép; ngược lại trả 429.
- Đặt TTL để khóa cũ tự xóa.

Token Bucket:
- Mỗi key có capacity = 100, số token hiện có và thời điểm cập nhật.
- Token được nạp theo tốc độ 100/60 token mỗi giây, không vượt capacity.
- Mỗi request tiêu thụ một token. Hết token thì trả 429.

Kịch bản ranh giới:
Nếu client gửi 100 request từ giây 59,0 đến 59,9 và thêm 100 request từ giây 60,0 đến 60,9, Fixed Window có thể cho phép cả 200 request trong khoảng gần 2 giây vì chúng thuộc hai phút khác nhau. Token Bucket dung lượng 100 không thể lập tức có lại 100 token ở giây 60; token chỉ được nạp dần theo tốc độ quy định. Sliding Window sẽ thấy gần 200 request trong 60 giây gần nhất và từ chối phần vượt giới hạn.

Đề xuất:
Với phiên bản đầu tiên, Fixed Window dễ triển khai, dễ kiểm tra và bám sát câu chữ 100 request trong một phút. Phải ghi nhận nhược điểm burst tại ranh giới. Với endpoint chuyển tiền hoặc đăng nhập có rủi ro cao, nên dùng Token Bucket hoặc Sliding Window. Khi chuyển sang nhiều máy chủ, mọi thao tác đọc-tăng-đặt TTL phải thực hiện nguyên tử trên một kho trạng thái dùng chung.
```

### Lượt chat 2: What-if Distributed Scenario

```text
Người dùng:
Tiếp tục thiết kế trên với kịch bản mới: SafePay chạy trên cụm 3 máy chủ sau load balancer. Nếu mỗi máy lưu count trong local memory, cùng một API Key có thể được định tuyến luân phiên và thực tế gửi đến 300 request/phút. Khi máy khởi động lại, bộ đếm cũng mất.

Hãy phân tích và đề xuất thiết kế dùng Redis làm kho tập trung cho Fixed Window. Yêu cầu:
1. Mô tả key, value, TTL và luồng xử lý cho mỗi request.
2. Giải thích race condition nếu gọi INCR và EXPIRE rời rạc; đề xuất Lua script nguyên tử.
3. Nêu cách hoạt động khi Redis Cluster, khi key hết hạn và khi request đến đúng ranh giới phút.
4. Phân tích ưu, nhược điểm, điểm lỗi đơn, độ trễ và khả năng mở rộng.
5. Đề xuất chiến lược khi Redis tạm thời không khả dụng: fail-open, fail-closed hoặc local fallback; so sánh rủi ro trong ứng dụng tài chính.

Chưa viết mã Java. Trả lời bằng tiếng Việt và kết thúc bằng một thiết kế được lựa chọn làm đầu vào cho bước sinh code.

Trợ lý AI:
Vấn đề của local memory:
Ba bộ đếm không chia sẻ trạng thái nên giới hạn thực tế có thể gấp ba. Việc restart, autoscaling hoặc thay đổi tuyến request tiếp tục làm sai lệch quota. Redis tạo một nguồn trạng thái chung để mọi instance nhìn thấy cùng giá trị.

Mô hình dữ liệu Fixed Window:
- windowId = floor(epochSecond / 60).
- Redis key = safepay:rate-limit:{hashApiKey}:windowId.
- Value = số request đã nhận trong cửa sổ.
- TTL = 120 giây. Key đã chứa windowId nên cửa sổ mới luôn dùng key mới; TTL chỉ dùng để dọn key cũ.
- Không đưa API Key thô vào key Redis. Dùng SHA-256 để giảm lộ dữ liệu trong log và công cụ vận hành.

Luồng xử lý:
1. Gateway băm API Key và tính windowId bằng thời gian UTC.
2. Gọi một Lua script với key của cửa sổ.
3. Script INCR. Nếu kết quả bằng 1, script đặt EXPIRE 120 giây.
4. Script trả count. Count <= 100 thì cho qua; count > 100 thì trả HTTP 429 và Retry-After bằng số giây đến phút tiếp theo.

Lua script:

local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[1]))
end
return current

INCR và EXPIRE rời rạc có một khoảng lỗi: tiến trình có thể dừng sau INCR đầu tiên nhưng trước EXPIRE, để lại key không hết hạn. Lua script được Redis thực thi nguyên tử, không có client khác xen giữa hai lệnh. Script cũng trả count từ chính thao tác tăng nên không có read-modify-write race condition.

Redis Cluster:
Mỗi script chỉ thao tác một key nên tương thích Redis Cluster. Cặp ngoặc nhọn trong key có thể tạo hash tag, nhưng không nên dùng cùng một hash tag cố định cho mọi API Key vì sẽ dồn tải vào một shard. Dùng hash của API Key làm hash tag để các cửa sổ của cùng key có vị trí ổn định và vẫn phân tán giữa các shard.

Hết hạn và ranh giới:
TTL không quyết định ranh giới logic; windowId quyết định. Request ở epoch 59,999 giây thuộc key cũ và request ở 60,000 giây thuộc key mới. Vì vậy không phụ thuộc việc Redis xóa key cũ đúng mili giây. Nhược điểm burst ở ranh giới của Fixed Window vẫn tồn tại.

Trade-off hạ tầng:
- Ưu điểm: một quota nhất quán cho cả cụm, thao tác O(1), Redis INCR nhanh, TTL tự dọn trạng thái, dễ scale theo hash API Key.
- Nhược điểm: thêm network hop và phụ thuộc Redis. Redis quá tải làm tăng độ trễ toàn Gateway.
- Redis đơn lẻ là điểm lỗi đơn. Production nên dùng replication, Sentinel hoặc managed Redis; Redis Cluster khi cần phân mảnh.
- Cần timeout ngắn, connection pool, metrics cho latency/error và cảnh báo khi tỷ lệ fallback tăng.

So sánh lỗi Redis:
- Fail-open: giữ tính sẵn sàng nhưng kẻ tấn công có thể gửi không giới hạn, không phù hợp khi đang bị DDoS.
- Fail-closed: bảo vệ mạnh nhất nhưng mọi người dùng hợp lệ đều bị từ chối khi Redis lỗi; có thể gây outage toàn hệ thống.
- Local fallback: mỗi máy dùng quota bảo thủ, ví dụ 30 request/phút với cụm 3 máy. Hệ thống còn phục vụ và tổng lý thuyết khoảng 90 nếu request phân bố qua cả ba máy. Tuy nhiên không thể bảo đảm quota toàn cục, state mất khi restart và phân bố tải không đều có thể từ chối sớm.

Thiết kế được chọn:
Dùng Redis Fixed Window với Lua script nguyên tử, giới hạn 100/phút và TTL 120 giây. Redis có replication/cluster, timeout ngắn và giám sát. Khi Redis lỗi, dùng local fallback 30/phút trên mỗi instance, ghi log và tăng metric cảnh báo. Với endpoint cực kỳ nhạy cảm như tạo giao dịch giá trị lớn, cấu hình riêng fail-closed. Quyết định fallback phải được tài liệu hóa vì local fallback không thể cam kết giới hạn chính xác toàn cụm.
```

### Lượt chat 3: Code Generation với phân tích theo bước

```text
Người dùng:
Hãy đóng vai trò Senior Java Developer và sinh mã cho thiết kế đã chốt ở hai lượt trước.

Bối cảnh:
- Java 17, Spring Boot 3, Spring Data Redis.
- SafePay có 3 instance.
- Fixed Window: tối đa 100 request/API Key/phút.
- Redis key chứa SHA-256 của API Key và epoch minute; TTL 120 giây.
- INCR + EXPIRE phải nguyên tử bằng Lua script.
- Vượt giới hạn trả HTTP 429 và header Retry-After.
- Logging dùng Lombok @Slf4j, tuyệt đối không log API Key thô.

Hãy làm theo quy trình:
1. Tóm tắt từng bước xử lý và các ranh giới lỗi trước khi viết code.
2. Sinh class DistributedRateLimiterService thực thi Lua script bằng StringRedisTemplate.
3. Sinh OncePerRequestFilter đọc header X-API-Key và trả JSON 429 khi bị chặn.
4. Khi Redis ném DataAccessException hoặc trả null, fallback sang LocalFallbackRateLimiter giới hạn 30 request/phút/instance. Fallback phải thread-safe và tự dọn trạng thái cũ.
5. Trả về thông tin allowed, remaining và source để có thể quan sát Redis hay fallback.
6. Cung cấp dependency Maven và cấu hình Redis tối thiểu.
7. Nêu giới hạn của fallback và các kiểm thử quan trọng.

Không dùng thao tác GET rồi SET tách rời. Không nuốt exception mà không log. Mã phải có đủ import và dùng tiếng Việt cho phần giải thích.

Trợ lý AI:
Phân tích theo bước:
1. Filter xác thực sự tồn tại của X-API-Key nhưng không ghi khóa thô vào log.
2. Service băm API Key bằng SHA-256, tính epoch minute và tạo một Redis key riêng cho cửa sổ.
3. Lua script tăng count và chỉ đặt TTL ở lần tăng đầu tiên. Redis thực thi cả script nguyên tử.
4. count <= 100 được phép. Nếu vượt, filter trả 429 và Retry-After đến cửa sổ kế tiếp.
5. Redis timeout/lỗi DataAccessException hoặc kết quả null kích hoạt local limiter 30/phút. Một lỗi ở Redis không làm request bỏ qua mọi giới hạn.
6. Local limiter bảo vệ từng JVM nhưng không có tính nhất quán toàn cụm. Log và metric phải giúp đội vận hành phát hiện ngay chế độ suy giảm.

pom.xml:

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>

application.yml:

spring:
  data:
    redis:
      host: localhost
      port: 6379
      connect-timeout: 500ms
      timeout: 500ms

RateLimitDecision.java:

package com.safepay.gateway.ratelimit;

public record RateLimitDecision(
        boolean allowed,
        long remaining,
        String source) {
}

LocalFallbackRateLimiter.java:

package com.safepay.gateway.ratelimit;

import lombok.extern.slf4j.Slf4j;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.time.Clock;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;

@Component
@Slf4j
public class LocalFallbackRateLimiter {
    private static final int LOCAL_LIMIT = 30;
    private final ConcurrentMap<String, WindowCounter> counters =
            new ConcurrentHashMap<>();
    private final Clock clock = Clock.systemUTC();

    public RateLimitDecision tryAcquire(String hashedApiKey) {
        long currentWindow = currentWindow();
        WindowCounter counter = counters.computeIfAbsent(
                hashedApiKey,
                ignored -> new WindowCounter(currentWindow));

        synchronized (counter) {
            if (counter.windowId != currentWindow) {
                counter.windowId = currentWindow;
                counter.count = 0;
            }
            counter.count++;
            long remaining = Math.max(0, LOCAL_LIMIT - counter.count);
            return new RateLimitDecision(
                    counter.count <= LOCAL_LIMIT,
                    remaining,
                    "LOCAL_FALLBACK");
        }
    }

    @Scheduled(fixedDelay = 60_000L)
    public void removeExpiredCounters() {
        long oldestAcceptedWindow = currentWindow() - 1;
        int sizeBefore = counters.size();
        counters.entrySet().removeIf(entry -> {
            WindowCounter counter = entry.getValue();
            synchronized (counter) {
                return counter.windowId < oldestAcceptedWindow;
            }
        });
        int removed = sizeBefore - counters.size();
        if (removed > 0) {
            log.debug("Đã xóa {} bộ đếm rate limit cục bộ hết hạn", removed);
        }
    }

    private long currentWindow() {
        return clock.instant().getEpochSecond() / 60;
    }

    private static final class WindowCounter {
        private long windowId;
        private int count;

        private WindowCounter(long windowId) {
            this.windowId = windowId;
        }
    }
}

DistributedRateLimiterService.java:

package com.safepay.gateway.ratelimit;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DataAccessException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Service;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.time.Clock;
import java.util.HexFormat;
import java.util.List;

@Service
@RequiredArgsConstructor
@Slf4j
public class DistributedRateLimiterService {
    private static final int GLOBAL_LIMIT = 100;
    private static final String KEY_TTL_SECONDS = "120";
    private static final DefaultRedisScript<Long> INCREMENT_SCRIPT =
            new DefaultRedisScript<>("""
                    local current = redis.call('INCR', KEYS[1])
                    if current == 1 then
                        redis.call('EXPIRE', KEYS[1], tonumber(ARGV[1]))
                    end
                    return current
                    """, Long.class);

    private final StringRedisTemplate redisTemplate;
    private final LocalFallbackRateLimiter fallbackRateLimiter;
    private final Clock clock = Clock.systemUTC();

    public RateLimitDecision tryAcquire(String apiKey) {
        String hashedApiKey = sha256(apiKey);
        long windowId = clock.instant().getEpochSecond() / 60;
        String redisKey = "safepay:rate-limit:{" + hashedApiKey + "}:" + windowId;

        try {
            Long count = redisTemplate.execute(
                    INCREMENT_SCRIPT,
                    List.of(redisKey),
                    KEY_TTL_SECONDS);

            if (count == null) {
                log.error("Redis trả về null khi thực thi rate limiter; chuyển sang fallback");
                return fallbackRateLimiter.tryAcquire(hashedApiKey);
            }

            boolean allowed = count <= GLOBAL_LIMIT;
            long remaining = Math.max(0, GLOBAL_LIMIT - count);
            if (!allowed) {
                log.warn("API Key hash={} đã vượt giới hạn Redis", shortHash(hashedApiKey));
            }
            return new RateLimitDecision(allowed, remaining, "REDIS");
        } catch (DataAccessException exception) {
            log.error(
                    "Không truy cập được Redis; dùng local fallback cho API Key hash={}",
                    shortHash(hashedApiKey),
                    exception);
            return fallbackRateLimiter.tryAcquire(hashedApiKey);
        }
    }

    private String sha256(String value) {
        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
            byte[] bytes = digest.digest(value.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(bytes);
        } catch (NoSuchAlgorithmException exception) {
            throw new IllegalStateException("JVM không hỗ trợ SHA-256", exception);
        }
    }

    private String shortHash(String hash) {
        return hash.substring(0, 12);
    }
}

ApiRateLimitFilter.java:

package com.safepay.gateway.ratelimit;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.time.Instant;

@Component
@RequiredArgsConstructor
@Slf4j
public class ApiRateLimitFilter extends OncePerRequestFilter {
    private static final String API_KEY_HEADER = "X-API-Key";
    private final DistributedRateLimiterService rateLimiterService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        String apiKey = request.getHeader(API_KEY_HEADER);

        if (apiKey == null || apiKey.isBlank()) {
            writeJsonError(
                    response,
                    HttpStatus.UNAUTHORIZED.value(),
                    "Thiếu X-API-Key");
            return;
        }

        RateLimitDecision decision = rateLimiterService.tryAcquire(apiKey);
        response.setHeader("X-RateLimit-Remaining", String.valueOf(decision.remaining()));
        response.setHeader("X-RateLimit-Source", decision.source());

        if (!decision.allowed()) {
            long retryAfterSeconds = 60 - (Instant.now().getEpochSecond() % 60);
            response.setHeader(HttpHeaders.RETRY_AFTER, String.valueOf(retryAfterSeconds));
            log.warn(
                    "Từ chối request do vượt rate limit, path={}, source={}",
                    request.getRequestURI(),
                    decision.source());
            writeJsonError(
                    response,
                    HttpStatus.TOO_MANY_REQUESTS.value(),
                    "Vượt quá giới hạn tần suất truy cập");
            return;
        }

        filterChain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return request.getRequestURI().equals("/actuator/health");
    }

    private void writeJsonError(
            HttpServletResponse response,
            int status,
            String message) throws IOException {
        response.setStatus(status);
        response.setCharacterEncoding(StandardCharsets.UTF_8.name());
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write(
                "{\"status\":" + status + ",\"message\":\"" + message + "\"}");
    }
}

SchedulingConfig.java:

package com.safepay.gateway.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableScheduling;

@Configuration
@EnableScheduling
public class SchedulingConfig {
}

Giới hạn và kiểm thử:
- Local fallback không bảo đảm chính xác 100 request toàn cụm. Ba instance với quota 30 tạo mức bảo thủ khoảng 90 khi tải phân bố đều, nhưng restart hoặc phân bố không đều vẫn làm kết quả khác Redis.
- Với endpoint tài chính nhạy cảm, nên có cấu hình fail-closed riêng thay vì luôn fallback.
- Cần metric đếm số lần REDIS và LOCAL_FALLBACK, Redis latency, số response 429 và số key cục bộ.
- Unit test Lua: request 1 được phép, request 100 được phép, request 101 bị chặn và TTL tồn tại.
- Concurrency test: nhiều thread cùng một API Key không được vượt 100 trên Redis.
- Boundary test: request ở hai phía ranh giới phút dùng hai key khác nhau.
- Failure test: Redis ném DataAccessException hoặc trả null thì local limiter được gọi; request thứ 31 trên một instance nhận 429.
- Filter test: thiếu API Key nhận 401; vượt quota nhận 429 kèm Retry-After; API Key thô không xuất hiện trong log.
- Integration test nên dùng Testcontainers Redis thay vì chỉ mock StringRedisTemplate để kiểm tra script thật.
```

## 3. Kết luận

Ba lượt chat thể hiện sự tiến hóa có chủ đích: lựa chọn thuật toán, kiểm tra lại dưới giả định phân tán rồi sinh mã theo thiết kế đã chốt. Giải pháp cuối dùng Redis và Lua để bảo đảm thao tác đếm nguyên tử trên toàn cụm; local fallback chỉ là chế độ suy giảm có giới hạn, không được xem là thay thế tương đương cho quota phân tán.
