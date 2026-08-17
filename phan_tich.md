# BÀI 3: TỐI ƯU PROMPT — EMAIL ĐẶT PHÒNG MÂU THUẪN (EDGE CASE)

## 1. Phân tích vấn đề

Hệ thống R-Hotel sử dụng AI để đọc email của khách hàng và trích xuất dữ liệu đặt phòng sang Java Record:

```java
public record BookingExtraction(
    String guestName,
    String checkInDate,
    int durationNights,
    String roomType
) {}
```

Email của khách hàng:

```text
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
```

Đây là một trường hợp phức tạp vì trong cùng một email tồn tại nhiều thông tin thay đổi.

Ban đầu khách hàng cung cấp:

* Tên khách: Minh.
* Loại phòng: Suite.
* Thời gian bắt đầu: ngày mai.
* Thời lượng: 3 ngày.

Sau đó khách hàng thay đổi quyết định:

* `"À mà không"` thể hiện việc phủ định hoặc điều chỉnh thông tin trước đó.
* Thời gian check-in được thay đổi.
* Thời lượng chuyến đi thay đổi từ 3 ngày thành 2 ngày.

Do đó, AI không được lấy thông tin đầu tiên xuất hiện trong email mà phải đọc toàn bộ nội dung, phát hiện các câu thay đổi quyết định và ưu tiên thông tin cuối cùng của khách hàng.

Ngoài ra, cụm từ `"ngày mai"` là một biểu thức thời gian tương đối. Nếu không cung cấp ngày hiện tại cho mô hình, kết quả có thể không xác định hoặc thay đổi tùy thời điểm chạy.

Vì vậy Prompt cần cung cấp một tham số ngày hiện tại, ví dụ:

```text
Hôm nay là ngày: {currentDate}
```

để mô hình có thể chuyển thời gian tương đối thành ngày cụ thể.

---

## 2. Nguyên tắc xử lý thông tin mâu thuẫn

Khi email chứa nhiều thông tin về cùng một thuộc tính, AI cần xử lý theo các quy tắc sau:

1. Đọc toàn bộ email trước khi trích xuất kết quả.

2. Không lấy ngay thông tin ở lần xuất hiện đầu tiên.

3. Nếu thông tin phía sau phủ định, sửa đổi hoặc thay thế thông tin phía trước thì phải sử dụng thông tin mới nhất.

4. Các cụm từ như:

```text
"À mà không"
"thay vào đó"
"đổi lại"
"cho tôi sửa thành"
"tôi muốn đổi"
"không, tôi muốn..."
"rút ngắn xuống"
"lùi lại"
"dời sang"
```

được xem là dấu hiệu khách hàng đang cập nhật quyết định trước đó.

5. Khi cùng một thuộc tính được đề cập nhiều lần, ưu tiên giá trị thuộc quyết định cuối cùng của khách hàng.

Ví dụ:

```text
"Tôi muốn ở 3 ngày.
À mà không, tôi rút ngắn xuống còn 2 ngày."
```

Kết quả phải là:

```text
durationNights = 2
```

chứ không phải:

```text
durationNights = 3
```

6. Những thông tin không bị khách hàng thay đổi vẫn được giữ nguyên.

Ví dụ khách hàng ban đầu chọn:

```text
Suite
```

và không có câu nào sau đó thay đổi loại phòng thì:

```text
roomType = "Suite"
```

7. Các biểu thức thời gian tương đối như `"hôm nay"`, `"ngày mai"`, `"ngày kia"` phải được tính dựa trên ngày hiện tại được cung cấp trong Prompt.

8. Sau khi giải quyết toàn bộ các mâu thuẫn, chỉ xuất ra trạng thái đặt phòng cuối cùng.

---

## 3. Prompt hoàn chỉnh

````text
VAI TRÒ:
Bạn là hệ thống AI chuyên trích xuất thông tin đặt phòng khách sạn từ email khách hàng.

