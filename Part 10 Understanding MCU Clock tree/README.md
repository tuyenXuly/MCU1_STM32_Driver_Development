# Understanding clock source and HSE
- Các nguồn xung nhịp trên vi điều khiển . Ba nguồn xung nhịp chính là HSI, HSE và PLL:

    - **HSI là "High Speed Internal"** - bộ dao động RC tích hợp bên trong vi điều khiển.
    - **HSE là "High Speed External" - tinh thể ngoài (ví dụ 8MHz trên Discovery board)**.
    - **PLL là mạch điều khiển xung bằng pha**, cho phép tăng hoặc giảm tần số từ HSI hoặc HSE.

- HSE trên các board khác nhau
    - Trên Discovery board, HSE là 8MHz từ tinh thể onboard. Trong khi đó, trên Nucleo board, HSE cũng là 8MHz nhưng lấy từ mạch ST-LINK (thay vì tinh thể).Discovery board có tinh thể gắn sẵn nên không cần cấu hình thêm.Nucleo board lấy HSE từ ST-LINK.

### HSI and RCC registers
- HSI là đồng hồ nội RC của microcontroller với giá trị mặc định là 16MHz. Đây là xung nhịp mặc định sau khi microcontroller khởi động lại hoặc sau khi có reset hệ thống. HSI không yêu cầu sử dụng crystal, do đó hệ thống có thể chạy ngay mà không cần cấu hình thêm.
- HSI có thể được thay đổi qua cấu hình mã nguồn để chuyển sang HSE (High-Speed External) hoặc PLL (Phase-Locked Loop). Trong cấu hình mặc định, HSE và PLL không hoạt động cho đến khi được bật qua mã.

- SYSCLK và các xung nhịp phụ: SYSCLK là xung nhịp hệ thống chính, từ đó các xung nhịp khác như HCLK (AHB Clock) và PCLK (APB Clock) được tạo ra với bộ chia tương ứng (prescaler) nhằm giới hạn xung nhịp theo quy định. Ví dụ, HCLK sẽ điều khiển các ngoại vi trên AHB như GPIO, còn APB1 và APB2 có xung nhịp giới hạn lần lượt là 42MHz và 84MHz.

- PLL và vai trò của nó: PLL là bộ khuếch đại xung nhịp, được sử dụng khi cần tốc độ cao hơn HSI hoặc HSE. PLL có thể lấy xung nhịp từ HSI hoặc HSE, sau đó khuếch đại lên qua bộ chia và bộ nhân. Khi cần xung nhịp cao hơn 16MHz, hệ thống có thể chọn PLL làm nguồn xung nhịp chính cho SYSCLK.

- Tất cả các bộ chia AHB và APB được cấu hình trong các **thanh ghi RCC** của microcontroller. Nếu xung nhịp của hệ thống đáp ứng yêu cầu, không cần thiết lập thêm các bộ chia; nếu không, có thể tùy chỉnh để đảm bảo hệ thống hoạt động ổn định.

- Và trong bộ vi điều khiển STM32, **đồng hồ ngoại vi được quản lý thông qua các thanh ghi RCC**. Vì vậy, trong vi điều khiển STM32 có một thiết bị ngoại vi RCC, thực chất là một thiết bị ngoại vi hệ thống, giờ đây thiết bị ngoại vi đó được sử dụng để quản lý đồng hồ cho các miền khác nhau của vi điều khiển.

### Peripheral clock Configuration
- Trong hầu hết các vi điều khiển hiện đại, trước khi sử dụng bất kỳ thiết bị ngoại vi nào, bạn phải **kích hoạt xung nhịp ngoại vi (peripheral clock)** của nó bằng cách sử dụng các **peripheral clock registers (thanh ghi điều khiển xung nhịp ngoại vi)**.

- Theo thiết kế của vi điều khiển, xung nhịp ngoại vi của hầu hết các thiết bị ngoại vi sẽ bị **vô hiệu hóa theo mặc định để tiết kiệm năng lượng**. Vì vậy, khi khởi động vi điều khiển, **xung nhịp ngoại vi của hầu hết các thiết bị ngoại vi sẽ bị vô hiệu hóa**.

- Trước khi làm việc với bất kỳ thiết bị ngoại vi nào, bạn cần phải kích hoạt xung nhịp của nó. Thiết bị ngoại vi sẽ không nhận hoặc phản hồi các giá trị cấu hình của bạn cho đến khi bạn kích hoạt xung nhịp ngoại vi của nó.

- Trong các vi điều khiển STM32, xung nhịp ngoại vi được quản lý thông qua các **RCC peripheral(thanh ghi RCC)**. Vì vậy, trong vi điều khiển STM32, có một ngoại vi RCC (Reset and Clock Control) là một hệ ngoại vi, được sử dụng để quản lý xung nhịp cho các lĩnh vực khác nhau của vi điều khiển.