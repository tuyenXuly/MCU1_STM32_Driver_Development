# GPIO programming structure
- GPIO pin, viết tắt của General Purpose Input Output (đầu vào/đầu ra đa năng), là một trong những khái niệm đầu tiên được làm quen mỗi khi 
tìm hiểu về bất kỳ 1 dòng vi điều khiển nào.
- Việc sử dụng GPIO không chỉ giới hạn ở việc điều khiển đèn LED mà còn có thể được sử dụng để đọc tín hiệu số, tạo ra các xung kích hoạt cho các thành phần bên ngoài, kích hoạt ngắt, đánh thức vi xử lý và nhiều tác vụ khác.
- Một GPIO Port là một tập hợp của một số lượng cố định các Pin I/O, tương tự như một cảng biển có vài chiếc thuyền. Trong hình này, bạn có thể thấy rằng GPIO port A là một tập hợp của 16 chân I/O.
![](./pin_and_port.png)

# GPIO behind the scene
- Các chân GPIO bên trong vi điều khiển được triển khai với hai bộ đệm:

    - **Bộ đệm đầu ra(Output buffer)**: điều khiển khi chân ở chế độ xuất dữ liệu.
    - **Bộ đệm đầu vào(Input buffer)**: điều khiển khi chân ở chế độ nhận dữ liệu.
    - **Đường “enable” (kích hoạt)(Enable line)**: kiểm soát bộ đệm nào sẽ hoạt động.
    ![](./GPIO_in_microcontroller.png)
# GPIO Output buffer
- Bộ đệm đầu ra trong GPIO gồm hai transistor PMOS (ở phía trên) và NMOS (ở phía dưới), được kết nối để điều khiển tín hiệu ra của chân GPIO. Khi điều khiển chân GPIO, chúng ta sử dụng logic đảo chiều, nên:

    - Khi muốn ghi 1 (mức cao) vào chân GPIO, một 0 sẽ được nạp vào transistor, điều này kích hoạt T1 (PMOS) và vô hiệu hóa T2 (NMOS). Lúc này, chân GPIO sẽ cho ra giá trị 1 vì được kéo lên mức cao.

    - Ngược lại, khi muốn ghi 0 (mức thấp) vào chân GPIO, 1 sẽ nạp vào transistor, kích hoạt T2 và vô hiệu hóa T1. Kết quả là chân GPIO bị kéo xuống đất, cho giá trị 0
![](./output_buffer.png)

# GPIO Input mode
## GPIO input mode with high impedance state 
- Chế độ đầu vào GPIO với trạng thái trở kháng cao (High Impedance).Trở kháng cao, còn được gọi là trạng thái HI-Z, thực chất là khi chân GPIO **không được kết nối với điện áp cao (VCC) hay nối đất (GND)**, tức là chân đang ở trạng thái thả "nổi" (floating state).
![](./input_mode_floating.png)

- Lưu ý rằng sau khi cấp nguồn cho MCU, **mặc định tất cả các chân GPIO sẽ ở chế độ đầu vào với trạng thái HI-Z (trạng thái nổi)**. Điều này đúng với hầu hết các vi điều khiển. 

- Giữ chân ở trạng thái nổi có thể dẫn đến **dòng rò, gây tiêu thụ năng lượng cao hơn**.

## GPIO input mode with Pull Up / Pull Down
![](./input_mode_pullUp_pullDown.png)
- Trong sơ đồ đơn giản, trạng thái nổi (floating) được tránh bằng cách kích hoạt một điện trở kéo lên hoặc kéo xuống nội bộ. Trong hình đầu tiên, điện trở kéo lên nội bộ được kích hoạt, đưa chân GPIO lên điện áp cao. Trong hình thứ hai, điện trở kéo xuống nội bộ được kích hoạt, kéo chân GPIO xuống mức đất.

- Cách kích hoạt điện trở kéo lên hoặc kéo xuống nội bộ, bằng cách cấu hình các thanh ghi cấu hình cho phép bạn điều chỉnh điện trở kéo lên hoặc kéo xuống.

