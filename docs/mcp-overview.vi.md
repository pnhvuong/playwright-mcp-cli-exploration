# Tổng quan về Playwright MCP

## 1. Giới thiệu

Playwright MCP là một browser automation server, cung cấp các khả năng điều khiển trình duyệt của Playwright cho AI agent thông qua Model Context Protocol (MCP).

AI agent có thể sử dụng các tool do server cung cấp để kiểm tra trang web, tương tác với các phần tử và kiểm tra kết quả sau mỗi thao tác trên trình duyệt.

Nhờ đó, AI agent có thể thực hiện các tác vụ tự động hóa trình duyệt mà không cần người dùng viết một Playwright automation script truyền thống cho từng tác vụ.

## 2. Model Context Protocol (MCP) là gì?

Model Context Protocol (MCP) là một giao thức mở, chuẩn hóa cách các ứng dụng AI kết nối với các tool và nguồn dữ liệu bên ngoài.

Trong một hệ thống MCP thông thường:

- **MCP host** là ứng dụng AI cung cấp môi trường hoạt động cho AI agent.
- **MCP client** quản lý việc giao tiếp giữa host và MCP server.
- **MCP server** cung cấp các tool hoặc khả năng khác cho ứng dụng AI.
- **AI agent** phân tích yêu cầu của người dùng và quyết định khi nào cần sử dụng các tool có sẵn.

Playwright MCP sử dụng MCP để cung cấp các tool tự động hóa trình duyệt cho AI agent.

## 3. Kiến trúc

Playwright MCP sử dụng mô hình client-server của MCP để kết nối ứng dụng AI với các khả năng tự động hóa trình duyệt.

### 3.1 Sơ đồ kiến trúc

```text
+--------------------------------+
|           MCP Host             |
|                                |
|       GitHub Copilot           |
|                                |
|          AI Agent              |
|                                |
|          MCP Client            |
+---------------+----------------+
                |
                | MCP communication
                |
+---------------v----------------+
|       Playwright MCP Server    |
|                                |
|     Browser Automation Tools   |
|                                |
|          Playwright            |
+---------------+----------------+
                |
                | Browser control
                |
+---------------v----------------+
|            Browser             |
|                                |
|       Web Application          |
+--------------------------------+
```

Sơ đồ thể hiện các thành phần chính và luồng giao tiếp. MCP client là một phần của ứng dụng host. Playwright được MCP server sử dụng để điều khiển trình duyệt, không phải một MCP server riêng biệt.

### 3.2 Các thành phần chính

| Thành phần | Vai trò |
|---|---|
| MCP Host (GitHub Copilot) | Cung cấp môi trường ứng dụng AI và chứa MCP client. |
| AI Agent | Hiểu yêu cầu của người dùng, lập kế hoạch hành động và phân tích kết quả. |
| MCP Client | Kết nối đến MCP server và gửi yêu cầu gọi tool. |
| Playwright MCP Server | Cung cấp các tool tự động hóa trình duyệt và xử lý việc thực thi chúng. |
| Playwright | Thực hiện các thao tác trên trình duyệt theo yêu cầu của MCP server. |
| Browser | Chạy ứng dụng web mục tiêu và hiển thị các trang của ứng dụng. |

## 4. Playwright MCP hoạt động như thế nào?

Một workflow tự động hóa trình duyệt thông thường gồm các bước:

1. Người dùng gửi yêu cầu tự động hóa trình duyệt cho AI agent.
2. AI agent phân tích yêu cầu và xác định các thao tác cần thực hiện.
3. AI agent yêu cầu MCP client gọi tool tương ứng.
4. MCP client gửi yêu cầu gọi tool đến Playwright MCP server.
5. MCP server sử dụng Playwright để thực hiện thao tác trên trình duyệt.
6. Kết quả được trả về AI agent thông qua MCP client.
7. AI agent phân tích kết quả và quyết định có cần thực hiện thao tác tiếp theo hay đã hoàn thành công việc.

Agent có thể gọi nhiều tool theo thứ tự. Kết quả của một thao tác có thể được sử dụng để quyết định thao tác tiếp theo.

## 5. Các khả năng tự động hóa trình duyệt

Playwright MCP cung cấp các tool để tương tác và kiểm tra trình duyệt.

Các khả năng phổ biến bao gồm:

| Khả năng | Mô tả |
|---|---|
| Navigation | Mở URL và điều hướng giữa các trang. |
| Page Inspection | Đọc thông tin trang thông qua accessibility snapshot. |
| Element Identification | Tìm phần tử dựa trên thông tin thu được từ việc kiểm tra trang. |
| User Interaction | Click phần tử, nhập văn bản, chọn option và thực hiện các thao tác được hỗ trợ khác. |
| State Verification | Kiểm tra trang sau thao tác để xác định trạng thái kết quả. |
| Screenshots | Chụp trang trình duyệt dưới dạng hình ảnh. |
| Browser Management | Quản lý page, tab và các thao tác trình duyệt thông qua những tool khả dụng. |

Các tool khả dụng phụ thuộc vào phiên bản Playwright MCP và những capability được bật. Một số nhóm tool có thể cần cấu hình bổ sung.

Xem danh sách hiện tại tại tài liệu chính thức [Playwright MCP Capabilities](https://playwright.dev/mcp/capabilities).

## 6. Kiểm tra trang và xác định phần tử

AI agent cần có thông tin về trang hiện tại trước khi có thể tương tác với đúng phần tử.

Playwright MCP cung cấp thông tin trang thông qua accessibility snapshot.

Accessibility snapshot biểu diễn trang dưới dạng một cây cấu trúc gồm các phần tử có thông tin accessibility. Snapshot có thể bao gồm:

- Role của phần tử, ví dụ `button`, `textbox` và `checkbox`.
- Accessible name và nội dung văn bản.
- Mối quan hệ và cấu trúc phân cấp giữa các phần tử.
- Các reference có thể được sử dụng bởi browser interaction tools.

Agent sử dụng thông tin này để xác định phần tử và lựa chọn thao tác phù hợp.

### Accessibility Snapshot và Screenshot khác nhau như thế nào?

Hai loại dữ liệu này có mục đích khác nhau:

| Loại dữ liệu | Mục đích |
|---|---|
| Accessibility Snapshot | Cung cấp thông tin trang có cấu trúc để agent xác định và tương tác với các phần tử. |
| Screenshot | Cung cấp hình ảnh trực quan của trang trình duyệt. |

Screenshot hữu ích cho việc quan sát giao diện, nhưng không nên nhầm lẫn với accessibility snapshot. Snapshot cung cấp thông tin có cấu trúc phục vụ việc tương tác với phần tử.

Tham khảo tài liệu chính thức về [Snapshots](https://playwright.dev/mcp/snapshots) và [Screenshots](https://playwright.dev/mcp/tools/screenshots).

## 7. Tương tác và xác minh trên trình duyệt

Một quy trình tương tác thông thường:

```text
Inspect Page
     |
     v
Identify Element
     |
     v
Perform Action
     |
     v
Inspect Updated Page
     |
     v
Verify Expected State
```

Ví dụ, khi thêm một todo item:

1. Kiểm tra trang TodoMVC.
2. Xác định ô nhập todo.
3. Nhập nội dung todo.
4. Submit nội dung.
5. Kiểm tra lại trang sau thao tác.
6. Xác minh todo mới đã hiển thị.

Agent nên kiểm tra trạng thái trang sau thao tác thay vì mặc định rằng thao tác đã thành công.

## 8. Các khía cạnh kỹ thuật cần tìm hiểu

Khi khám phá Playwright MCP, cần chú ý các khía cạnh sau:

- **Tool Discovery:** MCP client cung cấp các tool khả dụng của server cho AI agent như thế nào.
- **Tool Invocation:** Agent lựa chọn và gọi tool cần thiết như thế nào.
- **Context Usage:** Thông tin trang và kết quả tool ảnh hưởng đến context của agent như thế nào.
- **Element Identification:** Agent xác định đúng phần tử trên trang bằng cách nào.
- **Browser Session Management:** Trạng thái trình duyệt được duy trì qua nhiều thao tác như thế nào.
- **Execution Feedback:** Kết quả thành công, lỗi và phản hồi từ tool được trả về agent như thế nào.
- **Capabilities and Configuration:** Cấu hình server ảnh hưởng đến các tool mà agent có thể sử dụng như thế nào.

Các nội dung này sẽ được tìm hiểu thêm thông qua những experiment trong repository.

## 9. Cài đặt và cấu hình

Hướng dẫn thiết lập cho repository này được trình bày trong file `README.md` ở thư mục gốc.

Để tìm hiểu chi tiết về cấu hình MCP server và tích hợp GitHub Copilot, tham khảo tài liệu chính thức:

- [Playwright MCP – Getting Started](https://playwright.dev/docs/getting-started-mcp)
- [VS Code – Add and Use MCP Servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## 10. Tài liệu tham khảo

- [Playwright MCP – Getting Started](https://playwright.dev/docs/getting-started-mcp)
- [Playwright MCP – Capabilities](https://playwright.dev/mcp/capabilities)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [VS Code MCP Configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)