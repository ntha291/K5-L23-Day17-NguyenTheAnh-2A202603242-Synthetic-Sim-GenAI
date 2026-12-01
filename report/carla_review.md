# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm tối có đèn đường chiếu mặt đường ướt nhẹ, không thấy rõ hạt mưa hay sương mù (chưa đạt mức mưa 42, sương 12 của S-01). Xe buýt CARLA chắn ngang hai làn có vạch vàng kép; người đi bộ (#3) mặc đồ kaki đi ở phía trước xe buýt nên không bị xe buýt che khuất (ngược với mục tiêu ca nguy hiểm của S-01). Không thấy xe con hay người đi bộ khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát vật thể, không có vật thể nào bị sót nhãn trong khung hình; các xe/người khác trong `objects.json` đều bị che hoàn toàn (`vis=0.0`).
- Cần cải thiện kịch bản: Tăng cường độ hạt mưa, thêm hiệu ứng vệt nước/giọt mưa trên kính và đặt người đi bộ xuất hiện từ phía sau đầu/đuôi xe buýt để tạo ca che khuất thật sự.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ánh sáng đêm, mặt đường phản chiếu ướt nhưng không thấy hạt mưa rơi. Điểm bất hợp lý nặng: đuôi xe buýt nằm hẳn trên vỉa hè bên trái và xuyên qua thân cây xanh (`clipping` vật lý). Người đi bộ (#3) đi ngang phía trước đầu xe buýt, không bị che khuất; vắng bóng các xe khác dù `objects.json` spawn tới 41 đối tượng.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) tách đúng phần thân cây che phía trước, `person #3` (`vis=1.00`) sát người. Không có nhãn thừa hay thiếu cho vật nhìn thấy.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision check) khi spawn xe buýt để không đè lên vỉa hè/cây cối, đồng thời giữ xe buýt nằm gọn trên lòng đường và đưa thêm xe con vào tầm nhìn camera.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư rộng buổi tối có đèn tín hiệu giao thông phía sau, mặt đường ẩm nhẹ nhưng thiếu vệt mưa và sương mù. Xe buýt nằm ngang giữa ngã tư; vẫn là cùng một mẫu xe buýt và cùng nhân vật `person #3` đi phía trước thân xe (`vis=1.00`). Đường phố quá trống trải, chỉ có 2 đối tượng nhìn thấy.
- Nhận xét nhãn: Box và mask `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác, ôm khít biên. Không có đối tượng bị thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa ngoại hình/trang phục người đi bộ, thêm mật độ xe cộ chạy quanh ngã tư (đảm bảo nằm trong FOV thay vì khuất hoàn toàn) và tăng hiệu ứng mưa/sương.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm mưa nhẹ, mặt đường ướt bóng, có thêm một xe con màu đỏ sẫm (`car #16`) đang chạy ở làn bên phải giúp cảnh tự nhiên hơn một chút. Tuy nhiên bánh sau xe buýt leo sát mép vỉa hè bên trái và `person #3` vẫn đi phía trước xe buýt nên chưa tạo được tình huống người bất ngờ bước ra từ sau xe buýt.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều có box và mask sát vật, không sót đối tượng nào nhìn thấy.
- Cần cải thiện kịch bản: Chỉnh vị trí spawn xe buýt lùi vào đúng làn đường, cho `person #3` đi khuất một phần sau mũi/đuôi xe buýt và tăng độ rõ của mưa đêm.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Gần khu quảng trường/vỉa hè lát gạch bên phải, ánh sáng đêm rõ, không thấy mưa rơi. Xe buýt nằm sát camera hơn và đầu xe hơi chờm lên mép vỉa hè bên phải; `person #3` đi giữa lòng đường phía trước xe buýt. Mặt đường hơi phẳng và giống nhựa game.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) gán chuẩn, nhưng xuất hiện `car #4` dưới gầm xe buýt với kích thước chỉ 77×5 px (`vis=0.012`) — chỉ là một vệt bánh/gầm nhỏ, không đủ đặc trưng nhận diện nên cần lọc bỏ theo ngưỡng `min_visible` và `min_area_px2`.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc `min_visible >= 0.15` cho nhãn xuất ra, tránh đặt xe con ngay sau thân xe buýt trùng góc nhìn khiến xe con bị che 99%.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường phố buổi tối cạnh tường bê tông bên trái và nhà dân bên phải, mặt đường ẩm nhưng không thấy hạt mưa. Xe buýt nằm ngang cắt qua vạch phân làn; `person #3` đi trước đầu xe buýt, hoàn toàn không bị che khuất. Không có xe khác xuất hiện trong khung hình.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) rất sát, bao gồm cả phần gương chiếu hậu của xe buýt. Không sót nhãn.
- Cần cải thiện kịch bản: Thêm xe lưu thông tự do ở làn đối diện/phía trước để đúng mật độ S-01 (tối đa 40 xe) và thay đổi tư thế/vị trí người đi bộ sang trạng thái bị che khuất một phần.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Gần giao lộ có tòa nhà gạch đỏ bên phải và một xe sedan xanh đậm (`car #12`) ở làn bên trái. Đuôi xe buýt vẫn chờm lên phần lề đường bên trái; `person #3` đi ngang trước xe buýt trong ánh đèn pha sáng rõ, hầu như không thấy mưa hay sương.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) gán tốt. Tuy nhiên `car #7` nằm ngay sau gầm xe buýt chỉ ló phần gầm 82×18 px (`vis=0.183`), rất dễ gây nhiễu khi train detector — nên cân nhắc lọc hoặc đánh dấu `occluded` cẩn thận.
- Cần cải thiện kịch bản: Đổi góc đặt xe con phía sau xe buýt lệch sang trái/phải để thấy rõ thân xe thay vì chỉ thấy gầm, và giữ xe buýt không đè lề đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui có tường gạch trắng và cột bê tông lớn bên trái. Xe buýt nằm ngang chắn kín gần hết bề ngang lòng đường từ cột bê tông đến tường phải (tình huống rất phi thực tế); mặt đường trong hầm vẫn phản chiếu ướt dù có mái che. `person #3` đi trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát vật, nhưng `car #2` dưới gầm xe chỉ còn mảnh 38×9 px (`vis=0.031`) — chắc chắn cần lọc bỏ vì không thể nhận ra hình dáng ô tô.
- Cần cải thiện kịch bản: Loại trừ các đoạn đường hẹp/hầm chui khỏi danh sách vị trí spawn xe buýt nằm ngang để tránh xe buýt kẹt giữa tường và cột.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu phố đêm có tòa nhà trắng gắn nhiều cục nóng điều hòa bên phải, mặt đường ướt bóng. Đầu xe buýt hơi chạm mép vỉa hè bên phải; `person #3` đi phía trước thân xe buýt. Bối cảnh khá vắng (chỉ có 2 vật thể nhìn thấy trên tổng số 8 vật thể spawn).
- Nhận xét nhãn: Mask và box cho `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác, không có nhãn rác hay thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ trên vỉa hè và xe con ở khoảng trung cảnh/xa để khung hình không quá trống trải, tăng độ chân thực của cảnh đêm mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong buổi tối, đầu xe buýt lao sát lên thảm cỏ bên phải còn `person #3` đi phía trước bánh sau bên trái. Ánh sáng đèn pha chiếu sáng quá đều lên mặt đường khiến không có cảm giác đêm mưa (mưa 42, mặt trời -8°); chỉ có 5 đối tượng toàn cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask chuẩn, không bị lệch hay sót.
- Cần cải thiện kịch bản: Giảm độ sáng đèn pha giả lập trên mặt đường, tăng hiệu ứng mưa rơi/đọng nước và tránh spawn kịch bản ở đoạn cua hẹp dễ khiến xe buýt trèo lên cỏ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng hai làn buổi tối có tường gạch bên phải, mặt đường hơi ướt nhưng thiếu hẳn hạt mưa và sương mù. Xe buýt vẫn nằm ngang giữa đường, `person #3` đi ngay phía trước cửa xe buýt (`vis=1.00`). Toàn cảnh chỉ spawn đúng 3 đối tượng (`car #2` khuất sau xe buýt), mật độ quá thấp so với S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) gán nhãn đúng và sát biên, không có vật nào bị bỏ sót.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ ngẫu nhiên trên tuyến đường (tránh trường hợp chỉ spawn 3 đối tượng) và đặt người đi bộ ló ra từ sau mũi xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố có chung cư cao tầng bên phải, xe buýt nằm rất gần camera (chiếm phần lớn chiều ngang khung hình) và cắt ngang vạch vàng kép. `person #3` đi ngang trước bánh sau xe buýt; không thấy xe con nào khác dù `objects.json` ghi nhận 36 đối tượng được spawn trên map.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, không bị sót nhãn.
- Cần cải thiện kịch bản: Điều chỉnh phân bố spawn xe tự do tập trung gần khu vực ego-vehicle hơn để tránh tình trạng spawn nhiều nhưng khung hình vẫn trống trơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường chắn bê tông bên phải, đèn đường phản chiếu trên mặt đường ướt nhưng không rõ hạt mưa. Có một xe con (`car #17`) ló phần đầu/đuôi ở phía sau bên trái xe buýt, tạo chút chiều sâu cho cảnh, trong khi `person #3` vẫn đi trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #17` (23×29 px, `vis=0.265`) tuy nhỏ nhưng còn thấy đèn/góc xe nên có thể giữ làm ca che khuất; riêng `car #2` dưới gầm xe buýt (80×6 px, `vis=0.028`) quá mảnh và bị che gần hết, nên lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc `min_visible` để loại các box dưới gầm xe buýt, đồng thời tăng cường độ mưa và đa dạng hóa mẫu xe buýt/người đi bộ.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đường rộng có tường bê tông bên phải và một xe sedan tối màu (`car #14`) chạy tới ở làn phải giúp cảnh tự nhiên hơn. Tuy nhiên mặt đường vẫn ít dấu hiệu mưa rơi, xe buýt nằm ngang chắn làn và `person #3` đi trước thân xe nên không tạo tình huống khuất tầm nhìn.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.968`) đều có mask và box rất sát, không thiếu nhãn cho vật nhìn thấy.
- Cần cải thiện kịch bản: Cho `person #3` xuất hiện từ phía sau xe buýt hoặc từ khoảng hở giữa xe buýt và `car #14`, thêm vệt mưa rơi và sương mù nhẹ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đoạn đường ven tường bê tông, ánh sáng đêm, mặt đường phản chiếu nhẹ. Dù có tới 43 đối tượng trong `objects.json`, trên ảnh chỉ thấy mỗi `bus #1` và `person #3` đi ngay trước đầu xe buýt; bánh sau xe buýt hơi chờm lên mép vỉa hè trái.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát, không có lỗi nhãn.
- Cần cải thiện kịch bản: Sửa logic spawn xe tự do theo bán kính quanh camera (ví dụ trong 60 m phía trước) thay vì rải đều toàn Town03, và sửa hướng/vị trí người đi bộ để có ca bị xe buýt che.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư buổi tối có ghế đá và hàng rào cây bên phải. Điểm tích cực là có thêm một người đi bộ thứ hai (`person #7`, nữ mặc áo tối màu) đứng trên vỉa hè bên phải, tạo sự đa dạng hiếm hoi trong lô. Tuy nhiên `person #3` vẫn đi trước đầu xe buýt, và chưa thấy rõ mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều được gán box và mask chính xác, không sót người đứng trên vỉa hè.
- Cần cải thiện kịch bản: Tiếp tục duy trì nhiều người đi bộ với trang phục/giới tính khác nhau như khung hình này, nhưng cho họ di chuyển băng qua đường từ sau xe buýt và bật hiệu ứng mưa rõ hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Phố đêm gần cầu vượt/tường gạch, mặt đường ẩm nhẹ nhưng thiếu hạt mưa. Chỉ có 3 đối tượng trong toàn cảnh; xe buýt nằm ngang giữa đường, `person #3` đi phía trước đuôi xe buýt. Nền đường hơi lặp lại kết cấu gạch/nhựa.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát, không có vật thể sót nhãn.
- Cần cải thiện kịch bản: Tăng mật độ phương tiện và người đi bộ trong tầm nhìn camera, bổ sung mưa rơi dày hơn và thêm các tình huống che khuất thực tế.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố buổi tối có hàng rào trắng và cây bên phải, xe buýt nằm gần camera, `person #3` đi ngay trước đầu xe buýt. Không thấy xe khác dù có 28 đối tượng trong file JSON; độ mờ do sương (12) và hạt mưa (42) chưa thể hiện rõ trên ảnh.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) đều chính xác, không có đối tượng bị bỏ sót.
- Cần cải thiện kịch bản: Điều chỉnh tham số thời tiết (tăng mưa và độ dày sương mù hoặc thêm hiệu ứng hậu kỳ giọt nước trên kính) và cho người đi bộ xuất hiện sau đầu xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông phía trên bên phải, trời tối, mặt đường ướt nhẹ. Xe buýt nằm chắn ngang vạch dừng, `person #3` đi phía trước thân xe buýt; chỉ có 6 đối tượng được spawn nên ngã tư hoàn toàn vắng xe cộ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) gán nhãn đúng và sát vật thể. Không có nhãn thiếu hay nhiễu.
- Cần cải thiện kịch bản: Thêm xe đang dừng đèn đỏ hoặc rẽ tại ngã tư để tăng tính chân thực, đồng thời đa dạng hóa mẫu người đi bộ và tăng hiệu ứng mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt bằng thép/bê tông buổi tối. Đầu xe buýt đâm sát/xuyên nhẹ vào trụ cầu bê tông bên phải rất vô lý; `person #3` đi phía trước đầu xe buýt. Bối cảnh dưới gầm cầu có độ chi tiết tốt nhưng thiếu xe cộ xung quanh và thiếu mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box sát vật (mask xe buýt cắt đúng mép trụ cầu che). Không sót nhãn.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng cách an toàn với trụ cầu/vỉa hè khi đặt xe buýt và chuyển vị trí người đi bộ ra phía sau xe buýt để tạo ca che khuất.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ dưới cầu vượt buổi tối, có một xe con màu xanh dương (`car #4`) bật đèn pha ở phía sau bên trái xe buýt, tạo cảm giác giao thông thật hơn. Tuy nhiên `person #3` vẫn đi trước đuôi xe buýt và mưa đêm chưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) gán tốt. Riêng `car #2` dưới gầm xe buýt chỉ còn 6×2 px (`vis=0.001`) — nhãn lỗi/siêu nhỏ không thể nhìn bằng mắt thường, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ mọi đối tượng có diện tích dưới ngưỡng (ví dụ `< 400 px²`) hoặc `visibility < 0.15`, đồng thời đặt xe buýt đúng làn hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm chui có trụ bê tông lớn bên trái che mất phần đuôi xe buýt, ánh đèn trần hầm sáng gắt. Bối cảnh hầm chui lặp lại với ảnh 08 nhưng vẫn có mặt đường phản chiếu như trời mưa; xe buýt nằm ngang chắn cả làn đường trong hầm là không hợp lý.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.86`) bám sát đường cắt của trụ bê tông, `person #3` (`vis=1.00`) chuẩn; không có đối tượng nào khác xuất hiện.
- Cần cải thiện kịch bản: Loại bỏ vị trí trong hầm chui khỏi kịch bản S-01 (vì không có mưa ngoài trời và xe buýt không thể quay ngang trong hầm hẹp).

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt cạnh khu nhà gạch đỏ bên phải, mặt đường ẩm bóng nhẹ. Chỉ có 3 đối tượng toàn cảnh; xe buýt nằm ngang gần camera, bánh trước hơi chạm mép vỉa hè phải và `person #3` đi phía trước thân xe.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy tự do trong tầm nhìn, đổi góc đặt xe buýt (ví dụ đỗ song song lề đường thay vì nằm ngang 90°) để người đi bộ bước ra từ sau mũi xe buýt tự nhiên hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm chui, một trụ bê tông khổng lồ nằm ngay chính giữa che mất một phần ba thân xe buýt (`vis=0.66`), và `person #3` đi ngay trước trụ bê tông đó. Bố cục rất thiếu tự nhiên (xe buýt như đang kẹt sau cột giữa hầm), không phù hợp kịch bản đường phố đêm mưa.
- Nhận xét nhãn: Dù bị trụ che cắt đôi, mask và box gộp của `bus #1` (`vis=0.66`) và `person #3` (`vis=1.00`) vẫn đúng theo chuẩn mô phỏng (một box bao toàn bộ phần nhìn thấy).
- Cần cải thiện kịch bản: Chặn spawn kịch bản S-01 bên trong hầm chui có cột giữa đường; chỉ chọn các tuyến đường lộ thiên có vạch kẻ người đi bộ hoặc trạm dừng xe buýt.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Có vạch sang đường cho người đi bộ (crosswalk) ở phía trước — rất hợp lý với kịch bản người băng qua đường, lại có thêm `car #6` ló ra phía trước bên phải xe buýt. Tuy nhiên `person #3` vẫn đi phía trước xe buýt thay vì bị xe buýt che khuất, và mưa đêm vẫn quá nhẹ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.457`) gán tốt. Tuy nhiên `car #2` ở bánh sau xe buýt chỉ là chấm xanh 3×3 px (`vis=0.002`), cần lọc bỏ ngay để tránh làm nhiễu tập train.
- Cần cải thiện kịch bản: Giữ các điểm có crosswalk như cảnh này, nhưng đặt xe buýt lùi hoặc tiến để che một phần người đi bộ đang băng qua, và bật lọc `min_area_px2` + `min_visible`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Phố đêm dưới cầu vượt thép, đường cong có dải phân cách bên trái, xe buýt nằm hơi chéo gần lề phải và `person #3` đi trước thân xe. Bối cảnh khá tối ở phía xa, mặt đường bóng nhẹ nhưng không thấy vệt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. Xuất hiện `car #4` ở rất xa bên trái chỉ có kích thước 9×4 px (`vis=1.00`), quá nhỏ (< 20×20 px) nên cần lọc bỏ theo ngưỡng diện tích tối thiểu.
- Cần cải thiện kịch bản: Áp dụng bộ lọc kích thước tối thiểu cho đối tượng ở xa, tăng độ rõ của mưa đêm và thay đổi trang phục/dáng người đi bộ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cửa hầm/đường hẹp giữa hai bức tường, tường tối bên trái che mất phần đuôi xe buýt (`vis=0.80`), đầu xe buýt sát tường phải. `person #3` đi ngay sát góc tối bên trái phía trước xe buýt; không gian quá chật hẹp và thiếu thực tế cho xe buýt quay ngang.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`) cắt sát tường tối, không sót vật thể nào nhìn thấy.
- Cần cải thiện kịch bản: Giới hạn bề rộng tối thiểu của đoạn đường spawn kịch bản để xe buýt không bị kẹp sát hai bên tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố đêm có tòa nhà hiện đại bên phải và một người đi bộ khác (`person #29`, mặc áo sơ mi kẻ) đứng trên vỉa hè bên phải. Xe buýt vẫn nằm ngang qua vạch vàng kép và `person #3` đi trước đầu xe buýt; mặt đường ướt nhẹ nhưng chưa thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=0.999`) đều có box và mask rất chuẩn, không bị sót người trên vỉa hè.
- Cần cải thiện kịch bản: Cho người đi bộ phụ hoặc người chính xuất hiện từ phía sau xe buýt để tạo ca che khuất thật sự, và tăng hiệu ứng mưa/sương theo đúng thông số S-01.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư buổi tối có trụ đèn giao thông bên phải, mặt đường ẩm bóng. Xe buýt nằm ngang chắn cả ngã tư, đầu xe sát cột đèn; `person #3` đi phía trước thân xe. Đường vắng hoàn toàn các xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán nhãn chính xác, sát biên, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Cho xe buýt đỗ ở một phía đường hoặc đang rẽ vào giao lộ thay vì chắn ngang cứng nhắc, đồng thời tăng số lượng xe cộ và thêm mưa rơi.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường thẳng cạnh tường bê tông bên phải, ánh đèn pha chiếu sáng mặt đường ẩm nhưng không thấy mưa. `person #3` đi phía trước đầu xe buýt; không thấy xe con nào rõ ràng dù `objects.json` có 37 đối tượng.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán tốt. `car #2` dưới gầm đuôi xe buýt chỉ lộ dải mảnh 81×11 px (`vis=0.094`) — quá thấp và không đủ đặc trưng xe con, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn có `visibility < 0.15` trong pipeline xuất nhãn, đưa xe con ra khỏi vùng bị xe buýt che hoàn toàn và tăng hiệu ứng mưa đêm.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Sai mục tiêu che khuất và thiếu đa dạng đối tượng:** Trong cả 30 ảnh, xe buýt luôn là đúng 1 mẫu Mitsubishi Fuso Rosa trắng–xanh đặt nằm ngang chắn đường, và người đi bộ chính (`person #3`) luôn mặc cùng 1 bộ đồ kaki đi ở **phía trước** xe buýt (`visibility ≈ 1.00`) thay vì bị xe buýt che khuất một phần như kịch bản S-01.
  2. **Vị trí spawn xe buýt phi thực tế và xuyên vật thể:** Xe buýt thường xuyên đè lên vỉa hè/thảm cỏ, kẹt ngang trong hầm chui hoặc xuyên qua thân cây (ảnh 02), sát trụ cầu (ảnh 20, 22, 24); đồng thời chiếc xe con đi kèm (`car #2`) hầu như luôn bị che 90–100% sau thân xe buýt, tạo ra các box mảnh dưới gầm xe (`vis = 0.001–0.094`) gây nhiễu dữ liệu huấn luyện.
  3. **Thời tiết và mật độ chưa đạt S-01:** Dù cấu hình yêu cầu mưa 42, mây 66, sương 12 và tối đa 40 xe/20 người, thực tế ảnh chỉ có mặt đường phản chiếu ẩm nhẹ, hầu như không thấy hạt mưa rơi hay sương mù, và phần lớn khung hình chỉ thấy 2–3 đối tượng vì xe/người tự do bị spawn quá xa hoặc khuất sau xe buýt.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) **bị xe buýt che khuất một phần** (`visibility` khoảng 0.25–0.70) khi bước ra từ đầu hoặc đuôi xe buýt đang đỗ song song lề đường.
  - Mưa đêm nặng hạt thực sự có vệt mưa, ánh đèn chói/phản xạ mạnh trên mặt đường ướt hoặc sương mù dày làm giảm tầm nhìn.
  - Bối cảnh giao thông phức tạp kiểu Việt Nam: ngõ hẹp có xe đỗ, giờ tan tầm đông đúc nhiều xe/người đan xen, và đa dạng loại xe buýt, ô tô, trang phục người đi bộ.
- Đề xuất kịch bản cho lần chạy sau:
  - **Đặt xe buýt & người đi bộ:** Cho xe buýt đỗ song song lề đường hoặc hơi chéo ở trạm dừng (tránh hầm chui và kiểm tra collision với cây/cột/vỉa hè), đặt 1–2 người đi bộ với ngoại hình đa dạng bước ra từ phía **sau/trước bị khuất** của xe buýt để tạo ca che khuất tự nhiên.
  - **Thời tiết & ánh sáng:** Tăng `precipitation` lên 75–90, `precipitation_deposits` lên 70–85, `fog_density` lên 30–50, kết hợp thêm hiệu ứng giọt mưa/nhòe nhẹ và nguồn sáng đèn đường/đèn pha chân thực hơn.
  - **Mật độ & lọc nhãn:** Spawn xe/người tự do tập trung trong bán kính 60–80 m quanh camera (đặc biệt ở làn đối diện hoặc phía trước lệch góc xe buýt), và áp dụng hậu xử lý lọc bỏ các box có `visibility < 0.15` hoặc diện tích `< 400 px²` (như `car #2` dưới gầm xe buýt).
