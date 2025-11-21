# Fake Implementations for Output Ports

## Why Fake Implementations?

Fake implementations allow testing Service layer (application layer) without real infrastructure dependencies:

- **Fast execution**: No database, network, or external services
- **Predictable behavior**: Full control over test data
- **Easy assertion**: Can verify state changes directly
- **Isolation**: True unit testing of business logic

## Fake Storage Port Pattern

### Basic Pattern

```java
public class FakeOrderStoragePort implements OrderStoragePort {
    
    private final Map<Long, Order> storage = new HashMap<>();
    private Long idSequence = 1L;
    
    @Override
    public Order save(Order order) {
        if (order.getId() == null) {
            // Auto-generate ID for new orders
            Order newOrder = Order.builder()
                .id(idSequence++)
                .status(order.getStatus())
                .products(order.getProducts())
                .customerId(order.getCustomerId())
                .createdAt(order.getCreatedAt())
                .build();
            storage.put(newOrder.getId(), newOrder);
            return newOrder;
        }
        // Update existing order
        storage.put(order.getId(), order);
        return order;
    }
    
    @Override
    public Optional<Order> findById(Long id) {
        return Optional.ofNullable(storage.get(id));
    }
    
    @Override
    public List<Order> findByCustomerId(Long customerId) {
        return storage.values().stream()
            .filter(order -> order.getCustomerId().equals(customerId))
            .toList();
    }
    
    @Override
    public void delete(Long id) {
        storage.remove(id);
    }
    
    // Test helper methods
    public int count() {
        return storage.size();
    }
    
    public void clear() {
        storage.clear();
        idSequence = 1L;
    }
    
    public List<Order> findAll() {
        return new ArrayList<>(storage.values());
    }
}
```

### Advanced Pattern with Query Support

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
                .customerId(order.getCustomerId())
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
    public Page<Order> findAll(Pageable pageable) {
        List<Order> orders = new ArrayList<>(storage.values());
        
        // Sort
        if (pageable.getSort().isSorted()) {
            orders.sort((o1, o2) -> {
                for (Sort.Order order : pageable.getSort()) {
                    int comparison = compareByProperty(o1, o2, order.getProperty());
                    if (comparison != 0) {
                        return order.isAscending() ? comparison : -comparison;
                    }
                }
                return 0;
            });
        }
        
        // Paginate
        int start = (int) pageable.getOffset();
        int end = Math.min(start + pageable.getPageSize(), orders.size());
        List<Order> pageContent = orders.subList(start, end);
        
        return new PageImpl<>(pageContent, pageable, orders.size());
    }
    
    @Override
    public List<Order> findByStatus(OrderStatus status) {
        return storage.values().stream()
            .filter(order -> order.getStatus() == status)
            .toList();
    }
    
    @Override
    public List<Order> findByCustomerIdAndStatus(Long customerId, OrderStatus status) {
        return storage.values().stream()
            .filter(order -> order.getCustomerId().equals(customerId))
            .filter(order -> order.getStatus() == status)
            .toList();
    }
    
    private int compareByProperty(Order o1, Order o2, String property) {
        return switch (property) {
            case "id" -> o1.getId().compareTo(o2.getId());
            case "createdAt" -> o1.getCreatedAt().compareTo(o2.getCreatedAt());
            case "status" -> o1.getStatus().compareTo(o2.getStatus());
            default -> 0;
        };
    }
    
    // Test helper methods
    public int count() {
        return storage.size();
    }
    
    public void clear() {
        storage.clear();
        idSequence = 1L;
    }
    
    public void addOrder(Order order) {
        if (order.getId() == null) {
            save(order);
        } else {
            storage.put(order.getId(), order);
            idSequence = Math.max(idSequence, order.getId() + 1);
        }
    }
}
```

## Fake Client Port Pattern

### Simple Client Port

```java
public class FakeProductClientPort implements ProductClientPort {
    
