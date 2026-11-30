# The-tetris
Một game Tetris cơ bản chạy trên terminal, code bằng `Python 3`

# Cách chạy
Yêu cầu: Windows (game dùng thư viện `msvcrt`) và `Python 3`. Không cần cài thêm thư viện nào khác.

```
python main.py
```

# Điều khiển
Lưu ý: tắt Caps Lock và bộ gõ tiếng Việt khi chơi.

| Phím | Chức năng |
| ---- | --------- |
| `a` | Sang trái |
| `d` | Sang phải |
| `s` | Xuống 1 ô |
| `w` | Xoay khối 90 độ theo chiều kim đồng hồ |
| `space` | Thả khối thẳng xuống đáy |
| `p` | Tạm dừng / tiếp tục |
| `q` | Thoát game |

Ở màn hình game over: bấm `r` để chơi lại, `q` để thoát.

# Luật chơi
- Có 7 loại khối: I, O, T, S, Z, J, L.
- Xóa 1/2/3/4 dòng cùng lúc được 100/300/500/800 điểm, nhân với level hiện tại.
- Mỗi 10 dòng đã xóa thì lên 1 level.
- Thời gian giữa 2 lần khối rơi ở level 1 là 0.5 giây, mỗi level giảm 0.05 giây, thấp nhất là 0.1 giây.
- Game kết thúc khi khối mới không còn chỗ để xuất hiện.
- Điểm cao nhất được lưu trong file `highscore.txt`, nằm cùng thư mục với `main.py`.

# Danh sách thành viên
| STT | Tên | MSSV | Vai trò |
| --- | --- | ---- | ------- |
| 1 | Nguyễn Thịnh | 26521929 | Nhóm trưởng | 
| 2 | Nguyễn Việt Lâm | 26521077 | Thành viên | 
| 3 | Trương Tấn Phát | 26521563 | Thành viên | 
| 4 | Thái Trí Nhân | 26521457 | Thành viên | 
| 5 | Võ Ngọc Thơ | 25521792 | Thành viên | 

# Phân công công việc
| STT | Thành viên | Phần phụ trách |
| --- | ---------- | -------------- |
| 1 | Nguyễn Thịnh | Review, test, merge PR |
| 2 | Nguyễn Việt Lâm | Khối, điều khiển, xoay |
| 3 | Trương Tấn Phát | Xóa dòng, level, tốc độ |
| 4 | Thái Trí Nhân | Điểm, game over, chơi lại |
| 5 | Võ Ngọc Thơ | Giao diện |
