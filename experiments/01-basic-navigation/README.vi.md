# Experiment 01 – Tương tác cơ bản với trình duyệt

## 1. Mục tiêu

Xác minh GitHub Copilot có thể sử dụng Playwright MCP để điều khiển trình duyệt và hoàn thành một workflow TodoMVC cơ bản hay không.

Experiment tập trung vào việc điều hướng, kiểm tra trang, tương tác với phần tử và xác minh trạng thái.

## 2. Phạm vi

Experiment này bao gồm:

- Điều hướng trình duyệt.
- Kiểm tra accessibility snapshot.
- Xác định phần tử.
- Nhập và submit văn bản.
- Tương tác với todo item.
- Xác minh trạng thái cuối cùng.
- Chụp ảnh màn hình.

## 3. Kịch bản kiểm thử

| Bước | Hành động | Kết quả mong đợi |
|---|---|---|
| 1 | Truy cập ứng dụng TodoMVC. | Ứng dụng tải thành công. |
| 2 | Kiểm tra trang bằng accessibility snapshot. | Có thể kiểm tra cấu trúc trang và các phần tử hiện có. |
| 3 | Thêm hai todo item. | Cả hai todo item hiển thị trong danh sách. |
| 4 | Đánh dấu todo item đầu tiên là completed. | Item đầu tiên được đánh dấu hoàn thành. |
| 5 | Kiểm tra lại trang sau thao tác. | Có thể kiểm tra danh sách todo đã cập nhật và trạng thái các item. |
| 6 | Xác minh trạng thái cuối cùng. | Cả hai item đều tồn tại. Item đầu tiên đã hoàn thành, item thứ hai vẫn active. |
| 7 | Chụp ảnh màn hình cuối cùng. | Trạng thái trình duyệt cuối cùng được lưu thành file ảnh. |

## 4. Dữ liệu kiểm thử

| Trường | Giá trị |
|---|---|
| Todo item 1 | Buy groceries |
| Todo item 2 | Learn Playwright MCP |

## 5. Thông tin thực thi

Hoàn thành phần này sau khi chạy experiment.

| Thuộc tính | Giá trị |
|---|---|
| Tool | Playwright MCP |
| AI Agent | GitHub Copilot |
| Ứng dụng mục tiêu | [TodoMVC Demo](https://demo.playwright.dev/todomvc/) |
| Browser | Ghi nhận sau khi thực thi |
| Ngày thực thi | Ghi nhận sau khi thực thi |
| Trạng thái | Chưa chạy |

## 6. Bằng chứng

Lưu các ảnh chụp màn hình trong thư mục `screenshots/`.

| Bằng chứng | File |
|---|---|
| Trạng thái trình duyệt ban đầu | `screenshots/initial-state.png` |
| Trạng thái trình duyệt cuối cùng | `screenshots/final-state.png` |

Accessibility snapshot là dữ liệu cấu trúc của trang, không phải ảnh chụp màn hình. Nếu cần bằng chứng trực quan, hãy chụp screenshot riêng.

## 7. Quan sát

Ghi nhận quan sát thực tế sau khi thực thi:

- **Browser Launch:** Trình duyệt có khởi chạy thành công không?
- **MCP Tool Discovery:** GitHub Copilot có nhận diện được các browser tool cần thiết không?
- **Page Inspection:** Agent có kiểm tra được cấu trúc trang không?
- **Element Identification:** Agent có xác định đúng các phần tử không?
- **Browser Interaction:** Agent có hoàn thành được các thao tác yêu cầu không?
- **State Verification:** Agent có xác minh đúng trạng thái todo cuối cùng không?
- **Screenshot Capture:** Screenshot có được lưu đúng vào các file yêu cầu không?

## 8. Lỗi và sai lệch

Ghi nhận lỗi, hành vi ngoài dự kiến hoặc những thao tác cần can thiệp thủ công trong quá trình thực thi.

Đồng thời ghi lại những điểm khác biệt giữa kịch bản dự kiến và quá trình thực tế.

Nếu không có lỗi, ghi nhận experiment đã hoàn thành mà không phát hiện vấn đề.

## 9. Kết luận

Tổng hợp kết quả experiment dựa trên bằng chứng thực thi.

Bao gồm:

- Kết quả mong đợi có đạt được hay không.
- Những thao tác hoạt động đúng như dự kiến.
- Các giới hạn hoặc vấn đề đã quan sát được.
- Những điểm cần tìm hiểu thêm trong các experiment tiếp theo.

Không đưa ra kết luận trước khi experiment được thực thi.