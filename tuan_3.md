# Tuần 3 - Phân chia công việc thuyết trình

- **Ngày thuyết trình:** 05/12/2026, thời lượng 12 - 15 phút.
- **Hạn làm xong slide:** 23:59 ngày 02/12/2026.
- **Overleaf làm slide:** [project slide](https://www.overleaf.com/project/6b0cce066ee35ae4ed81f9c6/share#062da2a5be6f238aa9f9578538cfc1003d37b065aa42289c) (tách riêng với project báo cáo).
- **Trọng tâm:** quá trình làm việc nhóm, có minh chứng trên Git, Trello, Slack.
- **Không thuyết trình:** giới thiệu game, hướng dẫn sử dụng, tài liệu kỹ thuật, các kỹ năng đã thu nhận (2 GV tự chấm).

## Bảng phân công

| STT | Thành viên | Việc chính | Trong buổi báo cáo |
| --- | ---------- | ---------- | ------------------ |
| 1 | Nguyễn Thịnh (nhóm trưởng) | Duyệt lần cuối slide và `docs/main/main.tex`, đồng bộ lên GitHub | Nhắc lịch, hỗ trợ trả lời câu hỏi |
| 2 | Nguyễn Việt Lâm | Thuyết trình | Trình bày phần Thơ làm |
| 3 | Trương Tấn Phát | Làm slide | Bấm máy |
| 4 | Thái Trí Nhân | Thuyết trình | Trình bày phần Phát làm |
| 5 | Võ Ngọc Thơ | Làm slide | Canh giờ |

Cả 5 người phải có mặt. Ai cũng cần nắm được phần code và commit của mình để trả lời khi GV hỏi.

## Các mốc

| Hạn | Việc cần xong | Người làm |
| --- | ------------- | --------- |
| 23:59 ngày 02/12 | Slide đủ nội dung và ảnh trên project Overleaf của slide | Phát, Thơ |
| 03/12 | Duyệt lần cuối, nộp bài| Thịnh |
| 05/12 | Thuyết trình | Cả nhóm |


## Phần làm slide

| Người làm | Nội dung | Yêu cầu |
| --------- | -------- | ------- |
| Phát | Giới thiệu nhóm, công cụ và cách làm việc, quá trình thực hiện, cấu trúc game | Nêu rõ vai trò từng người, cách nhóm dùng Slack, Trello, GitHub, Overleaf và game gồm những module, nhóm hàm nào |
| Thơ | Phân công code, minh chứng làm việc nhóm, tổng kết | Nêu rõ ai code phần nào, có minh chứng từ Git (commit, PR, merge, conflict), Trello và Slack, ảnh rõ, dễ đọc |

Yêu cầu chung:

- Cả bộ slide khoảng 10 trang, viết hoàn toàn bằng LaTeX, khổ ngang theo layout có sẵn trong `slide.tex`. Được chèn ảnh chụp màn hình làm minh chứng.
- Phát và Thơ chỉ cần làm trên project Overleaf của slide (link ở đầu file). Thịnh sẽ đồng bộ lên GitHub.
- Hai bạn thống nhất cách trình bày, chỉ ghi ý chính và lấy số liệu ở phần dưới.
- Làm xong thì cập nhật thẻ Trello và báo trên Slack.

## Dữ liệu cho slide

Số liệu Git tính đến commit `21d32e2` (30/11/2026), giờ Việt Nam.

### Các mốc đã qua

| Ngày | Việc | Minh chứng |
| ---- | ---- | ---------- |
| 08/11 | Tạo repo, thêm code mẫu `mau.py` của GV và hợp đồng nhóm | `e8decb9`, `b18531f` |
| 08 - 10/11 | Lâm và Nhân gửi ảnh chữ ký qua PR | PR #1, #2 |
| 12/11 | Đồng bộ báo cáo từ Overleaf | `0466521`, `184d078` |
| 16/11 | Đổi tên nhóm thành 05, gộp các file `.tex` thành `docs/main.tex` | `d80d32b`, `df081f1` |
| 18/11 | Bắt đầu tuần 2: đổi `mau.py` thành `main.py`, dựng khung và chia phần | `3c822c4` |
| 21 - 22/11 | Các thành viên commit code và mở PR | PR #3 đến #6 |
| 22 - 24/11 | Merge 4 PR code vào `main` | `f75955a`, `661c65e`, `e093263`, `e0779ad` |
| 30/11 | Cập nhật README, bắt đầu tuần 3 | `21d32e2` |

### Cấu trúc game

- Game là 1 file `main.py` gồm 19 hàm, viết theo hướng thủ tục và **không có class tự viết**. Các nhóm hàm đóng vai trò như module.
- Module có sẵn của Python: `os`, `time`, `random`, `msvcrt`.
- Dữ liệu dùng chung: `board`, `blocks`, `cur`, `nextB`, `x`, `y`, `score`, `level`, `lines`, `speed`.
- Mỗi vòng lặp của `main()`:
  1. `boardDelBlock` xóa khối khỏi vị trí cũ. Nếu có phím bấm thì gọi `handleKey`.
  2. Nếu `canMove(0, 1)` cho phép, khối rơi xuống 1 ô.
  3. Nếu không, gọi lần lượt `block2Board`, `removeLine`, `addScore`, `getLevel`, `getSpeed`, `newBlock`, rồi kiểm tra `isGameOver`. Nếu thua, gọi `gameOverScreen`: chọn `q` thì thoát, chọn `r` thì gọi `resetGame`.
  4. Cuối vòng lặp, gọi `block2Board` và `draw`, rồi chờ `speed` giây.

### Ai code phần nào

| Thành viên | Phần phụ trách | Hàm, dữ liệu | Branch thực tế |
| ---------- | -------------- | ------------ | -------------- |
| Thịnh | Dựng khung từ code mẫu, kết nối các phần, merge PR | `initBoard`, `main` | `main` |
| Lâm | Khối, điều khiển, xoay | `blocks`, `canMove`, `block2Board`, `boardDelBlock`, `rotate`, `newBlock`, `handleKey` | `feat/control` |
| Phát | Xóa dòng, level, tốc độ | `removeLine`, `getLevel`, `getSpeed` | `feat/removeLine` |
| Nhân | Điểm, game over, chơi lại | `addScore`, `isGameOver`, `gameOverScreen`, `resetGame` và 3 hàm phụ `nhan_highscorePath`, `nhan_readHighscore`, `nhan_writeHighscore` | `feat/nhan` |
| Thơ | Giao diện | `draw` | `feat/ui` |

Một số hàm đã có trong code mẫu hoặc trong khung. Các thành viên chỉnh sửa hoặc viết tiếp phần thân hàm.

### Các commit code

| Thành viên (tên trên Git) | Commit | Nội dung |
| ------------------------- | ------ | -------- |
| Thịnh (`26521929-Nguyen-Thinh`) | `3c822c4` | Dựng khung `main.py` |
| Lâm (`Nguyễn Việt Lâm`) | `7c8c15c` | Đổi danh sách từ 16 khối thành 7 khối |
| | `6b98832` | Đổi `blocks[b]` thành `cur` |
| | `c86e6d4` | Sửa cách gán `cur` trong `newBlock` |
| | `4e812ae` | Xử lý các phím trong `handleKey` |
| | `1a840d5` | Thêm `rotate` |
| Lâm (`26521077-Nguyen Viet Lam`) | `796e2e9` | Sửa khối I |
| Phát (`26521563.TruongTanPhat`) | `f5821ad` | Thêm `removeLine` |
| | `62cd017` | Thêm `getSpeed`, `getLevel` |
| Nhân (`Armen367`) | `aab2fc0` | Thêm phần điểm, game over, chơi lại |
| Thơ (`Tho-25521792`) | `cc8770e` | Viết lại `draw` |

Cả repo có 27 commit: 20 commit thường và 7 merge commit (6 lần merge PR, 1 lần đồng bộ branch). Bảng trên có 11 commit liên quan đến code trong tuần 2. Số commit không thể hiện hết khối lượng công việc, vì vậy không dùng để so sánh các thành viên.

### Pull Request, merge và conflict

Các PR code, theo thứ tự merge:

| PR | Người tạo | Mở PR | Merge | Merge commit |
| -- | --------- | ----- | ----- | ------------ |
| #4 | Phát | 20:18 ngày 21/11 | 10:14 ngày 22/11 | `f75955a` |
| #5 | Nhân | 23:01 ngày 21/11 | 10:14 ngày 22/11 | `661c65e` |
| #3 | Lâm | 17:02 ngày 21/11 | 10:46 ngày 22/11 | `e093263` |
| #6 | Thơ | 17:18 ngày 22/11 | 09:59 ngày 24/11 | `e0779ad` |

**Lịch sử Git không ghi nhận conflict nào.** Khi dựng lại cả 7 lần merge, Git đều tự gộp được và cho kết quả giống hệt merge commit thật.

- **Vì sao không có conflict:** commit `3c822c4` chia sẵn vùng code cho từng người. Ai cũng làm trên branch riêng, chỉ sửa phần của mình và không sửa `main()`.
- **Lần đồng bộ `c0ec0c2`:** sau khi PR #4 và #5 được merge, Lâm gộp `main` mới vào `feat/control` rồi PR #3 mới được merge. Đây là một lần đồng bộ, **không phải một lần xử lý conflict**.

Các lệnh để minh chứng khi GV hỏi:

```
git log --graph --oneline --all
git log --merges --oneline
git show 3c822c4
git show c0ec0c2
git show --cc f75955a
```

Với merge commit, `git show --cc` chỉ hiện những chỗ khác với cả hai nhánh. Với các merge của nhóm, lệnh này không hiện diff, tức là không có đoạn code nào phải sửa tay khi merge. Lệnh này chỉ là dấu hiệu hỗ trợ. Căn cứ chính là kết quả dựng lại các lần merge ở trên.

### Gợi ý tổng kết

- **Làm tốt:** chia phần theo hàm trước khi code, mỗi người một branch, đưa code vào `main` qua PR và không có conflict.
- **Cần cải thiện:**
  - Tên branch chưa theo phân công: `feat/removeLine` thay cho `feat/line`, `feat/nhan` thay cho `feat/score`.
  - Commit message chưa thống nhất, nhiều commit thiếu tiền tố như `[Feat]`.
  - Các PR code (#3 đến #6) không có review hay bình luận nào trên GitHub. Khi nói về việc review, cần có minh chứng từ Slack hoặc Trello.

## Danh sách kiểm tra khi duyệt lần cuối (Thịnh)

- [ ] `slide.tex` biên dịch được trên project Overleaf của slide, khổ ngang, khoảng 10 trang.
- [ ] Không còn trang mẫu, chữ và ảnh không tràn khỏi slide.
- [ ] Mã commit, số PR, tên hàm và người phụ trách khớp với Git.
- [ ] Đủ minh chứng từ Git, Trello, Slack, chữ trong ảnh đọc được.
- [ ] Nói đúng rằng các lần merge đến `21d32e2` không có conflict. Nếu tuần 3 có conflict thì bổ sung vào slide và `docs/main/main.tex`, không gọi `c0ec0c2` là conflict.
- [ ] Slide không có các phần GV tự chấm.
- [ ] `docs/main/main.tex` khớp với nội dung slide.
- [ ] Tập thử trong khoảng 12 - 15 phút.

## Quy định

- Commit message ghi rõ thay đổi, ví dụ `[Docs] Thêm slide tuần 3`.
- Không thêm dòng `Co-Authored-By` vào commit và PR.
- Thịnh góp ý slide trên Slack để lưu lại minh chứng review.
- Cập nhật thẻ Trello khi bắt đầu và khi xong.
