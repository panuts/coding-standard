# Java Testing

---

## Stack

| Layer | Libraries |
|-------|-----------|
| Unit testing framework | JUnit 5 (`junit-jupiter`) |
| Assertions | AssertJ |
| Mocking | Mockito |
| Spring integration tests | `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest` |
| Test containers | Testcontainers |
| Contract testing | Pact JVM |

```xml
<!-- Spring Boot includes these via spring-boot-starter-test -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
```

---

## Unit Tests

### Structure — Arrange / Act / Assert

```java
@ExtendWith(MockitoExtension.class)
class PlaceOrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private CustomerNotifier notifier;

    @InjectMocks
    private PlaceOrderService placeOrderService;

    @Test
    void shouldPlaceOrderSuccessfully() {
        // Arrange
        var command = new PlaceOrderCommand("customer-1", List.of(
            new OrderItemCommand("product-1", 2, new BigDecimal("49.99"))
        ));
        var savedOrder = Order.builder().id("ord-123").status(OrderStatus.PENDING).build();
        when(orderRepository.save(any(Order.class))).thenReturn(savedOrder);

        // Act
        var result = placeOrderService.execute(command);

        // Assert
        assertThat(result.getOrderId()).isEqualTo("ord-123");
        assertThat(result.getStatus()).isEqualTo(OrderStatus.PENDING);
        verify(notifier).notifyOrderPlaced("customer-1", "ord-123");
    }

    @Test
    void shouldThrowExceptionWhenItemListIsEmpty() {
        var command = new PlaceOrderCommand("customer-1", List.of());

        assertThatThrownBy(() -> placeOrderService.execute(command))
            .isInstanceOf(InvalidOrderException.class)
            .hasMessageContaining("Order must have at least one item");
    }
}
```

### Parameterized Tests

```java
@ParameterizedTest(name = "{0}")
@MethodSource("discountScenarios")
void shouldApplyCorrectDiscount(String scenario, CustomerTier tier, BigDecimal price, BigDecimal expected) {
    var result = pricingService.applyDiscount(price, tier);
    assertThat(result).isEqualByComparingTo(expected);
}

static Stream<Arguments> discountScenarios() {
    return Stream.of(
        arguments("standard customer — no discount", CustomerTier.STANDARD, new BigDecimal("100"), new BigDecimal("100")),
        arguments("premium customer — 10% discount",  CustomerTier.PREMIUM,  new BigDecimal("100"), new BigDecimal("90")),
        arguments("VIP customer — 20% discount",      CustomerTier.VIP,      new BigDecimal("100"), new BigDecimal("80"))
    );
}
```

---

## Spring Test Slices

Use the narrowest slice that covers your test — don't spin up the full context unless needed.

### `@WebMvcTest` — HTTP Layer Only

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private PlaceOrderUseCase placeOrderUseCase;

    @Test
    void shouldReturn201WhenOrderIsPlaced() throws Exception {
        var result = new OrderResult("ord-123", OrderStatus.PENDING);
        when(placeOrderUseCase.execute(any())).thenReturn(result);

        mockMvc.perform(post("/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {
                      "customerId": "cust-1",
                      "items": [{ "productId": "prod-1", "quantity": 2 }]
                    }
                    """))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.data.orderId").value("ord-123"))
            .andExpect(jsonPath("$.data.status").value("PENDING"));
    }

    @Test
    void shouldReturn400WhenItemsAreEmpty() throws Exception {
        mockMvc.perform(post("/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""{ "customerId": "cust-1", "items": [] }"""))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.error.code").value("VALIDATION_ERROR"));
    }
}
```

### `@DataJpaTest` — Repository Layer

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class OrderJpaRepositoryTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16")
        .withDatabaseName("testdb");

    @DynamicPropertySource
    static void postgresProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private OrderJpaRepository orderJpaRepository;

    @Test
    void shouldFindOrderByPublicId() {
        var entity = OrderJpaEntity.builder().publicId("public-1").status("PENDING").build();
        orderJpaRepository.save(entity);

        var found = orderJpaRepository.findByPublicId("public-1");
        assertThat(found).isPresent();
        assertThat(found.get().getStatus()).isEqualTo("PENDING");
    }
}
```

### `@SpringBootTest` — Full Integration

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class OrderIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void shouldPlaceOrderEndToEnd() {
        var request = new PlaceOrderRequest("cust-1", List.of(new OrderItemRequest("prod-1", 2)));
        var response = restTemplate.postForEntity("/v1/orders", request, Map.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
    }
}
```

---

## Mockito Best Practices

```java
// Verify only what matters — don't verify every interaction
verify(notifier).notifyOrderPlaced(anyString(), eq("ord-123"));

// Use ArgumentCaptor to inspect what was passed
var captor = ArgumentCaptor.forClass(Order.class);
verify(orderRepository).save(captor.capture());
assertThat(captor.getValue().getStatus()).isEqualTo(OrderStatus.PENDING);

// Use lenient() for stubs not relevant to the test
lenient().when(clock.now()).thenReturn(Instant.parse("2024-01-01T00:00:00Z"));

// Avoid @InjectMocks with field injection — prefer constructor injection
```

---

## Test Data Builders

```java
// Avoid duplicating complex object creation across tests
public class OrderTestBuilder {
    private String id = "ord-test";
    private String customerId = "cust-test";
    private OrderStatus status = OrderStatus.PENDING;
    private List<OrderItem> items = List.of(OrderItemTestBuilder.defaults().build());

    public static OrderTestBuilder defaults() { return new OrderTestBuilder(); }
    public OrderTestBuilder withStatus(OrderStatus status) { this.status = status; return this; }
    public OrderTestBuilder withCustomerId(String customerId) { this.customerId = customerId; return this; }
    public Order build() { return new Order(id, customerId, items, status); }
}

// Usage
Order order = OrderTestBuilder.defaults().withStatus(OrderStatus.SHIPPED).build();
```

---

## Related
- [[../Common/Testing-Standard|Testing Standard]]
- [[Exception-Handling|Exception Handling]]
- [[Logging|Java Logging]]
