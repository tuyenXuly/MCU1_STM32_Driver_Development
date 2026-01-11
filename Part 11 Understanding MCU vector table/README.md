# What is MCU Vector table ?
- Có thể hiểu bảng vector là "bảng chứa các vector". Vậy vector ở đây có nghĩa gì? Khi nhắc đến "vector", có thể bạn sẽ nghĩ đến phương hướng hay một cái gì đó liên quan đến chỉ dẫn. Trong lập trình vi điều khiển, "vector" có thể hiểu là "địa chỉ bộ nhớ" hoặc "con trỏ". Như vậy, bảng vector thực chất là bảng chứa các địa chỉ bộ nhớ hoặc con trỏ.

- **Bảng vector dùng để làm gì?** : Bảng này lưu địa chỉ của các trình xử lý ngoại lệ (exception handlers). Ngoại lệ có thể là những ngắt (interrupts) từ bên ngoài hoặc là các ngoại lệ hệ thống do bộ xử lý tự sinh ra. Ví dụ, khi có một ngắt từ ngoại vi (như ngắt của bộ đếm thời gian), vi điều khiển sẽ tìm đến địa chỉ của trình xử lý ngắt đó trong bảng vector.

- **Vị trí của bảng vector trong vi điều khiển** : Bảng này thường được đặt ở vị trí đầu tiên trong bộ nhớ chương trình. Điều này giúp bộ xử lý có thể nhanh chóng tìm đến địa chỉ của các trình xử lý ngắt khi cần.

- **Ví dụ về cách hoạt động của bảng vector** : Giả sử có một ngoại lệ "reset" xảy ra, vi điều khiển sẽ tìm đến địa chỉ của trình xử lý reset trong bảng vector để thực hiện mã lệnh xử lý ngoại lệ này. Địa chỉ này đã được đặt sẵn ở trong bảng vector khi chương trình được biên dịch và tải vào vi điều khiển.

- **Cấu trúc của bảng vector trong code** : Bảng vector này thường được định nghĩa trong file khởi động (startup file) của dự án, file này có thể viết bằng Assembly hoặc C. Các địa chỉ cho các trình xử lý ngoại lệ được đặt trong một mảng hằng số, và mỗi địa chỉ sẽ được liên kết với một hàm cụ thể để xử lý ngoại lệ tương ứng.

![](./vector_table_stm32f401.png)

- Ví dụ về một phần của bảng Vector table của STM32F401 nucleo ở đây mỗi khi có một sự kiện xảy ra thì vi điều khiển sẽ tìm đến địa chỉ của trình xử lý ở cột Address. ở đây sẽ lưu các trình xử lý tương ứng với các sự kiện đó . Ví dụ 1 con trỏ hàm xử lý I2C , Reset ,.........

Giải thích thêm : 
**Ngoại lệ hệ thống (system exception)** là các sự kiện đặc biệt xảy ra trong quá trình hoạt động của vi điều khiển, **khiến bộ xử lý phải tạm dừng chương trình chính để thực hiện các tác vụ xử lý ngoại lệ**. Các ngoại lệ này chủ yếu liên quan đến các tình huống cần xử lý ngay lập tức và thường có độ ưu tiên cao hơn các tác vụ bình thường. Trong nhiều hệ thống, các ngoại lệ hệ thống được dùng để xử lý các sự cố phần cứng hoặc điều kiện đặc biệt.
Ví dụ về một số ngoại lệ hệ thống hay gặp :
- **Reset**: Đây là ngoại lệ hệ thống cơ bản nhất, xảy ra khi bộ xử lý được khởi động lại, có thể do nhấn nút reset, hoặc mất nguồn và khởi động lại. Khi ngoại lệ reset xảy ra, vi điều khiển sẽ truy cập vào Reset_Handler trong bảng vector để thực hiện các bước khởi tạo.

- **NMI (Non-Maskable Interrupt)**: Đây là một dạng ngắt không thể bị vô hiệu hóa (non-maskable), thường dùng cho các lỗi nghiêm trọng như lỗi bộ nhớ, lỗi hệ thống nguồn, hoặc các lỗi phần cứng không thể bỏ qua. Khi có NMI, vi điều khiển sẽ dừng mọi tác vụ để xử lý lỗi này.

- **Hard Fault**: Xảy ra khi có lỗi nghiêm trọng mà vi điều khiển không thể tiếp tục thực hiện chương trình, ví dụ như lỗi truy cập bộ nhớ không hợp lệ. Các lỗi này thường do lập trình viên hoặc do lỗi phần cứng.

- **Memory Management Fault**: Xảy ra khi có vấn đề về quản lý bộ nhớ, ví dụ như khi chương trình cố truy cập vào vùng bộ nhớ chưa được cấp phát hoặc đã bị khóa.

- **Bus Fault**: Liên quan đến lỗi trong quá trình truyền dữ liệu trên bus (giao tiếp giữa các thành phần trong vi điều khiển). Lỗi này có thể do địa chỉ bus không hợp lệ hoặc do xung đột trên bus.

- **Usage Fault**: Xảy ra khi có lỗi về cú pháp hoặc thao tác không hợp lệ, chẳng hạn như thực hiện một lệnh không hợp lệ hoặc chia cho 0.

and ......