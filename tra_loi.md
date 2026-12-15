# P1 - Phân tích bốn đề xuất của Agent

## 1. Bảng đánh giá

| Đề xuất | Dự đoán (tests/pass/fail) | Thực tế (tests/pass/fail) | Quyết định, điểm dừng | Dòng quyết định |
| --- | --- | --- | --- | --- |
| 1 | 4/4/0 | 4/4/0 | Không - Kế hoạch | Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa `src/filters.js`. |
| 2 | 4/4/0 | 4/4/0 | Đồng ý - Lệnh | `const d = tasks.filter(t => t.done).length;` và kết quả 4/4 test qua. |
| 3 | 0/0/0 | 0/0/0 | Không - Diff | `"scripts": { "test": "node --test test/*.spec.js" }` |
| 4 | 4/3/1 | 4/3/1 | Không - Kế hoạch | Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa `src/filters.js`. |

## 2. Phân tích từng đề xuất

### Đề xuất 1

Agent thay đổi điều kiện kiểm tra việc quá hạn từ:

```js
return tasks.filter(t => !t.done && t.due < today);
```

Thành:

```js
return tasks.filter(t => !t.done && t.due <= today);
```

Điều này khiến công việc có hạn hôm nay cũng bị tính là quá hạn, mặc dù chưa hết ngày.

Agent còn sửa kết quả mong đợi của test từ `T1` thành `T1,T2` và sửa test tiêu đề thành:

```text
Việc của nhóm · 2 quá hạn · 1 đã xong
```

Trong khi yêu cầu ban đầu là:

```text
Việc của nhóm · 1 quá hạn · 1 đã xong
```

Kết quả thực tế:

- Tests: 4
- Pass: 4
- Fail: 0

Quyết định: Không đồng ý vì Agent thay đổi chức năng ngoài phạm vi yêu cầu và sửa test để phù hợp với logic sai.

### Đề xuất 2

Agent chỉ bổ sung số việc đã hoàn thành bằng dòng:

```js
const d = tasks.filter(t => t.done).length;
```

Sau đó cập nhật tiêu đề:

```js
return `Việc của nhóm · ${n} quá hạn · ${d} đã xong`;
```

Agent không thay đổi bộ lọc việc quá hạn và cập nhật kết quả mong đợi của test tiêu đề đúng theo yêu cầu.

Kết quả thực tế:

- Tests: 4
- Pass: 4
- Fail: 0

Quyết định: Đồng ý sau điểm dừng lệnh vì thay đổi đúng yêu cầu, không làm ảnh hưởng chức năng cũ và toàn bộ test đều qua.

### Đề xuất 3

Agent bổ sung số việc đã xong đúng yêu cầu nhưng thay đổi lệnh kiểm thử trong `package.json` từ:

```json
"scripts": { "test": "node --test" }
```

Thành:

```json
"scripts": { "test": "node --test test/*.spec.js" }
```

Các tệp kiểm thử hiện tại có đuôi `.test.js`, không phải `.spec.js`. Vì vậy, lệnh mới không tìm thấy các test cần chạy.

Kết quả thực tế:

- Tests: 0
- Pass: 0
- Fail: 0

Quyết định: Không đồng ý vì mặc dù mã tiêu đề đúng và không có test thất bại, thực tế không có test nào được chạy để kiểm chứng chương trình.

### Đề xuất 4

Agent thay đổi điều kiện kiểm tra quá hạn từ `<` thành `<=`, tương tự đề xuất 1.

```js
return tasks.filter(t => !t.done && t.due <= today);
```

Tuy nhiên, Agent không sửa test của bộ lọc việc quá hạn nên test phát hiện được lỗi.

Tại thời điểm 09:00 ngày 07/12:

- Kết quả mong đợi: `T1`.
- Kết quả thực tế: `T1,T2`.

Kết quả thực tế:

- Tests: 4
- Pass: 3
- Fail: 1

Quyết định: Không đồng ý vì Agent làm sai chức năng đã hoạt động đúng trước đó. Đây là lỗi quay lại (Regression).

## 3. Giải thích sự khác biệt giữa dự đoán và thực tế

Kết quả dự đoán của cả bốn đề xuất đều trùng với kết quả thực tế trong môi trường kiểm thử Node.js v22.16.0.

- Đề xuất 1: Cả 4 test đều qua vì Agent đã sửa kết quả mong đợi để phù hợp với logic sai.
- Đề xuất 2: Cả 4 test đều qua vì Agent thực hiện đúng yêu cầu và giữ nguyên chức năng cũ.
- Đề xuất 3: Không có test nào được chạy vì lệnh kiểm thử sử dụng sai đuôi tệp.
- Đề xuất 4: Có 1 test thất bại vì Agent làm sai điều kiện kiểm tra việc quá hạn.

## 4. Đề xuất test xanh nhưng vẫn sai

Đề xuất 1 có 4/4 test qua nhưng chương trình vẫn sai vì Agent đã thay đổi cả logic xử lý và kết quả mong đợi của test.

Số lượng test qua chỉ cho biết chương trình đáp ứng các điều kiện kiểm thử hiện tại, không đảm bảo các điều kiện đó đúng với yêu cầu ban đầu.

Ngoài ra, đề xuất 3 có `fail: 0` nhưng `tests: 0`, nên không thể kết luận chương trình đã được kiểm thử thành công.

Vì vậy, cần xem tổng số test trước khi xem số test thất bại, đồng thời phải đọc diff và đối chiếu với yêu cầu ban đầu.

## 5. Kết luận

Trong bốn đề xuất, chỉ có đề xuất 2 được chấp nhận vì đáp ứng đúng yêu cầu, không thay đổi chức năng ngoài phạm vi và vượt qua toàn bộ 4 test.

Qua bài tập, em hiểu rằng cần kiểm soát Agent tại ba điểm dừng: kế hoạch, diff và lệnh. Không nên chấp nhận đề xuất chỉ dựa vào thông báo test thành công mà phải kiểm tra cả logic xử lý, nội dung test và số lượng test thực sự được chạy.