## 1. DOM-based XSS là gì?
- Các lỗ hổng DOM-based XSS thường phát sinh khi JavaScript lấy dữ liệu từ một nguồn (source) do kẻ tấn công kiểm soát, chẳng hạn như URL, rồi truyền dữ liệu đó đến một điểm tiếp nhận (sink) hỗ trợ thực thi mã động, chẳng hạn như `eval()` hoặc `innerHTML`. Điều này cho phép kẻ tấn công thực thi JavaScript độc hại, từ đó thường có thể chiếm quyền kiểm soát tài khoản của những người dùng khác.
- Để thực hiện một cuộc tấn công DOM-based XSS, bạn cần đưa dữ liệu vào một source để dữ liệu đó được truyền đến một sink và gây ra việc thực thi JavaScript tùy ý.
- Source phổ biến nhất của DOM XSS là URL, thường được truy cập thông qua đối tượng `window.location`. Kẻ tấn công có thể tạo một liên kết để gửi nạn nhân đến một trang dễ bị tấn công, trong đó payload được đặt trong phần query string và fragment của URL. Trong một số trường hợp nhất định, chẳng hạn như khi nhắm mục tiêu vào một trang 404 hoặc một trang web chạy PHP, payload cũng có thể được đặt trong đường dẫn (path).
- Để tìm hiểu lời giải thích chi tiết về luồng truyền dữ liệu (taint flow) giữa các source và sink, vui lòng tham khảo trang DOM-based vulnerabilities.
## 2. Cách kiểm tra các lỗ hổng DOM-based Cross-Site Scripting
- Phần lớn các lỗ hổng DOM XSS có thể được tìm thấy nhanh chóng và đáng tin cậy bằng cách sử dụng trình quét lỗ hổng web của Burp Suite. Để kiểm tra DOM-based Cross-Site Scripting theo cách thủ công, thông thường bạn cần sử dụng một trình duyệt có công cụ dành cho nhà phát triển (Developer Tools), chẳng hạn như Chrome. Bạn cần lần lượt kiểm tra từng source hiện có và kiểm tra từng source một cách riêng biệt.
### Kiểm tra các HTML sink
- Để kiểm tra DOM XSS trong một HTML sink, hãy đặt một chuỗi chữ và số ngẫu nhiên vào source (chẳng hạn như `location.search`), sau đó sử dụng Developer Tools để kiểm tra HTML và tìm vị trí mà chuỗi của bạn xuất hiện.
- Lưu ý rằng tùy chọn "View source" của trình duyệt sẽ không hoạt động đối với việc kiểm tra DOM XSS vì nó không tính đến những thay đổi đã được thực hiện đối với HTML bằng JavaScript. Trong Developer Tools của Chrome, bạn có thể sử dụng `Control+F` (hoặc `Command+F` trên macOS) để tìm kiếm chuỗi của mình trong DOM.
- Đối với mỗi vị trí mà chuỗi của bạn xuất hiện trong DOM, bạn cần xác định ngữ cảnh (context). Dựa trên ngữ cảnh này, bạn cần tinh chỉnh dữ liệu đầu vào để xem cách nó được xử lý. Ví dụ: nếu chuỗi của bạn xuất hiện bên trong một thuộc tính được đặt trong dấu nháy kép, hãy thử chèn dấu nháy kép vào chuỗi của bạn để xem liệu bạn có thể thoát khỏi thuộc tính đó hay không.
- Lưu ý rằng các trình duyệt có cách xử lý khác nhau đối với việc mã hóa URL (URL-encoding). Chrome, Firefox và Safari sẽ mã hóa URL đối với `location.search` và `location.hash`, trong khi IE11 và Microsoft Edge (phiên bản trước Chromium) sẽ không mã hóa các source này. Nếu dữ liệu của bạn được mã hóa URL trước khi được xử lý, thì một cuộc tấn công XSS khó có khả năng hoạt động.
### Kiểm tra các JavaScript execution sink
- Việc kiểm tra các JavaScript execution sink đối với DOM-based XSS khó hơn một chút. Với những sink này, dữ liệu đầu vào của bạn không nhất thiết phải xuất hiện ở bất kỳ vị trí nào trong DOM, vì vậy bạn không thể tìm kiếm nó ở đó. Thay vào đó, bạn sẽ cần sử dụng JavaScript debugger để xác định liệu dữ liệu đầu vào của mình có được gửi đến một sink hay không.
- Đối với mỗi source tiềm năng, chẳng hạn như location, trước tiên bạn cần tìm những vị trí trong mã JavaScript của trang mà source đó được tham chiếu. Trong Developer Tools của Chrome, bạn có thể sử dụng `Control+Shift+F` (hoặc `Command+Alt+F` trên macOS) để tìm kiếm source đó trong toàn bộ mã JavaScript của trang.
- Sau khi tìm được vị trí mà source được đọc, bạn có thể sử dụng JavaScript debugger để đặt một breakpoint và theo dõi cách giá trị của source được sử dụng. Bạn có thể phát hiện rằng source được gán cho các biến khác. Nếu đúng như vậy, bạn sẽ cần sử dụng lại chức năng tìm kiếm để theo dõi những biến này và xem liệu chúng có được truyền đến một sink hay không. Khi tìm thấy một sink đang được gán dữ liệu có nguồn gốc từ source, bạn có thể sử dụng debugger để kiểm tra giá trị bằng cách di chuột qua biến để hiển thị giá trị của nó trước khi được gửi đến sink. Sau đó, tương tự như với HTML sink, bạn cần tinh chỉnh dữ liệu đầu vào để xem liệu mình có thể thực hiện thành công một cuộc tấn công XSS hay không.
### Kiểm tra DOM XSS bằng DOM Invader
- Việc xác định và khai thác DOM XSS trong thực tế có thể là một quá trình tốn nhiều thời gian, thường đòi hỏi bạn phải tự mình rà soát thủ công các đoạn JavaScript phức tạp đã được rút gọn (minified). Tuy nhiên, nếu sử dụng trình duyệt của Burp, bạn có thể tận dụng tiện ích mở rộng DOM Invader được tích hợp sẵn, công cụ này sẽ giúp bạn thực hiện phần lớn công việc khó khăn đó.
## 3. Khai thác DOM XSS với các source và sink khác nhau
- Về nguyên tắc, một trang web dễ bị tấn công DOM-based Cross-Site Scripting nếu tồn tại một đường đi có thể thực thi được, thông qua đó dữ liệu có thể được truyền từ source đến sink. Trên thực tế, các source và sink khác nhau có những đặc tính và hành vi khác nhau, điều này có thể ảnh hưởng đến khả năng khai thác và quyết định những kỹ thuật cần thiết.
- Ngoài ra, các script của trang web có thể thực hiện xác thực hoặc xử lý dữ liệu mà bạn cần phải tính đến khi cố gắng khai thác một lỗ hổng. Có nhiều loại sink liên quan đến các lỗ hổng DOM-based. Vui lòng tham khảo danh sách bên dưới để biết chi tiết.
- Sink `document.write` hoạt động với các phần tử script, vì vậy bạn có thể sử dụng một payload đơn giản như sau:
  ```
  document.write('... <script>alert(document.domain)</script> ...');
  ```
