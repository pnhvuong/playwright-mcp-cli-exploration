# Khám phá Playwright MCP & CLI

Repository này tập trung tìm hiểu thực tế Playwright MCP và Playwright CLI trong việc tự động hóa trình duyệt bằng AI.

## 1. Tổng quan

Repository này tìm hiểu hai cách để AI agent tự động hóa trình duyệt web:

- **Playwright MCP:** Cung cấp các tool tự động hóa trình duyệt cho AI agent thông qua Model Context Protocol (MCP).
- **Playwright CLI:** Cung cấp các công cụ dòng lệnh và agent skills để coding agent điều khiển trình duyệt.

Mục tiêu là hiểu cách hai công cụ hoạt động, cách tích hợp với các AI agent như GitHub Copilot và mức độ hiệu quả khi thực hiện các tác vụ tự động hóa trình duyệt phổ biến.

## 2. Mục tiêu

Nội dung tìm hiểu bao gồm:

- Tìm hiểu cách Playwright MCP và Playwright CLI hoạt động.
- Cài đặt và cấu hình cả hai công cụ.
- Tích hợp cả hai với GitHub Copilot.
- Thực hiện các kịch bản tự động hóa trình duyệt có thể so sánh được.
- Đánh giá tính năng, giới hạn và mức độ dễ sử dụng.
- Ghi nhận quan sát và so sánh kết quả.

### Ngoài phạm vi

Repository này không được xây dựng nhằm:

- Phát triển một Playwright Test framework để sử dụng trong production.
- Xây dựng Page Object hoặc business flow riêng cho ứng dụng.
- Chuyển đổi các bài kiểm thử Selenium hiện tại.

## 3. Yêu cầu trước khi bắt đầu

Cài đặt các công cụ sau:

| Công cụ | Mục đích |
| --- | --- |
| Node.js 18 trở lên | Môi trường runtime cần thiết cho Playwright MCP |
| npm | Công cụ quản lý package, được cài kèm Node.js |
| Visual Studio Code | Môi trường phát triển |
| GitHub Copilot | AI coding agent |
| Git | Quản lý mã nguồn |

Kiểm tra phiên bản Node.js và npm:

```bash
node --version
npm --version
```

Kiểm tra tài liệu của từng công cụ để biết thêm các yêu cầu cần thiết.

## 4. Bắt đầu

### 4.1 Clone repository

```bash
git clone <repository-url>
cd playwright-mcp-cli-exploration
```

### 4.2 Thiết lập Playwright MCP

Repository có file cấu hình MCP ở cấp workspace:

```text
.mcp.json
```

Mở repository bằng Visual Studio Code, sau đó cấu hình hoặc bật Playwright MCP server để GitHub Copilot có thể sử dụng.

Xem hướng dẫn tại Playwright MCP Overview.

### 4.3 Thiết lập Playwright CLI

Cài đặt Playwright CLI và agent skills, sau đó kiểm tra CLI có thể sử dụng trong terminal.

Xem hướng dẫn tại Playwright CLI Overview `mcp-overview.md`.

> **Lưu ý:** Playwright CLI khác với Playwright Test CLI. Repository này tìm hiểu cách điều khiển trình duyệt thông qua Playwright CLI, không sử dụng `@playwright/test` làm test runner.

## 5. Cấu trúc repository

```text
playwright-mcp-cli-exploration/
│
├── .mcp.json
├── .gitignore
├── package.json
│
├── docs/
│   ├── mcp-overview.md
│   ├── cli-overview.md
│   └── mcp-vs-cli.md
│
├── experiments/
│   ├── 01-basic-browser-interaction/
│   ├── 02-form-interaction/
│   ├── 03-element-verification/
│   └── ...
│
└── findings/
    └── comparison.md
```

### Vai trò của từng thư mục

| Thư mục | Vai trò |
| --- | --- |
| `docs/` | Tài liệu khái niệm, hướng dẫn cài đặt, sử dụng và đánh giá công cụ. |
| `experiments/` | Các kịch bản thử nghiệm, prompt, bằng chứng thực thi và ghi chú. |
| `findings/` | Tổng hợp phát hiện, kết quả đánh giá và kết luận. |

