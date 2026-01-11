# CLocks
- Clock (xung nhịp) là thành phần quan trọng trong vi điều khiển vì nó điều phối hoạt động của tất cả các thành phần kỹ thuật số. 
Vi điều khiển hoạt động đồng bộ với xung nhịp, nếu không có xung nhịp thì các thành phần kỹ thuật số sẽ không hoạt động.
- Clock thực chất là các tín hiệu sóng vuông có tần số nhất định, và việc chọn tần số xung nhịp phù hợp là rất quan trọng cho từng ứng dụng, đặc biệt là các ứng dụng tiêu thụ năng lượng thấp.
- Vi điều khiển STM32F407 (hoặc các vi điều khiển khác) sử dụng 3 nguồn xung nhịp chính:

    - `Crystal oscillator`: Bộ dao động thạch anh, là thành phần ngoại vi, được kết nối bên ngoài vi điều khiển để cung cấp xung nhịp.(External to the MCU)
    - `RC oscillator`: Bộ dao động RC, được tích hợp sẵn bên trong vi điều khiển, không cần kết nối ngoại vi.(InternalNternal to the MCU)
    - `PLL (Phase Locked Loop)`: Là mạch tạo xung nhịp bên trong vi điều khiển, có khả năng tạo ra tần số cao hơn từ nguồn xung nhịp có tần số thấp.(Internal to the MCU)
