### 1. Cross-site scripting (XSS) là gì?
- Cross-site scripting (còn được gọi là XSS) là một lỗ hổng bảo mật web cho phép kẻ tấn công xâm phạm các tương tác của người dùng với một ứng dụng dễ bị tổn thương. Nó cho phép kẻ tấn công vượt qua chính sách cùng nguồn (Same-Origin Policy), vốn được thiết kế để tách biệt các website khác nhau với nhau. Các lỗ hổng Cross-site scripting thường cho phép kẻ tấn công giả mạo người dùng hợp lệ, thực hiện bất kỳ hành động nào mà người dùng đó có thể thực hiện và truy cập bất kỳ dữ liệu nào mà người dùng có quyền truy cập. Nếu người dùng nạn nhân có quyền truy cập đặc biệt trong ứng dụng, thì kẻ tấn công có thể giành được toàn quyền kiểm soát tất cả chức năng và dữ liệu của ứng dụng.
### 2. XSS hoạt động như thế nào?
- Cross-site scripting hoạt động bằng cách thao túng một website dễ bị tổn thương để website đó trả về JavaScript độc hại cho người dùng. Khi mã độc được thực thi bên trong trình duyệt của nạn nhân, kẻ tấn công có thể hoàn toàn kiểm soát các tương tác của họ với ứng dụng.
### 3. Bằng chứng khái niệm XSS
- Bạn có thể xác nhận hầu hết các loại lỗ hổng XSS bằng cách chèn một payload khiến chính trình duyệt của bạn thực thi một đoạn JavaScript tùy ý. Từ lâu, việc sử dụng hàm `alert()` đã trở thành thông lệ phổ biến cho mục đích này vì nó ngắn gọn, vô hại và rất dễ nhận biết khi được gọi thành công. Trên thực tế, bạn giải quyết phần lớn các bài lab XSS bằng cách gọi `alert()` trong trình duyệt của nạn nhân giả lập.
- Đáng tiếc, nếu bạn sử dụng Chrome thì sẽ có một vấn đề nhỏ. Kể từ phiên bản 92 (ngày 20 tháng 7 năm 2021), các iframe khác nguồn (cross-origin iframe) bị ngăn không cho gọi `alert()`. Vì chúng được sử dụng để xây dựng một số cuộc tấn công XSS nâng cao hơn, đôi khi bạn sẽ cần sử dụng một payload PoC thay thế. Trong trường hợp này, chúng tôi khuyến nghị sử dụng hàm `print()`. Nếu bạn quan tâm đến việc tìm hiểu thêm về thay đổi này và lý do tại sao chúng tôi thích sử dụng `print()`, hãy xem bài viết trên blog của chúng tôi về chủ đề này.
- Vì nạn nhân giả lập trong các bài lab của chúng tôi sử dụng Chrome, chúng tôi đã điều chỉnh những bài lab bị ảnh hưởng để chúng cũng có thể được giải quyết bằng cách sử dụng `print()`. Chúng tôi đã ghi chú điều này trong phần hướng dẫn tại những nơi có liên quan.
### 4. Các loại hình tấn công XSS
- Có ba loại tấn công XSS chính. Bao gồm:
  - Reflected XSS, trong đó script độc hại xuất phát từ yêu cầu HTTP hiện tại.
  - Stored XSS, trong đó script độc hại xuất phát từ cơ sở dữ liệu của website.
  - DOM-based XSS, trong đó lỗ hổng tồn tại trong mã phía client thay vì mã phía server.
### 5. XSS có thể được sử dụng để làm gì?
- Kẻ tấn công khai thác thành công một lỗ hổng cross-site scripting thường có khả năng:
  - Mạo danh hoặc giả làm người dùng nạn nhân.
  - Thực hiện bất kỳ hành động nào mà người dùng đó có thể thực hiện.
  - Đọc bất kỳ dữ liệu nào mà người dùng đó có quyền truy cập.
  - Thu thập thông tin đăng nhập của người dùng.
  - Thực hiện thay đổi giao diện website trái phép (virtual defacement).
  - Chèn chức năng Trojan vào website.
### 6.Tác động của các lỗ hổng XSS
- Tác động thực tế của một cuộc tấn công XSS thường phụ thuộc vào bản chất của ứng dụng, chức năng và dữ liệu của nó, cũng như trạng thái quyền hạn của người dùng bị xâm phạm. Ví dụ:
  - Trong một ứng dụng cung cấp thông tin dạng brochureware, nơi tất cả người dùng đều ẩn danh và mọi thông tin đều công khai, tác động thường sẽ rất nhỏ.
  - Trong một ứng dụng lưu trữ dữ liệu nhạy cảm, chẳng hạn như giao dịch ngân hàng, email hoặc hồ sơ chăm sóc sức khỏe, tác động thường sẽ nghiêm trọng.
  - Nếu người dùng bị xâm phạm có quyền hạn cao trong ứng dụng, thì tác động nhìn chung sẽ ở mức nghiêm trọng nhất, cho phép kẻ tấn công chiếm toàn quyền kiểm soát ứng dụng dễ bị tổn thương và xâm phạm tất cả người dùng cùng dữ liệu của họ.
