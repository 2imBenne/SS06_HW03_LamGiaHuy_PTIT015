# Bài tập 3 - Session 06: Thực hành Refactor & Nâng cấp Giao dịch

## 1. Phân tích lỗ hổng của đoạn mã gốc
Đoạn mã gốc của thực tập sinh chứa 4 lỗ hổng nghiêm trọng sau:
- **Thiếu Transaction gây sai lệch dữ liệu:** Không có `@Transactional`, nếu quá trình thanh toán (Payment) gặp lỗi nhưng số lượng kho hàng (Inventory) đã bị trừ trước đó, hệ thống sẽ rơi vào trạng thái bất đồng bộ (trừ kho nhưng không thu được tiền và không tạo đơn hàng).
- **Lỗi NullPointerException:** Không kiểm tra đầu vào (input validation) hoặc xử lý trường hợp không tìm thấy dữ liệu. Nếu `request` hoặc các tham số truyền vào là `null`, khi thao tác với đối tượng sẽ lập tức văng ngoại lệ `NullPointerException`, làm sập tiến trình hoặc lỗi luồng.
- **Thiếu kiểm tra số lượng tồn kho:** Không kiểm tra xem sản phẩm còn hàng hoặc đủ số lượng để trừ kho hay không, có thể dẫn đến tình trạng tồn kho bị âm.
- **Thiếu Logging:** Không ghi nhận trạng thái luồng xử lý hoặc bắt các lỗi xảy ra trong quá trình thực thi. Điều này làm cho việc theo dõi, gỡ lỗi (debug) trên môi trường Production trở nên cực kỳ khó khăn.

## 2. Thiết kế Chuỗi Prompt (Refinement Chain)

Dưới đây là 3 Prompt dùng để yêu cầu AI refactor đoạn mã qua 3 vòng:

**Vòng 1 (Robustness):**
> "Hãy refactor class `OrderPlacementService`. Thêm các bước kiểm tra tính hợp lệ của dữ liệu đầu vào và trạng thái hệ thống:
> 1. Kiểm tra null cho các thông tin liên quan, nếu không hợp lệ hãy ném ra ngoại lệ phù hợp.
> 2. Kiểm tra số lượng tồn kho trước khi tiến hành trừ kho. Nếu số lượng mua vượt quá tồn kho hiện tại, hãy ném ra `OutOfStockException`.
> 3. Đưa quá trình giao tiếp với `PaymentGateway` vào khối try-catch. Nếu gặp lỗi thanh toán, bắt lỗi và ném ra ngoại lệ tùy chỉnh `PaymentFailedException`."

**Vòng 2 (Maintainability):**
> "Tiếp tục cải thiện đoạn mã trên để dễ bảo trì hơn:
> 1. Thêm annotation `@Transactional` vào phương thức đặt hàng để đảm bảo tính chất ACID. Bất kỳ ngoại lệ nào xảy ra (kể cả `PaymentFailedException`) đều phải trigger rollback lại toàn bộ thao tác trước đó (đặc biệt là việc trừ kho).
> 2. Sử dụng annotation `@Slf4j` của Lombok để tích hợp ghi log. Thêm log dạng `INFO` ở đầu quá trình và khi hoàn tất thành công, dùng log `WARN` hoặc `ERROR` khi gặp ngoại lệ để dễ dàng theo vết sự cố."

**Vòng 3 (Context-specific):**
> "Hoàn thiện mã nguồn theo các chuẩn thực tế của dự án:
> 1. Thay vì trả về void, hãy tạo và trả về đối tượng record (hoặc class) `OrderPlacementResult` (bao gồm `orderId`, `status`, `message`).
> 2. Áp dụng Dependency Injection thông qua Constructor bằng cách sử dụng `@RequiredArgsConstructor` của Lombok.
> 3. Tạo một class test tên `OrderPlacementServiceTest` bằng JUnit 5 kết hợp Mockito. Trong class này, viết một test case giả lập tình huống `PaymentGateway` ném ra ngoại lệ khi thanh toán. Cần verify hai việc:
>    - `PaymentFailedException` thực sự được ném ra.
>    - Phương thức `save` của `orderRepository` KHÔNG được gọi bất kỳ lần nào."

