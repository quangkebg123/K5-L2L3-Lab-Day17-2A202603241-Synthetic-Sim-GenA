# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## A. Lô CARLA (đã sinh sẵn): S-01 · Người băng qua đường trước xe buýt, đêm mưa

Kịch bản mục tiêu theo [SCENARIO.md](../SCENARIO.md): CARLA 0.9.16, Town03, seed 1729; mặt trời -8 độ; mưa 42, mây 66, sương 12; tối đa 40 xe và 20 người đi bộ. Camera trước xe cao 1,6 m, pitch -5 độ, FOV ngang 90 độ, ảnh 960x540. Xe buýt Mitsubishi Fuso Rosa cách xe 10-12 m, gần ngang đường; người đi bộ băng qua phía trước, đôi khi bị xe buýt che.

## 1. Review 30 ảnh CARLA

### Computer vision

OpenCV đo độ sáng trung bình Y (0-255) và tỷ lệ pixel tối Y<40 trên RGB; instance mask dùng để đếm vật thể/pixel theo lớp. Đã đối chiếu pixel mask với visible_pixels trong JSON và kiểm tra mask nằm trong box. Độ sáng không tự chứng minh có mưa hoặc mức che khuất amodal.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt ,bánh xe trước to hơn bánh xe sau , không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn:box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: Một xe con phía trước và xe chạy tự do trên bản đồ giống kịch bản SCENARIO.md
- Computer vision: mean luminance Y=95.5/255; dark pixels (Y<40)=12.7%; visible instances person/car/bus=1/0/1; mask pixels=2658/0/108968.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: trời tối , Mưa 0, mây 20, sương 0 , Người chính băng ngang phía trước xe buýt ,bánh xe sau của xe bus bị lún xuống đường , không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên thay đổi thời tiết Mưa 42, mây 66, sương 12 giống kịch bản SCENARIO.md
- Computer vision: mean luminance Y=87.7/255; dark pixels (Y<40)=19.3%; visible instances person/car/bus=1/0/1; mask pixels=3539/0/135233.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt , không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên thay đổi thời tiết Mưa 42, mây 66, sương 12 giống kịch bản SCENARIO.md
- Computer vision: mean luminance Y=97.6/255; dark pixels (Y<40)=9.6%; visible instances person/car/bus=1/0/1; mask pixels=2283/0/106476.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt , có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên thay đổi thời tiết Mưa 42, mây 66, sương 12 giống kịch bản SCENARIO.md
- Computer vision: mean luminance Y=71.6/255; dark pixels (Y<40)=22.7%; visible instances person/car/bus=1/1/1; mask pixels=2560/3487/95216.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng:trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt , có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: thiếu nhãn xe truck
- Cần cải thiện kịch bản: không có
- Computer vision: mean luminance Y=88.0/255; dark pixels (Y<40)=17.8%; visible instances person/car/bus=1/1/1; mask pixels=3832/55/168268.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt , không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên thay đổi thời tiết Mưa 42, mây 66, sương 12 giống kịch bản , và thêm xa khác SCENARIO.md
- Computer vision: mean luminance Y=73.1/255; dark pixels (Y<40)=15.4%; visible instances person/car/bus=1/0/1; mask pixels=3108/0/127968.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt , không xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên thay đổi thời tiết Mưa 42, mây 66, sương 12 giống kịch bản , và thêm xe khác lên trc xe bus SCENARIO.md
- Computer vision: mean luminance Y=90.4/255; dark pixels (Y<40)=23.3%; visible instances person/car/bus=1/2/1; mask pixels=2244/11078/98545.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: trời tối , Mưa 0, mây 0, sương 0 , Người chính băng ngang phía trước xe buýt ,không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box person đang rộng ko bo sát
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xa khác đung SCENARIO.md
- Computer vision: mean luminance Y=101.7/255; dark pixels (Y<40)=20.9%; visible instances person/car/bus=1/1/1; mask pixels=3186/185/120699.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 , Người chính băng ngang phía trước xe buýt ,không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md
- Computer vision: mean luminance Y=102.7/255; dark pixels (Y<40)=11.8%; visible instances person/car/bus=1/0/1; mask pixels=2795/0/126924.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,bánh xe trước bị lún xuống đường ,Người chính băng ngang phía trước xe buýt ,không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,bánh xe trước bị lún xuống đường ,Người chính băng ngang phía trước xe buýt ,không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box và mask có sát vật label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,bánh xe trước bị lún xuống đường ,Người chính băng ngang phía trước xe buýt ,không có Một xe con phía trước và xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: box person đan bo sát
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: thừa box car
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ ,thêm người nhưng lại đứng trước xe bus, so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng , Người đi bộ theo SCENARIO.md

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có xe chạy tự do trên bản đồ , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe con phía trước , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác đúng SCENARIO.md

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe ,xe bus chỉ chắn 50
  % của đường, so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe phía trước,xe bus chỉ chắn 50
  % của đường, so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label chuẩn
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: trời tối , Mưa 0, mây 30, sương 0 ,Người chính băng ngang phía trước xe buýt ,không có Một xe , so với kịch bản S-01 là sai
- Nhận xét nhãn: đã label thừa car con
- Cần cải thiện kịch bản: nên đổi tham số thời tiết và xe khác ,xe bus đúng SCENARIO.md

## Tổng kết cả lô

3 vấn đề lặp lại nhiều nhất: thiếu xe con phía trước và xe trên đường , thời tiết sai
Tình huống còn thiếu: thiếu mật độ , Camera
Đề xuất kịch bản cho lần chạy sau:
Điều chỉnh thời tiết về đúng cấu hình S-01 (mặt trời −8°, mưa 42, mây 66, sương 12) và đặt camera dashcam cao 1,6 m, pitch −5°, ảnh 960×540. Giữ xe buýt cách xe 10–12 m, gần nằm ngang đường; thêm xe con phía trước cùng xe chạy tự do, với mật độ trong giới hạn 40 xe và 20 người đi bộ. Tạo chuỗi ảnh người chưa lộ, ló một phần sau xe buýt rồi băng qua để đánh giá khả năng nhận diện ở nhiều mức che khuất.
