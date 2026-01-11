# MCU Bus Interfaces
- Bộ xử lý(ARM cotex) và các thiết bị ngoại vi(UART,I2C,GPIO,SPI,Flash,...) giao tiếp qua các giao diện bus
![](./stm32f401_block_diagram.png)
- Về cơ bản bộ xử lý nào cũng cũng cung cấp 3 giao diện bus đó là :
    - I-BUS(Instruction bus) : Dùng để lấy lệnh từ không gian bộ nhớ mã (Code memory) trong flash.
    - D-BUS(Data bus) :  Dùng để truy cập dữ liệu và truy cập gỡ lỗi đến không gian bộ nhớ mã bên trong flash.
    - S-BUS(System bus) : Dùng cho việc lấy lệnh, truy cập dữ liệu và gỡ lỗi đến các khoảng địa chỉ khác.Đối với các truy cập đồng thời, thứ tự phân bổ theo độ ưu tiên giảm dần là:
        - Truy cập dữ liệu.
        - Lấy lệnh và vector.
        - Gỡ lỗi.
- Dữ liệu hằng (const) và các lệnh chương trình sẽ được lưu trong bộ nhớ Flash. Bộ nhớ SRAM lưu trữ dữ liệu có thể thay đổi trong quá trình chạy chương trình.   
- Có thể thấy rằng hầu hết các vùng nhớ của các ngoại vi nằm ngoài khoảng truy cập của I-BUS và D-BUS . Do vậy nó được truy cập qua S-BUS
- AHB: Viết tắt của Advanced High-performance Bus, là một giao thức bus thiết kế cho việc truyền dữ liệu tốc độ cao giữa các thiết bị trong vi điều khiển và vi xử lý.Các ngoại vi thường sử dụng như : GPIO, Camera,...
- APB: Viết tắt của Advanced Peripheral Bus, là một giao thức bus được sử dụng cho các thiết bị ngoại vi, thiết kế để cung cấp một kết nối đơn giản và chi phí thấp với tốc độ thấp hơn so với AHB.Các ngoại vi thường sử dụng là : UART,I2C,SPI,...
## một số kiến thức về Bus
1. System Bus không được kết nối với bộ nhớ Flash có thể nhìn xuống giao diện kết nối của flash như hình bên dưới.Flash thực sự kết nối với Core thông qua I-bus và D-bus
![](./flash_memory_interfaces.png)
2. SRAM thực sự được kết nối với S-bus
3. Vi xử lý có thể giao tiếp đồng thời với SRAM và FLASH cùng 1 lúc do với FLASH nó dùng I-bus và D-bus còn SRAM là S-bus

## Bus matrix
- Bus Matrix là một mạch điện tử phức tạp trong vi điều khiển, giúp quản lý việc giao tiếp giữa các master (bộ xử lý hoặc các thiết bị như DMA, Ethernet) và các slave (bộ nhớ SRAM, Flash, các thiết bị ngoại vi).

- Bus Matrix cung cấp nhiều bus AHB cho phép các master kết nối và giao tiếp với nhiều slave khác nhau thông qua các bus chuyên dụng như D-Bus, I-Bus và S-Bus. Tùy thuộc vào cấu hình, mỗi bus sẽ có quyền truy cập vào một số slave nhất định, tối ưu hóa quá trình truyền dữ liệu trong hệ thống.

- Ví dụ:

    - D-Bus có thể truy cập vào nhiều loại bộ nhớ như SRAM, Flash.
    - I-Bus thường chỉ truy cập vào Flash.
    - S-Bus không thể truy cập vào Flash nhưng được sử dụng cho các thiết bị ngoại vi tốc độ cao như USB.
- Bus Matrix đảm bảo rằng các thành phần trong vi điều khiển có thể giao tiếp một cách hiệu quả và không bị xung đột.