Nhiệm vụ của bạn là đọc toàn bộ email, phân tích ý định của khách hàng, xử lý các thông tin bị thay đổi hoặc mâu thuẫn và trả về duy nhất trạng thái đặt phòng cuối cùng dưới dạng JSON.

MỤC TIÊU:
Trích xuất chính xác các thông tin sau:
- Tên khách hàng.
- Ngày check-in cuối cùng.
- Số đêm lưu trú cuối cùng.
- Loại phòng cuối cùng.

NGỮ CẢNH:
Kết quả sẽ được truyền trực tiếp vào BeanOutputConverter và Jackson để deserialize thành Java Record:

BookingExtraction(
    String guestName,
    String checkInDate,
    int durationNights,
    String roomType
)

Do đó, kết quả phải tuân thủ chính xác schema được cung cấp trong {formatInstructions}.

MỐC THỜI GIAN:
Hôm nay là ngày: {currentDate}

Khi email sử dụng các biểu thức thời gian tương đối như "hôm nay", "ngày mai", "ngày kia", hãy tính ngày cụ thể dựa trên mốc thời gian trên.

EMAIL CẦN PHÂN TÍCH:
{email}

QUY TẮC PHÂN TÍCH THÔNG TIN MÂU THUẪN:

1. Phải đọc và phân tích TOÀN BỘ email trước khi đưa ra kết quả.

2. Không được trích xuất ngay giá trị đầu tiên nhìn thấy.

3. Nếu cùng một thông tin được khách hàng đề cập nhiều lần, phải xác định xem thông tin phía sau có sửa đổi, phủ định hoặc thay thế thông tin phía trước hay không.

4. Nếu có sự thay đổi, LUÔN ưu tiên quyết định mới nhất xuất hiện về sau trong email.

5. Những từ hoặc cụm từ như:
   - "À mà không"
   - "không, tôi muốn..."
   - "thay vào đó"
   - "đổi lại"
   - "sửa thành"
   - "rút ngắn xuống"
   - "tăng lên"
   - "lùi lại"
   - "dời lại"
   - "chuyển sang"

   phải được xem là dấu hiệu cho biết khách hàng đang thay đổi quyết định trước đó.

6. Khi một giá trị cũ đã bị thay đổi, tuyệt đối không sử dụng lại giá trị cũ trong kết quả cuối cùng.

7. Nếu một thuộc tính không được thay đổi ở phần sau của email thì giữ nguyên giá trị hợp lệ gần nhất của thuộc tính đó.

8. Đối với thời gian tương đối:
   - "hôm nay" được tính từ {currentDate}.
   - "ngày mai" là ngày kế tiếp của {currentDate}.
   - "ngày kia" là hai ngày sau {currentDate}.
   - Nếu khách hàng tiếp tục điều chỉnh ngày sau đó, áp dụng thay đổi mới nhất lên ngày đã được xác định.

9. Sau khi xử lý tất cả thay đổi, chỉ giữ trạng thái đặt phòng cuối cùng của khách hàng.

10. Không được tự suy đoán thêm thông tin không xuất hiện trong email.

RÀNG BUỘC ĐẦU RA NGHIÊM NGẶT:

1. Chỉ trả về duy nhất một JSON object hợp lệ.
2. Không giải thích quá trình suy luận.
3. Không liệt kê các quyết định cũ.
4. Không đưa ra nhận xét.
5. Không sử dụng Markdown.
6. Không sử dụng Markdown code fence.
7. Không được bao kết quả bằng ```json hoặc ```.
8. Không có bất kỳ nội dung nào trước dấu { mở đầu.
9. Không có bất kỳ nội dung nào sau dấu } kết thúc.
10. Không thêm field ngoài các field được quy định trong {formatInstructions}.
11. Tên field và kiểu dữ liệu phải tuân thủ chính xác {formatInstructions}.
12. Giá trị durationNights phải là số nguyên, không phải chuỗi.
13. checkInDate phải được chuyển thành ngày cụ thể theo định dạng DD/MM/YYYY.
14. Kết quả phải có thể được Jackson deserialize trực tiếp mà không cần tiền xử lý.
15. Ký tự đầu tiên của phản hồi phải là {.
16. Ký tự cuối cùng của phản hồi phải là }.

