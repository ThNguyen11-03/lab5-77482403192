Smoke test (make sim): PASS: 206/206 phep nhan dung
tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: Phep nhan 13 x 11 (30-220 ns); chu ky CALC dau tien (cnt=0, khoang 40-50 ns), mplier=0x000b (mplier[0]=1) nhung acc van la 0x00000000 (khac voi acc sau=0x0000000d trong make trace) vi b da doi sang du lieu rac.
Vi sao smoke test khong thay: Smoke test giu nguyen a, b sau khi gui cho den khi tinh xong nen b[cnt] van dung; tb_mul16 doi a, b sang du lieu rac khi req_valid=0 theo muc 4 dac ta.
Dong RTL sai va cach sua: Dong 57 rtl/mul16.sv dung if (b[cnt]) acc <= acc + mcand; sai voi muc 6 dac ta. Sua thanh if (mplier[0]) acc <= acc + mcand;
# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim):
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien:
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:
- Vi sao smoke test khong thay:
- Dong RTL sai va cach sua:

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   |PASS                                |                                          |
| 2   |PASS                            |                                          |
| 3   |FAIL                            |                                          |
| 4   |FAIL                            |                                          |
| 5   |PASS                            |                                          |

Smoke test khong bao gio thu: backpressure (resp_ready luon bang 1), gui yeu cau lien tuc khi bo nhan dang ban, va khong doi a, b sau khi gui.

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:
Do phu: ...
