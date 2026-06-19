# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Nội dung Prompt sau khi tối ưu

```text
Bạn là một lập trình viên Java có kinh nghiệm về bảo mật ứng dụng.

Hãy viết một class Java có tên VNPayPaymentService để tích hợp thanh toán trực tuyến với VNPay.

Yêu cầu:
1. Viết mã nguồn Java hoàn chỉnh, có cấu trúc rõ ràng và dễ bảo trì.

2. Tuyệt đối không hardcode bất kỳ thông tin nhạy cảm nào trong mã nguồn, bao gồm:
- API Key.
- Hash Secret.
- Access Token.
- Mật khẩu.
- Thông tin xác thực thanh toán.

3. Hãy sử dụng biến môi trường (Environment Variable) thông qua System.getenv() để lấy giá trị cấu hình bảo mật.

Ví dụ:
- VNPAY_HASH_SECRET lấy từ biến môi trường.
- VNPAY_URL lấy từ biến môi trường hoặc cấu hình an toàn.

4. Thêm logic kiểm tra:
- Nếu biến môi trường không tồn tại (null).
- Hoặc giá trị biến môi trường rỗng.

Thì phải ném ra ngoại lệ phù hợp để ngăn hệ thống chạy khi thiếu cấu hình bảo mật.

5. Không sử dụng trực tiếp các giá trị bí mật được cung cấp trong prompt.

6. Code sinh ra cần đảm bảo:
- Có xử lý lỗi.
- Dễ mở rộng.
- Tuân thủ nguyên tắc bảo mật khi triển khai thực tế.

public class VNPayPaymentService {

    private final String hashSecret;
    private final String vnpUrl;


    public VNPayPaymentService() {

        this.hashSecret = getRequiredEnv("VNPAY_HASH_SECRET");
        this.vnpUrl = getRequiredEnv("VNPAY_URL");
    }


    /**
     * Lấy giá trị từ biến môi trường
     * Nếu không tồn tại hoặc rỗng sẽ dừng ứng dụng
     */
    private String getRequiredEnv(String key) {

        String value = System.getenv(key);

        if (value == null || value.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Missing required environment variable: " + key
            );
        }

        return value;
    }


    /**
     * Xử lý tạo giao dịch thanh toán VNPay
     */
    public String createPayment(
            String transactionId,
            long amount
    ) {

        if (transactionId == null || transactionId.isEmpty()) {
            throw new IllegalArgumentException(
                    "Transaction ID cannot be empty"
            );
        }


        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be greater than zero"
            );
        }


        // Logic tạo request VNPay
        // Sử dụng hashSecret để ký dữ liệu
        // Không lưu hoặc hiển thị secret ra ngoài


        return "Payment request created at: " + vnpUrl;
    }
}