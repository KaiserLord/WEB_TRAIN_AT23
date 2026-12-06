### 1. Reflected Cross-Site Scripting là gì?
- Reflected Cross-Site Scripting (hay XSS) xảy ra khi một ứng dụng nhận dữ liệu từ một HTTP request và đưa dữ liệu đó vào ngay trong HTTP response theo một cách không an toàn.
- Giả sử một trang web có chức năng tìm kiếm, chức năng này nhận từ khóa tìm kiếm do người dùng cung cấp thông qua một tham số URL:
  ```
  https://insecure-website.com/search?term=gift
  ```
- Ứng dụng phản hồi lại từ khóa tìm kiếm được cung cấp trong URL này:
  ```
  <p>You searched for: gift</p>
  ```
- Giả sử ứng dụng không thực hiện bất kỳ quá trình xử lý nào khác đối với dữ liệu, kẻ tấn công có thể tạo ra một cuộc tấn công như sau:
  ```
  https://insecure-website.com/search?term=<script>/*+Bad+stuff+here...+*/</script>
  ```
- URL này tạo ra phản hồi như sau:
  ```
  <p>You searched for: <script>/* Bad stuff here... */</script></p>
  ```
- Nếu một người dùng khác của ứng dụng truy cập vào URL do kẻ tấn công tạo ra, thì đoạn script do kẻ tấn công cung cấp sẽ được thực thi trong trình duyệt của người dùng nạn nhân, trong phạm vi phiên làm việc (session) của họ với ứng dụng.
---
### 2. Tác động của các cuộc tấn công Reflected XSS
- Nếu kẻ tấn công có thể kiểm soát một đoạn script được thực thi trong trình duyệt của nạn nhân, thì thông thường chúng có thể chiếm quyền kiểm soát hoàn toàn người dùng đó. Trong số những việc khác, kẻ tấn công có thể:
  - Thực hiện bất kỳ hành động nào trong ứng dụng mà người dùng có thể thực hiện.
  - Xem bất kỳ thông tin nào mà người dùng có quyền xem.
  - Chỉnh sửa bất kỳ thông tin nào mà người dùng có quyền chỉnh sửa.
  - Khởi tạo các tương tác với những người dùng khác của ứng dụng, bao gồm cả các cuộc tấn công độc hại, khiến chúng có vẻ như xuất phát từ chính người dùng nạn nhân ban đầu.