Trong quá trình sử dụng, các công cụ có thể tạo những thư mục runtime như `.playwright/` và `.playwright-mcp/`. Đây là dữ liệu phát sinh trong quá trình chạy, không phải nội dung tài liệu nguồn. Không commit các thư mục này trừ khi có lý do cụ thể để chia sẻ nội dung bên trong.

## 6. Các kịch bản thử nghiệm

Mỗi experiment sử dụng một kịch bản tự động hóa trình duyệt để tìm hiểu và đánh giá các công cụ.

Các kịch bản ban đầu:

| ID | Kịch bản | Mục đích |
| --- | --- | --- |
| 01 | Basic Browser Interaction | Truy cập trang, kiểm tra nội dung và tương tác với các phần tử. |
| 02 | Form Interaction | Nhập dữ liệu vào form và submit. |
| 03 | Element Verification | Xác định phần tử và kiểm tra trạng thái của chúng. |
| 04 | Dynamic Content | Tương tác với nội dung thay đổi sau hành động của người dùng. |
| 05 | Error Handling | Quan sát cách agent xử lý hành động thất bại và kết quả ngoài dự kiến. |
| 06 | Multi-step Workflow | Thực hiện một chuỗi các hành động trình duyệt có liên quan. |

Mỗi experiment nên có các file sau khi phù hợp:

- `README.md` – Mục tiêu, phạm vi, kịch bản và kết quả mong đợi.
- `prompt.md` – Prompt chính xác đã gửi cho AI agent.
- `notes.md` – Quan sát thực tế, lỗi và những điểm khác với dự kiến.
- `screenshots/` – Ảnh chụp màn hình và bằng chứng trực quan khác.

Ví dụ:

```text
experiments/
└── 01-basic-browser-interaction/
    ├── README.md
    ├── README.vi.md
    ├── prompt.md
    ├── notes.md
    └── screenshots/
        ├── initial-state.png
        └── final-state.png
```

## 7. Tiêu chí đánh giá

Đánh giá hai cách tiếp cận bằng các kịch bản và điều kiện có thể so sánh được.

| Hạng mục đánh giá | Nội dung cần tìm hiểu |
| --- | --- |
| Setup Complexity | Mức độ dễ dàng khi cài đặt và cấu hình từng công cụ. |
| Agent Integration | AI agent có dễ phát hiện và sử dụng các tool không? |
| Browser Interaction | Agent tương tác với ứng dụng web hiệu quả như thế nào? |
| Element Identification | Agent xác định và chọn phần tử trên trang bằng cách nào? |
| Context Usage | Agent sử dụng bao nhiêu context trong một workflow? |
| Execution Time | Agent mất bao lâu để hoàn thành workflow? |
| Debugging | Việc tìm hiểu và phân tích lỗi có dễ dàng không? |
| Reliability | Agent có thể thực hiện cùng một kịch bản một cách nhất quán không? |

Ghi lại kết quả đánh giá chi tiết và kết luận tại:

```text
findings/comparison.md
```

Xem MCP vs CLI để biết cách tiếp cận khi đánh giá.

## 8. Tài liệu

| Tài liệu | Mô tả |
| --- | --- |
| Playwright MCP Overview | Khái niệm MCP, kiến trúc, cấu hình và cách sử dụng. |
| Playwright CLI Overview | Cài đặt CLI, cấu hình, các lệnh và agent skills. |
| MCP vs CLI | Cách tiếp cận đánh giá và các tiêu chí so sánh. |

## 9. Nguyên tắc thực hiện

Để quá trình tìm hiểu nhất quán và có giá trị:

1. Sử dụng các kịch bản có thể so sánh được cho cả hai công cụ khi có thể.
2. Sử dụng cùng ứng dụng mục tiêu và dữ liệu kiểm thử khi so sánh kết quả.
3. Lưu lại prompt chính xác đã sử dụng.
4. Ghi nhận quan sát thực tế và bằng chứng đi kèm.
5. Xác minh trạng thái trình duyệt trước khi kết luận một hành động đã thành công.
6. Phân biệt kết quả quan sát được với các giả định.
7. Không đưa ra kết luận khi chưa thu thập đủ bằng chứng.

## 10. Tài liệu tham khảo chính thức

- [Playwright MCP](https://playwright.dev/docs/getting-started-mcp)
- [Playwright CLI](https://playwright.dev/docs/getting-started-cli)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [VS Code MCP Servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)