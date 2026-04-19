# Bài 4: Form Đăng ký Nhà bán hàng 3 bước (Wizard Form)

## Phần 1 - Phân tích & Đề xuất đa giải pháp

Để mang dữ liệu xuyên suốt 3 trang HTML trong một hệ thống Web, chúng ta có 2 cách phổ biến:

**Giải pháp 1: Dùng thẻ `<input type="hidden">` (Lưu trạng thái ở phía Client)**
- Khi người dùng hoàn thành Bước 1 và submit, Server nhận dữ liệu và trả về giao diện Bước 2.
- Trong giao diện Bước 2, Server chèn các dữ liệu của Bước 1 vào các thẻ `<input type="hidden">`.
- Khi submit Bước 2, tất cả dữ liệu từ Bước 1 (trong hidden) và Bước 2 sẽ được đẩy lên Server. Quá trình lặp lại cho tới Bước 3.

**Giải pháp 2: Dùng Annotation `@SessionAttributes` của Spring (Lưu trạng thái ở phía Server)**
- Một đối tượng Form chung (ví dụ: `RegistrationForm`) được khai báo với `@ModelAttribute` và gắn thêm `@SessionAttributes("registrationForm")` trên Controller.
- Khi người dùng qua từng bước, dữ liệu tự động được cập nhật vào đối tượng này và lưu trữ trong bộ nhớ Session của Server.
- Khi hoàn tất ở Bước 3, dữ liệu được lấy từ Session lưu vào Database, sau đó Session phải được dọn dẹp để giải phóng bộ nhớ.

---

## Phần 2 - So sánh & Lựa chọn

| Tiêu chí | Giải pháp 1: `<input type="hidden">` | Giải pháp 2: `@SessionAttributes` |
| --- | --- | --- |
| **Bảo mật (Chống F12 sưả dữ liệu)** | **Rất yếu.** Khách hàng có thể dễ dàng dùng F12 (DevTools) để thay đổi dữ liệu của các bước trước đó trước khi nhấn "Hoàn tất". | **Rất cao.** Dữ liệu các bước trước nằm an toàn trên RAM của Server. Khách không thể can thiệp qua trình duyệt. |
| **Độ phức tạp khi code** | **Phức tạp dần ở View.** Phải viết rất nhiều thẻ input ẩn ở mỗi trang. Nếu có 50 trường, trang cuối cùng sẽ chứa cả 50 input ẩn. | **Rất nhàn.** Mọi thứ Spring Framework tự lo việc quản lý và gom dữ liệu vào chung một Object. Code rất gọn gàng. |
| **Rủi ro phình bộ nhớ Server (Tràn RAM)** | **Không có rủi ro.** Server không giữ trạng thái nào. User bỏ dở đăng ký cũng không sao. | **Rủi ro cao (Bẫy dữ liệu).** Nếu 1000 người vào Bước 1 rồi bỏ ngang, Session vẫn ngậm dữ liệu đó cho tới khi hết hạn (ví dụ 30 phút), gây thất thoát RAM. |

**Chốt giải pháp:**  
Với hệ thống lớn quan trọng (đăng ký làm đối tác/nhà bán hàng), **Bảo mật** là ưu tiên số 1, không được phép để lộ hoặc bị chỉnh sửa giá trị qua HTML. Vì vậy **Giải pháp 2: @SessionAttributes** là lựa chọn tuyệt vời và an toàn nhất, nhưng bắt buộc phải có cơ chế hủy Session một cách chính xác sau khi việc lưu trữ thành công để triệt tiêu nhược điểm là tràn RAM. Chúng ta cũng có thể cấu hình thời gian sống của tài nguyên Session ngắn đi nếu cần.

---

## Phần 3 - Thiết kế & Triển khai (Spring MVC)

Dưới đây là thiết kế Controller áp dụng `@SessionAttributes`, quản lý state qua 3 bước và quan trọng nhất là **dọn dẹp bộ nhớ** lưu vào DB ở Bước 3.

### Tạo đối tượng DTO chứa dữ liệu

