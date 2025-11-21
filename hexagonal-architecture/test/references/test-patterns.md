# Detailed Test Patterns by Layer

## IntegrationTestSupport Implementation

```java
package com.{service};

import io.github.resilience4j.circuitbreaker.CircuitBreakerRegistry;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.boot.test.system.OutputCaptureExtension;
import org.springframework.context.annotation.Import;
import org.springframework.test.context.ActiveProfiles;

@SpringBootTest
@ActiveProfiles("test")
@ExtendWith(OutputCaptureExtension.class)
@Import({EmbeddedRedisConfig.class, TestContainersConfig.class})
public abstract class IntegrationTestSupport {
    
    @MockBean
    protected CircuitBreakerRegistry circuitBreakerRegistry;
    
    @Autowired
    protected TestRestTemplate restTemplate;
}
```

## RestDocsSupport Implementation

```java
package com.{service};

import com.epages.restdocs.apispec.MockMvcRestDocumentationWrapper;
import com.epages.restdocs.apispec.ResourceDocumentation;
import com.epages.restdocs.apispec.ResourceSnippetParameters;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.restdocs.AutoConfigureRestDocs;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.restdocs.RestDocumentationContextProvider;
import org.springframework.restdocs.RestDocumentationExtension;
import org.springframework.restdocs.mockmvc.MockMvcRestDocumentation;
import org.springframework.restdocs.payload.FieldDescriptor;
import org.springframework.restdocs.payload.JsonFieldType;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.junit.jupiter.SpringExtension;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;
import org.springframework.test.web.servlet.request.MockHttpServletRequestBuilder;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.context.WebApplicationContext;

import static com.epages.restdocs.apispec.ResourceDocumentation.resource;
import static org.springframework.restdocs.mockmvc.MockMvcRestDocumentation.documentationConfiguration;
import static org.springframework.restdocs.operation.preprocess.Preprocessors.*;
import static org.springframework.restdocs.payload.PayloadDocumentation.fieldWithPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest
@ActiveProfiles("test")
@ExtendWith({RestDocumentationExtension.class, SpringExtension.class})
@AutoConfigureRestDocs
@Import({RestDocsConfig.class})
public abstract class RestDocsSupport {
    
    @Autowired
    protected MockMvc mockMvc;
    
    @Autowired
    protected ObjectMapper objectMapper;
    
    @BeforeEach
    void setUp(WebApplicationContext context, RestDocumentationContextProvider provider) {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(context)
            .apply(documentationConfiguration(provider))
            .alwaysDo(MockMvcRestDocumentation.document("{method-name}",
                preprocessRequest(prettyPrint()),
                preprocessResponse(prettyPrint())))
            .build();
    }
    
    /**
     * Perform request and generate documentation for successful response
     */
    protected ResultActions performAndDocument(
            MockHttpServletRequestBuilder request,
            String identifier,
            String description,
            FieldDescriptor[] requestFields,
            FieldDescriptor[] responseFields) throws Exception {
        
        return mockMvc.perform(request)
            .andExpect(status().isOk())
            .andDo(MockMvcRestDocumentationWrapper.document(identifier,
                resource(ResourceSnippetParameters.builder()
                    .description(description)
                    .requestFields(requestFields)
                    .responseFields(responseFields)
                    .build()
                )
            ));
    }
    
    /**
     * Perform request and generate documentation for error response
     */
    protected ResultActions performErrorDocument(
            MockHttpServletRequestBuilder request,
            String identifier,
            String description) throws Exception {
        
        return mockMvc.perform(request)
            .andExpect(status().is4xxClientError())
            .andDo(MockMvcRestDocumentationWrapper.document(identifier,
                resource(ResourceSnippetParameters.builder()
                    .description(description)
                    .responseFields(commonErrorFields())
                    .build()
                )
            ));
    }
    
    /**
     * Common error response fields
     */
    protected FieldDescriptor[] commonErrorFields() {
        return new FieldDescriptor[]{
            fieldWithPath("code").type(JsonFieldType.STRING).description("Error code"),
            fieldWithPath("message").type(JsonFieldType.STRING).description("Error message"),
            fieldWithPath("timestamp").type(JsonFieldType.STRING).description("Error timestamp")
        };
    }
}
```