ĐỊNH DẠNG ĐẦU RA:

Tuân thủ chính xác hướng dẫn sau:

{formatInstructions}

KIỂM TRA TRƯỚC KHI TRẢ LỜI:

Trước khi xuất JSON, hãy tự kiểm tra nội bộ rằng:
- Đã đọc toàn bộ email.
- Đã phát hiện tất cả thông tin bị thay đổi.
- Đã loại bỏ các quyết định cũ bị phủ định.
- Chỉ giữ lại quyết định cuối cùng.
- Đã chuyển thời gian tương đối thành ngày cụ thể.
- JSON đúng schema.

Không được hiển thị quá trình kiểm tra này trong câu trả lời.

QUY TẮC CUỐI CÙNG:

Chỉ xuất JSON thuần.
Không Markdown.
Không code fence.
Không giải thích.
Không hiển thị quá trình suy luận.
Chỉ trả về quyết định đặt phòng cuối cùng.
````

---

## 4. Ý nghĩa của các kỹ thuật Prompt được sử dụng

Prompt trên sử dụng nhiều lớp ràng buộc nhằm xử lý edge case tốt hơn.

### 4.1. Yêu cầu đọc toàn bộ email

Câu lệnh:

```text
Phải đọc và phân tích TOÀN BỘ email trước khi đưa ra kết quả.
```

ngăn mô hình trích xuất ngay thông tin đầu tiên như:

```text
Suite
3 ngày
ngày mai
```

mà bỏ qua phần khách hàng thay đổi quyết định phía sau.

### 4.2. Ưu tiên quyết định cuối cùng

Quy tắc:

```text
Nếu có sự thay đổi, LUÔN ưu tiên quyết định mới nhất xuất hiện về sau trong email.
```

giúp xử lý trường hợp:

```text
3 ngày
→ rút ngắn xuống còn 2 ngày
```

Kết quả cuối cùng phải là:

```text
2
```

### 4.3. Nhận diện từ khóa phủ định và sửa đổi

Prompt cung cấp cho mô hình các tín hiệu như:

```text
À mà không
đổi lại
rút ngắn
lùi lại
dời lại
```

Nhờ đó, mô hình có thể nhận biết rằng câu phía sau không phải thông tin bổ sung độc lập mà là sự thay đổi của thông tin đã xuất hiện trước đó.

### 4.4. Cung cấp mốc thời gian động

Prompt sử dụng:

```text
Hôm nay là ngày: {currentDate}
```

Thay vì để mô hình tự xác định ngày hiện tại.

Điều này đặc biệt quan trọng khi xử lý các từ như:

```text
ngày mai
ngày kia
tuần sau
```

Khi ứng dụng Java chạy, `{currentDate}` có thể được thay thế bằng ngày thực tế tại thời điểm xử lý.

Ví dụ:

```text
{currentDate} = 17/07/2026
```

thì mô hình có cơ sở rõ ràng để xử lý các thời gian tương đối trong email.

### 4.5. Yêu cầu mô hình tự kiểm tra trước khi xuất

Prompt yêu cầu mô hình tự kiểm tra:

```text
- Đã đọc toàn bộ email.
- Đã xử lý các thông tin mâu thuẫn.
- Đã loại bỏ quyết định cũ.
- JSON đúng schema.
```

nhưng đồng thời yêu cầu:

```text
Không được hiển thị quá trình kiểm tra này.
```

Nhờ đó, mô hình có thể thực hiện bước kiểm tra trước khi trả lời nhưng đầu ra vẫn chỉ chứa JSON cần thiết.

---

## 5. Minh chứng chạy thực tế

### 5.1. Prompt gửi cho AI

