## Câu 1: Theo em, tiêu chí nào để quyết định khi nào thì mình nên gõ lệnh `git commit`?

Theo em, việc commit không nên phụ thuộc vào thời gian cố định hay số lượng dòng code đã viết, mà nên dựa vào mức độ hoàn thành của một công việc có ý nghĩa.

Em sẽ commit khi:

- Hoàn thành một tính năng hoặc một phần chức năng độc lập.
- Sửa xong một lỗi cụ thể.
- Hoàn thành việc tái cấu trúc mã nguồn (refactoring).
- Đã kiểm tra và đảm bảo những thay đổi hoạt động đúng như mong đợi.

Ví dụ, trong bài tập Blog:

- Sau khi chuyển đổi thanh điều hướng sang thẻ `<nav>`, em sẽ tạo một commit.
- Sau khi chuyển đổi nội dung bài viết sang `<main>` và `<article>`, em sẽ tạo một commit khác.

Điều này giúp:

- Lịch sử Git rõ ràng, dễ đọc.
- Dễ dàng kiểm tra và review mã nguồn.
- Dễ dàng xác định nguyên nhân gây lỗi.
- Dễ dàng hoàn tác những thay đổi khi cần thiết.

## Câu 2: Giả sử trang Blog có thêm một thanh Menu bên lề chứa các quảng cáo và tag nổi bật, em sẽ dùng Semantic tag nào để chứa nó?

Em sẽ sử dụng thẻ `<aside>` vì đây là thẻ Semantic HTML đại diện cho những nội dung bổ trợ, có liên quan gián tiếp hoặc nằm ngoài nội dung chính của trang web.

### Ví dụ

<aside>
    <section>
        <h2>Advertisements</h2>
        <p>Advertisement content</p>
    </section>

    <section>
        <h2>Popular Tags</h2>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </section>
</aside>

Việc sử dụng `<aside>` thay vì `<div>` mang lại những lợi ích sau:

- Giúp trình duyệt hiểu rõ hơn cấu trúc trang web.
- Hỗ trợ công cụ tìm kiếm hiểu được vai trò của nội dung.
- Cải thiện Accessibility.
- Giúp mã nguồn có ý nghĩa và dễ bảo trì hơn.

Tuy nhiên, không phải cứ nội dung nằm bên lề thì sử dụng `<aside>`. Tuỳ thuộc vào nội dung và ý nghĩa của nó.

Nếu các tag nổi bật là một nhóm liên kết điều hướng quan trọng, em có thể sử dụng thêm `<nav>` bên trong `<aside>`.

## Câu 3: Khái niệm Staging Area (vùng đệm) trong Git có ý nghĩa gì đối với chiến lược Commit của em?

Staging Area là khu vực trung gian giữa Working Directory và Local Repository, cho phép em lựa chọn những thay đổi sẽ được đưa vào commit tiếp theo.

### Ý nghĩa đối với chiến lược Commit

- Cho phép lựa chọn những thay đổi cần commit thay vì commit toàn bộ mã nguồn đã chỉnh sửa.
- Giúp phân chia các thay đổi thành những commit có mục đích rõ ràng.
- Cho phép kiểm tra lại nội dung trước khi commit.
- Hạn chế việc đưa nhầm những đoạn code chưa hoàn thiện vào commit.
- Hỗ trợ thực hiện nguyên tắc Atomic Commit.

### Các câu lệnh Staging
git status	Kiểm tra trạng thái các file
git add index.html	Stage một file cụ thể
git add .	Stage các thay đổi trong thư mục hiện tại và thư mục con
git add -A	Stage toàn bộ thay đổi trong repository
git add -p	Lựa chọn từng nhóm thay đổi trong file
git diff	Kiểm tra thay đổi chưa được stage
git diff --staged	Kiểm tra thay đổi đã được stage
git restore --staged index.html	Đưa file ra khỏi Staging Area
git restore --staged .	Đưa các file đã stage trong thư mục hiện tại ra khỏi Staging Area
git commit -m "message"	Commit nội dung trong Staging Area

### Câu lệnh đơn giản hay dùng
git add: Tôi muốn lưu những thay đổi này.
git diff --staged: Tôi kiểm tra lại những gì chuẩn bị lưu.
git commit: Tôi chính thức lưu những thay đổi này vào lịch sử Git.

### Kết luận

Theo em, Staging Area không chỉ là một bước trung gian trong quy trình Git mà còn là công cụ giúp lập trình viên chủ động kiểm soát nội dung của mỗi commit.

Việc sử dụng Staging Area hiệu quả giúp em thực hiện tốt nguyên tắc Atomic Commit, duy trì lịch sử Git khoa học, dễ quản lý và thuận tiện hơn khi phát triển phần mềm theo nhóm.