## Controller (REST Docs) Test Pattern

Complete example with all error cases:

```java
@WebMvcTest(RegisterOrderController.class)
class RegisterOrderDocsTest extends RestDocsSupport {
    
    @MockBean
    private RegisterOrderUseCase useCase;
    
    @MockBean
    private JwtTokenProvider tokenProvider;
    
    @Test
    void success() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 2);
        RegisterOrderServiceResponse serviceResponse = 
            new RegisterOrderServiceResponse(100L, "PENDING");
        
        given(tokenProvider.validateToken(any())).willReturn(true);
        given(tokenProvider.getUserId(any())).willReturn("user123");
        given(useCase.register(any())).willReturn(serviceResponse);
        
        // when & then
        mockMvc.perform(
                post("/api/v1/orders")
                    .header("Authorization", "Bearer valid-token")
                    .contentType(APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request))
            )
            .andExpect(status().isOk())
            .andDo(document("register-order-success",
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary("Register a new order")
                    .requestFields(
                        fieldWithPath("productId").type(NUMBER).description("Product ID"),
                        fieldWithPath("quantity").type(NUMBER).description("Order quantity")
                    )
                    .responseFields(
                        fieldWithPath("orderId").type(NUMBER).description("Created order ID"),
                        fieldWithPath("status").type(STRING).description("Order status")
                    )
                    .build()
                )
            ));
    }
    
    @Test
    void error_unauthorized() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 2);
        given(tokenProvider.validateToken(any())).willReturn(false);
        
        // when & then
        mockMvc.perform(
                post("/api/v1/orders")
                    .header("Authorization", "Bearer invalid-token")
                    .contentType(APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request))
            )
            .andExpect(status().isUnauthorized())
            .andDo(document("register-order-error-unauthorized",
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary("Unauthorized - Invalid token")
                    .responseFields(commonErrorFields())
                    .build()
                )
            ));
    }
    
    @Test
    void error_missingRequiredField() throws Exception {
        // given - productId is null
        RegisterOrderRequest request = new RegisterOrderRequest(null, 2);
        
        // when & then
        mockMvc.perform(
                post("/api/v1/orders")
                    .header("Authorization", "Bearer valid-token")
                    .contentType(APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request))
            )
            .andExpect(status().isBadRequest())
            .andDo(document("register-order-error-validation",
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary("Bad Request - Validation error")
                    .responseFields(commonErrorFields())
                    .build()
                )
            ));
    }
    
    @Test
    void error_productNotFound() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(999L, 2);
        given(tokenProvider.validateToken(any())).willReturn(true);
        given(tokenProvider.getUserId(any())).willReturn("user123");
        given(useCase.register(any()))
            .willThrow(new ProductNotFoundException(999L));
        
        // when & then
        mockMvc.perform(
                post("/api/v1/orders")
                    .header("Authorization", "Bearer valid-token")
                    .contentType(APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request))
            )
            .andExpect(status().isNotFound())
            .andDo(document("register-order-error-not-found",
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary("Not Found - Product does not exist")
                    .responseFields(commonErrorFields())
                    .build()
                )
            ));
    }
    
    @Test
    void error_outOfStock() throws Exception {
        // given
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 100);
        given(tokenProvider.validateToken(any())).willReturn(true);
        given(tokenProvider.getUserId(any())).willReturn("user123");
        given(useCase.register(any()))
            .willThrow(new OutOfStockException(1L, 100, 50));
        
        // when & then
        mockMvc.perform(
                post("/api/v1/orders")
                    .header("Authorization", "Bearer valid-token")
                    .contentType(APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(request))
            )
            .andExpect(status().isInternalServerError())
            .andDo(document("register-order-error-out-of-stock",
                resource(ResourceSnippetParameters.builder()
                    .tag("Order")
                    .summary("Internal Server Error - Out of stock")
                    .responseFields(commonErrorFields())
                    .build()
                )
            ));
    }
}
```

