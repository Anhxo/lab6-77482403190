# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyễn Vỹ Thiên Long  MSSV: 77482403190

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: `ERROR: Latch inferred for signal mul16.tong from always_comb process`. Verilator cảnh báo LATCH tại dòng 50.
- Dong RTL sai va cach sua: Dòng 51: bỏ điều kiện `if (mplier[0])`, để `tong = acc + mcand;` luôn được gán trong always_comb; giữ nguyên điều kiện cập nhật acc trong always_ff.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Khi bit mplier[0] = 0, acc không sử dụng tong; testbench kiểm chức năng nên không phát hiện 32 latch thừa. Trước và sau sửa: smoke PASS 206/206; tb_mul16 PASS 308/308. Sau sửa không còn cảnh báo LATCH.
- Sau khi sua - tong so cell (Number of cells): 364 (Yosys 0.33).
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 / 0. Datapath 32+32+16+4=84 bit; FSM khai báo 2 bit (86 FF lý thuyết), Yosys mã hóa one-hot 3 FF (87 FF thực tế: 30 DFFE + 3 DFF + 2 SDFFCE + 52 SDFFE).

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-21_15-36-41_20ns
- Thoi gian chay (phut): 1.25 phút.
- Flow ket thuc voi dong nao: Flow complete.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.283 |
| Hold worst slack (ns) | 0.103305 |
| So vi pham setup / hold | 0 / 0 |

- Flip-flop trong netlist SKY130 cuối: 87 (sky130_fd_sc_hd__dfxtp_1: 87).

Thu chu ky ngan (CLOCK_PERIOD = 3 ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | -2.71641 |
| So vi pham setup | 256 |
| Goc PVT xau nhat (setup) | max_ss_100C_1v60 (-2.7164 ns) |


- Run thử: RUN_2026-12-21_15-38-05_short. So với 20 ns, số cell 735 → 840; diện tích cell 5793.0600 → 7100.5600 µm². Clock ngắn gây vi phạm setup (slack âm), công cụ tối ưu để cân bằng tốc độ và diện tích.

- Tan so toi da uoc luong (MHz): 148.88 (1000 / (20 - 13.2830)); ước lượng từ setup slack, không phải Fmax đo thực nghiệm.

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.9350 x 124.6550 µm; diện tích 14202.5674 µm² (DEF DIEAREA). GDS top: mul16; bounding box 113.9350 x 124.6550 µm.
- Mo ta ngan: cell dat o dau, duong nguon, cay clock: DEF có 37 hàng standard cell đặt theo grid, 72 chân được khai báo, các net nguồn đặc biệt VGND, VPWR; netlist cuối chứa 57 cell clkbuf của thư viện SKY130. Kiểm tra top cell GDS bằng KLayout thành công.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0
- So loi DRC KLayout: 0; DRC của bộ định tuyến: 0.
- Dong ket luan cua Netgen LVS: Final result: Circuits match uniquely. (LVS error count = 0).
- So vi pham antenna: 0 net; 0 pin.

- Ảnh layout (KLayout): [layout.png](layout.png).
