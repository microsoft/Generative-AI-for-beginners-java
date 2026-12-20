# Hướng dẫn Spring Boot với Foundry Local

Chạy một mô hình ngôn ngữ nhỏ trên máy của bạn và gọi
điểm cuối REST tương thích với OpenAI từ một ứng dụng Java chạy trong bảng điều khiển. Không triển khai lên Azure, đăng nhập Azure,
dùng khóa API đám mây hay suy luận trên đám mây. **GPT-5.6 Luna chỉ có trên Azure; không
cấu hình mô hình này làm mô hình Foundry Local.**

## Phiên bản và điều kiện tiên quyết

| Thành phần | Phiên bản |
| --- | --- |
| Java | 21 trở lên |
| Maven | 3.6.3 trở lên |
| Spring Boot | 4.1.1 |
| OpenAI Java SDK | 4.63.1 |
| Foundry Local SDK (máy chủ REST cục bộ) | 2.0.1 |
| Node.js (máy chủ REST cục bộ) | 20 trở lên |
| Foundry Local CLI (bản phát hành riêng, không bắt buộc) | bản xem trước 0.10.3 |

Spring Boot quản lý các phiên bản của Spring Framework, Jackson, JUnit và plugin Maven.
Ví dụ này sử dụng trực tiếp OpenAI Java SDK, không dùng Spring AI. Thuộc tính milestone cũ, không còn được sử dụng, của
Spring AI và kho lưu trữ đã bị loại bỏ.

Mô hình khởi đầu được khuyến nghị là **Qwen 2.5 0.5B**, biến thể CPU
`qwen2.5-0.5b-instruct-generic-cpu:4` (xấp xỉ 822 MB trong danh mục).
Mô hình này không yêu cầu các trình thực thi GPU. Có thể chọn rõ ràng các mô hình nhỏ khác được hỗ trợ và đã lưu trong bộ nhớ đệm.
Việc cài đặt mô hình và môi trường chạy cần có kết nối mạng;
prompt và quá trình suy luận vẫn chạy cục bộ. Foundry Local vẫn có thể xuất một lượng tối thiểu thông tin chẩn đoán của môi trường chạy
ngay cả khi đã tắt các telemetry không thiết yếu.

Chạy các lệnh sau từ thư mục ví dụ này.

## Xây dựng và kiểm thử Java

```powershell
mvn clean verify
```

Các bài kiểm thử hợp đồng HTTP khởi chạy một máy chủ loopback tạm thời và kiểm thử OpenAI Java SDK thực tế.
Chúng bao quát việc tuần tự hóa yêu cầu, khám phá mô hình, chọn mô hình tường minh, danh sách mô hình mơ hồ hoặc không hợp lệ, lỗi HTTP, phản hồi trống,
URL chỉ dùng cục bộ và việc truyền lỗi từ dòng lệnh.
Các bài kiểm thử không cần mô hình hay kết nối mạng ngoài việc cài đặt các phần phụ thuộc Maven.
Bài kiểm thử trực tiếp chỉ chạy khi được bật.

## Khởi chạy mô hình cục bộ

### Khuyến nghị: máy chủ SDK được ghim phiên bản

Không có Java SDK gốc cho Foundry Local. Trình trợ giúp Node.js nhỏ này lưu trữ máy chủ REST của SDK chính thức;
ứng dụng và yêu cầu trò chuyện vẫn được viết bằng Java.

Cài đặt các phần phụ thuộc môi trường chạy đã ghim phiên bản:

```powershell
npm ci
```

Nếu Windows x64 không thể kết nối NuGet trong quá trình cài đặt thành phần gốc của SDK, hãy dùng phương án dự phòng được cung cấp.
Phương án này tải xuống kho lưu trữ môi trường chạy chính thức tương ứng từ GitHub, kiểm tra
mã băm SHA-256 của bản phát hành và đặt các DLL bên cạnh tiện ích bổ sung gốc. Phương án này không
tắt xác thực TLS, không yêu cầu quyền nâng cao và không chỉnh sửa mã nguồn SDK.

```powershell
npm ci --ignore-scripts
pwsh -File ./scripts/install-foundry-runtime.ps1
```

Liệt kê các mô hình đã được lưu trong bộ nhớ đệm trên máy này:

```powershell
npm run start:foundry -- --list
```

