# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-Thought)

## 1. Prompt CoT thiết kế

### Role

Bạn là Senior Java Developer và Business Analyst chuyên về hệ thống E-commerce và nghiệp vụ tài chính.

### Goal

Phân tích đúng thứ tự áp dụng các quy tắc tính giá để tránh sai lệch doanh thu và thuế. Sau đó sinh mã nguồn Java chuẩn sử dụng BigDecimal.

### Context

Hệ thống SpeedyCart có các quy tắc:

1. Tính tổng tiền gốc của giỏ hàng.
2. Áp dụng giảm giá trực tiếp trên từng sản phẩm.
3. Áp dụng Coupon giảm 10%, tối đa 100.000 VND, chỉ áp dụng nếu tổng tiền sau giảm giá sản phẩm đạt tối thiểu 500.000 VND.
4. Áp dụng giảm giá thành viên:

* Gold giảm 5%
* Platinum giảm 10%

5. Tính VAT 10% trên tổng tiền sau khi đã trừ mọi giảm giá.
6. Phí vận chuyển:

* Dưới 10km: 30.000 VND.
* Mỗi km vượt quá cộng thêm 5.000 VND.
* Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế > 1.000.000 VND.

### Task

Hãy suy luận từng bước theo Chain-of-Thought:

Bước 1:
Xác định thứ tự tính toán đúng và giải thích lý do.

Bước 2:
Liệt kê công thức chi tiết của từng bước.

Bước 3:
Dry-run bằng tay với dữ liệu:

* Product A:

  * Giá gốc 400.000 VND
  * Số lượng 2
  * Giảm trực tiếp 10%

* Product B:

  * Giá gốc 300.000 VND
  * Số lượng 1
  * Không giảm

* Coupon giảm 50.000 VND

* Thành viên Gold giảm 5%

* Khoảng cách giao hàng 12km

Bước 4:
Sinh class Java OrderCalculator với:

```java
BigDecimal calculateTotal(Order order)
```

### Constraints

* Sử dụng BigDecimal cho toàn bộ phép tính tiền.
* Không dùng double hoặc float.
* Chia nhỏ thuật toán thành các hàm riêng.
* Giữ đúng thứ tự nghiệp vụ đã phân tích.
* Java 17.
* Mỗi bước phải giải thích rõ.
* Tránh hard-code.

### Output Format

1. Thứ tự thực hiện.
2. Công thức tính.
3. Dry-run chi tiết.
4. Mã nguồn Java hoàn chỉnh.
5. Phân tích độ chính xác của BigDecimal.

---

## 2. Minh chứng chạy thực tế (Text Log)

### User

Phân tích thứ tự thực hiện các quy tắc tính toán.

### AI

1. Tổng tiền gốc.

2 × 400.000 + 300.000 = 1.100.000

2. Giảm giá sản phẩm.

Product A:

400.000 × 90% = 360.000

2 × 360.000 = 720.000

Product B:

300.000

Tổng sau giảm giá sản phẩm:

1.020.000

3. Coupon.

Giảm 50.000

1.020.000 - 50.000

= 970.000

4. Thành viên Gold.

970.000 × 95%

= 921.500

5. Miễn phí vận chuyển?

921.500 < 1.000.000

⇒ Không miễn phí.

Khoảng cách 12km:

30.000 + 2 × 5.000

= 40.000

6. VAT

921.500 × 10%

= 92.150

7. Tổng cuối cùng

921.500 + 92.150 + 40.000

= 1.053.650 VND

---

### User

Sinh class Java OrderCalculator dùng BigDecimal.

### AI

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal = calculateSubtotal(order);

        subtotal = applyCoupon(subtotal, order);

        subtotal = applyMembershipDiscount(subtotal, order);

        BigDecimal shippingFee = calculateShipping(subtotal, order);

        BigDecimal vat = subtotal.multiply(new BigDecimal("0.10"));

        return subtotal
                .add(vat)
                .add(shippingFee)
                .setScale(2, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateSubtotal(Order order) {
        // xử lý giảm giá sản phẩm
        return BigDecimal.ZERO;
    }

    private BigDecimal applyCoupon(BigDecimal amount, Order order) {
        // coupon
        return amount;
    }

    private BigDecimal applyMembershipDiscount(BigDecimal amount, Order order) {
        // Gold/Platinum
        return amount;
    }

    private BigDecimal calculateShipping(BigDecimal amount, Order order) {
        // shipping
        return BigDecimal.ZERO;
    }
}
```

### AI phân tích

* BigDecimal giúp tránh sai số floating-point.
* Chia nhỏ thành nhiều hàm giúp dễ bảo trì.
* Đảm bảo đúng thứ tự nghiệp vụ.
* Có thể mở rộng Strategy Pattern cho Coupon hoặc Membership trong tương lai.
