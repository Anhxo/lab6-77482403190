# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyễn Vỹ Thiên Long  MSSV: 77482403190

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: `ERROR: Latch inferred for signal mul16.tong from always_comb process`. Verilator cảnh báo LATCH tại dòng 50.
- Dong RTL sai va cach sua: Dòng 51: bỏ điều kiện `if (mplier[0])`, để `tong = acc + mcand;` luôn được gán trong always_comb; giữ nguyên điều kiện cập nhật acc trong always_ff.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Khi bit mplier[0] = 0, acc không sử dụng tong; testbench kiểm chức năng nên không phát hiện 32 latch thừa. Trước và sau sửa: smoke PASS 206/206; tb_mul16 PASS 308/308. Sau sửa không còn cảnh báo LATCH.
- Sau khi sua - tong so cell (Number of cells): 364 (Yosys 0.33).
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 / 0. Datapath 32+32+16+4=84 bit; FSM khai báo 2 bit (86 FF lý thuyết), Yosys mã hóa one-hot 3 FF (87 FF thực tế: 30 DFFE + 3 DFF + 2 SDFFCE + 52 SDFFE).

## Buoc 3 - Chay flow

- Ten thu muc run:
- Thoi gian chay (phut):
- Flow ket thuc voi dong nao:

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