    private final Map<Long, Product> products = new HashMap<>();
    
    @Override
    public Product findProduct(Long productId) {
        Product product = products.get(productId);
        if (product == null) {
            throw new ProductNotFoundException(productId);
        }
        return product;
    }
    
    @Override
    public void reserveStock(Long productId, Integer quantity) {
        Product product = findProduct(productId);
        if (product.getStock() < quantity) {
            throw new OutOfStockException(productId, quantity, product.getStock());
        }
        
        Product updated = Product.builder()
            .id(product.getId())
            .name(product.getName())
            .price(product.getPrice())
            .stock(product.getStock() - quantity)
            .build();
        products.put(productId, updated);
    }
    
    @Override
    public void releaseStock(Long productId, Integer quantity) {
        Product product = findProduct(productId);
        Product updated = Product.builder()
            .id(product.getId())
            .name(product.getName())
            .price(product.getPrice())
            .stock(product.getStock() + quantity)
            .build();
        products.put(productId, updated);
    }
    
    // Test helper methods
    public void addProduct(Product product) {
        products.put(product.getId(), product);
    }
    
    public void clear() {
        products.clear();
    }
    
    public Product getProduct(Long productId) {
        return products.get(productId);
    }
}
```

### Client Port with Call History

```java
public class FakeProductClientPort implements ProductClientPort {
    
    private final Map<Long, Product> products = new HashMap<>();
    private final List<CallRecord> callHistory = new ArrayList<>();
    
    @Override
    public Product findProduct(Long productId) {
        callHistory.add(new CallRecord("findProduct", productId));
        
        Product product = products.get(productId);
        if (product == null) {
            throw new ProductNotFoundException(productId);
        }
        return product;
    }
    
    @Override
    public void reserveStock(Long productId, Integer quantity) {
        callHistory.add(new CallRecord("reserveStock", productId, quantity));
        
        Product product = findProduct(productId);
        if (product.getStock() < quantity) {
            throw new OutOfStockException(productId, quantity, product.getStock());
        }
        
        Product updated = Product.builder()
            .id(product.getId())
            .name(product.getName())
            .price(product.getPrice())
            .stock(product.getStock() - quantity)
            .build();
        products.put(productId, updated);
    }
    
    // Test helper methods
    public void addProduct(Product product) {
        products.put(product.getId(), product);
    }
    
    public void clear() {
        products.clear();
        callHistory.clear();
    }
    
    public boolean wasCalled(String method) {
        return callHistory.stream()
            .anyMatch(record -> record.method.equals(method));
    }
    
    public int getCallCount(String method) {
        return (int) callHistory.stream()
            .filter(record -> record.method.equals(method))
            .count();
    }
    
    public List<CallRecord> getCallHistory() {
        return new ArrayList<>(callHistory);
    }
    
    public record CallRecord(String method, Object... args) {}
}
```

## Dummy Port Pattern

For ports where behavior doesn't matter in specific tests:

```java
public class DummyMessageProducerPort implements MessageProducerPort {
    
    @Override
    public void send(OrderCreatedEvent event) {
        // Do nothing - we don't care about message sending in these tests
    }
    
    @Override
    public void send(OrderCancelledEvent event) {
        // Do nothing
    }
}
```

With call tracking (if needed):

```java
public class DummyMessageProducerPort implements MessageProducerPort {
    
    private final List<Object> sentMessages = new ArrayList<>();
    
    @Override
    public void send(OrderCreatedEvent event) {
        sentMessages.add(event);
    }
    
    @Override
    public void send(OrderCancelledEvent event) {
        sentMessages.add(event);
    }
    
    // Test helper methods
    public boolean wasSent(Class<?> eventClass) {
        return sentMessages.stream()
            .anyMatch(msg -> msg.getClass().equals(eventClass));
    }
    
    public int getSentCount() {
        return sentMessages.size();
    }
    