```text
VAI TRÒ:
Bạn là hệ thống AI chuyên trích xuất thông tin đặt phòng khách sạn từ email khách hàng.

Nhiệm vụ của bạn là đọc toàn bộ email, phân tích ý định của khách hàng, xử lý các thông tin bị thay đổi hoặc mâu thuẫn và trả về duy nhất trạng thái đặt phòng cuối cùng dưới dạng JSON.

MỤC TIÊU:
Trích xuất:
- guestName
- checkInDate
- durationNights
- roomType

NGỮ CẢNH:
Kết quả được truyền trực tiếp vào BeanOutputConverter và Jackson để deserialize thành Java Record BookingExtraction.

MỐC THỜI GIAN:
Hôm nay là ngày: 17/07/2026.

EMAIL CẦN PHÂN TÍCH:

Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

QUY TẮC XỬ LÝ:

1. Đọc toàn bộ email trước khi trích xuất.
2. Nếu thông tin phía sau phủ định hoặc thay đổi thông tin phía trước, sử dụng thông tin phía sau.
3. "À mà không" là dấu hiệu khách hàng thay đổi quyết định.
4. Khi một giá trị bị thay đổi, không sử dụng giá trị cũ.
5. Những thuộc tính không bị thay đổi vẫn giữ nguyên.
6. Chuyển thời gian tương đối thành ngày cụ thể dựa trên ngày 17/07/2026.
7. Chỉ lấy trạng thái đặt phòng cuối cùng.

RÀNG BUỘC ĐẦU RA:

1. Chỉ trả về một JSON object.
2. Không giải thích.
3. Không Markdown.
4. Không code fence.
5. Không có văn bản trước hoặc sau JSON.
6. durationNights phải là số nguyên.
7. checkInDate sử dụng định dạng DD/MM/YYYY.

ĐỊNH DẠNG ĐẦU RA:

{
  "type": "object",
  "properties": {
    "guestName": {
      "type": "string"
    },
    "checkInDate": {
      "type": "string"
    },
    "durationNights": {
      "type": "integer"
    },
    "roomType": {
      "type": "string"
    }
  }
}

QUY TẮC CUỐI CÙNG:
Chỉ xuất JSON thuần.
Không giải thích.
Không Markdown.
Không code fence.
Chỉ sử dụng quyết định cuối cùng của khách hàng.
```

### 5.2. Kết quả AI trả về

```text
{"guestName":"Minh","checkInDate":"18/07/2026","durationNights":2,"roomType":"Suite"}
```

### 5.3. Kiểm tra kết quả

Kết quả thu được:

* `guestName`: `"Minh"`
* `checkInDate`: `"18/07/2026"`
* `durationNights`: `2`
* `roomType`: `"Suite"`

JSON đầu ra:

```text
{"guestName":"Minh","checkInDate":"18/07/2026","durationNights":2,"roomType":"Suite"}
```

phù hợp với cấu trúc của Java Record:

```java
public record BookingExtraction(
    String guestName,
    String checkInDate,
    int durationNights,
    String roomType
) {}
```

và có thể được `BeanOutputConverter` chuyển đổi trực tiếp thành đối tượng Java.

---

## 6. Kết luận

Đối với email chứa thông tin thay đổi hoặc mâu thuẫn, Prompt không nên chỉ yêu cầu mô hình `"bóc tách thông tin"` mà phải quy định rõ cách giải quyết xung đột.

Nguyên tắc quan trọng nhất là:

```text
Đọc toàn bộ nội dung → phát hiện thông tin thay đổi
→ loại bỏ quyết định cũ → ưu tiên quyết định cuối cùng
→ chuẩn hóa thời gian → xuất JSON.
```

Việc cung cấp `{currentDate}` giúp mô hình xử lý chính xác các biểu thức thời gian tương đối, trong khi `{formatInstructions}` đảm bảo cấu trúc đầu ra tương thích với `BeanOutputConverter`.

Các ràng buộc về JSON thuần, không Markdown, không giải thích và không hiển thị quá trình suy luận giúp kết quả có thể được Jackson deserialize trực tiếp và ổn định hơn khi tích hợp AI vào ứng dụng Java.
