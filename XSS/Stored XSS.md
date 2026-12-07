### 1. Stored Cross-Site Scripting là gì?
- Stored Cross-Site Scripting (còn được gọi là Second-order XSS hoặc Persistent XSS) xảy ra khi một ứng dụng nhận dữ liệu từ một nguồn không đáng tin cậy và đưa dữ liệu đó vào các HTTP response ở những lần phản hồi sau theo một cách không an toàn.
- Giả sử một trang web cho phép người dùng gửi bình luận trên các bài đăng blog và những bình luận này được hiển thị cho những người dùng khác. Người dùng gửi bình luận bằng một HTTP request như sau:
  ```
  POST /post/comment HTTP/1.1
  Host: vulnerable-website.com
  Content-Length: 100
  
  postId=3&comment=This+post+was+extremely+helpful.&name=Carlos+Montoya&email=carlos%40normal-user.net
  ```
- Sau khi bình luận này được gửi đi, bất kỳ người dùng nào truy cập vào bài đăng blog đó đều sẽ nhận được nội dung sau trong HTTP response của ứng dụng:
  ```
  <p>This post was extremely helpful.</p>
  ```
- Giả sử ứng dụng không thực hiện bất kỳ quá trình xử lý nào khác đối với dữ liệu, kẻ tấn công có thể gửi một bình luận độc hại như sau:
  ```
  <script>/* Bad stuff here... */</script>
  ```
- Trong request của kẻ tấn công, bình luận này sẽ được mã hóa URL (URL-encoded) như sau:
  ```
  comment=%3Cscript%3E%2F*%2BBad%2Bstuff%2Bhere...%2B*%2F%3C%2Fscript%3E
  ```
- Bất kỳ người dùng nào truy cập vào bài đăng blog đó từ bây giờ đều sẽ nhận được nội dung sau trong HTTP response của ứng dụng:
  ```
  <p><script>/* Bad stuff here... */</script></p>
  ```
- Đoạn script do kẻ tấn công cung cấp sau đó sẽ được thực thi trong trình duyệt của người dùng nạn nhân, trong phạm vi phiên làm việc (session) của họ với ứng dụng.
---
### 2. Tác động của các cuộc tấn công Stored XSS
- Nếu kẻ tấn công có thể kiểm soát một đoạn script được thực thi trong trình duyệt của nạn nhân, thì thông thường chúng có thể chiếm quyền kiểm soát hoàn toàn người dùng đó. Kẻ tấn công có thể thực hiện bất kỳ hành động nào tương ứng với những tác động của lỗ hổng Reflected XSS.
- Xét về khả năng khai thác, điểm khác biệt chính giữa Reflected XSS và Stored XSS là lỗ hổng Stored XSS cho phép các cuộc tấn công được triển khai và tồn tại ngay bên trong chính ứng dụng. Kẻ tấn công không cần tìm cách từ bên ngoài để khiến những người dùng khác thực hiện một request cụ thể có chứa mã khai thác của chúng. Thay vào đó, kẻ tấn công đưa mã khai thác vào chính ứng dụng và chỉ cần chờ người dùng truy cập vào đó.
- Đặc tính tự chứa (self-contained) của các cuộc khai thác Stored Cross-Site Scripting đặc biệt có ý nghĩa trong những tình huống mà lỗ hổng XSS chỉ ảnh hưởng đến những người dùng hiện đang đăng nhập vào ứng dụng. Nếu XSS là dạng phản chiếu (Reflected), thì cuộc tấn công phải được thực hiện đúng thời điểm: một người dùng bị dụ thực hiện request của kẻ tấn công vào thời điểm họ chưa đăng nhập sẽ không bị xâm phạm. Ngược lại, nếu XSS là dạng lưu trữ (Stored), thì người dùng chắc chắn sẽ đang đăng nhập tại thời điểm họ gặp phải mã khai thác.
---
### 3. Stored XSS trong các ngữ cảnh khác nhau
- Có nhiều dạng Stored Cross-Site Scripting khác nhau. Vị trí mà dữ liệu được lưu trữ xuất hiện trong HTTP response của ứng dụng sẽ quyết định loại payload cần thiết để khai thác lỗ hổng và cũng có thể ảnh hưởng đến mức độ tác động của lỗ hổng.
- Ngoài ra, nếu ứng dụng thực hiện bất kỳ quá trình xác thực hoặc xử lý nào khác đối với dữ liệu trước khi lưu trữ, hoặc tại thời điểm dữ liệu đã lưu trữ được đưa vào các HTTP response, thì điều này nhìn chung sẽ ảnh hưởng đến loại XSS payload cần sử dụng.
### 4. Cách tìm kiếm và kiểm tra các lỗ hổng Stored XSS
- Nhiều lỗ hổng Stored XSS có thể được tìm thấy bằng cách sử dụng trình quét lỗ hổng web của Burp Suite.
- Việc kiểm tra thủ công các lỗ hổng Stored XSS có thể là một thách thức. Bạn cần kiểm tra tất cả các "điểm đầu vào" (entry points) có liên quan mà thông qua đó dữ liệu do kẻ tấn công kiểm soát có thể đi vào quá trình xử lý của ứng dụng, và tất cả các "điểm đầu ra" (exit points) nơi dữ liệu đó có thể xuất hiện trong HTTP response của ứng dụng.
- Các điểm đầu vào trong quá trình xử lý của ứng dụng bao gồm:
  - Các tham số hoặc dữ liệu khác nằm trong chuỗi truy vấn URL (URL query string) và phần thân thông điệp (message body).
  - Đường dẫn tệp URL (URL file path).
  - Các HTTP request header có thể không khai thác được trong trường hợp Reflected XSS.
  - Bất kỳ tuyến đường truyền dữ liệu ngoài băng tần (out-of-band routes) nào mà thông qua đó kẻ tấn công có thể đưa dữ liệu vào ứng dụng. Các tuyến đường này tồn tại tùy thuộc vào chức năng của ứng dụng. Ví dụ: một ứng dụng webmail có thể xử lý dữ liệu nhận được trong email; một ứng dụng hiển thị nguồn cấp dữ liệu Twitter có thể xử lý dữ liệu chứa trong các tweet của bên thứ ba; và một trình tổng hợp tin tức sẽ bao gồm dữ liệu có nguồn gốc từ các trang web khác.
