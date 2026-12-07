# Nhật ký phản biện báo cáo tuần (P3)

## 1. Bảng quyết định Giữ - Sửa - Loại bỏ

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/filters.js` dòng 1-6 (`todayLocal`) | Giữ | Lấy ngày `YYYY-MM-DD` theo giờ địa phương (`getFullYear`, `getMonth`, `getDate`), tránh lệch ngày do UTC. | `npm test` sau khi giữ nguyên: `pass 4/4` (`09:00 ngày 07/12: chỉ T1 quá hạn` và `06:30 ngày 08/12: T1 và T2 quá hạn` đều `ok`). |
| `src/report.js` dòng 6-8 (`done`, `late`, `noDue`) | Giữ | Đếm đúng số việc đã xong, quá hạn (tái sử dụng `overdue`), và chưa có hạn (`!t.due`) theo đúng yêu cầu của chị Linh. | `node thu_bao_cao.js` in ra `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`, khớp với 4 việc trong `src/tasks.js` (`T1` quá hạn, `T2` đến hạn hôm nay, `T3` đã xong, `T4` `due: null`). |
| `src/report.js` dòng 12-13 (cũ là 11-12) & `src/app.js` dòng 3, 6 | Giữ | Xử lý trường hợp không có việc sắp tới (`'không có'`), định dạng chuỗi báo cáo tuần rõ ràng và hiển thị cùng tiêu đề trong `src/app.js`. | `node src/app.js` in đủ 2 dòng: `Việc của nhóm · 1 quá hạn` và `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. |
| `src/filters.js` dòng 9 (`overdue`) | Sửa | Đổi `t.due <= today` thành `Boolean(t.due) && t.due < today`: việc có hạn đúng hôm nay (`T2`, `2026-12-07`) chưa phải quá hạn, đồng thời chặn rõ trường hợp `due: null` (`T4`). | Trước khi sửa, `npm test` fail 2/4 test (`filters.test.js`: expected `'T1'`, actual `'T1,T2'`; `render.test.js`: expected `'Việc của nhóm · 1 quá hạn'`, actual `'Việc của nhóm · 2 quá hạn'`). Sau khi sửa, `npm test` pass `4/4`. |
| `src/report.js` dòng 9-11 (cũ là 9-10) | Sửa | Trước đó gọi `tasks.sort((a, b) => a.due.localeCompare(b.due))` gây crash khi gặp `T4` (`due: null`) và sắp xếp trực tiếp mảng `tasks` gốc. Đổi sang lọc `!t.done && Boolean(t.due) && t.due >= today` tạo mảng mới rồi mới `.sort(...)[0]`. | Trước khi sửa, `node thu_bao_cao.js` văng `TypeError: Cannot read properties of null (reading 'localeCompare')` tại `src/report.js:9:45`. Sau khi sửa, chạy không lỗi và in `Trước: T1,T2,T3,T4` / `Sau: T1,T2,T3,T4` (danh sách gốc giữ nguyên). |
| Sắp xếp in-place trên `tasks` (`tasks.sort(...)` ở `src/report.js` dòng 9 cũ) và mọi đề xuất sửa các tệp `test/*.test.js` | Loại bỏ | Sắp xếp trực tiếp làm biến đổi thứ tự mảng `tasks` gốc (vi phạm yêu cầu màn hình lịch sử vẫn dùng danh sách gốc); không sửa tệp test theo đúng quy định đề bài. | `node thu_bao_cao.js` xác nhận `Trước: T1,T2,T3,T4` bằng `Sau: T1,T2,T3,T4`; `git diff f0ed8cc ec26842 --stat` chỉ chạm `src/filters.js` và `src/report.js`, không chạm `test/`. |

---

## 2. Bằng chứng lệnh đã chạy

### Trước khi sửa (tại commit `f0ed8cc`)

- `npm test`:
  - `fail 2 / pass 2` trong tổng số `4` test:
    - `09:00 ngày 07/12: chỉ T1 quá hạn`: thực tế `'T1,T2'`, mong đợi `'T1'` (`test/filters.test.js:7`).
    - `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12`: thực tế `'Việc của nhóm · 2 quá hạn'`, mong đợi `'Việc của nhóm · 1 quá hạn'` (`test/render.test.js:6`).
- `node thu_bao_cao.js`:
  ```text
  Trước: T1,T2,T3,T4
  TypeError: Cannot read properties of null (reading 'localeCompare')
      at D:\Rikkei\AI Driven\Session01\bai2\P3\todo-app\src\report.js:9:45
  ```

### Sau khi sửa (tại commit `ec26842`)

- `npm test`:
  ```text
  # tests 4
  # suites 0
  # pass 4
  # fail 0
  ```
- `node thu_bao_cao.js`:
  ```text
  Trước: T1,T2,T3,T4
  Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm
  Sau: T1,T2,T3,T4
  ```
- `node src/app.js`:
  ```text
  Việc của nhóm · 1 quá hạn
  Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm
  ```
- `git log --oneline` & `git status`:
  ```text
  ec26842 Sua dieu kien qua han, xu ly due null va khong doi mang tasks goc
  f0ed8cc Luu ban bao cao tuan do agent giao
  On branch master
  nothing to commit, working tree clean
  ```

