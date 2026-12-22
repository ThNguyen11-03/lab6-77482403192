# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Huynh Thi Thao Nguyen  MSSV: 77482303192

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua:
  Yosys phat hien latch duoc suy luan cho tin hieu tong trong khoi always_comb.

- Dong RTL sai va cach sua:
  Tin hieu tong khong duoc gan gia tri trong moi truong hop. Sua bang cach gan tong = acc + mcand trong always_comb, khong dat dieu kien mplier[0] tai day.

- Vi sao smoke test va tb_mul16 van PASS voi ban loi:
  Testbench chi kiem tra chuc nang cua thiet ke. Tin hieu tong chi duoc su dung khi mplier[0] = 1 nen loi latch khong lam sai ket qua mo phong.

- Sau khi sua - tong so cell (Number of cells):
  364

- Sau khi sua - so flip-flop ($ _DFF_...) / so latch ($ _DLATCH_...):
  87 flip-flop / 0 latch.

## Buoc 3 - Chay flow

- Ten thu muc run:
  RUN_2026-12-22_11-42-45

- Thoi gian chay (phut):
  Chua ghi nhan thoi gian chinh xac.

- Flow ket thuc voi dong nao:
  Flow complete. Hoan thanh 78/78 stages.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.2830 |
| Hold worst slack (ns) | 0.1033 |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz): 148.9

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 x 124.655 µm.
- Dien tich die: 14202.57 µm².

- Mo ta ngan:
  + Cell chuẩn được bố trí thành các hàng bên trong vùng die.
  + Đường nguồn VPWR và VGND được phân phối qua mạng lưới nguồn (PDN).
  + Cây clock phân phối tín hiệu clock đến các flip-flop trong thiết kế.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0
- So loi DRC KLayout: 0
- Dong ket luan cua Netgen LVS: Circuits match uniquely.
- So vi pham antenna: 0
