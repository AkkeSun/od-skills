---
name: hexagonal-architecture
description: Spring Boot backend development using Hexagonal Architecture (Ports & Adapters) pattern. Use when developing or modifying Spring-based backend services with hexagonal architecture for features including REST APIs, gRPC services, Kafka integration, database operations, or any backend service component. Applies to creating new services, adding features, implementing business logic, or refactoring existing code to follow hexagonal principles.
---

# Hexagonal Architecture (Ports & Adapters) - Spring Boot Backend

## Architecture Overview

Hexagonal Architecture separates core business logic from external dependencies through ports and adapters:

```
adapter/              # External communication
├── in/              # Inbound (external → internal)
│   ├── controller/  # REST API
│   ├── grpc/        # gRPC Server
│   └── consumer/    # Kafka Consumer
└── out/             # Outbound (internal → external)
    ├── persistence/ # JPA, Redis, MongoDB
    ├── client/      # External services (REST, gRPC)
    └── producer/    # Kafka Producer

application/         # Business logic orchestration
├── port/
│   ├── in/         # UseCases (input ports)
│   └── out/        # Dependencies (output ports)
└── service/        # Business logic implementation

domain/             # Core business logic
└── model/         # Entities, Value Objects

infrastructure/     # Technical concerns
├── config/        # Security, Kafka, Redis
├── exception/     # Exception handling
└── util/          # Utilities
```

## Layer Responsibilities

**Adapter**: External world communication (HTTP, gRPC, Kafka, DB)
**Application**: UseCase implementation, business orchestration
**Domain**: Core business logic, domain models
**Infrastructure**: Technical concerns (config, security, exceptions)

### Dependency Rules

```
[Adapter] → [Application] → [Domain] ← [Infrastructure]
              ↓
           [Port]
```

- **Domain**: No dependencies on other layers
- **Application**: Depends only on Domain
- **Adapter**: Depends on Application Ports
- **Infrastructure**: Used by all layers

## Feature-Based Packaging

Organize code by feature, not by layer:

```
adapter/in/controller/
├── register_order/          # Feature package
│   ├── RegisterOrderController.java
│   ├── RegisterOrderRequest.java
│   └── RegisterOrderResponse.java
└── cancel_order/           # Feature package
    ├── CancelOrderController.java
    └── CancelOrderResponse.java

application/service/
├── register_order/
│   ├── RegisterOrderService.java
│   └── RegisterOrderServiceResponse.java
└── cancel_order/
    └── CancelOrderService.java
```

## Implementation Patterns

### 1. Inbound Adapter (REST Controller)

```java
@RestController
@RequiredArgsConstructor
class RegisterOrderController {
    private final RegisterOrderUseCase useCase;
    
    @PostMapping("/orders")
    ResponseEntity<RegisterOrderResponse> register(
        @Valid @RequestBody RegisterOrderRequest request) {
        
        RegisterOrderCommand command = request.toCommand();
        RegisterOrderServiceResponse response = useCase.register(command);
        return ResponseEntity.ok(RegisterOrderResponse.of(response));
    }
}

record RegisterOrderRequest(
    @NotNull Long productId,
    @Min(1) Integer quantity
) {
    RegisterOrderCommand toCommand() {
        return RegisterOrderCommand.builder()
            .productId(productId)
            .quantity(quantity)
            .build();
    }
}

record RegisterOrderResponse(Long orderId, String status) {
    static RegisterOrderResponse of(RegisterOrderServiceResponse response) {
        return new RegisterOrderResponse(
            response.orderId(), 
            response.status()
        );
    }
}
```

### 2. UseCase (Input Port)

```java
public interface RegisterOrderUseCase {
    RegisterOrderServiceResponse register(RegisterOrderCommand command);
}
```

### 3. Service Implementation

```java
@Service
@RequiredArgsConstructor
class RegisterOrderService implements RegisterOrderUseCase {
    private final OrderStoragePort storagePort;
    private final ProductClientPort productClient;
    private final MessageProducerPort producer;
    
    @Override
    public RegisterOrderServiceResponse register(RegisterOrderCommand command) {
        // Business logic orchestration
        Product product = productClient.findProduct(command.productId());
        Order order = Order.create(command, product);
        Order saved = storagePort.save(order);
        producer.send(OrderCreatedEvent.from(saved));
        
        return RegisterOrderServiceResponse.ofSuccess(saved);
    }
}

record RegisterOrderServiceResponse(Long orderId, String status) {
    static RegisterOrderServiceResponse ofSuccess(Order order) {
        return new RegisterOrderServiceResponse(
            order.getId(), 
            order.getStatus().name()
        );
    }
}
```

### 4. Command DTO

```java
record RegisterOrderCommand(
    Long productId,
    Integer quantity,
    Long customerId
) {
    public static Builder builder() {
        return new Builder();
    }
    
    public static class Builder {
        private Long productId;
        private Integer quantity;
        private Long customerId;
        
        public Builder productId(Long productId) {
            this.productId = productId;
            return this;
        }
        
        public Builder quantity(Integer quantity) {
            this.quantity = quantity;
            return this;
        }
        
        public Builder customerId(Long customerId) {
            this.customerId = customerId;
            return this;
        }
        
        public RegisterOrderCommand build() {
            return new RegisterOrderCommand(productId, quantity, customerId);
        }
    }
}
```