    public <T> List<T> getSentMessages(Class<T> eventClass) {
        return sentMessages.stream()
            .filter(msg -> msg.getClass().equals(eventClass))
            .map(eventClass::cast)
            .toList();
    }
    
    public void clear() {
        sentMessages.clear();
    }
}
```

## Usage Example in Service Test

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
        Product product = Product.builder()
            .id(1L)
            .name("Product A")
            .price(10000)
            .stock(100)
            .build();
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
        
        // Verify storage state
        assert storagePort.count() == 1;
        Order saved = storagePort.findById(response.orderId()).orElseThrow();
        assert saved.getProducts().size() == 1;
        
        // Verify product stock was reserved
        Product updated = productClient.getProduct(1L);
        assert updated.getStock() == 98;
        
        // Verify message was sent
        assert producer.wasSent(OrderCreatedEvent.class);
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
        
        // Verify no order was created
        assert storagePort.count() == 0;
    }
    
    @Test
    void register_OutOfStock_ThrowsException() {
        // given
        Product product = Product.builder()
            .id(1L)
            .stock(5)
            .build();
        productClient.addProduct(product);
        
        RegisterOrderCommand command = RegisterOrderCommand.builder()
            .productId(1L)
            .quantity(10)
            .build();
        
        // when & then
        assertThrows(OutOfStockException.class, () -> service.register(command));
        
        // Verify no order was created
        assert storagePort.count() == 0;
        
        // Verify stock wasn't changed
        Product unchanged = productClient.getProduct(1L);
        assert unchanged.getStock() == 5;
    }
}
```

## Best Practices for Fake Implementations

### 1. ID Generation

Always auto-generate IDs for new entities to simulate database behavior:

```java
@Override
public Order save(Order order) {
    if (order.getId() == null) {
        Order newOrder = Order.builder()
            .id(idSequence++)
            // ... copy other fields
            .build();
        storage.put(newOrder.getId(), newOrder);
        return newOrder;
    }
    // ... update logic
}
```

### 2. Page Object Support

Implement pagination properly for realistic testing:

```java
@Override
public Page<Order> findAll(Pageable pageable) {
    List<Order> orders = new ArrayList<>(storage.values());
    
    // Apply sorting
    // Apply pagination
    
    return new PageImpl<>(pageContent, pageable, orders.size());
}
```

### 3. Exception Simulation

Throw the same exceptions as real implementations:

```java
@Override
public Product findProduct(Long productId) {
    Product product = products.get(productId);
    if (product == null) {
        throw new ProductNotFoundException(productId);  // Same as real adapter
    }
    return product;
}
```

### 4. State Verification

Provide helper methods for test assertions:

```java
// Helper methods for tests
public int count() { return storage.size(); }
public void clear() { storage.clear(); }
public List<Order> findAll() { return new ArrayList<>(storage.values()); }
```

### 5. Cleanup Between Tests

Always provide a clear() method and use it in @BeforeEach or @AfterEach:

```java
@BeforeEach
void setUp() {
    storagePort = new FakeOrderStoragePort();
    storagePort.clear();  // Ensure clean state
    // ...
}
```

## When to Use Fake vs Mock

**Use Fake when:**
- Testing Service layer (application logic)
- Need to verify state changes
- Want fast, isolated unit tests
- Testing complex interactions

**Use Mock when:**
- Testing Adapters
- Verifying method calls
- Need to simulate specific behaviors
- Integration testing is too slow

**Example:**

```java
// ✅ Good: Service test with Fake
class OrderServiceTest {
    private FakeOrderStoragePort storagePort = new FakeOrderStoragePort();
    // ...
}

// ✅ Good: Controller test with Mock
@WebMvcTest(OrderController.class)
class OrderDocsTest {
    @MockBean
    private OrderUseCase useCase;
    // ...
}

// ❌ Bad: Service test with Mock (loses state verification)
class OrderServiceTest {
    @Mock
    private OrderStoragePort storagePort;
    // Hard to verify complex state changes
}
```
