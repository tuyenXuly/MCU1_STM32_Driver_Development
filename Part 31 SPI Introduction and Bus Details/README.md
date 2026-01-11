# SPI Introduction
- SPI viết tắt của **Serial Peripheral Interface** (Giao diện ngoại vi nối tiếp)
- Bus SPI cho phép việc truyền thông giữa **một thiết bị chủ (master)** và **một hoặc nhiều thiết bị tớ (slave)**
![](./Pictures/spi_bus.png)
- SPI sử dụng 4 chân I/O chuyên dụng để giao tiếp với các thiết bị bên ngoài:
    - **MISO (Master In / Slave Out)**: Chân dữ liệu "Vào Master / Ra từ Slave". Trong trường hợp thông thường, chân này được dùng để truyền dữ liệu khi ở chế độ Slave và nhận dữ liệu khi ở chế độ Master.
    - **MOSI (Master Out / Slave In)**: Chân dữ liệu "Ra từ Master / Vào Slave". Trong trường hợp thông thường, chân này được dùng để truyền dữ liệu khi ở chế độ Master và nhận dữ liệu khi ở chế độ Slave.
    - **SCK (Serial Clock)**: Chân ngõ ra xung nhịp nối tiếp đối với thiết bị Master và là chân ngõ vào đối với các thiết bị Slave.
    - **NSS (Slave Select)**: Chân chọn thiết bị Slave. Tùy thuộc vào các thiết lập của SPI và chân NSS, chân này có thể được sử dụng để lựa chọn một thiết bị Slave riêng lẻ để thực hiện truyền thông.
![](./Pictures/spi_interface.png)
- **Lưu ý quan trọng**: Trong giao thức SPI, **Master là bên duy nhất tạo ra xung nhịp**. Slave chỉ nhận xung nhịp, vì vậy Slave không có quyền kiểm soát đối với xung nhịp nối tiếp do Master tạo ra. Nếu không có xung nhịp này, việc giao tiếp SPI hoàn toàn không thể diễn ra. Đó là lý do tại sao khi giao tiếp không hoạt động, mẹo gỡ lỗi (debug) đầu tiên là kiểm tra xem Master có thực sự tạo ra xung nhịp hay không.
## Distance, CLock and Application
- SPI thường được sử dụng để giao tiếp với các thiết bị yêu cầu **tốc độ truyền dữ liệu cao** , chẳng hạn như: Serial Flash, EEPROM, màn hình LCD/TFT, ADC/DAC tốc độ cao và các cảm biến có băng thông lớn (ví dụ cảm biến hình ảnh, cảm biến IMU tốc độ cao).
- Trong thực tế SPI có thể hoạt động từ vài hundreds of kHz cho đến vài chục MHz.
- **Về khoảng cách truyền**, SPI chỉ phù hợp cho kết nối ngắn. Trong thực tế thiết kế, khoảng cách khuyến nghị cho SPI thường là dưới 30 cm để đảm bảo tín hiệu ổn định và méo xung thấp. Khoảng cách tối đa có thể đạt dưới 3 m (~10 feet) nếu tốc độ xung clock được giảm đáng kể và chất lượng dây dẫn tốt.
- Chính vì giới hạn này, SPI thường được sử dụng trong cùng một PCB hoặc giữa các module đặt rất gần nhau.

![](./Pictures/spi_vs_other_protocols.png)
## Importance of SPI slave select pin
- Mỗi khi Master muốn giao tiếp với Slave, **bước đầu tiên và bắt buộc** là Master phải chọn Slave bằng cách dùng **một chân GPIO để kéo chân Slave Select (CS/NSS) của Slave xuống mức thấp (GND)**.
![](./Pictures/slave_select_pin.png)
- Nếu chân Slave Select không ở mức LOW, **các chân dữ liệu của Slave sẽ ở trạng thái trở kháng cao - High Impedance (HI-Z)**, nghĩa là **Slave không truyền, không nhận và không phản hồi bất kỳ dữ liệu nào từ Master**.
## Minimal SPI Bus Configuration
- Tùy thuộc vào ứng dụng cụ thể, **không bắt buộc phải sử dụng đầy đủ bốn chân SPI**.
- Trong một số ứng dụng, bus SPI có thể chỉ bao gồm 2 dây. Một dây dùng cho xung clock, và dây còn lại dùng cho truyền dữ liệu đồng bộ.
- Ví dụ như: 
    - Chỉ có một Slave duy nhất
    - Ứng dụng chỉ yêu cầu Master gửi dữ liệu và Slave nhận dữ liệu
![](./Pictures/minimal_spi_bus_configuration.png)
## Behind-the-scenes operation 
- Trong mỗi ngoại vi SPI, sẽ **có một thanh ghi dịch**, và **giao tiếp SPI dựa hoàn toàn trên thanh ghi dịch** này.
- SPI là truyền thông nối tiếp đồng bộ Master tạo xung clock (SCK). Mỗi xung clock:
    - 1 bit từ Master → Slave (qua MOSI)
    - 1 bit từ Slave → Master (qua MISO)
- Tức là mỗi lần ghi dữ liệu SPI cũng chính là đồng thời cũng đọc được dữ liệu.
![](./Pictures/spi_operation.png)
- Nếu muốn chỉ gửi, vẫn phải đọc và bỏ dữ liệu nhận được. 
- Nếu muốn chỉ đọc thì phải gửi dữ liệu “dummy” để tạo xung clock