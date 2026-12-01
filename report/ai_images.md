# Ảnh sinh bằng AI

- Model / công cụ:
  - **Gemini Image Generation** (`960×540`, 8 ảnh: `g1_01`, `g1_02`, `g2_01`, `g2_02`, `g3_01`, `g4_01`, `g4_02`, `g5_01`) cho các cảnh góc nhìn dashcam Việt Nam độ chi tiết cao.
  - **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, `torch.float16`, `768×432`, chạy trên Google Colab T4 GPU, 15 ảnh giữ lại) để bổ sung đủ 5 nhóm kịch bản.
  - **Gán nhãn:** Tiền gán nhãn bằng `fasterrcnn_resnet50_fpn_v2` kết hợp rà soát, xóa nhiễu (nắp capo xe ego, biển hiệu/ánh đèn nhận nhầm) và bổ sung box thủ công, xuất chuẩn CVAT 1.1 vào `ai_images/boxes.xml` (tổng 203 box: `96 person`, `96 car`, `11 bus`).
- Prompt (ghi các prompt đã dùng):
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ — 5 ảnh `g1_01`..`g1_05`):**
    `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` (kèm biến thể góc rộng qua kính lái, ánh sáng ban ngày/âm u, xe buýt xanh/xanh dương nội đô Việt Nam).
  - **G2 (Đêm mưa, người băng qua đường — 5 ảnh `g2_01`..`g2_05`):**
    `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` (kèm biến thể cần gạt nước kính lái, vệt mưa rơi, người đi bộ mặc áo mưa/che ô qua vạch kẻ đường).
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ — 5 ảnh `g3_01`..`g3_05`):**
    `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - **G4 (Sương mù dày — 4 ảnh `g4_01`..`g4_04`):**
    `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - **G5 (Giờ tan tầm đông đúc — 4 ảnh `g5_01`..`g5_04`):**
    `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: **33** (8 ảnh từ Gemini + 25 ảnh từ Stable Diffusion v1.5) &nbsp;&nbsp; Số ảnh giữ lại: **23** (loại **10** ảnh hỏng: `g1_02`, `g1_04` SD bị biến dạng tay/xe đạp; `g2_01`, `g2_04` SD bị nhòe/ngập nước trừu tượng không rõ vật thể; `g3_02` SD biến dạng không rõ xe/người; `g4_00`, `g4_01`, `g4_04` SD là đường sương mù trống không có `person`/`car`/`bus`; `g5_01`, `g5_03` SD bị trôi góc nhìn từ trên cao và xe dính liền nhau). Phân bổ giữ lại: G1 (5), G2 (5), G3 (5), G4 (4), G5 (4).
- Lỗi thường gặp ở ảnh AI:
  - **Sai lệch văn bản & chi tiết nhỏ:** Biển số xe, chữ trên bảng hiệu cửa hàng Việt Nam và bảng điện tử xe buýt thường bị biến dạng hoặc thành ký tự vô nghĩa (rõ nhất ở Stable Diffusion v1.5).
  - **Biến dạng hình học ở cảnh phức tạp:** Khi mật độ đông (G5) hoặc ngõ hẹp (G3), một số người và xe máy/ô tô bị dính liền khối, méo bánh xe hoặc mất chi tiết gương/đèn; cảnh đêm mưa (G2) dễ bị nhòe chuyển động quá mức.
  - **Trôi góc nhìn & thiếu đối tượng:** Một số ảnh sinh ra chuyển thành góc nhìn cao (drone/cầu vượt) thay vì góc dashcam ngang tầm mắt lái xe, hoặc bỏ sót hoàn toàn đối tượng yêu cầu trong prompt (như đường sương mù trống trơn ở G4).
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA:** Bối cảnh đường phố Việt Nam chân thực hơn hẳn (nhà ống, dây điện, bảng hiệu, xe máy, xe buýt nội đô), ánh sáng/thời tiết tự nhiên (hạt mưa rơi thật, mặt đường phản chiếu đèn neon, sương mù giảm tầm nhìn rõ rệt), và tạo được đúng tình huống che khuất tự nhiên như trẻ em bước ra từ sau/cạnh xe buýt đang đỗ.
  - **Kém CARLA:** Không có nhãn ground-truth tự động (phải tự gán box và kiểm tra thủ công, không có instance/semantic mask hay chỉ số `visibility` chính xác); không kiểm soát được chính xác vị trí, khoảng cách hay tham số camera 3D; và tỷ lệ ảnh hỏng cần lọc bỏ khá cao (~30%).
