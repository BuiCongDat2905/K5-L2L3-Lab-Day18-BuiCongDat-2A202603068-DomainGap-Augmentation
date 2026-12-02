# Báo cáo Day 18

Mã số: 2A202603068 (theo tên fork; cần tự xác nhận trước khi nộp)
Link fork GitHub: https://github.com/BuiCongDat2905/K5-L2L3-Lab-Day18-BuiCongDat-2A202603068-DomainGap-Augmentation
Nơi train và thiết bị: Máy Windows cá nhân, CPU Intel Core i5-12450HX; Python 3.12.10, Ultralytics 8.4.215.

## 1. Dữ liệu và rà nhãn

Tôi rà 24 ảnh test: giữ nguyên 126 box, chỉnh 0, thêm 1, xóa 17; 30 ảnh train: giữ 147, chỉnh 4, thêm 5, xóa 26. Nhãn gán sẵn có nhiều box thừa và bỏ sót vật thể. Ở r013.jpg, xe tối nhỏ phía xa gần đường chân trời khó phân biệt nhưng vẫn nhận ra là car; r011.jpg có người và xe nhỏ, một phần bị che, cần giữ box sát phần nhìn thấy.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 66.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 50.3 | 66.5 | 34.1 | 79.0 |
| synth_only | 33.5 | 47.5 | 19.6 | 99.8 |

AP50 synth_only trên ảnh synthetic là 99.8, cao hơn AP50 trên ảnh thật 33.5 điểm, cho thấy domain gap lớn. Ảnh thật có nhiều xe và người nhỏ, xa hoặc bị che; synth_only bỏ sót xe bị cắt ở mép trái trong r014.jpg. Hai ảnh dùng để đánh giá chỉ có 24 ảnh mỗi miền nên chưa đại diện toàn bộ dữ liệu.

## 3. Quá trình thử nghiệm

Tôi không loại ảnh thủ công; không đặt synth.exclude nên lab lấy mẫu theo seed 0 từ đủ 448 ảnh synthetic. thu1 thêm 200 ảnh, không augmentation: AP50 thật 46.6, thấp hơn real_only 3.7 điểm; vì vậy giảm còn 100 ảnh. thu2 dùng 100 ảnh, không augmentation: AP50 51.7, tăng 1.4 điểm; tiếp theo bật fliplr. thu3 giữ 100 ảnh, bật fliplr 0.5: AP50 52.7, tăng 1.0 điểm so với thu2. thu4 giữ 100 ảnh, bật mosaic 0.5: AP50 52.7; recall 59.8, cao hơn thu3 là 55.1. Ảnh thu4_batch.jpg cho thấy mosaic ghép cảnh và box còn hiển thị; thu4_misses.jpg vẫn có vật thể nhỏ hoặc xa bị bỏ sót. Mosaic được tắt ở 5 epoch cuối theo thiết lập lab.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 50.3 | 66.5 | 34.1 | 60.6 | 74.0 | 79.0 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.5 | 47.5 | 19.6 | 29.9 | 86.4 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 52.7 | 68.7 | 36.7 | 55.1 | 72.9 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 52.7 | 67.7 | 37.7 | 59.8 | 73.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 51.7 | 66.2 | 37.1 | 59.8 | 73.1 | 98.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 46.6 | 70.3 | 23.0 | 54.3 | 74.2 | 99.6 |

Tôi chọn thu4 vì AP50 thật tăng 2.4 điểm so với real_only và recall cao hơn thu3 dù AP50 bằng nhau. Kết quả chỉ dựa trên 24 ảnh thật, cùng seed 0; cách lấy mẫu nhỏ có thể làm thứ hạng đổi. Chưa có đánh giá trên tập riêng của Coach nên không kết luận về điểm mục này.
