# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: Phep nhan 13 x 11 (30-220 ns); chu ky CALC dau tien (cnt=0, khoang 40-50 ns), mplier=0x000b (mplier[0]=1) nhung acc van la 0x00000000 (khac voi acc sau=0x0000000d trong make trace) vi b da doi sang du lieu rac.
- Vi sao smoke test khong thay: Smoke test giu nguyen gia tri a, b sau khi gui cho den khi tinh xong nen b[cnt] van dung; tb_mul16 doi a, b sang du lieu rac khi req_valid=0 theo muc 4 dac ta.
- Dong RTL sai va cach sua: Dong 57 rtl/mul16.sv dung if (b[cnt]) acc <= acc + mcand; sai voi muc 6 dac ta. Sua thanh if (mplier[0]) acc <= acc + mcand;

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|----------------------------|------------------------------------------|
| 1   | PASS (206/206)             | FAIL (291 loi, A1)                       |
| 2   | PASS (206/206)             | FAIL (348 loi, A2)                       |
| 3   | FAIL (93/206 sai)          | FAIL (459 loi, A3)                       |
| 4   | FAIL (204/206 sai)         | FAIL (307 loi, scoreboard)               |
| 5   | PASS (206/206)             | FAIL (148 loi, A1)                       |

Smoke test khong bao gio thu: backpressure (resp_ready luon bang 1), gui yeu cau lien tuc khi bo nhan dang ban, va khong doi a, b sau khi gui.

## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1
- Tren dang song: thoi diem, tin hieu sai, gia tri: Tai t=1465 ns co state=DONE (resp_valid=1) va resp_ready=0, nhung den t=1475 ns state tu nhay ve IDLE lam resp_valid=0.
- Gia thuyet (dong RTL nao sai, vi sao): Nhanh DONE trong FSM thieu dieu kien if (resp_ready), tu dong chuyen ve IDLE khi chua duoc nhan.
- Xac nhan: Dong 44 rtl_loi/mul16_l1.sv viet "DONE: state_next = IDLE;" thay vi "DONE: if (resp_ready) state_next = IDLE;".

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2
- Tren dang song: thoi diem, tin hieu sai, gia tri: Tai t=205 ns, state=DONE nen resp_valid=1 nhung req_ready van bang 1 (sai voi muc 5 dac ta).
- Gia thuyet: Dong assign req_ready bi gan sai dieu kien nen bang 1 ca khi dang o DONE.
- Xac nhan: Dong 65 rtl_loi/mul16_l2.sv viet "assign req_ready = (state != CALC);" thay vi "(state == IDLE)".

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3
- Tren dang song: thoi diem, tin hieu sai, gia tri: Phep nhan dau tien (35-195 ns), tai t=185 ns cnt=0xE (14), sang t=195 ns state da chuyen tu CALC sang DONE (thieu 1 chu ky so voi 16).
- Gia thuyet: Dieu kien roi CALC trong FSM kiem tra cnt bang W-2 (14) thay vi W-1 (15).
- Xac nhan: Dong 23 rtl_loi/mul16_l3.sv viet "localparam int LAST = W - 2;" thay vi "W - 1".

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: scoreboard
- Tren dang song: thoi diem, tin hieu sai, gia tri: O phep nhan thu 2 (0 x 0), tai canh nap yeu cau (IDLE va req_valid=1), acc khong duoc xoa ve 0 ma giu nguyen 0x0000008f cua phep nhan 1.
- Gia thuyet: Nhanh nap datapath (state == IDLE && req_valid) thieu dong xoa acc <= '0.
- Xac nhan: rtl_loi/mul16_l4.sv bi xoa mat dong "acc <= '0;" trong nhanh if (state == IDLE && req_valid).

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (keo theo scoreboard)
- Tren dang song: thoi diem, tin hieu sai, gia tri: Tai t=3835 ns co state=DONE, resp_valid=1, resp_ready=0, p=0x599f047b; den t=3845 ns van o DONE nhung p (acc) bi xoa thanh 0x00000000.
- Gia thuyet: Datapath van nap/xoa acc khi khong o CALC (khi dang o DONE ma req_valid=1).
- Xac nhan: Dong 51 rtl_loi/mul16_l5.sv viet "if (state != CALC && req_valid) begin" thay vi "if (state == IDLE && req_valid) begin".

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