Trong lần chạy đầu tiên, hãy cho phép tải xuống mô hình CPU nhỏ một cách tường minh:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --download --port 5273
```

Trong các lần chạy tiếp theo, hãy bỏ qua `--download` để yêu cầu dùng mô hình đã lưu trong bộ nhớ đệm:

```powershell
npm run start:foundry -- --model qwen2.5-0.5b-instruct-generic-cpu:4 --port 5273
```

Trình trợ giúp ưu tiên mô hình phù hợp đã lưu trong bộ nhớ đệm, chấp nhận bí danh hoặc ID biến thể chính xác,
và từ chối khi không tìm thấy mô hình, trừ khi `--download` được cung cấp. Trình trợ giúp chỉ đăng ký trình thực thi của
mô hình đã chọn nếu cần. Các biến thể GPU đã lưu trong bộ nhớ đệm vẫn có thể cần các gói trình thực thi tương thích
và trình điều khiển phù hợp.

Nếu cổng 5273 đang được sử dụng, hãy truyền `--port 0` để dùng một cổng còn trống. Khi sẵn sàng, trình trợ giúp sẽ in ra
`FOUNDRY_LOCAL_BASE_URL`, ID `FOUNDRY_LOCAL_MODEL` chính xác và PID của mô hình.
Dùng điểm cuối được in ra trong Java. Để cửa sổ dòng lệnh này mở trong khi chạy Java;
**Ctrl+C** sẽ dừng máy chủ REST và giải phóng mô hình.

Bộ nhớ đệm mặc định nằm tại `~/.foundry/cache/models`. Đặt `FOUNDRY_LOCAL_CACHE_DIR` để dùng một bộ nhớ đệm hiện có
khác. Nhật ký và trạng thái của trình trợ giúp được ghi trong thư mục của ví dụ này.
`target/foundry-local` Hãy dừng trình trợ giúp trước khi chạy `mvn clean`.

### Không bắt buộc: Foundry Local CLI

CLI và SDK có các bản phát hành độc lập: CLI **0.10.3** đóng gói SDK **1.2.4**;
trong khi trình trợ giúp ở trên dùng SDK **2.0.1**. Việc cài đặt CLI mới nhất không cài đặt SDK ngôn ngữ mới nhất. Xem
ghi chú phát hành của [CLI](https://github.com/microsoft/Foundry-Local/releases/tag/cli-preview-0.10.3).

Trên Windows, nếu chưa có CLI, hãy dùng lệnh cài đặt cho từng người dùng:

```powershell
winget install --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Hoặc nâng cấp bản cài đặt hiện có:

```powershell
winget upgrade --id Microsoft.FoundryLocal --exact --source winget --scope user --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
foundry --version
```

CLI 0.10.x thay thế các lệnh cũ bằng `foundry service` các lệnh mới: `foundry server`:

```powershell
foundry server start --port 5273
foundry cache list
foundry model load qwen2.5-0.5b-instruct-generic-cpu:4
foundry server status --output json
```

`model load` yêu cầu đã có sẵn một mô hình đã tải xuống. Kiểm tra `foundry model --help` các lệnh tải xuống tại
. Hãy dùng điểm cuối thực tế trong đầu ra trạng thái; nếu không, CLI sẽ dùng một cổng được tự động gán.
Không khởi chạy CLI và trình trợ giúp SDK trên cùng một cổng. Khi hoàn tất:
Khi hoàn tất:

```powershell
foundry server stop
```

## Chạy ứng dụng Java

Trong cửa sổ dòng lệnh thứ hai, đặt điểm cuối và ID mô hình chính xác mà máy chủ của bạn đã in ra:

```powershell
$env:FOUNDRY_LOCAL_BASE_URL = "http://127.0.0.1:5273/v1"
$env:FOUNDRY_LOCAL_MODEL = "qwen2.5-0.5b-instruct-generic-cpu:4"
mvn spring-boot:run
```

Hoặc chạy ứng dụng đã được đóng gói:

```powershell
java -jar target/foundry-local-spring-boot-0.0.1-SNAPSHOT.jar
```

Điểm vào Java duy nhất là `com.example.Application`. Ứng dụng in ra điểm cuối được chọn,
ID mô hình thực tế, prompt và phản hồi được tạo, sau đó đóng ngữ cảnh Spring
và HTTP client. Nếu suy luận thất bại hoặc không có văn bản phản hồi, ứng dụng sẽ
thoát với trạng thái lỗi thay vì đưa ra một giá trị giữ chỗ trông như thành công.

### Cấu hình

| Biến môi trường | Mặc định | Mục đích |
| --- | --- | --- |
| `FOUNDRY_LOCAL_BASE_URL` | `http://127.0.0.1:5273/v1` | Điểm cuối HTTP loopback, bao gồm `/v1` |
| `FOUNDRY_LOCAL_MODEL` | Để trống | ID mô hình chính xác; nếu không, hãy chọn mô hình duy nhất được quảng bá |
| `FOUNDRY_LOCAL_PROMPT` | Câu hỏi một câu về các mô hình cục bộ | Prompt được gửi bởi chương trình chạy trong bảng điều khiển |

Các đối số Spring tương đương là `--foundry.local.base-url=...`,
`--foundry.local.model=...`, và `--foundry.local.prompt=...`.
Chỉ chấp nhận các điểm cuối HTTP loopback. Các điểm cuối/đám mây từ xa, thông tin xác thực nhúng,
chuỗi truy vấn và đường dẫn không có `/v1` đều bị từ chối.

Thiết lập mô hình để trống chỉ hoạt động khi `/v1/models` quảng bá chính xác một mô hình.
Mô hình được quảng bá chưa chắc đã được tải. Nếu có nhiều mô hình được quảng bá,
hãy đặt ID chính xác của mô hình đã tải thay vì dựa vào thứ tự trong danh mục.

