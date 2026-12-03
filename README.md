<div align="center">

# 🧱 The Tetris

**Game Tetris chạy ngay trong terminal, viết bằng Python 3 thuần.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-none-brightgreen)
![License](https://img.shields.io/github/license/26521929-Nguyen-Thinh/The-tetris)

<img src="assets/gameplay.gif" alt="Gameplay trong terminal" width="420">

<sub>Ghi lại từ output thật của <code>main.py</code></sub>

</div>

---

## ✨ Tính năng

- 7 loại khối cổ điển: **I, O, T, S, Z, J, L**
- Di chuyển, xoay, thả nhanh, tạm dừng
- Xóa dòng, tính điểm theo combo, tăng level và tốc độ
- Lưu điểm cao nhất, chơi lại ngay sau Game Over
- Không cần cài thêm thư viện nào

## 🚀 Bắt đầu nhanh

> **Yêu cầu:** Windows (game dùng `msvcrt`) và Python 3.

```bash
git clone https://github.com/26521929-Nguyen-Thinh/The-tetris.git
cd The-tetris
python main.py
```

## 🎮 Điều khiển

> [!TIP]
> Tắt **Caps Lock** và **bộ gõ tiếng Việt** trước khi chơi.

| Phím | Chức năng |
| :---: | --- |
| <kbd>A</kbd> | Sang trái |
| <kbd>D</kbd> | Sang phải |
| <kbd>S</kbd> | Xuống 1 ô |
| <kbd>W</kbd> | Xoay khối 90° theo chiều kim đồng hồ |
| <kbd>Space</kbd> | Thả khối thẳng xuống đáy |
| <kbd>P</kbd> | Tạm dừng / tiếp tục |
| <kbd>Q</kbd> | Thoát game |

Ở màn hình Game Over: <kbd>R</kbd> để chơi lại, <kbd>Q</kbd> để thoát.

## 📜 Luật chơi

| Số dòng xóa cùng lúc | 1 | 2 | 3 | 4 |
| --- | :---: | :---: | :---: | :---: |
| **Điểm** (× level) | 100 | 300 | 500 | 800 |

- Mỗi **10 dòng** đã xóa thì lên 1 level.
- Tốc độ rơi: **0.5 giây** ở level 1, mỗi level giảm 0.05 giây, nhanh nhất **0.1 giây**.
- Game kết thúc khi khối mới không còn chỗ xuất hiện.
- Điểm cao nhất lưu trong `highscore.txt`, cùng thư mục với `main.py`.

## 📁 Cấu trúc thư mục

```
The-tetris/
├── main.py          # Toàn bộ game
├── assets/          # Ảnh, GIF cho README
└── docs/
    ├── main/        # Báo cáo (LaTeX)
    └── slide/       # Slide thuyết trình (LaTeX Beamer)
```

## 👥 Nhóm 05

| Thành viên | MSSV | Vai trò |
| --- | :---: | --- |
| Nguyễn Thịnh | 26521929 | Nhóm trưởng |
| Nguyễn Việt Lâm | 26521077 | Thành viên |
| Trương Tấn Phát | 26521563 | Thành viên |
| Thái Trí Nhân | 26521457 | Thành viên |
| Võ Ngọc Thơ | 25521792 | Thành viên |

<div align="center"><sub>Đồ án môn Kỹ năng nghề nghiệp (SS004) · Trường ĐH Công nghệ Thông tin, ĐHQG-HCM</sub></div>