- Tuy nhiên, hãy lưu ý rằng trong một số tình huống, nội dung được ghi vào `document.write` có thể bao gồm một số ngữ cảnh xung quanh mà bạn cần tính đến trong quá trình khai thác. Ví dụ: bạn có thể cần đóng một số phần tử HTML hiện có trước khi sử dụng payload JavaScript của mình.
- Sink innerHTML không chấp nhận các phần tử script trên bất kỳ trình duyệt hiện đại nào, đồng thời các sự kiện svg onload cũng không được kích hoạt. Điều này có nghĩa là bạn sẽ cần sử dụng các phần tử thay thế như img hoặc iframe. Các trình xử lý sự kiện như onload và onerror có thể được sử dụng kết hợp với những phần tử này. Ví dụ:
  ```
  element.innerHTML='... <img src=1 onerror=alert(document.domain)> ...'
  ```
### Source và sink trong các thư viện phụ thuộc bên thứ ba (third-party dependencies)
Các ứng dụng web hiện đại thường được xây dựng bằng cách sử dụng một số thư viện và framework của bên thứ ba, những công cụ này thường cung cấp thêm các hàm và khả năng cho nhà phát triển. Điều quan trọng cần nhớ là một số thành phần trong số đó cũng có thể là các source và sink của DOM XSS.
### DOM XSS trong jQuery
- Nếu một thư viện JavaScript như jQuery đang được sử dụng, hãy chú ý đến các sink có khả năng thay đổi các phần tử DOM trên trang. Ví dụ, hàm `attr()` của jQuery có thể thay đổi các thuộc tính của phần tử DOM. Nếu dữ liệu được đọc từ một source do người dùng kiểm soát như URL, sau đó được truyền đến hàm `attr()`, thì có thể thao túng giá trị được truyền vào để gây ra XSS.
- Ví dụ, dưới đây là một đoạn JavaScript có thể thay đổi thuộc tính `href` của một phần tử anchor bằng cách sử dụng dữ liệu từ URL:
  ```
  $(function() {
    $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnUrl'));
  });
  ```