```java
package sessioncookie.ss09_ex01.model;

public class MerchantRegistrationForm {
    // Bước 1: Thông tin cá nhân
    private String fullName;
    private String phoneNumber;
    
    // Bước 2: Thông tin Gian hàng
    private String shopName;
    private String businessDomain;

    // Getter and Setter
    public String getFullName() { return fullName; }
    public void setFullName(String fullName) { this.fullName = fullName; }
    public String getPhoneNumber() { return phoneNumber; }
    public void setPhoneNumber(String phoneNumber) { this.phoneNumber = phoneNumber; }
    public String getShopName() { return shopName; }
    public void setShopName(String shopName) { this.shopName = shopName; }
    public String getBusinessDomain() { return businessDomain; }
    public void setBusinessDomain(String businessDomain) { this.businessDomain = businessDomain; }
}
```

### Bộ định tuyến và Xử lý Luồng (Controller)
```java
package sessioncookie.ss09_ex01.controller;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.bind.support.SessionStatus;
import sessioncookie.ss09_ex01.model.MerchantRegistrationForm;

@Controller
@RequestMapping("/merchant/register")
// 1. Chỉ định Spring giữ attribute "merchantForm" này lại trong Session thay vì bị hủy sau mỗi request
@SessionAttributes("merchantForm")
public class MerchantRegistrationWizardController {

    // Tạo form mới tinh khi session chưa có
    @ModelAttribute("merchantForm")
    public MerchantRegistrationForm setupForm() {
        return new MerchantRegistrationForm();
    }

    // ============= BƯỚC 1 =============
    @GetMapping("/step1")
    public String step1Form() {
        return "step1"; // Hiển thị form Bước 1
    }

    @PostMapping("/step1")
    public String processStep1(@ModelAttribute("merchantForm") MerchantRegistrationForm form) {
        // Validation thông tin cá nhân ở đây...
        return "redirect:/merchant/register/step2"; 
    }

    // ============= BƯỚC 2 =============
    @GetMapping("/step2")
    public String step2Form() {
        return "step2"; // Hiển thị form Bước 2
    }

    @PostMapping("/step2")
    public String processStep2(@ModelAttribute("merchantForm") MerchantRegistrationForm form) {
        // Validation thông tin gian hàng ở đây...
        return "redirect:/merchant/register/step3"; 
    }

    // ============= BƯỚC 3 =============
    @GetMapping("/step3")
    public String step3Form() {
        return "step3"; // Hiển thị màn hình confirm lấy thông tin từ "merchantForm" trong session
    }

    @PostMapping("/step3")
    public String processStep3(
        @ModelAttribute("merchantForm") MerchantRegistrationForm form, 
        SessionStatus sessionStatus
    ) {
        // 1. Lưu DB 1 LẦN DUY NHẤT VỚI DỮ LIỆU GOM TỪ 3 BƯỚC
        System.out.println("Lưu DB: Nhà bán " + form.getFullName() + " - Shop: " + form.getShopName());

        // 2. [QUAN TRỌNG] DỌN DẸP BỘ NHỚ (Xử lý bẫy tràn RAM)
        // Lệnh này đánh dấu là tiến trình đã xong, Spring sẽ lập tức xóa "merchantForm" 
        // khỏi RAM (Session). Nếu không có lệnh này, rác session sẽ kẹt lại rất lâu!
        sessionStatus.setComplete();

        return "redirect:/merchant/register/success";
    }
    
    @GetMapping("/success")
    public String success() {
        return "success";
    }
}
```

### Phân tích kỹ lưỡng cách dọn dẹp bẫy dữ liệu
1. Khi Controller đánh dấu `@SessionAttributes("merchantForm")`, mỗi lượt người dùng kết nối, Server phải tốn không gian RAM cấp phát cho Object này đối với session đó.
2. Nếu hàng nghìn nhà cung cấp điền bước 1 xong tắt web bỏ ngang tiến trình, RAM có thể bị lấp đầy bởi các Session giữ các form dang dở.
3. Khi luồng kết thúc (Lưu DB), Object `sessionStatus` được tiêm vào, method `sessionStatus.setComplete()` chịu trách nhiệm xóa sạch attribute được chỉ định `merchantForm` ra khỏi session, đảm bảo thu hồi trực tiếp rác dữ liệu ngay khi tác vụ hoàn thành.
