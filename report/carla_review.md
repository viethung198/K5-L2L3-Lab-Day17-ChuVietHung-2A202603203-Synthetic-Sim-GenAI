# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã tư đêm, đường ướt, xe bus nằm ngang đường (nhìn thẳng cạnh hông), người đi bộ băng qua phía trước bus ở khoảng giữa thân xe. Không có actor nào khác, đường trống.
- Nhận xét nhãn: Bus #1 vis=0.99, person #3 vis=1.00; bbox ôm khít, mask bus phủ đúng thân xe. Nhãn sạch, không nhiễu.
- Cần cải thiện kịch bản: Người hoàn toàn nằm phía trước bus, không bị che; chưa tạo được tình huống người ló ra từ sau/đầu bus.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cành cây thấp che phần góc trên-trái của bus; người đi bộ ở gần bánh sau, sát tường đá bên phải. Camera đặt thấp, bus chiếm gần hết khung.
- Nhận xét nhãn: Bus vis=0.94 (thấp nhất lô) hợp lý do cây che; mask bus chừa đúng vùng tán cây. Người vis=1.00, có mảng tối vuông nhỏ trên lưng trong mask (có vẻ là lỗi segmentation/texture), không ảnh hưởng bbox.
- Cần cải thiện kịch bản: Đây là ảnh duy nhất có che khuất tự nhiên (do cây); nên chủ động thêm vật cản/che khuất lên người, không chỉ lên bus.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đường rộng có đèn giao thông phía xa, bus nằm ngang, người đi bộ ở trước bus lệch về trái. Cảnh rất trống, không xe nào khác.
- Nhận xét nhãn: Bus 0.99, person 1.00; bbox chuẩn. Không có nhãn thừa.
- Cần cải thiện kịch bản: Cảnh quá thưa, thiếu giao thông nền (xe đang chạy tới, xe đỗ) nên không tạo áp lực phản ứng cho model.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây lớn nằm sát phía trước bên trái che đuôi bus, tán cây che góc trên; người đi bộ đứng cạnh gốc cây, ở phần đuôi bus. Có một xe con ở xa bên phải khung, đường trống.
- Nhận xét nhãn: Bus vis=0.93 (bị cây che, hợp lý), person 1.00, car #16 vis=1.00 bbox khít. Chữ nhãn người bị thân cây/logo che nên khó đọc, không ảnh hưởng bbox.
- Cần cải thiện kịch bản: Ảnh có vật cản thật và xe nền rõ ràng, nên giữ loại này; thử đặt cây/cột che trực tiếp lên người thay vì chỉ che bus.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera rất gần, bus tràn sát mép trái khung hình (gần như bị cắt), người đi bộ ở giữa phía trước bus. Chậu hoa và vỉa hè bên phải.
- Nhận xét nhãn: Bus 0.99, person 1.00 tốt. Có một bbox cyan mảnh như đường kẻ ngay cạnh chân người (nhãn car, vis ≈ 0) – đây là xe bị bus che gần hết, nhãn dạng này là nhiễu.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–bus đủ xa để bus không chạm mép; lọc nhãn vis dưới ngưỡng (ví dụ <0.1–0.2) hoặc bbox quá mảnh.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong, nhà dân bên phải, bus nằm ngang, người đi bộ ngay trước cửa bus.
- Nhận xét nhãn: Bus 0.98, person 1.00; bbox khớp, không nhãn thừa.
- Cần cải thiện kịch bản: Người đi chính giữa thân bus, hướng đi lặp lại như các ảnh khác; thử cho người dừng, quay đầu hoặc đi chéo.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có thêm một xe con (cyan) bên trái đi trên làn riêng, bus ở giữa, người đi bộ gần đuôi bus, tòa nhà đỏ bên phải.
- Nhận xét nhãn: Car #12 vis=0.94 chuẩn. Có thêm box car #7 vis=0.16 mảnh nằm sát gầm bus (xe bị bus che gần hết) – giá trị thấp, nhiều khả năng là nhãn nhiễu/khó dùng để train.
- Cần cải thiện kịch bản: Tốt vì có xe nền; nên cho xe nền đi vào vùng người/bus để tạo tương tác thật thay vì chỉ đứng ngoài khung.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm/gầm cầu, ánh sáng khác hẳn các ảnh còn lại, cột bê tông lớn bên trái; người đi bộ sát cột, chồng lên phần đuôi bus.
- Nhận xét nhãn: Bus 0.99, person 1.00. Có box cyan rất nhỏ cạnh chân người, vis=0.03 – gần như vô hình, nhãn nhiễu. Chữ nhãn của người chồng lên logo bus, khó đọc.
- Cần cải thiện kịch bản: Bối cảnh hầm là tình huống hay (thiếu sáng, phản chiếu mặt đường); nên có thêm ảnh kiểu này và loại nhãn vis quá thấp.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Nhà trắng có máy lạnh bên phải, bus nằm ngang, người đi bộ ở giữa phía trước.
- Nhận xét nhãn: Bus 0.99, person 1.00; bbox đúng. Sạch.
- Cần cải thiện kịch bản: Bố cục gần như trùng ảnh 03, 11, 14 (bus ngang giữa khung, người ở giữa); cần đa dạng góc và vị trí.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong, bus lớn, người đi bộ chồng lên chữ CARLA gần đuôi bus, nhà dân và cây bên cạnh.
- Nhận xét nhãn: Bus 0.98, person 1.00; bbox ổn. Chữ nhãn person bị chồng lên logo nên bị khó đọc (chỉ ảnh hưởng overlay).
- Cần cải thiện kịch bản: Người luôn ở phía camera so với bus; cần bổ sung ca người đi phía sau bus (xa camera hơn) để có che khuất thật.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có cột đèn, cây, tường gạch; bus nằm ngang, người đi bộ qua cửa bus.
- Nhận xét nhãn: Bus 0.99, person 1.00; nhãn chuẩn, không thừa.
- Cần cải thiện kịch bản: Lặp lại mô-típ cũ; thêm biến thiên tốc độ/hướng người đi và vị trí bus (chéo, đầu xe hướng vào camera).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu chung cư có gara bên phải, bus sát mép trái khung, người đi bộ ở trước bánh sau, chồng một phần lên bánh xe.
- Nhận xét nhãn: Bus 0.98 (bbox sát mép trái), person 1.00. Chữ nhãn người chồng lên thân bus. Không nhãn thừa.
- Cần cải thiện kịch bản: Bus gần chạm mép khung; điều chỉnh camera/vị trí spawn để bus không bị cắt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải, đèn pha chói bên phải, người đi bộ trước bus. Phía trái xa có xe nhỏ và một vệt xe dưới gầm bus.
- Nhận xét nhãn: Bus 0.99, person 1.00. Hai box cyan: một box vuông nhỏ (car xa, vis ≈ 0.77, chấp nhận được) và một box rất mảnh dưới bus (vis ≈ 0, nhiễu). Chữ nhãn của cả hai rất nhỏ, khó đọc.
- Cần cải thiện kịch bản: Có glare từ đèn xe là tình huống tốt; cần cho xe chạy thật vào cảnh và đặt ngưỡng lọc nhãn nhỏ/mảnh.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Có xe con (cyan) xuất hiện ở mép phải, bus ở giữa, người đi bộ ở trước bus lệch trái.
- Nhận xét nhãn: Car #14 vis=0.97 nhưng bbox bị cắt ở mép phải khung (xe đang đi vào cảnh); bus 0.99, person 1.00. Nhãn đúng, cần kiểm tra quy ước nhãn cho vật thể bị cắt mép.
- Cần cải thiện kịch bản: Ảnh có tương tác xe tiến vào là hướng tốt; nên cho xe tiến gần người/bus hơn để tạo tình huống nguy hiểm.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, người đi bộ ở phía đầu bus (bên phải khung), gần chỗ bus ngoặt vào.
- Nhận xét nhãn: Bus 0.98, person 1.00; nhãn chuẩn. Chữ vis của người bị cắt trên overlay.
- Cần cải thiện kịch bản: Vị trí người sát đầu bus là gần nhất với tình huống "ló ra từ đầu xe"; nên khai thác thêm với người xuất hiện từ phía sau/đầu bus.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: person #3 đi trước bus (có mảng tối trên mask), person #7 đứng yên trên vỉa hè bên phải cạnh ghế đá và thùng rác.
- Nhận xét nhãn: Cả hai vis=1.00, bbox ôm sát. Person #3 có mảng tối vuông trên thân (artifact mask như ảnh 02). Bus 0.98.
- Cần cải thiện kịch bản: Ảnh duy nhất có người thứ hai – nên tăng số lượng (nhóm người, người đứng chờ, trẻ em) và cho người thứ hai di chuyển.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ ở nửa đuôi bus, chồng lên logo CARLA; tường gạch phía phải, vạch vàng đôi trên đường.
- Nhận xét nhãn: Bus 0.98, person 1.00; bbox khớp. Chữ nhãn người bị logo che, chỉ là vấn đề overlay.
- Cần cải thiện kịch bản: Giống các ảnh trước về hướng đi/tư thế; cần thêm biến thể hành vi.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Camera gần, người đi bộ ở giữa thân bus và hiện khá lớn trong khung; cây và hàng rào gỗ bên phải, có vạch mũi tên trên mặt đường. Không có actor khác.
- Nhận xét nhãn: Bus 0.99, person 1.00; bbox người hơi rộng do tư thế đi nhưng vẫn khít. Không nhãn thừa.
- Cần cải thiện kịch bản: Cảnh sạch nhưng không có thêm khó khăn nào; nên thêm xe nền hoặc vật cản để ảnh có giá trị hơn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, nhà gạch đỏ hai bên, bus nằm ngang giữa giao lộ, người đi bộ nhỏ hơn các ảnh khác (camera xa hơn).
- Nhận xét nhãn: Bus 0.99, person 1.00; bbox người mảnh nhưng đúng. Không nhãn thừa.
- Cần cải thiện kịch bản: Bối cảnh ngã tư có đèn đỏ rất hợp tình huống; nên khai thác thêm các góc xa hơn để người nhỏ hơn trong khung.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới kết cấu đường trên cao, có trụ bê tông lớn và tường gạch phía sau bên phải; bus nằm ngang, người đi bộ ở gần bánh trước bus, đứng trước trụ bê tông.
- Nhận xét nhãn: Bus bị thanh dầm và chữ nhãn chồng lên nên khó đọc vis, bbox bus đúng; person 1.00, bbox khít. Không nhãn thừa.
- Cần cải thiện kịch bản: Bối cảnh có vật cản cố định (trụ, dầm) là tốt; nên cho người đi ra sau trụ hoặc sau bus để tạo che khuất thực sự.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con (cyan) ở mép trái, người đi bộ gần đầu bus và chồng một phần với xe, đèn giao thông đỏ phía sau.
- Nhận xét nhãn: Car #4 vis=0.58 (bị che một phần, hợp lý); có thêm nhãn car #2 vis=0.00 nhỏ xíu cạnh tay người – nhãn ma, nên loại. Chữ nhãn person bị chồng lên thân bus.
- Cần cải thiện kịch bản: Ảnh này có chồng lấp người–xe thật, là loại cần nhiều hơn; đồng thời cần cơ chế lọc nhãn vis=0.00.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm có tường gạch trắng bên phải, một khối bê tông nghiêng bên trái che phần đuôi bus; người đi bộ ở gần bánh trước bus. Ánh sáng khá chói.
- Nhận xét nhãn: Bus vis=0.86 (bị khối bê tông che một phần, hợp lý), mask nửa đuôi tối hơn đúng vùng bị che; person 1.00, bbox đúng. Không nhãn thừa.
- Cần cải thiện kịch bản: Đây là một ca che khuất bus khác trong hầm; cần thêm ca che lên người, và giảm độ cháy sáng của đèn hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu cầu đường trên cao, có ghế đá và công viên bên trái, nhà gạch đỏ bên phải; bus nằm ngang, người đi bộ ở giữa phía trước.
- Nhận xét nhãn: Bus 0.98, person 1.00; bbox ôm sát, mask bus đúng. Không nhãn thừa.
- Cần cải thiện kịch bản: Bối cảnh khác (dưới cầu) nhưng bố cục bus–người vẫn như các ảnh khác; cần đổi góc và hành vi.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm có cột bê tông lớn chắn ngay giữa bus, chia bus thành hai nửa; đèn trần chói và đường tối. Người đi bộ đi phía trước cột, không bị che.
- Nhận xét nhãn: Bus vis=0.66 (thấp nhất lô), hợp lý vì cột che; bbox bus bao cả hai nửa, mask tách hai phần đúng vị trí cột. Person 1.00. Nhãn nhất quán.
- Cần cải thiện kịch bản: Đây là ca che khuất bus tốt nhất của lô; nên cho người đi ra sau cột để người bị che thay vì chỉ bus. Ánh sáng hơi cháy, cần kiểm tra độ phơi sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Bus nằm đè lên vạch đi bộ, trời tối có sương nhẹ; người đi bộ ở phía đầu bus, một xe con bật đèn pha đang ló ra ở đầu bus bên phải.
- Nhận xét nhãn: Bus 0.99, person 1.00. Car #6 vis=0.46 là xe bị bus che một phần, hợp lý. Có thêm nhãn car #2 vis=0.00 rất nhỏ cạnh bánh sau bus – nhãn ma cần lọc. Chữ nhãn người bị chồng lên thân bus.
- Cần cải thiện kịch bản: Đây là tình huống tương tác tốt nhất (xe ló ra từ đầu bus gần người); nên tăng số lượng ca như vậy và lọc nhãn vis=0.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường tàu trên cao, đường rộng, tường gạch bên phải; bus nằm ngang, người đi bộ ở giữa phía trước. Có một xe rất xa ở bên trái.
- Nhận xét nhãn: Bus bị che chữ nhãn nên không đọc rõ vis nhưng bbox đúng; person 1.00. Car #4 vis=1.00 nhưng bbox chỉ vài pixel do quá xa, giá trị train thấp, nên đặt ngưỡng kích thước tối thiểu.
- Cần cải thiện kịch bản: Bố cục lặp lại; thêm xe ở khoảng cách vừa phải để nhãn xe có kích thước dùng được.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh rất tối, một tường đen chiếm nửa trái khung, bus nằm trong vùng ánh sáng yếu; người đi bộ đứng sát đuôi bus, trông mảnh và tối màu.
- Nhận xét nhãn: Bus vis=0.80, person 1.00. Mask người hẹp và tối, hầu như không phân biệt được trong ảnh RGB so với nhãn, nguy cơ lệch giữa ảnh và nhãn. Chữ nhãn chồng lên logo bus.
- Cần cải thiện kịch bản: Điều kiện thiếu sáng là tình huống đáng giữ, nhưng cần tăng đèn đường hoặc phơi sáng để người còn nhìn thấy được; nếu quá tối thì nên loại hoặc gắn cờ khó.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người đi bộ #3 ở sát đầu bus (bên phải), có thêm một người thứ hai đứng nhỏ ở vỉa hè xa bên phải, gần tòa nhà. Đường có vạch vàng đôi.
- Nhận xét nhãn: Bus 0.98, person 1.00, cả hai bbox đúng. Person #3 có mảng tối vuông trên thân/tay (artifact mask như các ảnh 02, 16). Chữ nhãn người thứ hai bị tràn và khó đọc.
- Cần cải thiện kịch bản: Có người thứ hai là điểm cộng; nên cho người thứ hai di chuyển và ở khoảng cách đa dạng.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn giao thông và cột đèn, cột bê tông ở bên phải chồng lên phần đầu bus; người đi bộ ở giữa thân bus, chồng lên logo CARLA.
- Nhận xét nhãn: Bus 0.98 (cột che phần đầu), person 1.00; bbox khớp, không nhãn thừa. Chữ nhãn người bị logo che.
- Cần cải thiện kịch bản: Cột đèn che bus là che khuất tự nhiên tốt; thêm ca người bị cột/xe che. Hướng đi và dáng người vẫn lặp lại.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải với đèn pha chói, cột đèn bên trái; người đi bộ ở gần bánh trước bus. Dưới gầm bus bên trái có vệt xe thấp.
- Nhận xét nhãn: Bus 0.98, person 1.00. Có box cyan rất mảnh dưới gầm bus (xe bị che gần hết, vis rất thấp), nhãn nhiễu giống ảnh 13; chữ nhãn của box này không đọc được.
- Cần cải thiện kịch bản: Glare từ đèn là điều kiện hay; cần cho xe chạy thật vào cảnh và lọc box xe vis quá thấp/quá mảnh.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Người luôn ở phía trước bus và không bị che**: 30/30 ảnh person #3 vis=1.00. Che khuất chỉ xảy ra với bus (cột/khối bê tông ảnh 24 vis=0.66 và ảnh 22 vis=0.86, tường tối ảnh 27 vis=0.80, cây ảnh 02/04 vis 0.93–0.94) hoặc xe con (0.46, 0.58), chưa có ca nào người bị che hoặc ló ra từ sau bus.
  2. **Bố cục và hành vi quá giống nhau**: bus luôn nằm ngang cạnh hông chắn đường, cùng một người (cùng mô hình, cùng dáng đi, id #3) đi ngang cùng hướng, camera cùng phía. Chỉ 2/30 ảnh có người thứ hai (16, 28) và người này chỉ đứng yên. Ảnh 05, 12 để bus sát mép khung.
  3. **Nhãn nhiễu**: nhiều box xe bị bus che có vis≈0 hoặc rất mảnh (05, 07, 08, 13, 21, 25, 30); box xe quá xa chỉ vài pixel (26); mảng tối vuông trên mask người (02, 16, 28); chữ nhãn overlay chồng lên logo bus khó đọc.
- Tình huống còn thiếu:
  - Người bị bus/cột/xe che một phần hoặc hoàn toàn rồi mới xuất hiện (vis < 0.5).
  - Nhiều người (nhóm, trẻ em, người chạy, người dừng hoặc quay lại), người thứ hai di chuyển.
  - Bus ở các góc khác (chéo, đầu/đuôi hướng camera), bus đang chạy, mở cửa.
  - Xe con, xe máy, xe đạp chạy thật vào cảnh, nhất là từ phía sau hoặc đầu bus (ảnh 25 là ví dụ tốt nhưng chỉ có một).
  - Điều kiện khác ban đêm đường ướt: ban ngày, mưa, sương, ngược sáng; ảnh quá tối (27) cần cân nhắc.
- Đề xuất kịch bản cho lần chạy sau:
  - Spawn người ở phía xa camera hơn bus (sau bus/sau cột) và cho đi ra phía đầu/đuôi bus, kiểm soát mức che khuất theo nhóm (vis > 0.8, 0.4–0.8, < 0.4) để cân bằng.
  - Random hóa: góc bus, khoảng cách camera 8–25 m, vị trí người dọc thân bus, hướng và tốc độ đi, mô hình/quần áo người đi bộ.
  - Mỗi cảnh thêm 1–3 actor nền chuyển động và ít nhất 20–30% ảnh có tương tác gần (xe tiến vào làn người băng qua); giữ các bối cảnh đặc biệt như hầm, dưới cầu, vạch đi bộ.
  - Hậu xử lý nhãn: loại box vis < ~0.1–0.2 hoặc bbox quá mảnh/quá nhỏ; quy ước rõ cho vật thể bị cắt mép khung; kiểm tra mảng tối trên mask người; giữ bus cách mép khung một khoảng nhỏ để không bị cắt.