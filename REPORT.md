# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603157
Link fork GitHub: https://github.com/Ngocanh203/K5-L2-DAY18-TranThiNgocAnh-2A202603157-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU Tesla T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Lệnh `labels` cho tập test ghi nhận 143 box giữ nguyên, 0 box chỉnh, 5 box thêm và 0 box xóa; tập train có 147 box giữ nguyên, 0 box chỉnh, 8 box thêm và 30 box xóa. Lỗi gán sẵn thường gặp là box thừa trên phần nắp capo của xe chụp ảnh, thể hiện rõ ở `r045` và `r047`, ngoài ra model dễ bỏ sót người hoặc xe nhỏ ở xa. Với trường hợp người rất nhỏ, bị che một phần hoặc đứng gần xe, box chỉ được giữ khi đối tượng vẫn nhận ra là người đi bộ/đứng và không nhỏ hơn ngưỡng khoảng 12×12 pixel theo quy tắc của bài.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 58.5 | 60.3 | 56.6 | 88.3 |
| synth_only | 32.6 | 36.6 | 28.7 | 95.5 |

Mô hình `synth_only` đạt 95,5 AP50 trên ảnh mô phỏng nhưng chỉ đạt 32,6 trên ảnh thật, cho thấy chênh lệch miền rất lớn. Trong `results/synth_only_misses.jpg`, ảnh `r028` có nhiều xe và người nhỏ bị bỏ sót; xe bán tải gần máy ảnh cũng không được phát hiện. Ảnh thật có ánh sáng, bóng cây, che khuất, phản xạ kính và kích thước vật thể đa dạng hơn, trong khi ảnh mô phỏng có kết cấu và điều kiện dựng hình đồng đều hơn. Vì vậy mô hình học hoàn toàn từ synthetic có precision cao 83,3% nhưng recall ảnh thật chỉ 23,6%.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Seed 0 được giữ cố định và dữ liệu không bị lọc theo đêm, mưa hay sương mù để phép so sánh chỉ thay đổi đúng yếu tố đang xét. `thu1` trộn 30 ảnh thật với 200 ảnh synthetic, theo giả thuyết thêm mô phỏng sẽ tăng độ đa dạng; AP50 thật đạt 59,0, chỉ hơn `real_only` 0,5 điểm nên lượng synthetic lớn chưa đem lại lợi ích rõ. `thu2` giảm còn 100 ảnh synthetic và đạt 60,9, tăng 1,9 điểm so với `thu1`; tỷ lệ này vì vậy được giữ cho các lượt augmentation.

`thu3` chỉ thêm lật ngang `fliplr: 0.5` vào `thu2` để đo augmentation đơn giản; AP50 giảm xuống 59,2, precision giảm từ 82,4% xuống 74,8%, nên lật ngang riêng không có lợi trên tập so sánh này. `thu4` giữ lật ngang và thêm augmentation nâng cao `mosaic: 1.0`; AP50 thật tăng lên 62,5, trong đó car đạt 66,4 và person đạt 58,5. Ảnh `results/thu4_batch.jpg` cho thấy box vẫn bám theo vật thể sau khi lật và ghép, nhưng mosaic tạo một số vật thể bị cắt tại đường nối; đây là biến đổi mạnh cần được kiểm soát. `thu4` được chọn vì đạt AP50 cao nhất và precision 86,0%; ảnh `results/thu4_misses.jpg` đồng thời xác nhận mô hình vẫn bỏ sót nhiều vật thể nhỏ trong `r028`, `r020` và `r019`.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 58.5 | 60.3 | 56.6 | 55.4 | 76.6 | 88.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.6 | 36.6 | 28.7 | 23.6 | 83.3 | 95.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 62.5 | 66.4 | 58.5 | 50.0 | 86.0 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 60.9 | 62.2 | 59.6 | 50.7 | 82.4 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 59.2 | 63.7 | 54.6 | 52.0 | 74.8 | 95.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 59.0 | 64.4 | 53.6 | 50.0 | 84.1 | 99.8 |

Cấu hình được chọn là `thu4`: 30 ảnh thật, 100 ảnh synthetic, `fliplr: 0.5`, `mosaic: 1.0`, 400 bước, kích thước 480 và freeze 10. Cấu hình này đạt 62,5 AP50 thật, cao hơn `real_only` 4,0 điểm; precision tăng 9,4 điểm nhưng recall giảm 5,4 điểm, nên cải thiện chủ yếu đến từ dự đoán ít sai hơn chứ chưa giảm bỏ sót. Kết luận còn hạn chế vì cấu hình được chọn trên cùng 24 ảnh thật dùng để so sánh, tập nhỏ và có thể gây thiên lệch lựa chọn; mức tăng cần được xác nhận trên tập chấm độc lập của Coach hoặc một tập validation thật lớn hơn.
