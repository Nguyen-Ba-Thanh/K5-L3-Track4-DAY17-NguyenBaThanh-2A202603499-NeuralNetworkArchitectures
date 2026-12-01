# Day 17 · Kiến trúc mạng nơ-ron trên MNIST

Mỗi lượt phân loại dùng 55.000 ảnh train, 5.000 ảnh validation và 10.000 ảnh test. Các phép đo chạy trên CPU với PyTorch 2.15.0+cpu.

## 1. MLP và CNN gốc

Qua ba seed, MLP đạt val accuracy **95.25 ± 0.38%** với **50,890** tham số. CNN đạt **98.09 ± 0.12%** với **9,098** tham số. Một kernel CNN dùng lại trọng số ở mọi vị trí để dò cùng một mẫu cục bộ. CNN gốc còn dùng pooling và đưa bản đồ đặc trưng đã thu nhỏ vào tầng phân loại.

## 2. Xáo pixel ở seed 0

| Mô hình | Val ảnh gốc | Val ảnh xáo | Chênh lệch (điểm %) |
|---|---:|---:|---:|
| MLP | 94.88% | 95.28% | +0.40 |
| CNN | 98.18% | 94.56% | -3.62 |

Cùng một hoán vị được áp dụng cho train, validation và test. Mỗi pixel vẫn có một vị trí nhất quán để MLP học, còn các cửa sổ 3×3 của CNN mất phần lớn quan hệ lân cận của nét chữ.

## 3. Thử từng thay đổi ở seed 0

| Model / config | Val | Val dịch 4 px | Tham số | p95 (ms/ảnh) | Train (s) |
|---|---:|---:|---:|---:|---:|
| cnn / w8-flatten | 98.18% | 61.40% | 9,098 | 0.29 | 27.0 |
| cnn / w8-flatten-aug2 | 97.96% | 90.64% | 9,098 | 0.548 | 27.4 |
| cnn / w8-flatten-bn | 98.16% | 64.16% | 9,146 | 0.569 | 30.3 |
| lstm / default | 96.98% | 49.82% | 24,714 | 0.431 | 11.1 |

LSTM đọc theo hàng và giữ trạng thái qua 28 bước. So với CNN gốc, LSTM giảm 1.20 điểm phần trăm trên val gốc và 11.58 điểm trên val dịch 4 px so với CNN gốc. Lượt LSTM train nhanh hơn (11.1 so với 27.0 giây), nhưng dùng nhiều tham số hơn và có độ trễ p95 cao hơn.

## 4. Cấu hình chọn và kết quả cuối

Ngưỡng val gốc là 98.18% − 0,50 điểm phần trăm = **97.68%**. Chọn **cnn / w8-flatten-aug2** vì đạt 97.96% và có val dịch 4 px cao nhất trong các lượt đạt ngưỡng (**90.64%**).

| Cấu hình | Val gốc (%) | Val dịch 4 px (%) | Test gốc (%) | Test dịch 2 px (%) | Test dịch 4 px (%) |
|---|---:|---:|---:|---:|---:|
| CNN gốc | 98.09 ± 0.12 | 60.33 ± 1.40 | 98.47 ± 0.11 | 95.29 ± 0.66 | 62.82 ± 1.45 |
| Cấu hình chọn | 97.98 ± 0.07 | 89.75 ± 1.38 | 98.51 ± 0.04 | 97.77 ± 0.13 | 91.17 ± 1.39 |

Dịch ngẫu nhiên khi train cho CNN gặp cùng kiểu nét ở nhiều vị trí. So với CNN gốc ở seed 0, val dịch 4 px tăng 29.24 điểm phần trăm, số tham số giữ ở 9.098. Thời gian train và p95 ở seed 0 được đo khi CPU cũng chạy diffusion.

Bảng dùng trung bình ± độ lệch chuẩn mẫu trên seed 0, 1 và 2. Khi triển khai, ảnh chụp có thể bị nghiêng hoặc cắt mất nét. Các phép thử dịch ngang trên MNIST chưa đo hai trường hợp đó.

## Bonus · Diffusion

Tiny U-Net train 3 epoch trên 20.000 ảnh. Ba lưới 64 mẫu dùng cùng checkpoint, seed 0 và DDIM với eta = 1.

| Lần gọi mạng | Giây / 64 ảnh | Quan sát |
|---:|---:|---|
| 200 | 12.67 | Nền sạch, nhiều nét dạng chữ số rõ, vẫn có hình khó đọc. |
| 20 | 1.86 | Nhiều chữ số còn nhận ra được, một số nét đứt hoặc dính. |
| 5 | 0.54 | Nền lấm tấm hơn, nhiều nét nhòe và hình khó đọc. |

Giảm từ 200 xuống 20 lần gọi giúp sinh ảnh nhanh hơn khoảng 6.8 lần trên lượt đo này. Với 5 lần gọi, chất lượng nhìn thấy giảm rõ hơn.