Các yêu cầu sử dụng `temperature=0`, giới hạn đầu ra 150 token, thời gian chờ 120 giây và
không tự động thử lại. Trường `max_tokens` của yêu cầu là có chủ ý: trường này
được hỗ trợ bởi hợp đồng REST của Foundry Local, mặc dù OpenAI Java đánh dấu
trường đó là lỗi thời đối với các mô hình đám mây mới hơn. Danh tính mô hình lấy từ cấu hình hoặc
quá trình khám phá, chứ không phải từ những gì mô hình tự nhận về mình.

## Xác thực trực tiếp

Khi máy chủ cục bộ đang chạy, hãy chạy tất cả các bài kiểm thử, bao gồm cả bài kiểm thử trực tiếp không bắt buộc.
Thay cổng của điểm cuối bằng giá trị mà máy chủ của bạn in ra. Hãy đặt các thuộc tính Maven có dấu chấm trong PowerShell giữa dấu ngoặc kép:
trong PowerShell:

```powershell
mvn "-Dfoundry.local.live=true" "-Dfoundry.local.base-url=http://127.0.0.1:5273/v1" "-Dfoundry.local.model=qwen2.5-0.5b-instruct-generic-cpu:4" verify
```

Bài kiểm thử trực tiếp gọi `Application.main`, cung cấp thông tin “Thủ đô của
Pháp là Paris”, yêu cầu nêu tên thành phố và xác nhận văn bản thực tế được tạo ra là
`Paris`. Bài kiểm thử xác minh kết quả về mặt ngữ nghĩa, không chỉ kiểm tra trạng thái HTTP thành công.

Đây là bước kiểm tra tích hợp, không phải phép đo chuẩn về độ chính xác. Trong quá trình xác thực, mô hình
0.5B này trả lời một prompt riêng “2 + 2” bằng `3` thông qua cả Java lẫn REST
trực tiếp. Đừng dựa vào mô hình để tính toán hay đảm bảo độ chính xác thực tế nếu chưa xác minh độc lập;
hãy dùng các công cụ xác định để tính toán.

## Khắc phục sự cố

| Triệu chứng | Kiểm tra |
| --- | --- |
| Từ chối kết nối | Chờ thông báo sẵn sàng; dùng cổng được in ra và `/v1` đường dẫn. |
| Có nhiều mô hình được quảng bá | Đặt `FOUNDRY_LOCAL_MODEL` thành ID chính xác của mô hình đã tải. |
| Không tìm thấy mô hình | Dùng `--list`, hoặc cho phép tải xuống một cách tường minh bằng `--download`. |
| Trình thực thi GPU bị lỗi hoặc treo | Dùng mô hình CPU nhỏ. Mô hình GPU đã lưu trong bộ nhớ đệm vẫn cần trình thực thi tương ứng. |
| CLI vẫn ở trạng thái `initializing` | Đọc `foundry server logs --lines 80`; dừng daemon và dùng trình trợ giúp SDK. |
| TLS của NuGet/lỗi tải xuống | Khắc phục sự cố mạng hoặc dùng phương án dự phòng Windows x64 đã xác minh ở trên. Không tắt TLS. |
| Cổng đang được sử dụng | Dùng `--port 0` và cấu hình Java bằng điểm cuối được in ra. |
| Không có lựa chọn hoặc văn bản trống | Ứng dụng cố ý báo lỗi; hãy kiểm tra nhật ký mô hình và môi trường chạy. |

## Mã nguồn và tài liệu tham khảo

- [Application.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/Application.java): chương trình chạy Spring Boot một lần.
- [FoundryLocalService.java](../../../../04-PracticalSamples/foundrylocal/src/main/java/com/example/FoundryLocalService.java): khám phá có kiểu và hoàn tất trò chuyện cục bộ.
- [FoundryLocalServiceTest.java](../../../../04-PracticalSamples/foundrylocal/src/test/java/com/example/FoundryLocalServiceTest.java): kiểm thử hợp đồng HTTP, chương trình chạy và kiểm thử trực tiếp.
- [start-foundry.mjs](../../../../04-PracticalSamples/foundrylocal/scripts/start-foundry.mjs): máy chủ REST SDK chính thức, có chọn mô hình đã lưu trong bộ nhớ đệm và dọn dẹp.
- [install-foundry-runtime.ps1](../../../../04-PracticalSamples/foundrylocal/scripts/install-foundry-runtime.ps1): phương án dự phòng môi trường chạy gốc Windows x64 đã xác minh.
- [application.properties](../../../../04-PracticalSamples/foundrylocal/src/main/resources/application.properties), [pom.xml](../../../../04-PracticalSamples/foundrylocal/pom.xml), và [package.json](../../../../04-PracticalSamples/foundrylocal/package.json): cấu hình và các phần phụ thuộc.
- [Tích hợp REST của Foundry Local](https://learn.microsoft.com/azure/foundry-local/how-to/how-to-integrate-with-inference-sdks).
- [Bản phát hành Foundry Local 2.0.1 và ghi chú di chuyển](https://github.com/microsoft/Foundry-Local/releases/tag/v2.0.1).
- [Chương 04: Ví dụ thực tiễn](../README.md).

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->