- Có nhiều cách khác nhau mà kẻ tấn công có thể sử dụng để khiến người dùng nạn nhân thực hiện một request do chúng kiểm soát, nhằm triển khai một cuộc tấn công Reflected XSS. Những cách này bao gồm việc đặt các liên kết trên một trang web do kẻ tấn công kiểm soát, hoặc trên một trang web khác cho phép tạo nội dung, hoặc gửi một liên kết qua email, tweet hay các tin nhắn khác. Cuộc tấn công có thể nhắm trực tiếp vào một người dùng đã xác định, hoặc có thể là một cuộc tấn công không phân biệt đối tượng nhắm vào bất kỳ người dùng nào của ứng dụng.
- Việc cần có một cơ chế phân phối từ bên ngoài để thực hiện cuộc tấn công đồng nghĩa với việc tác động của Reflected XSS nhìn chung ít nghiêm trọng hơn Stored XSS, trong đó một cuộc tấn công độc lập có thể được phân phối ngay bên trong chính ứng dụng tồn tại lỗ hổng.
---
### 3. Reflected XSS trong các ngữ cảnh khác nhau
- Có nhiều dạng Reflected Cross-Site Scripting khác nhau. Vị trí mà dữ liệu được phản chiếu xuất hiện trong HTTP response của ứng dụng sẽ quyết định loại payload cần thiết để khai thác lỗ hổng, đồng thời cũng có thể ảnh hưởng đến mức độ tác động của lỗ hổng.
- Ngoài ra, nếu ứng dụng thực hiện bất kỳ quá trình xác thực hoặc xử lý nào khác đối với dữ liệu được gửi lên trước khi phản chiếu lại, thì điều này nhìn chung sẽ ảnh hưởng đến loại XSS payload cần sử dụng.
---
### 4. Cách tìm kiếm và kiểm tra các lỗ hổng Reflected XSS
- Phần lớn các lỗ hổng Cross-Site Scripting dạng phản chiếu có thể được tìm thấy một cách nhanh chóng và đáng tin cậy bằng cách sử dụng trình quét lỗ hổng web của Burp Suite.
- Việc kiểm tra thủ công các lỗ hổng Reflected XSS bao gồm những bước sau:
  - Kiểm tra mọi điểm đầu vào (entry point). Kiểm tra riêng biệt từng điểm đầu vào của dữ liệu trong các HTTP request của ứng dụng. Điều này bao gồm các tham số hoặc dữ liệu khác nằm trong chuỗi truy vấn URL (URL query string) và phần thân thông điệp (message body), cũng như đường dẫn tệp URL (URL file path). Nó cũng bao gồm các HTTP header, mặc dù hành vi tương tự XSS chỉ có thể được kích hoạt thông qua một số HTTP header nhất định có thể không khai thác được trong thực tế.
  - Gửi các giá trị chữ và số ngẫu nhiên (random alphanumeric values). Đối với mỗi điểm đầu vào, hãy gửi một giá trị ngẫu nhiên duy nhất và xác định xem giá trị đó có được phản chiếu lại trong HTTP response hay không. Giá trị này cần được thiết kế để có thể vượt qua hầu hết các bước xác thực dữ liệu đầu vào, vì vậy nó cần tương đối ngắn và chỉ chứa các ký tự chữ và số. Tuy nhiên, nó cũng cần đủ dài để khiến khả năng vô tình trùng khớp với các nội dung khác trong HTTP response trở nên rất thấp. Một giá trị chữ và số ngẫu nhiên có độ dài khoảng 8 ký tự thường là lý tưởng. Bạn có thể sử dụng number payloads của Burp Intruder với các giá trị hex được tạo ngẫu nhiên để tạo ra những giá trị phù hợp. Và bạn có thể sử dụng cài đặt grep payloads của Burp Intruder để tự động đánh dấu các HTTP response có chứa giá trị đã gửi.
  - Xác định ngữ cảnh phản chiếu (reflection context). Đối với mỗi vị trí trong HTTP response mà giá trị ngẫu nhiên được phản chiếu lại, hãy xác định ngữ cảnh của nó. Vị trí này có thể nằm trong phần văn bản giữa các thẻ HTML, bên trong một thuộc tính của thẻ (có thể được đặt trong dấu nháy), hoặc bên trong một chuỗi JavaScript, v.v.
  - Kiểm tra một payload tiềm năng (candidate payload). Dựa trên ngữ cảnh phản chiếu, hãy kiểm tra một XSS payload ban đầu có khả năng kích hoạt việc thực thi JavaScript nếu nó được phản chiếu nguyên vẹn trong HTTP response. Cách dễ nhất để kiểm tra payload là gửi request đến Burp Repeater, chỉnh sửa request để chèn candidate payload, gửi request và sau đó xem lại HTTP response để kiểm tra xem payload có hoạt động hay không. Một cách làm hiệu quả là giữ lại giá trị ngẫu nhiên ban đầu trong request và đặt candidate XSS payload ở phía trước hoặc phía sau nó. Sau đó, đặt giá trị ngẫu nhiên làm từ khóa tìm kiếm trong phần hiển thị HTTP response của Burp Repeater. Burp sẽ đánh dấu từng vị trí mà từ khóa tìm kiếm xuất hiện, giúp bạn nhanh chóng xác định vị trí phản chiếu.
  - Kiểm tra các payload thay thế (alternative payloads). Nếu candidate XSS payload bị ứng dụng chỉnh sửa hoặc bị chặn hoàn toàn, thì bạn sẽ cần kiểm tra các payload và kỹ thuật thay thế có khả năng thực hiện thành công cuộc tấn công XSS, dựa trên ngữ cảnh phản chiếu và loại xác thực dữ liệu đầu vào đang được thực hiện. Để biết thêm chi tiết, hãy xem phần cross-site scripting contexts.
  - Kiểm tra cuộc tấn công trên trình duyệt. Cuối cùng, nếu bạn tìm được một payload có vẻ hoạt động trong Burp Repeater, hãy chuyển cuộc tấn công sang một trình duyệt thực tế (bằng cách dán URL vào thanh địa chỉ hoặc chỉnh sửa request trong chế độ intercept của Burp Proxy) và kiểm tra xem JavaScript được chèn vào có thực sự được thực thi hay không. Thông thường, tốt nhất là nên thực thi một đoạn JavaScript đơn giản như alert(document.domain), đoạn mã này sẽ kích hoạt một cửa sổ bật lên có thể nhìn thấy được trong trình duyệt nếu cuộc tấn công thành công.
