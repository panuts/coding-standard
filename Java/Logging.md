# Java Logging

---

## Stack

- **SLF4J** — logging facade (API).
- **Logback** — default implementation (via Spring Boot).
- **Logstash Logback Encoder** — JSON output for production.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

---

## Logger Declaration

```java
// Use Lombok @Slf4j (preferred)
@Slf4j
@Service
public class OrderService { ... }

// Or declare manually
private static final Logger log = LoggerFactory.getLogger(OrderService.class);
```

---

## Logback Configuration

### Production (JSON)

```xml
<!-- logback-spring.xml -->
<configuration>
    <springProfile name="!local">
        <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <fieldNames>
                    <timestamp>timestamp</timestamp>
                    <message>message</message>
                    <logger>logger</logger>
                    <thread>thread</thread>
                    <levelValue>[ignore]</levelValue>
                </fieldNames>
                <customFields>{"service":"order-service","environment":"${spring.profiles.active}"}</customFields>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="JSON"/>
        </root>
    </springProfile>

    <springProfile name="local">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>
</configuration>
```

---

## MDC — Mapped Diagnostic Context

Use MDC to attach correlation fields to every log line automatically.

```java
// Servlet filter / Spring interceptor — set MDC at request boundary
public class MdcFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String requestId = Optional.ofNullable(httpRequest.getHeader("X-Request-ID"))
                .orElse(UUID.randomUUID().toString());
        String traceId = Optional.ofNullable(httpRequest.getHeader("traceparent"))
                .orElse("");
        try {
            MDC.put("requestId", requestId);
            MDC.put("traceId", traceId);
            MDC.put("userId", resolveUserId(httpRequest));
            chain.doFilter(request, response);
        } finally {
            MDC.clear();  // CRITICAL — clears MDC for thread pool reuse
        }
    }
}
```

```xml
<!-- Include MDC fields in logback pattern -->
<encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <includeMdcKeyName>requestId</includeMdcKeyName>
    <includeMdcKeyName>traceId</includeMdcKeyName>
    <includeMdcKeyName>userId</includeMdcKeyName>
</encoder>
```

---

## Logging Usage

### Use Parameterized Messages

```java
// Good — lazy evaluation, no string concat when log level disabled
log.info("Order placed: orderId={}, customerId={}", order.getId(), order.getCustomerId());

// Bad — always evaluates toString even if INFO is disabled
log.info("Order placed: " + order.getId() + " for " + order.getCustomerId());
```

### Log Levels in Practice

```java
// ERROR — unexpected, needs attention
log.error("Failed to save order: orderId={}", orderId, exception);

// WARN — degraded but recovered
log.warn("Payment retry attempt {}/{}: orderId={}", attempt, maxAttempts, orderId);

// INFO — lifecycle events
log.info("Order placed successfully: orderId={}, total={}", orderId, total);

// DEBUG — developer diagnostics (never in production)
log.debug("Cache miss for key={}", cacheKey);
```

### Structured Fields with Logstash Markers

```java
import static net.logstash.logback.argument.StructuredArguments.*;

// Add structured fields alongside the message
log.info("Order placed",
    keyValue("orderId", order.getId()),
    keyValue("customerId", order.getCustomerId()),
    keyValue("total", order.getTotal()),
    keyValue("durationMs", stopwatch.elapsed(TimeUnit.MILLISECONDS))
);
```

---

## Request / Response Logging

Use a filter/interceptor — keep business logic clean.

```java
@Component
@Slf4j
public class RequestLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {
        long start = System.currentTimeMillis();
        try {
            filterChain.doFilter(request, response);
        } finally {
            log.info("HTTP {} {} → {} ({}ms)",
                request.getMethod(),
                request.getRequestURI(),
                response.getStatus(),
                System.currentTimeMillis() - start);
        }
    }
}
```

---

## What NOT to Log

```java
// NEVER log credentials
log.debug("Authenticating user={}, password={}", username, password);  // NO

// NEVER log tokens or secrets
log.info("Using API key: {}", apiKey);  // NO

// NEVER log PII without masking
log.info("Customer email: {}", customer.getEmail());  // NO — mask it
log.info("Customer email: {}", mask(customer.getEmail()));  // OK
```

---

## Related
- [[../Common/Logging-Standard|Logging Standard]]
- [[Exception-Handling|Exception Handling]]
