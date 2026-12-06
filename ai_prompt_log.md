# Sử dụng Staging Area như thế nào?
# Hướng dẫn sử dụng Staging Area trong Git

## 1. Khái niệm Staging Area

Staging Area (vùng đệm), còn được gọi là Git Index, là khu vực trung gian giữa Working Directory và Local Repository, cho phép lập trình viên lựa chọn và chuẩn bị những thay đổi trước khi thực hiện commit.

### Quy trình hoạt động

```mermaid
flowchart TD
    A[Working Directory] -->|git add| B[Staging Area]
    B -->|git commit| C[Local Repository]
    B -->|git restore --staged| A
```

| Khu vực | Chức năng |
|---|---|
| Working Directory | Nơi chỉnh sửa, thêm hoặc xóa mã nguồn. |
| Staging Area | Nơi lựa chọn và chuẩn bị những thay đổi trước khi commit. |
| Local Repository | Nơi lưu trữ lịch sử các phiên bản đã commit. |

## 2. Các câu lệnh sử dụng Staging Area

| Câu lệnh | Chức năng |
|---|---|
| `git status` | Kiểm tra trạng thái các file. |
| `git add index.html` | Đưa thay đổi của một file cụ thể vào Staging Area. |
| `git add .` | Stage các thay đổi trong thư mục hiện tại và thư mục con. |
| `git add -A` | Stage toàn bộ thay đổi trong Repository. |
| `git add -p` | Lựa chọn từng nhóm thay đổi trong file. |
| `git diff` | Kiểm tra những thay đổi chưa được stage. |
| `git diff --staged` | Kiểm tra những thay đổi đã được stage. |
| `git restore --staged index.html` | Loại bỏ thay đổi của một file khỏi Staging Area. |
| `git restore --staged .` | Loại bỏ các thay đổi đã stage trong thư mục hiện tại khỏi Staging Area. |
| `git commit -m "message"` | Lưu nội dung trong Staging Area vào Local Repository. |

## 3. Ví dụ thực tế

Giả sử em đang phát triển một trang Blog và chỉnh sửa đồng thời ba file:

- `index.html`: Chuyển đổi cấu trúc sang Semantic HTML.
- `style.css`: Thay đổi giao diện trang web.
- `script.js`: Phát triển chức năng mới.

Tuy nhiên, em chỉ muốn commit phần Semantic HTML vì hai công việc còn lại chưa hoàn thành.

### Bước 1: Kiểm tra trạng thái các file

```bash
git status
```

Kết quả:

```text
Changes not staged for commit:
    modified: index.html
    modified: style.css
    modified: script.js
```

### Bước 2: Đưa file mong muốn vào Staging Area

```bash
git add index.html
```

### Bước 3: Kiểm tra lại trạng thái

```bash
git status
```

Kết quả:

```text
Changes to be committed:
    modified: index.html

Changes not staged for commit:
    modified: style.css
    modified: script.js
```

Lúc này, chỉ những thay đổi của `index.html` được chuẩn bị để commit.

### Bước 4: Kiểm tra nội dung chuẩn bị commit

```bash
git diff --staged
```

Câu lệnh này giúp em kiểm tra chính xác những thay đổi sẽ được lưu vào commit tiếp theo.

### Bước 5: Thực hiện commit

```bash
git commit -m "refactor: implement semantic HTML"
```

Kết quả:

- Những thay đổi đã stage của `index.html` được commit.
- Những thay đổi của `style.css` vẫn được giữ trong Working Directory.
- Những thay đổi của `script.js` vẫn được giữ trong Working Directory.
- Không có mã nguồn chưa hoàn thiện nào bị đưa vào commit.

## 4. Loại bỏ file khỏi Staging Area

Giả sử em vô tình sử dụng câu lệnh:

```bash
git add .
```

Cả ba file được đưa vào Staging Area. Tuy nhiên, em không muốn commit `style.css` và `script.js`.

Em có thể sử dụng:

```bash
git restore --staged style.css
git restore --staged script.js
```

**Lưu ý:** Câu lệnh này không xóa file hoặc làm mất những thay đổi đã thực hiện. Nó chỉ loại bỏ những thay đổi khỏi Staging Area.

## 5. Lựa chọn từng phần thay đổi trong một file

Trong trường hợp một file chứa nhiều thay đổi phục vụ các mục đích khác nhau, em có thể sử dụng:

```bash
git add -p index.html
```

Git sẽ hiển thị từng nhóm thay đổi (hunk) và cho phép em quyết định có đưa nhóm thay đổi đó vào Staging Area hay không.

Một số lựa chọn phổ biến:

| Lựa chọn | Ý nghĩa |
|---|---|
| `y` | Đưa nhóm thay đổi hiện tại vào Staging Area. |
| `n` | Không đưa nhóm thay đổi hiện tại vào Staging Area. |
| `s` | Chia nhóm thay đổi thành các phần nhỏ hơn nếu có thể. |
| `e` | Chỉnh sửa thủ công nhóm thay đổi. |
| `q` | Thoát khỏi chế độ lựa chọn. |
| `?` | Hiển thị hướng dẫn. |

Cách này giúp em thực hiện Atomic Commit ngay cả khi nhiều công việc khác nhau được thực hiện trong cùng một file.

## 6. Lưu ý về cơ chế hoạt động của Staging Area

Staging Area lưu lại trạng thái nội dung tại thời điểm thực hiện lệnh `git add`.

Ví dụ:

```bash
git add index.html

# Tiếp tục chỉnh sửa nội dung index.html

git commit -m "update HTML"
```

Những thay đổi được thực hiện sau lệnh `git add` sẽ không được đưa vào commit trên.

Nếu muốn commit nội dung mới nhất, em cần thực hiện lại lệnh:

```bash
git add index.html
git commit -m "update HTML"
```

Điều này cũng có nghĩa là một file có thể đồng thời chứa những thay đổi đã được stage và những thay đổi chưa được stage.

## 7. Ý nghĩa của Staging Area đối với chiến lược Commit

Việc sử dụng Staging Area mang lại những lợi ích sau:

- Chủ động lựa chọn nội dung của mỗi commit.
- Phân chia các thay đổi theo từng mục đích cụ thể.
- Kiểm tra mã nguồn trước khi commit.
- Hạn chế việc commit nhầm mã nguồn chưa hoàn thiện.
- Hỗ trợ thực hiện nguyên tắc Atomic Commit.
- Giúp lịch sử Git rõ ràng và dễ đọc.
- Thuận tiện cho việc Code Review, Debugging và Revert.
- Nâng cao hiệu quả phát triển phần mềm theo nhóm.

## 8. Quy trình Commit được đề xuất

```bash
# Kiểm tra trạng thái
git status

# Kiểm tra những thay đổi chưa stage
git diff

# Lựa chọn file cần commit
git add <filename>

# Kiểm tra những thay đổi đã stage
git diff --staged

# Thực hiện commit
git commit -m "type: description"

# Kiểm tra lại trạng thái Repository
git status
```

## 9. Kết luận

Theo em, Staging Area không chỉ là một khu vực trung gian trong Git mà còn là công cụ giúp lập trình viên kiểm soát nội dung và chất lượng của mỗi commit.

Thay vì sử dụng `git add .` một cách máy móc, em sẽ chủ động lựa chọn những thay đổi có cùng mục đích, kiểm tra nội dung trước khi commit và áp dụng nguyên tắc Atomic Commit.

Việc này giúp duy trì lịch sử Git khoa học, dễ bảo trì, dễ truy vết lỗi và thuận tiện hơn khi làm việc trong các dự án phần mềm thực tế.

# Ví dụ của <aside>

## 1. Khái niệm

Thẻ `<aside>` là một thẻ Semantic HTML được sử dụng để chứa những nội dung bổ trợ, có liên quan gián tiếp đến nội dung chính của trang web nhưng không phải là nội dung trọng tâm.

Các nội dung thường được đặt trong thẻ `<aside>` bao gồm:

- Quảng cáo.
- Bài viết liên quan.
- Các tag nổi bật.
- Thông tin bổ sung về tác giả.
- Gợi ý sản phẩm.
- Các liên kết tham khảo.

## 2. Ví dụ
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

## 3. Khi nào nên sử dụng `<aside>`?

| Nội dung | Có nên sử dụng `<aside>`? |
|---|---|
| Quảng cáo bên lề | Có |
| Bài viết liên quan | Có |
| Tag nổi bật | Có |
| Thông tin bổ trợ về tác giả | Có |
| Gợi ý sản phẩm liên quan | Có |
| Nội dung chính của bài viết | Không |
| Thanh điều hướng chính | Không, sử dụng `<nav>` |
| Chia cột chỉ để định dạng giao diện | Không, sử dụng `<div>` |

## 4. Lợi ích của việc sử dụng `<aside>` thay cho `<div>`

- Giúp cấu trúc HTML có ý nghĩa rõ ràng hơn.
- Giúp công cụ tìm kiếm hiểu được vai trò của nội dung.
- Hỗ trợ trình đọc màn hình (Screen Reader).
- Cải thiện khả năng tiếp cận (Accessibility).
- Giúp lập trình viên dễ đọc và bảo trì mã nguồn.
- Phân biệt nội dung chính với nội dung bổ trợ.