---
name: hexagonal-testing
description: Comprehensive testing guide for Hexagonal Architecture (Ports & Adapters) in Spring Boot projects. Use when writing or modifying test code for hexagonal architecture services including unit tests, integration tests, REST Docs tests, or any testing task. Applies to testing controllers, services, adapters, domain models, and infrastructure components with proper test structure and patterns.
---

# Hexagonal Architecture Testing Guide

## Test Strategy

### Test Pyramid

```
           /\  
          /  \  E2E Tests (Few)  
         /____\  
        /      \  
       / Integ- \ Integration Tests (Moderate)  
      /  ration  \  
     /____________\  
    /              \  
   /  Unit Tests    \ Unit Tests (Many)  
  /__________________\  
```

### Layer Testing Strategy

| Layer | Test Type | Dependencies | Purpose |
|-------|-----------|--------------|---------|
| **Domain** | Unit Test | Pure Java | Business logic validation |
| **Application (Service)** | Unit Test | Fake implementations | UseCase flow validation |
| **Adapter (In)** | Unit/Integration | Mock/Real | Input validation & conversion |
| **Adapter (Out)** | Integration Test | Real infrastructure | External integration validation |
| **Infrastructure** | Unit Test | Mock/Real | Technical feature validation |

## Test Directory Structure

**Critical Rule**: Test files must be in the **same package** as the source code they test.

```
src/test/java/com/{service}/
├── IntegrationTestSupport.java       # Root: Integration test base
├── RestDocsSupport.java              # Root: REST Docs base
├── ControllerTestSupport.java        # Root: Controller test base (optional)
├── fakeClass/                        # Root: Fake implementations
│   ├── Fake{Port}Implementation.java
│   └── Dummy{Port}Implementation.java
├── adapter/                          # Same structure as src/main/java
│   ├── in/controller/{feature}/
│   │   └── {Feature}DocsTest.java
│   └── out/persistence/jpa/
│       ├── {Entity}StorageAdapterTest.java
│       └── {Entity}MapperTest.java
├── application/service/{feature}/
│   └── {Feature}ServiceTest.java
├── domain/model/
│   └── {Entity}Test.java
└── infrastructure/
    └── util/{Util}Test.java
```

## Test Support Classes

### IntegrationTestSupport

Base class for integration tests with full Spring Context:

```java
@SpringBootTest
@ActiveProfiles("test")
@ExtendWith(OutputCaptureExtension.class)
@Import({EmbeddedRedisConfig.class, TestContainersConfig.class})
public abstract class IntegrationTestSupport {
    
    @MockBean
    protected CircuitBreakerRegistry circuitBreakerRegistry;
    
    @BeforeEach
    void setUp() {
        // Setup logic
    }
}
```

### RestDocsSupport

Base class for REST API documentation tests:

```java
@WebMvcTest
@ActiveProfiles("test")
@AutoConfigureRestDocs
@Import({RestDocsConfig.class})
public abstract class RestDocsSupport {
    
    @Autowired
    protected MockMvc mockMvc;
    
    @Autowired
    protected ObjectMapper objectMapper;
}
```

## Testing Patterns by Layer

### 1. Domain Model Tests

Pure unit tests with no dependencies:

```java
class OrderTest {
    
    @Test
    void create_ValidCommand_Success() {
        // given
        RegisterOrderCommand command = RegisterOrderCommand.builder()
            .productId(1L)
            .quantity(2)
            .customerId(100L)
            .build();
        Product product = Product.builder().id(1L).price(10000).build();
        
        // when
        Order order = Order.create(command, product);
        
        // then
        assert order.getStatus() == OrderStatus.PENDING;
        assert order.getProducts().size() == 1;
    }
    
    @Test
    void cancel_PendingOrder_Success() {
        // given
        Order order = Order.builder().status(OrderStatus.PENDING).build();
        
        // when
        order.cancel();
        
        // then
        assert order.getStatus() == OrderStatus.CANCELLED;
    }
    
    @Test
    void cancel_CompletedOrder_ThrowsException() {
        // given
        Order order = Order.builder().status(OrderStatus.COMPLETED).build();
        
        // when & then
        assertThrows(InvalidOrderStateException.class, () -> order.cancel());
    }
}
```

### 2. Service Tests (with Fake Ports)

Test business logic with fake implementations:

```java
class RegisterOrderServiceTest {
    
    private RegisterOrderService service;
    private FakeOrderStoragePort storagePort;
    private FakeProductClientPort productClient;
    private DummyMessageProducerPort producer;
    
    @BeforeEach
    void setUp() {
        storagePort = new FakeOrderStoragePort();
        productClient = new FakeProductClientPort();
        producer = new DummyMessageProducerPort();
        service = new RegisterOrderService(storagePort, productClient, producer);
    }
    
    @Test
    void register_ValidCommand_Success() {
        // given
        Product product = Product.builder().id(1L).price(10000).stock(100).build();
        productClient.addProduct(product);
        
        RegisterOrderCommand command = RegisterOrderCommand.builder()
            .productId(1L)
            .quantity(2)
            .customerId(100L)
            .build();
        
        // when
        RegisterOrderServiceResponse response = service.register(command);
        
        // then
        assert response.orderId() != null;
        assert response.status().equals("PENDING");
        assert storagePort.count() == 1;
    }
    
    @Test
    void register_ProductNotFound_ThrowsException() {
        // given
        RegisterOrderCommand command = RegisterOrderCommand.builder()
            .productId(999L)
            .quantity(2)
            .build();
        
        // when & then
        assertThrows(ProductNotFoundException.class, () -> service.register(command));
    }
}
```

### 3. Controller Tests (REST Docs)

Test API endpoints with documentation generation:

```java
@WebMvcTest(RegisterOrderController.class)
class RegisterOrderDocsTest extends RestDocsSupport {
    
    @MockBean
    private RegisterOrderUseCase useCase;
    
    @Test
    void success() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 2);
        RegisterOrderServiceResponse serviceResponse = 
            new RegisterOrderServiceResponse(100L, "PENDING");
        
        given(useCase.register(any())).willReturn(serviceResponse);
        
        // when & then
        performAndDocument(
            post("/orders")
                .contentType(APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)),
            "register-order-success",
            "Register a new order",
            requestFields(
                fieldWithPath("productId").type(NUMBER).description("Product ID"),
                fieldWithPath("quantity").type(NUMBER).description("Order quantity")
            ),
            responseFields(
                fieldWithPath("orderId").type(NUMBER).description("Created order ID"),
                fieldWithPath("status").type(STRING).description("Order status")
            )
        );
    }
    
    @Test
    void error_missingRequiredField() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(null, 2);
        
        // when & then
        performErrorDocument(
            post("/orders")
                .contentType(APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)),
            "register-order-error-validation",
            "Validation error when required field is missing"
        );
    }
    
    @Test
    void error_productNotFound() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(999L, 2);
        given(useCase.register(any()))
            .willThrow(new ProductNotFoundException(999L));
        
        // when & then
        performErrorDocument(
            post("/orders")
                .contentType(APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)),
            "register-order-error-not-found",
            "Error when product is not found"
        );
    }
    
    private void performAndDocument(MockHttpServletRequestBuilder request,
                                    String identifier,
                                    String description,
                                    FieldDescriptor[] requestFields,
                                    FieldDescriptor[] responseFields) throws Exception {
        mockMvc.perform(request)
            .andExpect(status().isOk())
            .andDo(document(identifier,
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary(description)
                    .requestFields(requestFields)
                    .responseFields(responseFields)
                    .build()
                )
            ));
    }
    
    private void performErrorDocument(MockHttpServletRequestBuilder request,
                                     String identifier,
                                     String description) throws Exception {
        mockMvc.perform(request)
            .andExpect(status().is4xxClientError())
            .andDo(document(identifier,
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary(description)
                    .build()
                )
            ));
    }
}
```

### 4. Persistence Adapter Tests

Integration tests with real database:

```java
class OrderStorageAdapterTest extends IntegrationTestSupport {
    
    @Autowired
    private OrderStorageAdapter adapter;
    
    @Autowired
    private OrderRepository repository;
    
    @AfterEach
    void tearDown() {
        repository.deleteAll();
    }
    
    @Test
    void save_ValidOrder_Success() {
        // given
        Order order = Order.builder()
            .status(OrderStatus.PENDING)
            .createdAt(LocalDateTime.now())
            .build();
        
        // when
        Order saved = adapter.save(order);
        
        // then
        assert saved.getId() != null;
        assert repository.count() == 1;
    }
    
    @Test
    void findById_ExistingId_ReturnsOrder() {
        // given
        OrderJpaEntity entity = OrderJpaEntity.builder()
            .status(OrderStatus.PENDING)
            .build();
        OrderJpaEntity saved = repository.save(entity);
        
        // when
        Optional<Order> result = adapter.findById(saved.getId());
        
        // then
        assert result.isPresent();
        assert result.get().getId().equals(saved.getId());
    }
}
```

## Fake Implementations

Create fake implementations for output ports:

```java
public class FakeOrderStoragePort implements OrderStoragePort {
    
    private final Map<Long, Order> storage = new HashMap<>();
    private Long idSequence = 1L;
    
    @Override
    public Order save(Order order) {
        if (order.getId() == null) {
            Order newOrder = Order.builder()
                .id(idSequence++)
                .status(order.getStatus())
                .products(order.getProducts())
                .createdAt(order.getCreatedAt())
                .build();
            storage.put(newOrder.getId(), newOrder);
            return newOrder;
        }
        storage.put(order.getId(), order);
        return order;
    }
    
    @Override
    public Optional<Order> findById(Long id) {
        return Optional.ofNullable(storage.get(id));
    }
    
    @Override
    public void delete(Long id) {
        storage.remove(id);
    }
    
    public int count() {
        return storage.size();
    }
    
    public void clear() {
        storage.clear();
        idSequence = 1L;
    }
}
```

## Exception Testing Checklist

When testing a Service/UseCase, identify all exception cases:

- [ ] Check all injected Ports and their possible exceptions
- [ ] Check Request DTO validation annotations (@NotNull, @NotBlank, etc.)
- [ ] Check authentication/authorization filter exceptions
- [ ] Check business logic exceptions

**Example tracking:**

```java
// Target Service
public class RegisterOrderService implements RegisterOrderUseCase {
    private final OrderStoragePort storagePort;     // Dependency 1
    private final ProductClientPort productClient;  // Dependency 2
    private final MessageProducerPort producer;     // Dependency 3
    
    @Override
    public RegisterOrderServiceResponse register(RegisterOrderCommand command) {
        // 1. productClient.findProduct() -> ProductNotFoundException
        // 2. productClient.reserveStock() -> OutOfStockException
        // 3. storagePort.save() -> DatabaseException
        // 4. producer.send() -> KafkaException (usually ignored)
    }
}

// Required test cases:
// 1. error_unauthorized() - Authentication failure (401)
// 2. error_missingRequiredField() - Validation failure (400)
// 3. error_productNotFound() - Product not found (404)
// 4. error_outOfStock() - Out of stock (500)
// 5. success() - Normal case (200/201)
```

## Test Configuration

### application-test.yml

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  data:
    redis:
      host: localhost
      port: 6370

grpc:
  server:
    port: ${random.int[10000,20000]}

spring.kafka:
  bootstrap-servers: localhost:9092

logging:
  level:
    com.{service}: DEBUG
```

## Best Practices

### 1. Exception Coverage

Track all dependencies and test all possible exception paths. Use the exception tracking checklist above.

### 2. Test Independence

Each test should be independently executable. Use `@BeforeEach` and `@AfterEach` for state initialization.

### 3. Assertion Style

**Simple checks**: Use Java assert statements
```java
assert actual.equals(expected);
assert actual != null;
```

**Complex validation**: Use AssertJ
```java
assertThat(result)
    .isNotNull()
    .hasSize(3)
    .extracting("status")
    .containsOnly(Status.ACTIVE);
```

### 4. Test Naming

- Test method: `{methodName}_{condition}_{expected}`
- Example: `register_ValidCommand_Success`
- Example: `register_ProductNotFound_ThrowsException`

### 5. Coverage Goals

- Domain models: 100%
- Services: 80%+
- Controllers: Major paths
- Adapters: Major paths

## Common Patterns

### DTO Tests

Test Request/Response/Command/ServiceResponse records:

```java
class RegisterOrderRequestTest {
    
    @Test
    void toCommand_ValidRequest_ConvertsCorrectly() {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 2);
        
        // when
        RegisterOrderCommand command = request.toCommand();
        
        // then
        assert command.productId().equals(1L);
        assert command.quantity().equals(2);
    }
    
    @Test
    void builder_AllFields_Success() {
        // when
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 2);
        
        // then
        assert request.productId().equals(1L);
        assert request.quantity().equals(2);
    }
}
```

### Mapper Tests

```java
class OrderMapperTest {
    
    private OrderMapper mapper = new OrderMapper();
    
    @Test
    void toDomain_ValidEntity_Success() {
        // given
        OrderJpaEntity entity = OrderJpaEntity.builder()
            .id(1L)
            .status(OrderStatus.PENDING)
            .build();
        
        // when
        Order domain = mapper.toDomain(entity);
        
        // then
        assert domain.getId().equals(1L);
        assert domain.getStatus() == OrderStatus.PENDING;
    }
}
```

## References

For comprehensive testing patterns, test support class implementations, and detailed examples by layer, see:
- `references/test-patterns.md` - Detailed testing patterns for each layer
- `references/fake-implementations.md` - Complete fake implementation examples
- `references/rest-docs-examples.md` - REST Docs test examples
