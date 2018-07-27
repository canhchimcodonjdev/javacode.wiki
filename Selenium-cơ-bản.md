# Ứng dụng
Selenium là một thư viện cho phép người dùng điều khiển nhiều web browser như firefox, chrome...
# Sử dụng cơ bản nhất
## 1. Mở trình duyệt web
Trong phạm vi sử dụng 2 web browser firefox và chrome
### 1.1 Firefox, từ firefox 47 trở về sau cần dùng gecko driver, tốn rất nhiều ram va hoạt động chậm chạp. Đối với phiên bản trước 47
```
FirefoxDriver ffdriver = new FirefoxDriver();
```
```
String firefoxbinary = "/path/to/firefox binary";
String fireprofile= "/path/to/firefox profile";
FirefoxDriver ffdriver = new FirefoxDriver(new FirefoxBinary(new File(firefoxbinary )),new FirefoxProfile(new File(fireprofile)));
```
### 1.2 Cần xem xét phiên bản chrome để chọn chromedriver hợp lí

## 2. Truy cập đường link
## 3. Duyệt tìm dữ liệu
## 4. Xử lí form
## 5. Đóng trình duyệt web