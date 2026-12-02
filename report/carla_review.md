# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đường sáng và hơi ẩm, không thấy hạt mưa. Xe buýt nằm ngang, người đi bộ rõ ở giữa thân xe, nền bên trái là tòa nhà đỏ. Không thấy xe khác.
- Nhận xét nhãn: Bus #1 và person #3 đúng lớp, mask sát. Box bus kéo sang phải vì gồm gương chiếu hậu. Giữ cả hai.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên 70; thêm 1–2 xe con ở làn trái đang trống.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: **Không đạt.** Cây xuyên qua xe buýt: tán lá nằm trước xe nhưng thân cây thấy qua kính và gốc cây ở dưới gầm, ngoài đời không thể xảy ra. Đêm, có đèn đường, tường đá bên phải; người đứng gần bánh trước xe buýt, không thấy rõ mưa.
- Nhận xét nhãn: Bus #1 vis=0.94, mask trừ đúng phần tán lá che. Person #3 rõ. Nhãn khớp với ảnh nhưng cảnh sai vật lý, nên loại cả ảnh khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Sinh lại ảnh: kiểm tra va chạm với cây trước khi đặt xe buýt, dịch xe ra khỏi vỉa hè và gốc cây; vị trí nào bị chồng vật thì bỏ, chọn điểm đặt khác.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đêm tại ngã tư có nhiều cột đèn, hơi mù. Người đi bộ bị nhạt màu. Mặt đường gần như khô.
- Nhận xét nhãn: Bus #1 và person #3 sát vật, đúng lớp. Người nhạt màu nhưng vẫn rõ dáng, giữ.
- Cần cải thiện kịch bản: Tăng độ ướt mặt đường (wetness, precipitation_deposits) lên khoảng 70; thêm xe dừng ở ngã tư.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Khá tối. Cây bên trái che đuôi xe buýt, người tối màu đứng trên vỉa hè/dải phân cách gần bánh sau. Xe con đỏ bên phải thấy trọn.
- Nhận xét nhãn: Bus #1 vis=0.93 sát phần nhìn thấy. Car #16 vis=1.00, 129×39 px: giữ. Person #3 đúng nhưng lẫn vào phần đen của xe buýt, giữ làm ca khó.
- Cần cải thiện kịch bản: Bật đèn pha xe gắn camera; dịch người xuống lòng đường để đúng ý băng qua đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời đêm, đường khá sáng, mặt đường ẩm nhưng không thấy rõ hạt mưa. Xe buýt chắn gần hết đường, người đi bộ phía trước thân xe. Xe con phía sau bị xe buýt che gần hết, chỉ lộ một dải sát mặt đường qua gầm nên không thể biết là car hay loại xe khác.
- Nhận xét nhãn: Box bus #1 và person #3 sát vật. Car #4 vis=0.01, box 77×5 px: nên lọc bỏ vì không đủ đặc điểm để nhận ra lớp.
- Cần cải thiện kịch bản: Thêm vài frame cho xe con chạy ra khỏi phía sau xe buýt để lộ khoảng 25–50% thân xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, đường tối vừa và khá khô, vạch đứt cong. Người rõ, có bóng trên đường. Không có xe khác, không thấy mưa.
- Nhận xét nhãn: Bus #1 và person #3 đúng lớp, sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Tăng mưa lên 70 và lượng nước đọng; thêm xe chạy ở làn bên trái.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, có xe con xanh rõ ở mép trái. Dưới gầm xe buýt thấy phần thấp của một xe khác và vệt đèn đỏ. Cảnh che khuất xe khá đúng ý kịch bản.
- Nhận xét nhãn: Car #12 vis=0.94 bị mép ảnh cắt nhẹ: giữ. Car #7 vis=0.18, 82×18 px: chỉ thấy phần thấp dưới gầm, cao dưới 20 px nên lọc. Bus và person sát vật.
- Cần cải thiện kịch bản: Cho xe #7 dịch ra khỏi xe buýt để lộ 30–50%; giữ xe xanh ở làn bên.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Dưới hầm có đèn, tường trắng bên phải bị cháy sáng. Mặt đường ướt phản chiếu nhưng không thấy mưa vì có trần. Người đi bộ ở gần đuôi xe buýt; xe con phía sau chỉ lộ phần rất thấp và vệt đèn đỏ.
- Nhận xét nhãn: Person #3 và bus #1 sát vật. Car #2 vis=0.03, box 38×9 px: không nhận ra được loại xe, nên lọc bỏ.
- Cần cải thiện kịch bản: Dịch xe con sang trái khoảng 1–2 m hoặc lấy thêm frame sau để lộ xe. Đưa cảnh ra ngoài hầm nếu muốn có mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm, nhà trắng bên phải rất sáng và nhìn thấy xuyên qua kính xe buýt. Người rõ, mặt đường ẩm ở bên trái. Không có xe khác.
- Nhận xét nhãn: Bus #1 và person #3 đúng lớp, sát vật. Mask bus gồm cả kính dù nhìn thấy nền phía sau, chấp nhận được.
- Cần cải thiện kịch bản: Giảm độ sáng mặt nhà; thêm xe ở làn trái và tăng mưa lên 70.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm ở khu nhà dân, đường cong, nền tối. Phần đầu xe buýt lấn sang lề cỏ. Người tối màu đứng trước bánh sau nên khó tách.
- Nhận xét nhãn: Person #3 vis=1.00, box đúng nhưng tương phản thấp: giữ. Bus #1 sát vật.
- Cần cải thiện kịch bản: Chỉnh hướng xe buýt theo đoạn cong để không lên lề; đổi người sang áo sáng.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đêm, đường cong có tường gạch và cây bên phải. Người khá nhỏ (cao 115 px) nhưng rõ. Mặt đường có phản chiếu nhẹ.
- Nhận xét nhãn: Bus #1 và person #3 sát vật, đúng lớp, giữ. Không có xe con nào nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe con ló ra từ đuôi xe buýt; thêm người trên vỉa hè phải.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đêm, khu chung cư. Xe buýt rất gần, chiếm khoảng 70% chiều ngang ảnh. Người ở trước bánh sau. Mặt đường sáng, gần như khô.
- Nhận xét nhãn: Bus #1 và person #3 sát vật. Nhiều xe/người khác trong JSON đều vis=0.00 và bbox null: không dùng để huấn luyện.
- Cần cải thiện kịch bản: Lùi xe buýt ra 12–15 m để thấy giao thông phía sau; tăng độ ướt đường.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, có đèn đường và quầng sáng trên tường phải. Không thấy rõ mưa. Người đi bộ trước thân xe buýt. Một xe con lộ mép ở bên trái, một xe khác chỉ thấy phần gầm/bánh dưới xe buýt.
- Nhận xét nhãn: Car #2 vis=0.03, box 80×6 px: chỉ thấy bánh, nên lọc. Car #17 vis=0.27, box 23×29 px: nhỏ và bị che, có thể giữ làm ca khó vì còn thấy phần thân xe. Bus và person sát vật.
- Cần cải thiện kịch bản: Thêm frame để xe con #2 lộ ít nhất 25% thân xe; tăng mưa lên khoảng 70 để hạt mưa rõ hơn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, tường được chiếu sáng ở xa. Xe con đỏ bên phải bị mép ảnh cắt nhẹ. Dưới chân người có vệt sáng tách khỏi giày, trông như hơi lơ lửng.
- Nhận xét nhãn: Car #14 vis=0.97, 181×59 px: giữ. Person #3 và bus #1 sát vật.
- Cần cải thiện kịch bản: Hạ người xuống sát mặt đường khi đặt; giữ xe đỏ làm xe nền.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, tường đá bên phải. Bánh sau xe buýt nằm trên vỉa hè/dải phân cách, không hợp lý. Người ở sát đầu xe buýt, gần bánh trước.
- Nhận xét nhãn: Person #3 và bus #1 sát vật, giữ. Box người chồng lên box bus nhưng là hai vật riêng.
- Cần cải thiện kịch bản: Dịch xe buýt xuống lòng đường; thêm frame người đã qua khỏi đầu xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đa dạng hơn các ảnh khác: ngoài người chính trước bánh xe còn có người thứ hai áo xanh đứng trên vỉa hè phải. Hàng rào cây sáng, không thấy rõ mưa.
- Nhận xét nhãn: Person #3 và #7 (vis=1.00, 53×187 px) đều đúng, sát vật. Box bus chạm box #7 vì gồm gương. Giữ tất cả.
- Cần cải thiện kịch bản: Dùng thêm kiểu này: 2–4 người, nhiều trang phục; cho người thứ hai cũng bước xuống đường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đêm, nền tối, tường gạch bên phải. Người ở gần đuôi xe buýt, rõ trên nền thân trắng. Mặt đường ẩm bên trái. Không có xe khác.
- Nhận xét nhãn: Bus #1 và person #3 sát vật, đúng lớp, giữ.
- Cần cải thiện kịch bản: Thêm xe ngược chiều bật đèn ở làn trái; tăng mưa lên 70.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất gần (box rộng 726 px). Người ở giữa, rõ và lớn. Bánh sau xe buýt đặt sát/lấn vỉa hè trái. Đường phản chiếu nhẹ.
- Nhận xét nhãn: Bus #1 và person #3 (52×163 px) sát vật, giữ.
- Cần cải thiện kịch bản: Dịch xe buýt khỏi vỉa hè; lùi ra 12 m để thấy cảnh xung quanh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đêm tại ngã tư có đèn giao thông đỏ, nhà có đèn sáng. Người dáng hẹp, gần vạch ngang đường. Không có xe dừng dù là ngã tư.
- Nhận xét nhãn: Person #3 box 27×126 px hẹp vì khép chân, vẫn sát. Bus #1 đúng.
- Cần cải thiện kịch bản: Thêm xe dừng đèn đỏ; đặt người băng qua đúng vạch sang đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đêm dưới cầu thép, nền nhiều chi tiết và đèn. Người ở gần bánh trước. Mặt đường chỉ hơi phản chiếu, không thấy mưa.
- Nhận xét nhãn: Bus #1 và person #3 sát vật, đúng lớp, giữ.
- Cần cải thiện kịch bản: Giảm số cảnh dưới cầu vì không thấy mưa; thêm cảnh đường hở.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm tại ngã tư, đường khá sáng. Xe buýt nằm ngang, người đi bộ gần bánh sau, xe con màu xanh bật đèn ở bên trái bị xe buýt che một phần. Không thấy rõ mưa.
- Nhận xét nhãn: Car #2 vis=0.00 (thực tế 0.001), box chỉ 6×2 px: bỏ luôn. Car #4 vis=0.58 còn rõ đầu xe: giữ. Person #3 và bus #1 sát vật.
- Cần cải thiện kịch bản: Lọc tự động box có cạnh dưới 20 px hoặc visibility < 0.10. Giữ cách đặt car #4 vì tạo ca che khuất tốt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột lớn bên trái tối và che đuôi xe buýt. Tường phải sáng, nửa trái rất tối. Người vẫn rõ. Không có mưa.
- Nhận xét nhãn: Bus #1 vis=0.86, box chỉ lấy phần nhìn thấy, đúng. Person #3 sát vật. Giữ làm ca bị cột che.
- Cần cải thiện kịch bản: Không dùng cảnh hầm cho yêu cầu mưa; dịch camera để cột che người một phần thay vì chỉ che xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Gần cầu thép, cảnh sáng, nhà gạch bên phải. Người rõ ở giữa. Đầu xe buýt lấn lên vỉa hè phải. Mặt đường phản chiếu ở bên trái.
- Nhận xét nhãn: Bus #1 và person #3 sát vật, giữ. Không có xe con trong nhãn.
- Cần cải thiện kịch bản: Dịch xe buýt sang trái khỏi vỉa hè; thêm xe con và giảm sáng để giống chập tối.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Dưới hầm rất tối. Cột cầu che đoạn giữa xe buýt. Người đi bộ đứng trước cột, màu gần như trùng với màu cột/tường nên rất khó thấy. Không thấy mưa vì ở dưới hầm.
- Nhận xét nhãn: Person #3 vis=1.00 vì không bị vật nào che, nhưng mắt gần như không thấy do thiếu tương phản: visibility không phản ánh độ dễ nhìn. Box đúng, giữ nhưng đánh dấu ca khó. Bus #1 vis=0.66, một box bao cả hai phần hai bên cột.
- Cần cải thiện kịch bản: Tăng sáng: bật đèn pha xe gắn camera hoặc tăng exposure_compensation khoảng +1. Thêm người mặc áo sáng/phản quang và frame đã đi ra khỏi cột.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngoài trời, tối, có vạch sang đường. Xe buýt nằm ngang, người đi bộ tối màu phía trước; xe con đỏ bên phải bị che một phần. Hơi mù, không thấy rõ mưa.
- Nhận xét nhãn: Car #2 vis=0.00 (thực tế 0.002), box 3×3 px: bỏ. Car #6 vis=0.46 thấy được thân xe: giữ. Person #3 và bus #1 sát vật.
- Cần cải thiện kịch bản: Bật đèn pha xe gắn camera để người rõ hơn; áp dụng lọc box dưới 20 px.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đêm dưới cầu thép, đường khá sáng. Xe buýt và người đi bộ rõ. Ở xa bên trái có nhãn xe con nhưng nhìn ảnh gốc gần như không thấy xe. Không thấy rõ mưa.
- Nhận xét nhãn: Car #4 vis=1.00 nhưng box chỉ 9×4 px do ở quá xa: nên lọc. Visibility chỉ đo che khuất, không đo kích thước. Bus và person sát vật.
- Cần cải thiện kịch bản: Thêm điều kiện kích thước tối thiểu 20×20 px bên cạnh visibility; đặt xe nền gần hơn, khoảng 20–40 m.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Quá tối. Tường/cột lớn bên trái che đuôi xe buýt và chiếm gần một phần ba ảnh. Người đi bộ tối màu lẫn vào bánh và phần đen của thân xe. Mặt đường có phản chiếu, không thấy rõ mưa.
- Nhận xét nhãn: Person #3 vis=1.00 nhưng rất khó nhìn vì tối: giữ và đánh dấu ca khó. Bus #1 vis=0.80, box sát phần nhìn thấy.
- Cần cải thiện kịch bản: Cần sáng hơn: bật đèn pha, thêm đèn đường hoặc đổi mặt trời từ −8° lên khoảng −4°. Dịch camera sang phải để tường bớt che.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, khu nhà cao. Người chính ở sát đầu xe buýt và người thứ hai áo tối đứng xa bên phải. Không thấy xe con.
- Nhận xét nhãn: Person #3 và #29 (40×92 px, vis=0.999) đều sát, đủ lớn: giữ cả hai. Bus #1 đúng.
- Cần cải thiện kịch bản: Cho người thứ hai đi về phía lòng đường; thêm xe con từ phía sau xe buýt.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm tại ngã tư, cảnh hơi mờ. Người hơi nhòe và lẫn với bánh sau xe buýt. Dưới đuôi xe có vệt đỏ nhưng không thấy xe.
- Nhận xét nhãn: Person #3 vis=1.00, đúng nhưng tương phản thấp, giữ. Bus #1 sát vật. Không có car nào có box.
- Cần cải thiện kịch bản: Giảm sương từ 12 xuống 8 hoặc bật đèn pha; đưa xe phía sau lộ ra ngoài.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, tường đá bên phải có quầng sáng mạnh. Người đi bộ rõ trước nửa đầu xe buýt. Xe con phía sau chỉ thấy phần bánh/gầm ở bên trái. Không thấy rõ mưa.
- Nhận xét nhãn: Car #2 vis=0.09, box 81×11 px: chỉ thấy bánh, không đủ để nhận ra loại xe, nên lọc. Bus #1 và person #3 sát vật.
- Cần cải thiện kịch bản: Lùi xe con sang trái hoặc lấy thêm frame để lộ 25–50% thân xe; giảm độ sáng quầng đèn trên tường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Cảnh và vật lặp lại: luôn một mẫu xe buýt trắng nằm ngang và một kiểu người chính áo nâu; chỉ ảnh 16 và 28 có người thứ hai. (2) Không đạt mưa và mật độ: hầu như không thấy hạt mưa, một số cảnh ở trong hầm hoặc dưới cầu; chỉ 10/30 ảnh có box car, trong đó 8/14 box car quá nhỏ hoặc bị che quá nhiều. (3) Visibility không phản ánh độ dễ nhìn: ảnh 24, 27 người vis=1.00 nhưng quá tối, ảnh 26 xe vis=1.00 nhưng chỉ 9×4 px. Ngoài ra có lỗi đặt vật: xe buýt lấn vỉa hè (15, 23); ảnh 02 không đạt vì cây xuyên qua xe buýt, cần loại.
- Tình huống còn thiếu: Người bị che một phần khi ló ra từ sau xe buýt (mọi person có box đều có visibility trên 0.99), trẻ em, nhóm người, người cầm ô/mặc áo mưa, xe máy, đường đông, xe buýt ở hướng và khoảng cách khác, ban ngày, sương dày, ngược sáng.
- Đề xuất kịch bản cho lần chạy sau: Mưa 70–90, wetness 70 và bỏ cảnh trong hầm; mặt trời −4° đến −8°, bật đèn pha; gom xe và người trong bán kính 50 m quanh camera, mỗi ảnh ít nhất 2 xe và 2–4 người nhìn thấy; đổi mẫu người, mẫu/màu xe buýt, khoảng cách 8–20 m và góc xe; lấy chuỗi frame người lộ 25–50–75–100%; kiểm tra va chạm khi đặt. Khi xuất nhãn, lọc box có visibility < 0.10 hoặc cạnh < 20 px, nhưng giữ người ở ảnh tối làm ca khó.
