# Báo cáo nhóm · Day 25

- **Nhóm / Lớp:** XBach · K5-L2A
- **Phân công:** xem [TEAM.md](../../TEAM.md) (`P1` Giang Nguyễn Xuân Bách, `P2` Hoàng Gia Bảo, `P3` Ngọ Đức Trinh, `P4` Đặng Hoàng Gia, `P5` Nguyễn Mạnh Đức).

## 1. Bảng tổng hợp 6 lô

*(Tổng mẫu QC: `60` box trong bán kính ≤ 50 m với seed `XBach`, mỗi lô `≥ 8` box.)*

| Lô | Chẩn đoán ban đầu | Phép sửa giữ lại (`final_file`) | Kết quả QC (`qc.csv`) | Quyết định | Nguyên nhân gốc |
| --- | --- | --- | --- | --- | --- |
| `lo1` | `L-NONE` (cờ script `L-SIZE`/`L-XY`/`L-YAW` là cảnh báo chung model) | `lo1_fixed.json` (`217` box: xóa 4 box ma `E6` chắc chắn, thêm 1 `Truck` thật `E5`) | 11 box: `7/11` `E6` nặng (`63,6%`) trên bụi cây/tán cây | **Rework** | `model` |
| `lo2` | `L-NONE` (nhãn thủ công, không có `pp_id`) | `lo2_fixed.json` (`144` box: xóa 1 `Truck` sai `s04f12 p12` bằng `fix_lot.py --drop`) | 8 box: `8/8` `OK` (`0,0%` lỗi chính) | **Release** | – |
| `lo3` | `L-NONE` (đáy−đất Car `+0,049 m`, xác nhận V2–V3 không lỗi hình học cả lô) | *(prelabel gốc, `183` box)* | 10 box: `7/10` `E6` nặng (`70,0%`) | **Rework** | `model` |
| `lo4` | `L-SIZE` (Car co ~18%, `0/135` Bảng 4.3, trung vị `3,54×1,49×1,27 m`) | `lo4_fixed.json` (`170` box: `fix_lot.py --class Car --scale-* 1.15 --keep-base`, Car về `4,07×1,71×1,47 m`) | 11 box: 3/3 Car & 2/2 Cyclist thật `OK`, còn `6/11` `E6` nặng (`54,5%`) | **Rework** | `model` |
| `lo5` | `L-NONE` (Car đáy−đất `+0,143 m`, trung vị `4,12×1,74×1,50 m`) | *(prelabel gốc, `182` box)* | 12 box: `4/12` `E6` nặng + `2/12` `E1` nặng (`50,0%`) | **Rework** | `model` |
| `lo6` | `L-Z` (Car đáy−đất `+0,518 m`, Cyclist `+0,555 m`, Ped `+0,873 m`) | `lo6_fixed.json` (`82` box: sửa tay CVAT xóa 122 `E6`, thêm 12 `E5`, hạ `dz` ~30 box; Car còn `+0,351 m`) | 8 box: `4/8` `E2` nặng (`+0,43…+0,81 m`) + `1/8` `E6` (`62,5%`) | **Rework** | `quy trình` |

## 2. Dẫn chứng trong thư mục bài nộp

- Kế hoạch & ngân sách: [audit_plan.md](../../ket-qua/audit_plan.md)
- Script & ghi chú: [batch_checks.py](../../src/batch_checks.py), [batch_report.json](../../ket-qua/batch_report.json), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json), [script_note.md](../../ket-qua/script_note.md)
- Nhật ký mở box & sửa lô: [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv)
- Báo cáo lỗi model & phiếu lỗi: [model_defect_report.md](../../ket-qua/model_defect_report.md) và thư mục `ket-qua/tickets/`
- QC & quyết định: [qc.csv](../../ket-qua/qc.csv), [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json)

## 3. Kết luận sau phản biện và điều nhóm bỏ sót

- **Điểm làm tốt:** Phát hiện đúng `L-SIZE` ở `lo4` (sửa kích thước Car về `134/135` trong ngưỡng nới ±15%), lọc được các cảnh báo nhầm toàn model (`L-XY`, `L-SIZE` Car, `L-YAW` trên `lo1/lo3`), và giữ ngân sách mở box dưới 40 lượt.
- **Điều nhóm bỏ sót:**
  - Ở `lo6`, thay vì chạy `fix_lot.py --dz` đồng bộ cho cả lô, nhóm sửa tay trong CVAT và chỉ hạ `dz` cho ~30 box nên `L-Z` vẫn tồn tại (`+0,351 m`) và QC vẫn gặp `4/8` `E2` nặng, dẫn tới `Rework` (`quy trình`).
  - Các lô `lo1, lo3, lo4, lo5` vẫn còn tỉ lệ box ma `E6` cao (`33,3%–70,0%` trong QC) do chưa có bước lọc tự động các box giả trên bụi cây/xe thu trước khi phát hành.