- Các điểm đầu ra đối với các cuộc tấn công Stored XSS là tất cả những HTTP response có thể được trả về cho bất kỳ người dùng nào của ứng dụng trong mọi tình huống.
- Bước đầu tiên khi kiểm tra các lỗ hổng Stored XSS là xác định mối liên hệ giữa các điểm đầu vào và điểm đầu ra, qua đó xác định liệu dữ liệu được gửi đến một điểm đầu vào có được phát ra tại một điểm đầu ra hay không. Những lý do khiến việc này có thể trở nên khó khăn bao gồm:
  - Dữ liệu được gửi đến bất kỳ điểm đầu vào nào về nguyên tắc đều có thể được phát ra tại bất kỳ điểm đầu ra nào. Ví dụ: tên hiển thị do người dùng cung cấp có thể xuất hiện trong một nhật ký kiểm tra (audit log) ít được chú ý, mà chỉ một số người dùng ứng dụng mới có thể nhìn thấy.
  - Dữ liệu hiện đang được ứng dụng lưu trữ thường dễ bị ghi đè bởi những hành động khác được thực hiện bên trong ứng dụng. Ví dụ: một chức năng tìm kiếm có thể hiển thị danh sách các tìm kiếm gần đây, nhưng danh sách này nhanh chóng bị thay thế khi người dùng thực hiện các tìm kiếm khác.
- Để xác định một cách toàn diện mối liên hệ giữa các điểm đầu vào và điểm đầu ra, bạn sẽ phải kiểm tra riêng từng trường hợp kết hợp bằng cách gửi một giá trị cụ thể đến điểm đầu vào, điều hướng trực tiếp đến điểm đầu ra và xác định xem giá trị đó có xuất hiện ở đó hay không. Tuy nhiên, cách tiếp cận này không thực tế đối với một ứng dụng có nhiều hơn một vài trang.
- Thay vào đó, một cách tiếp cận thực tế hơn là kiểm tra một cách có hệ thống từng điểm đầu vào dữ liệu, gửi một giá trị cụ thể đến từng điểm và theo dõi các HTTP response của ứng dụng để phát hiện những trường hợp giá trị đã gửi xuất hiện. Cần đặc biệt chú ý đến các chức năng liên quan của ứng dụng, chẳng hạn như bình luận trên các bài đăng blog. Khi giá trị đã gửi được phát hiện trong một HTTP response, bạn cần xác định liệu dữ liệu đó có thực sự được lưu trữ và xuất hiện qua nhiều request khác nhau hay không, thay vì chỉ đơn thuần được phản chiếu lại trong HTTP response ngay lập tức.
- Khi đã xác định được các mối liên hệ giữa các điểm đầu vào và điểm đầu ra trong quá trình xử lý của ứng dụng, mỗi mối liên hệ cần được kiểm tra cụ thể để xác định xem có tồn tại lỗ hổng Stored XSS hay không. Điều này bao gồm việc xác định ngữ cảnh nơi dữ liệu được lưu trữ xuất hiện trong HTTP response và kiểm tra các XSS payload phù hợp với ngữ cảnh đó. Tại thời điểm này, phương pháp kiểm tra nhìn chung tương tự như phương pháp tìm kiếm các lỗ hổng Reflected XSS.