- Bạn có thể khai thác điều này bằng cách chỉnh sửa URL sao cho source `location.search` chứa một URL JavaScript độc hại. Sau khi JavaScript của trang áp dụng URL độc hại này vào thuộc tính href của liên kết quay lại, việc nhấp vào liên kết đó sẽ thực thi nó:
  ```
  ?returnUrl=javascript:alert(document.domain)
  ```
- Một sink tiềm năng khác cần chú ý là hàm selector `$()` của jQuery, hàm này có thể được sử dụng để chèn các đối tượng độc hại vào DOM.
- jQuery từng cực kỳ phổ biến và một lỗ hổng DOM XSS kinh điển đã xuất hiện do các trang web sử dụng selector này kết hợp với source location.hash để tạo hiệu ứng hoạt ảnh hoặc tự động cuộn đến một phần tử cụ thể trên trang. Hành vi này thường được triển khai bằng cách sử dụng một trình xử lý sự kiện hashchange dễ bị tấn công, tương tự như sau:
  ```
  $(window).on('hashchange', function() {
    var element = $(location.hash);
    element[0].scrollIntoView();
  });
  ```
- Vì `hash` có thể được người dùng kiểm soát, kẻ tấn công có thể lợi dụng điều này để chèn một vector XSS vào sink `selector $()`. Các phiên bản jQuery mới hơn đã vá lỗ hổng cụ thể này bằng cách ngăn chặn việc chèn HTML vào selector khi dữ liệu đầu vào bắt đầu bằng ký tự dấu thăng (#). Tuy nhiên, bạn vẫn có thể tìm thấy những đoạn mã dễ bị tấn công trong thực tế.
- Để thực sự khai thác lỗ hổng kinh điển này, bạn cần tìm cách kích hoạt sự kiện `hashchange` mà không cần sự tương tác của người dùng. Một trong những cách đơn giản nhất để thực hiện điều này là phân phối mã khai thác thông qua một `iframe`:
  ```
  <iframe src="https://vulnerable-website.com#" onload="this.src+='<img src=1 onerror=alert(1)>'">
  ```
- Trong ví dụ này, thuộc tính `src` trỏ đến trang dễ bị tấn công với giá trị hash trống. Khi `iframe` được tải, một vector XSS được thêm vào hash, khiến sự kiện `hashchange` được kích hoạt.
- **Lưu ý:** Ngay cả những phiên bản jQuery mới hơn vẫn có thể dễ bị tấn công thông qua sink selector `$()`, với điều kiện bạn có toàn quyền kiểm soát dữ liệu đầu vào của nó từ một source không yêu cầu tiền tố `#`.
### DOM XSS trong AngularJS
- Nếu một framework như AngularJS được sử dụng, có thể thực thi JavaScript mà không cần dấu ngoặc nhọn góc (angle brackets) hoặc các sự kiện (events). Khi một trang web sử dụng thuộc tính `ng-app` trên một phần tử HTML, phần tử đó sẽ được AngularJS xử lý. Trong trường hợp này, AngularJS sẽ thực thi JavaScript bên trong các cặp dấu ngoặc nhọn kép, có thể xuất hiện trực tiếp trong HTML hoặc bên trong các thuộc tính.
## 4. DOM XSS kết hợp với dữ liệu phản chiếu và dữ liệu được lưu trữ
- Một số lỗ hổng DOM-based thuần túy (pure DOM-based vulnerabilities) được chứa hoàn toàn trong một trang duy nhất. Nếu một script đọc dữ liệu từ URL và ghi dữ liệu đó vào một sink nguy hiểm, thì lỗ hổng này hoàn toàn nằm ở phía client (client-side).
- Tuy nhiên, các source không chỉ giới hạn ở những dữ liệu được trình duyệt trực tiếp cung cấp – chúng cũng có thể bắt nguồn từ chính trang web. Ví dụ: các trang web thường phản chiếu các tham số URL trong HTTP response HTML từ máy chủ. Điều này thường liên quan đến XSS thông thường, nhưng cũng có thể dẫn đến các lỗ hổng Reflected DOM XSS.
- Trong một lỗ hổng Reflected DOM XSS, máy chủ xử lý dữ liệu từ request và đưa dữ liệu đó vào response. Dữ liệu được phản chiếu có thể được đặt trong một chuỗi JavaScript literal hoặc một mục dữ liệu bên trong DOM, chẳng hạn như một trường biểu mẫu (form field). Sau đó, một script trên trang sẽ xử lý dữ liệu được phản chiếu theo cách không an toàn, cuối cùng ghi dữ liệu đó vào một sink nguy hiểm.
  ```
  eval('var data = "reflected string"');
  ```
- Các trang web cũng có thể lưu trữ dữ liệu trên máy chủ và phản chiếu dữ liệu đó ở một vị trí khác. Trong một lỗ hổng Stored DOM XSS, máy chủ nhận dữ liệu từ một request, lưu trữ dữ liệu đó và sau đó đưa dữ liệu vào một response ở lần truy cập sau. Một script bên trong response sau đó chứa một sink xử lý dữ liệu theo cách không an toàn.
  ```
  element.innerHTML = comment.author
  ```
## 5. Những sink nào có thể dẫn đến các lỗ hổng DOM-XSS?
- Sau đây là một số sink chính có thể dẫn đến các lỗ hổng DOM-XSS:
  ```
  document.write()
  document.writeln()
  document.domain
  element.innerHTML
  element.outerHTML
  element.insertAdjacentHTML
  element.onevent
  ```
- Các hàm jQuery sau đây cũng là những sink có thể dẫn đến DOM-XSS:
  ```
  add()
  after()
  append()
  animate()
  insertAfter()
  insertBefore()
  before()
  html()
  prepend()
  replaceAll()
  replaceWith()
  wrap()
  wrapInner()
  wrapAll()
  has()
  constructor()
  init()
  index()
  jQuery.parseHTML()
  $.parseHTML()
  ```
## 6. Cách ngăn chặn các lỗ hổng DOM-XSS
- Ngoài các biện pháp chung được mô tả trên trang DOM-based vulnerabilities, bạn nên tránh cho phép dữ liệu từ bất kỳ nguồn không đáng tin cậy nào được ghi động vào tài liệu HTML (HTML document).
