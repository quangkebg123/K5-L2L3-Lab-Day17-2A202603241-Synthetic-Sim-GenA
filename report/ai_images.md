# Báo cáo ảnh sinh bằng AI

## Nguồn và công cụ

- **Công cụ/model sinh ảnh:** chưa xác định được chính xác từ metadata của lô ảnh. Một số ảnh G2–G4 có watermark “Dreamina AI”, nhưng không có tên phiên bản model hay lịch sử tạo ảnh kèm theo.
- **Gán nhãn:** YOLO11n pretrained trên COCO tạo box đề xuất với ngưỡng tin cậy 0,25; bỏ box nhỏ hơn 20×20 px và chỉ giữ `person`, `car`, `bus`. Đã xem ảnh có overlay và xóa 5 box `car` giả ở phần taplo/kính xe. Các box còn lại vẫn là nhãn tự động, cần người gán nhãn kiểm tra/chỉnh trong `out/label_ai.html` trước khi dùng làm ground truth.
- **Prompt:** prompt nguyên văn không được lưu cùng ảnh. Các mô tả dưới đây là chủ đề theo nhóm để đối chiếu với kịch bản, không khẳng định là prompt gốc.

| Nhóm | Chủ đề/prompt mô tả | Số file hiện có | Nhận xét |
|---|---|---:|---|
| G1 | Góc dashcam phố Việt Nam; trẻ em xuất hiện gần xe buýt đỗ | 5 | `g1_05.png` là ảnh ghép bốn khung có số/chữ, không phù hợp làm một ảnh huấn luyện bình thường. |
| G2 | Đường phố ban đêm mưa lớn; người đi bộ băng qua, mặt đường phản chiếu đèn | 4 | Thấy được người và điều kiện mưa/đêm; nhiều ảnh có watermark. |
| G3 | Ngõ hẹp ban ngày; người đi bộ và xe đỗ | 4 | Có người/xe, nhưng một vài xe nhỏ hoặc xe máy dễ gây nhầm lớp. |
| G4 | Kịch bản dự kiến là sương mù hoặc ngược sáng | 4 | Ảnh thực tế chủ yếu là phố đông ban ngày, chưa thể hiện rõ sương mù/ngược sáng như yêu cầu. |
| G5 | Giờ tan tầm đông đúc | 4 | Có xe buýt, ô tô và người đi đường trong cảnh đông; watermark AI xuất hiện trên một số ảnh. |
| **Tổng** |  | **21** | **Đạt số lượng 20–30 ảnh và đủ 5 nhóm, mỗi nhóm có ít nhất 4 ảnh.** |

## Số ảnh và nhãn

- Có **21 ảnh** trong `ai_images/`; nên loại `g1_05.png` khỏi tập huấn luyện vì là ảnh ghép.
- `ai_images/boxes.xml` có **193 box đề xuất còn lại**: 142 `person`, 32 `car`, 19 `bus` trên 21 file, sau khi xóa 5 box `car` giả ở taplo/kính xe. Số box do mô hình phát hiện không đồng nghĩa với số đối tượng thật; cần kiểm tra từng ảnh, đặc biệt các đối tượng nhỏ, khuất và xe máy.
- Số lượng ảnh và phân bố 5 nhóm đã đạt yêu cầu. Nên tạo lại ảnh G4 đúng điều kiện sương mù/ngược sáng trước khi chốt lô.

## Lỗi/giới hạn quan sát được

- `g1_05.png` chứa bốn khung ảnh ghép, chữ và số phủ lên ảnh.
- Một số ảnh có watermark AI; ảnh phố có thể chứa chữ biển hiệu/overlay không tự nhiên.
- Cảnh G4 lệch prompt mục tiêu.
- Bộ phát hiện có thể bỏ sót người nhỏ trong cảnh tối/mưa, box có thể không ôm sát phần nhìn thấy, và xe máy có thể bị nhận nhầm là `car`. Vì vậy XML hiện là nhãn đề xuất, không nên coi là ground truth nếu chưa kiểm tra thủ công.

## So với ảnh CARLA

- Ảnh AI có thể bổ sung nhanh góc nhìn, thời tiết và bối cảnh phố Việt Nam đa dạng hơn, nhất là tình huống hiếm như người bước ra sau xe buýt.
- Ảnh CARLA có dữ liệu mô phỏng và nhãn hình học nhất quán hơn; ảnh AI nhìn tự nhiên hơn ở một số chi tiết nhưng có watermark/chữ giả và sai lệch vật thể, đồng thời box phải được rà soát thủ công.
- Nên dùng ảnh AI như dữ liệu bổ sung sau khi lọc ảnh lỗi và kiểm tra box, không trộn nhãn tự động chưa duyệt vào tập đánh giá.

## Trạng thái nộp

Bộ ảnh hiện có 21 ảnh, đủ số lượng và 5 nhóm; XML nhãn đã được tạo cho toàn bộ ảnh hiện tại. Lô **chưa sẵn sàng để dùng làm ground truth hoặc nộp như một bài hoàn chỉnh** cho đến khi duyệt thủ công các box còn lại và cân nhắc bổ sung ảnh G4 đúng điều kiện sương mù/ngược sáng.