## DTO Test Patterns

### Request DTO Test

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
    void record_WithAllFields_Success() {
        // when
        RegisterOrderRequest request = new RegisterOrderRequest(1L, 2);
        
        // then
        assert request.productId().equals(1L);
        assert request.quantity().equals(2);
    }
    
    @Test
    void record_Immutability_EqualsAndHashCode() {
        // given
        RegisterOrderRequest request1 = new RegisterOrderRequest(1L, 2);
        RegisterOrderRequest request2 = new RegisterOrderRequest(1L, 2);
        
        // then
        assert request1.equals(request2);
        assert request1.hashCode() == request2.hashCode();
    }
}
```

### Response DTO Test

```java
class RegisterOrderResponseTest {
    
    @Test
    void of_ValidServiceResponse_ConvertsCorrectly() {
        // given
        RegisterOrderServiceResponse serviceResponse = 
            new RegisterOrderServiceResponse(100L, "PENDING");
        
        // when
        RegisterOrderResponse response = RegisterOrderResponse.of(serviceResponse);
        
        // then
        assert response.orderId().equals(100L);
        assert response.status().equals("PENDING");
    }
}
```

### Command Test

```java
class RegisterOrderCommandTest {
    
    @Test
    void builder_AllFields_Success() {
        // when
        RegisterOrderCommand command = RegisterOrderCommand.builder()
            .productId(1L)
            .quantity(2)
            .customerId(100L)
            .build();
        
        // then
        assert command.productId().equals(1L);
        assert command.quantity().equals(2);
        assert command.customerId().equals(100L);
    }
}
```

## Persistence Adapter Test Pattern

```java
class OrderStorageAdapterTest extends IntegrationTestSupport {
    
    @Autowired
    private OrderStorageAdapter adapter;
    
    @Autowired
    private OrderRepository repository;
    
    @Autowired
    private OrderMapper mapper;
    
    @AfterEach
    void tearDown() {
        repository.deleteAll();
    }
    
    @Test
    void save_NewOrder_GeneratesId() {
        // given
        Order order = Order.builder()
            .status(OrderStatus.PENDING)
            .products(List.of())
            .createdAt(LocalDateTime.now())
            .build();
        
        // when
        Order saved = adapter.save(order);
        
        // then
        assert saved.getId() != null;
        assert repository.count() == 1;
    }
    
    @Test
    void save_ExistingOrder_Updates() {
        // given
        Order order = Order.builder()
            .status(OrderStatus.PENDING)
            .build();
        Order saved = adapter.save(order);
        
        // when
        Order updated = Order.builder()
            .id(saved.getId())
            .status(OrderStatus.COMPLETED)
            .build();
        Order result = adapter.save(updated);
        
        // then
        assert result.getId().equals(saved.getId());
        assert result.getStatus() == OrderStatus.COMPLETED;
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
    
    @Test
    void findById_NonExistingId_ReturnsEmpty() {
        // when
        Optional<Order> result = adapter.findById(999L);
        
        // then
        assert result.isEmpty();
    }
    
    @Test
    void delete_ExistingOrder_Removes() {
        // given
        Order order = adapter.save(Order.builder().status(OrderStatus.PENDING).build());
        
        // when
        adapter.delete(order.getId());
        
        // then
        assert repository.count() == 0;
    }
}
```

## Mapper Test Pattern

```java
class OrderMapperTest {
    
    private OrderMapper mapper = new OrderMapper();
    
