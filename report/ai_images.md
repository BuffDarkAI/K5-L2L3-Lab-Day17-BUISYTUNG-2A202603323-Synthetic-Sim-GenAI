# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion XL Base 1.0 (`stabilityai/stable-diffusion-xl-base-1.0`) với VAE `madebyollin/sdxl-vae-fp16-fix`, chạy bằng thư viện `diffusers` trên Google Colab (GPU T4). Ảnh 1024×576, 30 bước khử nhiễu. Lần 1: CFG 6.5; lần 2: CFG 8.0. Giấy phép model: CreativeML Open RAIL++-M.
  Gán nhãn: dùng auto-label của CVAT (lần 1) và YOLO11x (cho ảnh lần 2) để tạo box nháp, sau đó lọc và sửa lại: bỏ xe máy, xe đạp, box trùng, box quá nhỏ (dưới khoảng 20×20 px); đổi `truck`/`van` thành `car`; đánh `occluded` cho vật bị che. Kết quả: 25 ảnh, 151 box (100 `person`, 31 `car`, 20 `bus`), 57 box `occluded`, lưu ở `ai_images/boxes.xml`.

- Prompt (ghi các prompt đã dùng): đầy đủ 66 prompt kèm seed trong `ai_images/prompts/prompts_lan1.csv` và `ai_images/prompts/prompts_lan2.csv`.
  - Lần 1, mẫu theo nhóm (`{}` là cảnh cụ thể, 8 cảnh mỗi nhóm):
    - G1: `realistic dashcam photo, Vietnamese street, {}, eye level, sharp`, ví dụ `a child stepping out from behind a parked bus, daytime`
    - G2: `realistic dashcam photo, Hanoi street at night, heavy rain, wet road reflections, {}`, ví dụ `a person in a raincoat crossing in front of a bus`
    - G3: `realistic dashcam photo, narrow Vietnamese alley, daytime, {}, sharp`, ví dụ `parked cars on one side, three people walking`
    - G4: `realistic dashcam photo, Vietnamese road, {}`, ví dụ `dense fog, a bus and a car ahead, a person on the roadside`
    - G5: `realistic dashcam photo, Vietnamese city street at rush hour, {}, sharp`, ví dụ `a bus and cars ahead, several pedestrians`
    - Negative: `cartoon, painting, 3d render, aerial view, car interior, deformed people, extra limbs, fused bodies, distorted vehicles, text, watermark, blurry`
  - Lần 2 (sinh bù G1–G4): đưa người và xe lên đầu prompt, bỏ chữ "dashcam" vì hay sinh ra nội thất xe. Mẫu: `{}, photo taken from the middle of the road, eye level, wide shot, full body, Vietnam`, ví dụ `a small child walking out from behind the rear of a parked white bus, side view of the bus`. Negative thêm `steering wheel, dashboard, window frame, empty road`.

- Số ảnh sinh ra: 66 (lần 1: 40, mỗi nhóm 8; lần 2: 26).            Số ảnh giữ lại: 25 (mỗi nhóm 5), loại 41.

  | Nhóm | Giữ |
  |---|---|
  | G1 Trẻ em sau xe buýt | g1_01, g1_04, g1_07, g1_10, g1_13 |
  | G2 Đêm mưa | g2_03, g2_10, g2_11, g2_12, g2_14 |
  | G3 Ngõ hẹp ban ngày | g3_07, g3_09, g3_10, g3_11, g3_14 |
  | G4 Sương mù / ngược sáng | g4_07, g4_10, g4_11, g4_12, g4_14 |
  | G5 Giờ tan tầm | g5_01, g5_03, g5_04, g5_05, g5_08 |

- Lỗi thường gặp ở ảnh AI:
  - Không theo prompt về người: nhiều ảnh lần 1 ra đường trống, không có người băng qua (G2, G3, G4); G1 hiếm khi ra đúng cảnh trẻ "ló ra từ sau xe buýt", thường chỉ là trẻ đứng gần xe buýt.
  - Sai góc nhìn: chữ "dashcam" làm model vẽ nội thất xe, vô lăng, gương chiếu hậu (g4_03, g4_04, g4_08).
  - Người, vật biến dạng: chân và bánh xe đạp méo (g1_11), đầu trẻ to bất thường (g1_14), ô dính vào đầu như cái mũ (g2_13), người lơ lửng, tỉ lệ sai (g4_15).
  - Ra tranh minh họa thay vì ảnh thật (g4_13, g4_16, g5_07); một ảnh ra đen trắng (g4_09).
  - Biển số, biển hiệu là chữ vô nghĩa, có nơi giống chữ Trung; nhà cửa, xe buýt thường giống Thái Lan/Ấn Độ hơn Việt Nam.
  - Ảnh giống ảnh chụp đường phố có bố cục đẹp hơn là camera gắn trên xe; một số có viền hoặc dải trắng/đen (g2_09, g3_09).
  - Không có nhãn sẵn: phải gán tay hoặc auto-label rồi sửa; cảnh đông (G5) có nhiều người ngồi trên xe máy, chồng lấn, mất nhiều công.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: đa dạng hơn nhiều về bối cảnh (ngõ hẹp, phố đông, sương mù, ngược sáng), loại xe buýt, màu sắc, trang phục và số người; có trẻ em, người cầm ô, áo mưa, nón lá, xe máy, những thứ lô CARLA không có. Mưa đêm, mặt đường ướt và phản chiếu trông thật hơn hẳn (lô CARLA gần như không thấy hạt mưa). Ánh sáng và chất liệu gần ảnh thật hơn.
  - Kém: không kiểm soát chính xác được kịch bản (vị trí xe buýt, khoảng cách, góc camera, mức che khuất) và không lặp lại được theo tham số như CARLA; tỉ lệ ảnh hỏng cao (giữ 25/66). Không có nhãn tự động chính xác (box, mask, visibility) như CARLA nên tốn công gán và có thể sai. Ảnh có lỗi giải phẫu và chữ vô nghĩa, có nguy cơ làm mô hình học sai; nhà cửa, đường phố chưa thật sự giống Việt Nam.