### 5. Output Port Interface

```java
public interface OrderStoragePort {
    Order save(Order order);
    Optional<Order> findById(Long id);
    void delete(Long id);
}

public interface ProductClientPort {
    Product findProduct(Long productId);
    void reserveStock(Long productId, Integer quantity);
}
```

### 6. Outbound Adapter (Persistence)

```java
@Component
@RequiredArgsConstructor
class OrderStorageAdapter implements OrderStoragePort {
    private final OrderRepository repository;
    private final OrderMapper mapper;
    
    @Override
    public Order save(Order order) {
        OrderJpaEntity entity = mapper.toEntity(order);
        OrderJpaEntity saved = repository.save(entity);
        return mapper.toDomain(saved);
    }
    
    @Override
    public Optional<Order> findById(Long id) {
        return repository.findById(id)
            .map(mapper::toDomain);
    }
}

@Component
class OrderMapper {
    Order toDomain(OrderJpaEntity entity) {
        return Order.builder()
            .id(entity.getId())
            .status(entity.getStatus())
            .build();
    }
    
    OrderJpaEntity toEntity(Order domain) {
        return OrderJpaEntity.builder()
            .id(domain.getId())
            .status(domain.getStatus())
            .build();
    }
}
```

### 7. Domain Model

```java
@Getter
@Builder
public class Order {
    private Long id;
    private OrderStatus status;
    private List<OrderProduct> products;
    private LocalDateTime createdAt;
    
    public static Order create(RegisterOrderCommand command, Product product) {
        // Domain business logic
        return Order.builder()
            .status(OrderStatus.PENDING)
            .products(List.of(OrderProduct.of(product, command.quantity())))
            .createdAt(LocalDateTime.now())
            .build();
    }
    
    public void cancel() {
        if (status != OrderStatus.PENDING) {
            throw new InvalidOrderStateException("Cannot cancel order");
        }
        this.status = OrderStatus.CANCELLED;
    }
}
```

### 8. External Client Adapter

```java
@Component
@RequiredArgsConstructor
class ProductClientAdapter implements ProductClientPort {
    private final RestTemplate restTemplate;
    @Value("${product.service.url}") 
    private String productServiceUrl;
    
    @Override
    @CircuitBreaker(name = "product-service", fallbackMethod = "fallbackFindProduct")
    public Product findProduct(Long productId) {
        String url = productServiceUrl + "/products/" + productId;
        ProductDto dto = restTemplate.getForObject(url, ProductDto.class);
        return Product.from(dto);
    }
    
    private Product fallbackFindProduct(Long productId, Exception e) {
        throw new ProductServiceUnavailableException(productId, e);
    }
}
```

## Best Practices

### DTO Conversion Pattern

- **Request → Command**: `request.toCommand()` in Controller
- **ServiceResponse → Response**: `Response.of(serviceResponse)` static factory
- **Domain ↔ Entity**: Use dedicated Mapper classes

### Record vs Class

- **Use record for**: DTOs (Request, Response, Command, ServiceResponse)
- **Use class for**: Domain models with business logic

### Exception Handling

Define business exceptions in infrastructure/exception:

```java
public class OrderNotFoundException extends BusinessException {
    public OrderNotFoundException(Long orderId) {
        super(ErrorCode.ORDER_NOT_FOUND, "Order not found: " + orderId);
    }
}

@RestControllerAdvice
class ExceptionAdvice {
    @ExceptionHandler(BusinessException.class)
    ResponseEntity<ErrorResponse> handleBusinessException(BusinessException e) {
        return ResponseEntity
            .status(e.getErrorCode().getStatus())
            .body(ErrorResponse.of(e));
    }
}
```

### Transaction Management

Apply `@Transactional` at Service layer:

```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
class RegisterOrderService implements RegisterOrderUseCase {
    
    @Transactional
    @Override
    public RegisterOrderServiceResponse register(RegisterOrderCommand command) {
        // Transactional business logic
    }
}
```

### Distributed Patterns

**Circuit Breaker**: Apply to external service calls with fallback
**Distributed Lock**: Use Redisson for concurrency control (stock management)
**Distributed Tracing**: Configure Micrometer for observability

## Service Communication

- **Synchronous**: Use gRPC for internal service calls (type-safe, performant)
- **Asynchronous**: Use Kafka for event-driven communication (loose coupling)
- **REST**: Expose external APIs only

## Naming Conventions

- **UseCase**: `{Feature}UseCase.java`
- **Service**: `{Feature}Service.java`
- **Command**: `{Feature}Command.java`
- **ServiceResponse**: `{Feature}ServiceResponse.java`
- **Port**: `{Entity}StoragePort.java`, `{Service}ClientPort.java`
- **Adapter**: `{Implementation}Adapter.java`

## Common Pitfalls

❌ **Don't**: Let adapters contain business logic
✅ **Do**: Keep adapters thin, delegate to service layer

❌ **Don't**: Use domain models in controllers
✅ **Do**: Convert through Request → Command → Domain → ServiceResponse → Response

❌ **Don't**: Make domain depend on infrastructure
✅ **Do**: Use dependency inversion (ports)

❌ **Don't**: Share databases between services
✅ **Do**: Follow DB per Service pattern

## References

For detailed architecture structure and build commands, refer to the main architecture guide in project root.