- Việc giữ các chân GPIO không sử dụng ở một trong các trạng thái này là an toàn hơn,**giúp chúng tránh khỏi những biến động điện áp, có thể gây ra dòng rò**.

# GPIO Output Mode
## GPIO output mode with open drain state
- Cấu hình đầu ra open-drain thực chất là khi transistor PMOS ở trên cùng bị vô hiệu hóa.Có nghĩa là nó không còn tồn tại nữa.Lúc này **chỉ còn lại một transistor NMOS duy nhất**.
![](./output_mode_opendrain.png)

- Khi transistor NMOS này được bật, chân GPIO sẽ được kéo xuống đất. Và khi transistor NMOS này tắt, đầu ra của transistor sẽ ở trạng thái mở.Đó là lý do tại sao nó được gọi là open-drain.

- Kết quả là, cấu hình **đầu ra open-drain chỉ có khả năng kéo chân xuống đất, nhưng không có khả năng kéo lên**. Điều này có nghĩa là nó chỉ có 2 trạng thái: hoặc là đất (ground) hoặc là mở (float), mà thực sự không có ích gì.

- Đầu ra open-drain sẽ vô dụng cho đến khi bạn cung cấp khả năng kéo lên bằng cách sử dụng một điện trở kéo lên, bằng cách kích hoạt một điện trở kéo lên nội bộ hoặc một điện trở kéo lên bên ngoài.
**Vì vậy, nếu không có điện trở kéo lên áp dụng cho chế độ open-drain, chế độ này hoàn toàn vô dụng.**
![](./open_drain.png)
- Ngày nay, hầu hết các vi điều khiển (MCU) đều hỗ trợ điện trở kéo lên nội bộ cho mỗi chân GPIO.

- Bạn chỉ cần sử dụng thanh ghi cấu hình GPIO để kích hoạt hoặc vô hiệu hóa chúng. Nếu MCU của bạn không hỗ trợ điện trở kéo lên nội bộ có thể nghĩ đến việc thêm một điện trở kéo lên bên ngoài.

## GPIO output mode with push pull state
- Đây là cấu hình mặc định của bất kỳ chân GPIO nào khi cấu hình chân đó ở chế độ đầu ra. (Còn ban đầu khi bật một cổng GPIO, mặc định các chân của nó sẽ ở chế độ đầu vào.)
![](./output_mode_pushpull.png)
- Để kéo đầu ra lên mức cao trong cấu hình open-drain,cần một điện trở kéo lên, nếu không, chân sẽ ở trạng thái mở (floating).Nhưng trong cấu hình push-pull,**không cần bất kỳ điện trở kéo lên hoặc kéo xuống nào!**

- Đầu ra push-pull thực sự sử dụng hai transistor. Mỗi transistor sẽ được bật để điều khiển đầu ra đến mức thích hợp.Transistor ở trên cùng PMOS sẽ được bật khi đầu ra cần được kéo lên mức CAO .Và transistor ở dưới NMOS sẽ được bật khi đầu ra cần xuống thấp.

# Optimizing I/O power consumption
- Đầu tiên, hãy lấy trường hợp của một chân đầu vào không phải là floating, mà được cố định ở mức VCC hoặc đất. Đây là mạch đệm đầu vào bên trong MCU. Khi chân được đưa đến mức điện áp cao, lúc này điện áp là thấp do bộ đảo, kết quả là T1 được bật và T2 bị tắt. Do đó, không có đường dẫn nào cho dòng điện đến đất.Và ngược lại cũng vậy
![](./current_pullUp_pullDown.png)
- Bây giờ hãy đến với trạng thái floating. Trong trường hợp này, điện áp đầu vào không được cố định. Do tiếng ồn từ mạch, điều xảy ra là điện áp đầu vào có thể dao động giữa 50% hoặc 70% của VCC, đến 30% của VCC.
- **Điều này thực sự làm cho cả hai transistor PMOS và CMOS đều được bật**.Kết quả là một lượng nhỏ dòng điện sẽ chảy xuống đất theo đường dẫn như hình.
![](./current_floating.png)