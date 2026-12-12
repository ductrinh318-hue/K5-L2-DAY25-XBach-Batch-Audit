# Báo cáo cá nhân · Day 25

- **MSSV:** 2202603105
- **Họ và tên:** Giang Nguyễn Xuân Bách
- **Mã vai:** P1 (Lead — Phụ trách hướng dẫn, kế hoạch `audit_plan.md`, giữ máy chung 6 lô, điều phối)
- **Nhóm / Lớp:** XBach · K5-L2A

## Phần việc đã thực hiện

- Hoàn thành T1 đo mốc đối chiếu trên frame `s04f05` (Day 24) và lập báo cáo [prelabel_report.md](../../ket-qua/prelabel_report.md).
- Lập kế hoạch kiểm định và phân bổ ngân sách 40 lượt soi trong [audit_plan.md](../../ket-qua/audit_plan.md).
- Tham gia hoàn thiện và chạy kiểm tra `src/batch_checks.py` trên cả 6 lô, ghi nhận kết quả và cảnh báo nhầm trong [script_note.md](../../ket-qua/script_note.md).
- Thực hiện T4 Vòng 1 (`lo1, lo2`) và Vòng 2 (`lo6`): mở 7 box trên CVAT (`s01f43`, `s01f56`, `s04f47`), xác nhận lỗi `L-Z` và nhiều lỗi lẻ `E1/E3/E4/E5/E6/E7`, xuất bản sửa `ket-qua/lo6_fixed.json` (**82 box** sau khi xóa 122 box ma `E6`, thêm 12 box sót `E5`, hạ `dz` cho ~30 box), và ghi nhận vào [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv).

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Sửa pre-label tiết kiệm **74,5%** công (2,8 vs 11) trên 10 box đầu và **24,7%** (12,8 vs 17) so với `day24_v1.csv` | Box `Car` gần–trung bình (`pp_score > 0,85`) có kích thước/vị trí sát chuẩn; box `pp_score < 0,60` hoặc sát gốc tọa độ (`p13, p14, p15`) hay bị `E2, E3, E7` | Không mở box thuộc 6 lô ở T1 (giữ `0/40` lượt ngân sách) |
| Lô của tôi ở vòng 1 (`lo1, lo2`) | `lo1` có dấu hiệu `L-Z` ở `Cyclist` và `L-YAW` (`25,7%`); `lo2` có `Car` lệch `median_dx = -0,461 m` và `Cyclist` thấp | `lo1`: `median_base_cyclist = -1,183 m` (`base - ground = +0,209 m`); `lo2`: `table43_ratio_cyclist = 0,533` (`h = 1,476 m`) | Chuyển `P2` mở box kiểm tra thực tế trên CVAT ở Vòng 2 |
| Lô của tôi ở vòng 2 (`lo6`) | Xác nhận lỗi cả lô **`L-Z`** và nhiều lỗi lẻ (`E1, E5, E6, E7`); bản sửa tay `lo6_fixed.json` (**82 box**) chưa hạ `dz` đồng bộ cho toàn lô nên vẫn còn `L-Z` | Trước sửa: `Car` đáy−đất `+0,518 m` (`n=117`), `Cyclist` `+0,555 m` (`n=56`). Mở 7 box (`s01f43 p1/p22/p24/p32`, `s01f56 p16/p35`, `s04f47 p7`) thấy box nổi, ngược hướng, lệch tâm; sửa tay hạ ~30 box (`dz` `-0,59…-0,22 m`), xóa 122 box ma, thêm 12 box | Sau sửa (`82` box): `Car` đáy−đất chỉ giảm xuống `+0,351 m` (`n=53`), `Cyclist` `+0,20 m` (`n=14`); QC gặp `4/8` `E2` nặng → chốt **Rework (`quy trình`)** |
| Lô của tôi ở vòng 3 (`lo5`) | Không có lỗi hình học cả lô (`L-NONE`), giữ prelabel gốc; tuy nhiên vẫn bị lỗi model rải rác ở QC | `Car` đáy−đất `+0,143 m`, trung vị `4,12×1,74×1,50 m`; QC 12/182 box ghi nhận `4/12` `E6` nặng và `2/12` `E1` nặng (`s04f13 p17`, `s04f58 p9`) | Chốt **Rework (`model`)** để lọc box ma và sửa box ngược hướng |
| Một cảnh báo của script mà tôi cho là nhầm | `L-XY` và `L-SIZE` trên `Car` ở các lô bình thường (`lo1, lo2, lo3, lo5, lo6`) | `median_distance_car = 0,877–1,234 m` ở cả 6 lô (do LiDAR chỉ quét 1 mặt xe); `table43_ratio_car = 0,508–0,691` (lỗi chung model, khác hẳn `lo4 = 0,0`) | Ghi vào `script_note.md` và báo cáo lỗi model T5, không sửa cả lô nhầm |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo6 s01f43 p24` (`Car`, `pp_id 888`) và `lo6 s01f43 p22` (`Cyclist`, `pp_id 12`) | Thoạt nhìn có cụm điểm gần box, nhưng kiểm tra kỹ thấy ngược hướng `~174–175°` và đáy box nổi cao hơn mặt đường `~0,58–0,59 m` | Xoay lại hướng và hạ đáy `-0,58` đến `-0,59 m` trong CVAT (và rút kinh nghiệm phải chạy `fix_lot.py` đồng bộ cả lô thay vì sửa tay lẻ) |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Ở `lo6`, việc chọn sửa tay từng box trên CVAT (chỉ hạ `dz` cho ~30 box, giảm `192 → 82 box`) thay vì chạy `fix_lot.py --dz` đồng bộ trên cả lô khiến `batch_report_sau_sua.json` vẫn bật `L-Z` (`+0,351 m`) và QC vẫn gặp `4/8` `E2` nặng, buộc phải giữ **Rework (`quy trình`)** trong [decision.md](../../ket-qua/decision.md) và [diagnosis.json](../../ket-qua/diagnosis.json).

## Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box (lỗi lẻ `E1`–`E8`) chỉ xảy ra rải rác trên từng đối tượng đơn lẻ (ví dụ `lo2 s04f12 p12` là box ma `E6` khoanh nhầm hàng rào tôn xanh, hay `lo6 s04f47 p8` sót xóa), không đại diện cho cả lô. Ngược lại, lỗi cả lô (`L-*`) lặp lại có hệ thống trên đa số box của cả class hoặc cả lô và sửa được bằng một phép biến đổi chung.
   - Ví dụ mã **`L-Z`** ở `lo6`: trước sửa, `batch_report.json` ghi nhận `median_base_car = -1,230 m` (`median_base_ground_car = +0,518 m`, `n=117`) và `median_base_cyclist = -0,890 m` (`median_base_ground_cyclist = +0,555 m`, `n=56`), đều vượt ngưỡng `0,20 m`.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Giữ phép sửa khi chỉ số thống kê cả lô cải thiện về trong ngưỡng và khi mở xác minh thực tế trên **ít nhất 2 box khác** (chưa từng mở ở Vòng 2) đều đạt; hoàn tác hoặc kết luận **Rework** nếu chỉ số vẫn vượt ngưỡng hoặc QC/xác minh còn lỗi hệ thống.
   - Ví dụ trên `lo4` (`fix_lot.py --class Car --scale-l 1.15 --scale-w 1.15 --scale-h 1.15 --keep-base`): tỉ lệ đạt Bảng 4.3 của `Car` tăng từ **`0/135`** (`3,54×1,49×1,27 m`) lên **`61/135`** (`4,07×1,71×1,47 m`, và `134/135` trong ngưỡng nới ±15%), được `P5` xác minh trên 2 box khác (`s04f07 p6`, `s05f09 p1`). Ngược lại, ở `lo6` (`lo6_fixed.json`, 82 box sửa tay CVAT), `median_base_ground_car` chỉ giảm từ **`+0,518 m`** xuống **`+0,351 m`** và QC 8 box vẫn gặp `4/8` `E2` nặng nên không thể Release mà phải chốt **Rework (`quy trình`)**.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Nhóm chọn quyết định **`Hold`** (giữ đến lúc nộp), xem hết cả 7 box này và rút bù từ lô khác cho đủ 60 box QC; đồng thời ghi trường `qc_shortfall` trong `ket-qua/diagnosis.json` (ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`) kèm `root_cause` và giải thích lý do trong `ket-qua/decision.md`.