### 7. Cách tìm và kiểm tra các lỗ hổng XSS
- Phần lớn các lỗ hổng XSS có thể được tìm thấy một cách nhanh chóng và đáng tin cậy bằng cách sử dụng trình quét lỗ hổng web của Burp Suite.
- Việc kiểm tra thủ công đối với reflected XSS và stored XSS thường bao gồm việc gửi một số dữ liệu đầu vào đơn giản, duy nhất (chẳng hạn như một chuỗi ký tự chữ và số ngắn) vào mọi điểm nhập liệu trong ứng dụng, xác định tất cả các vị trí mà dữ liệu đầu vào đã gửi được trả về trong các phản hồi HTTP, sau đó kiểm tra từng vị trí riêng lẻ để xác định xem liệu dữ liệu đầu vào được tạo phù hợp có thể được sử dụng để thực thi JavaScript tùy ý hay không. Bằng cách này, bạn có thể xác định được ngữ cảnh mà XSS xảy ra và lựa chọn một payload phù hợp để khai thác nó.
- Việc kiểm tra thủ công đối với DOM-based XSS phát sinh từ các tham số URL cũng bao gồm một quy trình tương tự: đặt một dữ liệu đầu vào đơn giản, duy nhất vào tham số, sử dụng công cụ dành cho nhà phát triển của trình duyệt (browser's developer tools) để tìm kiếm dữ liệu đầu vào này trong DOM và kiểm tra từng vị trí để xác định xem nó có thể bị khai thác hay không. Tuy nhiên, những loại DOM XSS khác sẽ khó phát hiện hơn. Để tìm các lỗ hổng DOM-based XSS trong những dữ liệu đầu vào không dựa trên URL (chẳng hạn như document.cookie) hoặc những điểm tiếp nhận dữ liệu không dựa trên HTML (chẳng hạn như setTimeout), không có phương pháp nào thay thế được việc xem xét mã JavaScript, vốn có thể tiêu tốn rất nhiều thời gian. Trình quét lỗ hổng web của Burp Suite kết hợp phân tích tĩnh và phân tích động JavaScript để tự động hóa việc phát hiện các lỗ hổng DOM-based một cách đáng tin cậy.
 #### 7.1 Content security policy
 - Content Security Policy (CSP) là một cơ chế của trình duyệt nhằm giảm thiểu tác động của cross-site scripting và một số lỗ hổng khác. Nếu một ứng dụng sử dụng CSP có chứa hành vi tương tự XSS, thì CSP có thể cản trở hoặc ngăn chặn việc khai thác lỗ hổng đó. Thông thường, CSP vẫn có thể bị vượt qua để cho phép khai thác lỗ hổng tiềm ẩn bên dưới.
 #### 7.2 Dangling markup injection
 - Dangling markup injection là một kỹ thuật có thể được sử dụng để thu thập dữ liệu xuyên miền (cross-domain) trong những tình huống mà việc khai thác cross-site scripting hoàn chỉnh là không thể do các bộ lọc đầu vào hoặc những cơ chế phòng vệ khác. Kỹ thuật này thường có thể bị khai thác để thu thập thông tin nhạy cảm hiển thị với những người dùng khác, bao gồm cả các CSRF token có thể được sử dụng để thực hiện những hành động trái phép thay mặt người dùng.
### 8. Cách ngăn chặn các cuộc tấn công XSS
Việc ngăn chặn cross-site scripting khá đơn giản trong một số trường hợp, nhưng có thể khó khăn hơn rất nhiều tùy thuộc vào độ phức tạp của ứng dụng và cách ứng dụng xử lý dữ liệu do người dùng kiểm soát. Nhìn chung, việc ngăn chặn hiệu quả các lỗ hổng XSS có thể sẽ cần kết hợp các biện pháp sau:
  - Lọc dữ liệu đầu vào ngay khi tiếp nhận (Filter input on arrival). Tại thời điểm dữ liệu đầu vào của người dùng được tiếp nhận, hãy lọc dữ liệu một cách nghiêm ngặt nhất có thể dựa trên những gì được mong đợi hoặc được xem là hợp lệ.
  - Mã hóa dữ liệu khi xuất ra (Encode data on output). Tại thời điểm dữ liệu do người dùng kiểm soát được xuất ra trong các phản hồi HTTP, hãy mã hóa dữ liệu đầu ra để ngăn không cho nó bị diễn giải như nội dung có thể thực thi. Tùy thuộc vào ngữ cảnh đầu ra, điều này có thể yêu cầu áp dụng kết hợp các phương pháp mã hóa HTML, URL, JavaScript và CSS.
  - Sử dụng các header phản hồi phù hợp (Use appropriate response headers). Để ngăn chặn XSS trong các phản hồi HTTP không được thiết kế để chứa bất kỳ HTML hoặc JavaScript nào, bạn có thể sử dụng các header Content-Type và X-Content-Type-Options nhằm đảm bảo trình duyệt diễn giải các phản hồi theo đúng cách mà bạn mong muốn.
  - Content Security Policy. Là tuyến phòng thủ cuối cùng, bạn có thể sử dụng Content Security Policy (CSP) để giảm mức độ nghiêm trọng của bất kỳ lỗ hổng XSS nào vẫn còn tồn tại.
