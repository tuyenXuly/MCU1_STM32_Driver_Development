# Overview
- EXTI (External Interrupt Controller) là một bộ điều khiển ngắt ngoài của STM32, có chức năng nhận ngắt từ các chân GPIO hoặc các thiết bị ngoại vi khác, rồi gửi ngắt đến bộ điều khiển ngắt trung tâm NVIC.

- NVIC (Nested Vectored Interrupt Controller) là bộ điều khiển ngắt của bộ xử lý, có nhiệm vụ phân phối và ưu tiên các ngắt.

- **Không phải tất cả ngắt từ ngoại vi đều được gửi trực tiếp đến NVIC**: 
    - Một số thiết bị ngoại vi như RTC hoặc USB gửi ngắt thông qua EXTI. Ví dụ, RTC có ngắt wake-up truyền đến NVIC qua EXTI thay vì kết nối trực tiếp.
    - Tuy nhiên, các ngoại vi khác như SPI,I2C,... có thể gửi ngắt trực tiếp đến NVIC mà không cần đi qua EXTI.

# Cách GPIO cung cấp ngắt cho NVIC
- GPIO cũng gửi ngắt đến NVIC thông qua EXTI.
![](./external_interrupt_GPIO_mapping.png)
- Có thể thấy tất cả các chân thứ 0 như PA0,PB0,PC0,.. đều kết nối với line EXTI0 thông qua 1 bộ chọn kênh - MUX => Do vậy **tại bất kỳ thời điểm nào, bạn chỉ có thể chọn một đầu vào đến đầu ra**.

# External interrupt/event controller block diagram
![](./external_interrupt_controller_block_diagram.png)
- Bộ điều khiển EXTI trong vi điều khiển STM32 cho phép xử lý các ngắt từ các chân GPIO (General Purpose Input/Output). Nó cung cấp khả năng phát hiện các sự kiện như cạnh lên (rising edge) và cạnh xuống (falling edge) trên các chân này. EXTI hỗ trợ tối đa 23 đường ngắt khác nhau, trong đó 16 đường có thể được kết nối với các chân GPIO để tạo ra ngắt cho CPU.
- Bộ điều khiển EXTI bao gồm nhiều thanh ghi quan trọng:

    - **Thanh ghi mặt nạ ngắt (Interrupt Mask Register)**:Kiểm soát việc chuyển giao ngắt của các đường EXTI.
Mỗi bit trong thanh ghi này tương ứng với một đường EXTI; khi bit được đặt thành 1, ngắt từ đường đó không bị che. Mặc định, giá trị là 0, nghĩa là các ngắt bị che.

    - **Thanh ghi lựa chọn kích hoạt cạnh lên (Rising Trigger Selection Register)**:Cấu hình để phát hiện cạnh lên.Ví dụ, để phát hiện cạnh lên trên đường EXTI0, bạn phải đặt bit 0 thành 1.

    - **Thanh ghi lựa chọn kích hoạt cạnh xuống (Falling Trigger Selection Register)**:Tương tự như thanh ghi kích hoạt cạnh lên, nhưng dùng để phát hiện cạnh xuống.

    - **Thanh ghi sự kiện ngắt phần mềm (Software Interrupt Event Register)**: Được sử dụng để tạo ra ngắt thông qua phần mềm.

    - **Thanh ghi chờ (Pending Register)**: Cập nhật trạng thái của sự kiện ngắt.Bit trong thanh ghi này được đặt thành 1 khi sự kiện xảy ra, nhưng lập trình viên phải xóa bit này bằng cách ghi giá trị 1 vào thanh ghi, để thông báo rằng sự kiện đã được xử lý.

- Cách hoạt động của Bộ điều khiển EXTI
Khi có sự kiện ngắt xảy ra (ví dụ: nút bấm), bộ điều khiển EXTI phát hiện sự thay đổi (cạnh lên hoặc cạnh xuống) trên chân tương ứng:

1. **Phát hiện sự kiện**: Khi cạnh lên hoặc cạnh xuống xảy ra, bộ điều khiển EXTI sẽ đặt bit tương ứng trong thanh ghi chờ thành 1.
2. **Gửi tín hiệu đến NVIC (Nested Vectored Interrupt Controller)**: Bit trong thanh ghi chờ được đặt, và cổng OR kết nối với NVIC sẽ tạo ra tín hiệu ngắt.

3. **Xử lý ngắt**: CPU sẽ dừng thực thi mã hiện tại và chuyển đến trình xử lý ngắt tương ứng (ví dụ: EXTI0_IRQHandler).

4. **Xóa trạng thái ngắt**: Sau khi xử lý xong, lập trình viên cần xóa bit trong thanh ghi chờ bằng cách ghi giá trị 1 để tránh ngắt giả **đây là việc làm của lập trình viên để kết thúc 1 ngắt, vi điều khiển sẽ không tự động xóa nó**.

# Ví dụ về Xử lý Ngắt với Mức Ưu Tiên Khác Nhau
Giả sử bạn có một vi điều khiển với hai ngắt như sau:

Ngắt A: Mức ưu tiên cao (ví dụ: ngắt từ cảm biến an toàn).
Ngắt B: Mức ưu tiên thấp (ví dụ: ngắt từ nút nhấn).

**Tình huống**:
Ngắt A xảy ra: Khi cảm biến an toàn phát hiện một sự kiện quan trọng (ví dụ: phát hiện khói), ngắt A sẽ được kích hoạt. Vi điều khiển ngay lập tức chuyển sang thực thi trình xử lý ngắt cho Ngắt A.

Ngắt B xảy ra trong khi đang xử lý Ngắt A: Trong quá trình xử lý ngắt A, người dùng nhấn nút bấm (ngắt B), điều này sẽ kích hoạt ngắt B. Tuy nhiên, vì ngắt A có mức ưu tiên cao hơn, vi điều khiển không thể dừng xử lý ngắt A để xử lý ngắt B ngay lập tức.

**Cách hoạt động của Thanh ghi Chờ**:
Ghi nhận Ngắt B: Khi ngắt B xảy ra, hệ thống sẽ thiết lập bít tương ứng trong thanh ghi chờ (pending register) cho ngắt B, ghi nhận rằng ngắt này đã xảy ra nhưng chưa được xử lý.

Hoàn thành Ngắt A: Sau khi hoàn thành công việc trong trình xử lý ngắt A, vi điều khiển sẽ trở lại chế độ bình thường.

Xử lý Ngắt B: Lúc này, vi điều khiển sẽ kiểm tra thanh ghi chờ và thấy rằng ngắt B đã xảy ra (bít tương ứng trong thanh ghi chờ được thiết lập). Vi điều khiển sẽ chuyển sang xử lý ngắt B.