## 3. Minh chứng mã nguồn (Kết quả Vòng 3)

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryService inventoryService;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(OrderRequest request) {
        log.info("Bắt đầu xử lý đơn hàng cho userId: {}, productId: {}, quantity: {}", 
                 request.userId(), request.productId(), request.quantity());

        // 1. Kiểm tra null & hợp lệ
        if (request == null || request.userId() == null || request.productId() == null || request.quantity() <= 0) {
            log.error("Dữ liệu đơn hàng không hợp lệ: {}", request);
            throw new IllegalArgumentException("Dữ liệu đầu vào không hợp lệ.");
        }

        // 2. Kiểm tra và trừ tồn kho
        boolean hasStock = inventoryService.checkStock(request.productId(), request.quantity());
        if (!hasStock) {
            log.warn("Sản phẩm productId: {} không đủ số lượng tồn kho.", request.productId());
            throw new OutOfStockException("Sản phẩm đã hết hàng hoặc không đủ số lượng.");
        }
        
        inventoryService.deductStock(request.productId(), request.quantity());
        log.info("Đã trừ tồn kho thành công cho productId: {}, số lượng: {}", request.productId(), request.quantity());

        // 3. Thanh toán
        try {
            log.info("Đang tiến hành thanh toán cho userId: {} với số tiền: {}", request.userId(), request.totalAmount());
            paymentGateway.processPayment(request.userId(), request.totalAmount());
            log.info("Thanh toán thành công cho userId: {}", request.userId());
        } catch (Exception e) {
            log.error("Thanh toán thất bại cho userId: {}. Đang thực hiện rollback...", request.userId(), e);
            throw new PaymentFailedException("Giao dịch thanh toán bị từ chối hoặc có lỗi xảy ra.");
        }

        // 4. Lưu đơn hàng
        Order order = new Order(request.userId(), request.productId(), request.quantity(), request.totalAmount());
        Order savedOrder = orderRepository.save(order);
        
        log.info("Đơn hàng đã được tạo thành công với orderId: {}", savedOrder.getId());
        return new OrderPlacementResult(savedOrder.getId(), "SUCCESS", "Đặt hàng thành công.");
    }
}

// -------------------------------------------------------------
// Các Record/Class phụ trợ
// -------------------------------------------------------------
record OrderRequest(Long userId, Long productId, int quantity, double totalAmount) {}

record OrderPlacementResult(Long orderId, String status, String message) {}

class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}

class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message) {
        super(message);
    }
}
```

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryService inventoryService;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    void placeOrder_whenPaymentFails_thenThrowsPaymentFailedException_andDoesNotSaveOrder() {
        // Arrange
        OrderRequest request = new OrderRequest(10L, 100L, 2, 500.0);
        
        // Giả lập tồn kho đủ điều kiện
        when(inventoryService.checkStock(100L, 2)).thenReturn(true);
        doNothing().when(inventoryService).deductStock(100L, 2);
        
        // Giả lập hệ thống thanh toán ném lỗi
        doThrow(new RuntimeException("Insufficient funds")).when(paymentGateway).processPayment(10L, 500.0);

        // Act & Assert
        PaymentFailedException exception = assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(request);
        });
        
        assertEquals("Giao dịch thanh toán bị từ chối hoặc có lỗi xảy ra.", exception.getMessage());

        // Verify
        verify(inventoryService, times(1)).checkStock(100L, 2);
        verify(inventoryService, times(1)).deductStock(100L, 2);
        verify(paymentGateway, times(1)).processPayment(10L, 500.0);
        
        // Xác minh rằng orderRepository.save() KHÔNG được gọi
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```
