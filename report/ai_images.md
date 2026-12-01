# Báo cáo ảnh sinh bằng AI

## Nguồn và công cụ

- **Công cụ/model sinh ảnh:** chưa xác định được chính xác từ metadata của lô ảnh. Một số ảnh G2–G4 có watermark “Dreamina AI”, nhưng không có tên phiên bản model hay lịch sử tạo ảnh kèm theo.
- **Gán nhãn:** YOLO11n pretrained trên COCO tạo box đề xuất; đã rà soát ảnh xem trước và loại các box nhầm rõ ràng như phần taplo/kính xe, cùng một số xe máy bị nhận nhầm thành ô tô. `boxes.xml` vẫn cần người gán nhãn kiểm tra/chỉnh thủ công trong `out/label_ai.html` trước khi dùng làm ground truth.
- **Prompt:** prompt nguyên văn không được lưu cùng ảnh. Các mô tả dưới đây là chủ đề theo nhóm để đối chiếu với kịch bản, không khẳng định là prompt gốc.

| Nhóm | Chủ đề/prompt mô tả | Số file hiện có | Nhận xét |
|---|---|---:|---|
| G1 | Góc dashcam phố Việt Nam; trẻ em xuất hiện gần xe buýt đỗ | 5 | `g1_05.png` là ảnh ghép bốn khung có số/chữ, không phù hợp làm một ảnh huấn luyện bình thường. |
| G2 | Đường phố ban đêm mưa lớn; người đi bộ băng qua, mặt đường phản chiếu đèn | 4 | Thấy được người và điều kiện mưa/đêm; nhiều ảnh có watermark. |
| G3 | Ngõ hẹp ban ngày; người đi bộ và xe đỗ | 4 | Có người/xe, nhưng một vài xe nhỏ hoặc xe máy dễ gây nhầm lớp. |
| G4 | Kịch bản dự kiến là sương mù hoặc ngược sáng | 4 | Ảnh thực tế chủ yếu là phố đông ban ngày, chưa thể hiện rõ sương mù/ngược sáng như yêu cầu. |
| G5 | Giờ tan tầm đông đúc | 0 | Chưa có ảnh. |
| **Tổng** |  | **17** | **Chưa đạt yêu cầu 20–30 ảnh và đủ 5 nhóm.** |

## Số ảnh và nhãn

- Có **17 ảnh** trong `ai_images/`; hiện giữ nguyên để rà soát, nhưng nên loại `g1_05.png` khỏi tập huấn luyện vì là ảnh ghép.
- `ai_images/boxes.xml` có **129 box đề xuất**: 104 `person`, 11 `car`, 14 `bus` trên 17 file. Số box do mô hình phát hiện không đồng nghĩa với số đối tượng thật; cần kiểm tra từng ảnh, đặc biệt các đối tượng nhỏ, khuất và xe máy.
- Chưa có đủ ảnh để bảo đảm tối thiểu 4 ảnh cho mỗi nhóm: G5 còn thiếu hoàn toàn. Nên bổ sung ít nhất 4 ảnh G5 và tạo lại ảnh G4 đúng điều kiện sương mù/ngược sáng trước khi chốt lô.

## Lỗi/giới hạn quan sát được

- `g1_05.png` chứa bốn khung ảnh ghép, chữ và số phủ lên ảnh.
- Một số ảnh có watermark AI; ảnh phố có thể chứa chữ biển hiệu/overlay không tự nhiên.
- Cảnh G4 lệch prompt mục tiêu; G5 chưa có.
- Bộ phát hiện có thể bỏ sót người nhỏ trong cảnh tối/mưa, box có thể không ôm sát phần nhìn thấy, và xe máy có thể bị nhận nhầm là `car`. Vì vậy XML hiện là nhãn đề xuất, không nên coi là ground truth nếu chưa kiểm tra thủ công.

## So với ảnh CARLA

- Ảnh AI có thể bổ sung nhanh góc nhìn, thời tiết và bối cảnh phố Việt Nam đa dạng hơn, nhất là tình huống hiếm như người bước ra sau xe buýt.
- Ảnh CARLA có dữ liệu mô phỏng và nhãn hình học nhất quán hơn; ảnh AI nhìn tự nhiên hơn ở một số chi tiết nhưng có watermark/chữ giả và sai lệch vật thể, đồng thời box phải được rà soát thủ công.
- Nên dùng ảnh AI như dữ liệu bổ sung sau khi lọc ảnh lỗi và kiểm tra box, không trộn nhãn tự động chưa duyệt vào tập đánh giá.

## Trạng thái nộp

Báo cáo và XML đã có trong repo, nhưng lô ảnh **chưa sẵn sàng để nộp như một bài hoàn chỉnh**: hiện chỉ có 17 ảnh, thiếu nhóm G5, G4 lệch điều kiện, và box chưa được duyệt thủ công. Cần hoàn thiện các điểm này rồi mới chốt và xuất bản repo.