    @Test
    void toDomain_ValidEntity_ConvertCorrectly() {
        // given
        OrderJpaEntity entity = OrderJpaEntity.builder()
            .id(1L)
            .status(OrderStatus.PENDING)
            .customerId(100L)
            .createdAt(LocalDateTime.now())
            .build();
        
        // when
        Order domain = mapper.toDomain(entity);
        
        // then
        assert domain.getId().equals(1L);
        assert domain.getStatus() == OrderStatus.PENDING;
        assert domain.getCustomerId().equals(100L);
    }
    
    @Test
    void toEntity_ValidDomain_ConvertCorrectly() {
        // given
        Order domain = Order.builder()
            .id(1L)
            .status(OrderStatus.PENDING)
            .customerId(100L)
            .build();
        
        // when
        OrderJpaEntity entity = mapper.toEntity(domain);
        
        // then
        assert entity.getId().equals(1L);
        assert entity.getStatus() == OrderStatus.PENDING;
        assert entity.getCustomerId().equals(100L);
    }
}
```

## Client Adapter Test Pattern

With MockWebServer:

```java
class ProductClientAdapterTest extends IntegrationTestSupport {
    
    private ProductClientAdapter adapter;
    private MockWebServer mockWebServer;
    
    @BeforeEach
    void setUp() throws IOException {
        mockWebServer = new MockWebServer();
        mockWebServer.start();
        
        RestTemplate restTemplate = new RestTemplate();
        adapter = new ProductClientAdapter(restTemplate);
        ReflectionTestUtils.setField(adapter, "productServiceUrl", 
            mockWebServer.url("/").toString());
    }
    
    @AfterEach
    void tearDown() throws IOException {
        mockWebServer.shutdown();
    }
    
    @Test
    void findProduct_Success() throws Exception {
        // given
        ProductDto dto = new ProductDto(1L, "Product A", 10000);
        mockWebServer.enqueue(new MockResponse()
            .setBody(objectMapper.writeValueAsString(dto))
            .addHeader("Content-Type", "application/json"));
        
        // when
        Product product = adapter.findProduct(1L);
        
        // then
        assert product.getId().equals(1L);
        assert product.getName().equals("Product A");
    }
    
    @Test
    void findProduct_NotFound_ThrowsException() {
        // given
        mockWebServer.enqueue(new MockResponse()
            .setResponseCode(404)
            .setBody("{\"error\":\"Not Found\"}"));
        
        // when & then
        assertThrows(ProductNotFoundException.class, 
            () -> adapter.findProduct(999L));
    }
}
```

## Infrastructure Test Patterns

### Util Class Test

```java
class DateUtilTest {
    
    @Test
    void formatDateTime_ValidDateTime_ReturnsFormattedString() {
        // given
        LocalDateTime dateTime = LocalDateTime.of(2024, 1, 15, 10, 30);
        
        // when
        String result = DateUtil.formatDateTime(dateTime);
        
        // then
        assert result.equals("2024-01-15 10:30:00");
    }
    
    @Test
    void parseDateTime_ValidString_ReturnsLocalDateTime() {
        // given
        String dateString = "2024-01-15 10:30:00";
        
        // when
        LocalDateTime result = DateUtil.parseDateTime(dateString);
        
        // then
        assert result.equals(LocalDateTime.of(2024, 1, 15, 10, 30));
    }
}
```

### Filter Test

```java
@WebMvcTest
class JwtAuthenticationFilterTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private JwtTokenProvider tokenProvider;
    
    @Test
    void filter_ValidToken_AllowsRequest() throws Exception {
        // given
        given(tokenProvider.validateToken(any())).willReturn(true);
        given(tokenProvider.getUserId(any())).willReturn("user123");
        
        // when & then
        mockMvc.perform(get("/api/test")
                .header("Authorization", "Bearer valid-token"))
            .andExpect(status().isOk());
    }
    
    @Test
    void filter_InvalidToken_ReturnsUnauthorized() throws Exception {
        // given
        given(tokenProvider.validateToken(any())).willReturn(false);
        
        // when & then
        mockMvc.perform(get("/api/test")
                .header("Authorization", "Bearer invalid-token"))
            .andExpect(status().isUnauthorized());
    }
}
```
