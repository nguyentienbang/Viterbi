# Hướng Dẫn Thực Hành Từ Đầu Trên Laptop Mới: RTL → 5 Hard Macro → Layout Top GDSII (`sky130_scl_9T`)

Tài liệu này được thiết kế riêng cho **máy Linux / VMware mới cài xong Cadence và `~/setup_env.sh` (chưa có RTL, chưa có script)**. Bạn làm lần lượt từ Bước 0 đến Bước 5 sẽ:
- Hiểu rõ bản chất từng công đoạn từ **RTL → Xcelium → Genus → Innovus 5 Hard Macro (`M1–M3`) → Ghép Top (`M2–M5`) → GDSII hợp nhất → Đo Power VCD 3 góc `SS/TT/FF`**.
- Thu được **đầy đủ 100% ảnh màn hình hộp thoại GUI, Terminal và Report** để viết trọn vẹn **Chương 4: Thiết kế vật lý** (đủ mọi mục giống báo cáo mẫu + bổ sung phần **5 Hard Macro** ăn điểm vượt trội).
- Toàn bộ lệnh dùng biến động `$HOME`, `$WORK`, `$PDK` — **chạy đúng trên mọi tên user Linux**, không bị lỗi đường dẫn cứng.

---

## Mục lục nhanh
1. [Bước 0 — Chép PDK `sky130_9T` & Kiểm tra môi trường Cadence](#bước-0--chép-pdk-sky130_9t--kiểm-tra-môi-trường-cadence)
2. [Bước 1 — Tạo toàn bộ 11 file RTL + `sky130_9T.map` + Mô phỏng Xcelium](#bước-1--tạo-toàn-bộ-11-file-rtl--sky130_9tmap--mô-phỏng-xcelium)
3. [Bước 2 — Tổng hợp Logic 5 Block bằng Cadence Genus (Mục 4.2 & 4.3)](#bước-2--tổng-hợp-logic-5-block-bằng-cadence-genus-mục-42--43)
4. [Bước 3 — Tạo 5 Hard Macro bằng Innovus Stylus `M1–M3` (Mục 4.4 — phần Hard Macro)](#bước-3--tạo-5-hard-macro-bằng-innovus-stylus-m1m3-mục-44--phần-hard-macro)
5. [Bước 4 — Tích hợp 5 Hard Macro lên `viterbi_top` trên GUI Innovus (Mục 4.5 — đủ 10 bước)](#bước-4--tích-hợp-5-hard-macro-lên-viterbi_top-trên-gui-innovus-mục-45--đủ-10-bước)
6. [Bước 5 — Đo công suất thật toàn chip 3 góc `SS / TT / FF` bằng VCD 202 MHz (Mục 4.6)](#bước-5--đo-công-suất-thật-toàn-chip-3-góc-ss--tt--ff-bằng-vcd-202-mhz-mục-46)
7. [Bảng Checklist đầy đủ ảnh cần chụp cho Chương 4](#bảng-checklist-đầy-đủ-ảnh-cần-chụp-cho-chương-4)

---

## Bước 0 — Chép PDK `sky130_9T` & Kiểm tra môi trường Cadence

### 0.1. Copy thư mục PDK của thầy vào laptop
Copy thư mục PDK `sky130_scl_9T` của thầy (thư mục `OneDrive_1_15-12-2026` có 3 thư mục con `lib/`, `lef/`, `qrc/`) vào đúng đường dẫn **`~/pdk/sky130_9T/`** trên máy Linux laptop.

### 0.2. Nạp môi trường & kiểm tra 3 tool + file PDK
Mở Terminal bash trên laptop và chạy *(mỗi khi mở Terminal mới, nhớ chạy lại 3 dòng `source` / `export` đầu tiên này!)*:

```bash
source ~/setup_env.sh
export PDK="$HOME/pdk/sky130_9T"
export WORK="$HOME/Desktop/viterbi_9T_laptop"

# 1. Kiem tra 3 tool Cadence da san sang chua
which xrun genus innovus

# 2. Kiem tra du cac file PDK bat buoc (khong duoc bao No such file!)
ls -lh \
  "$PDK/lib/sky130_ss_1.62_125_nldm.lib" \
  "$PDK/lib/sky130_tt_1.8_25_nldm.lib" \
  "$PDK/lib/sky130_ff_1.98_0_nldm.lib" \
  "$PDK/lef/sky130_scl_9T.tlef" \
  "$PDK/lef/sky130_scl_9T.lef" \
  "$PDK/lef/sky130_scl_9T_phyCells.lef" \
  "$PDK/qrc/qrcTechFile_RCgen"

# 3. Tao cau truc thu muc lam viec
mkdir -p "$WORK"/{RTL,common,top,sim}
mkdir -p "$WORK"/blocks/{cnt,blk_piso_bmu,blk_acs,re,blk_mp_ou}
```

> **Kiểm tra đạt:** Cả 3 lệnh `xrun`, `genus`, `innovus` đều in ra đường dẫn cài đặt và 7 file PDK phía trên đều tồn tại. Nếu file PDK nằm tên thư mục khác, chỉ cần sửa lại biến `export PDK="..."` cho đúng.

---

## Bước 1 — Tạo toàn bộ 11 file RTL + `sky130_9T.map` + Mô phỏng Xcelium

> **Mẹo nhanh:** Nếu bạn có chép kèm file nén **`viterbi_laptop_starter.tar.gz`** (`~12 KB`) vào `~/Desktop/`, bạn chỉ cần giải nén:
> ```bash
> tar -xzf ~/Desktop/viterbi_laptop_starter.tar.gz -C "$WORK"
> ```
> Còn nếu **chỉ mở duy nhất file `.md` này trên laptop**, hãy copy-paste các khối lệnh bên dưới để tự tạo đủ 11 file RTL + `sky130_9T.map` + `tb_viterbi.v`.

### 1.1. Kiến trúc chia 5 Hard Macro (ghi vào Mục 4.2.1 của báo cáo)

| STT | Hard Macro | Module bên trong | Số FF | Lý do gom khối |
|---:|---|---|---:|---|
| 1 | **`blk_piso_bmu`** | `piso.v` + `bmu.v` | `16` | Thêm `shf_en = piso_load_flag \| acs_en_dec` để chèn Clock Gating `ICGX1` ngắt clock 16 FF khi rảnh; dây `bmu_din` nằm gọn nội bộ. |
| 2 | **`blk_acs`** | `u_acs0..3` (`acs.v`) | `12` | Gom 4 bộ ACS vào 1 macro để 12 dây hồi tiếp Path Metric (`pm0..pm3`) nằm hoàn toàn nội bộ. |
| 3 | **`re`** | `re.v` | `24` | Bộ nhớ thanh ghi Register Exchange 4 trạng thái × 6 bit, ngắt clock bằng `re_en`. |
| 4 | **`blk_mp_ou`** | `mp.v` + `ou.v` | `3` | Tìm trạng thái Metric nhỏ nhất (`mp`) và xuất `output_data[7:0]`, `output_done` (`ou`). |
| 5 | **`cnt`** | `cnt.v` | `5` | Máy trạng thái FSM đếm 8 chu kỳ điều khiển toàn chip. |

### 1.2. Tạo 7 module RTL lõi (`piso.v`, `bmu.v`, `acs.v`, `re.v`, `mp.v`, `ou.v`, `cnt.v`)

```bash
cd "$WORK/RTL"

cat << 'EOF' > piso.v
module piso (
    input  wire        clk,
    input  wire        piso_load_flag,
    input  wire        acs_en_dec,
    input  wire [15:0] input_data,
    output wire [1:0]  bmu_din
);
    reg [15:0] shf_reg;
    wire shf_en = piso_load_flag | acs_en_dec;

    always @(posedge clk) begin
        if (shf_en)
            shf_reg <= piso_load_flag ? input_data : {shf_reg[13:0], 2'b00};
    end

    assign bmu_din = shf_reg[15:14];
endmodule
EOF

cat << 'EOF' > bmu.v
module bmu (
    input  wire [1:0] bmu_din,
    output wire [1:0] acs_bm00,
    output wire [1:0] acs_bm11,
    output wire [1:0] acs_bm10,
    output wire [1:0] acs_bm01
);
    wire b0 = bmu_din[1] ^ bmu_din[0];
    wire bm00_b1 = bmu_din[1] & bmu_din[0];
    wire bm11_b1 = (~bmu_din[1]) & (~bmu_din[0]);
    wire bm10_b1 = (~bmu_din[1]) & bmu_din[0];
    wire bm01_b1 = bmu_din[1] & (~bmu_din[0]);

    assign acs_bm00 = {bm00_b1,  b0};
    assign acs_bm11 = {bm11_b1,  b0};
    assign acs_bm10 = {bm10_b1, ~b0};
    assign acs_bm01 = {bm01_b1, ~b0};
endmodule
EOF

cat << 'EOF' > acs.v
module acs #(
    parameter init_vld = 1
)(
    input  wire clk,
    input  wire acs_en_dec,
    input  wire acs_init_flag,
    input  wire [1:0] bmu_bm_a,
    input  wire [1:0] bmu_bm_b,
    input  wire [2:0] acs_pm_a,
    input  wire [2:0] acs_pm_b,
    output reg  [2:0] acs_mp_pm,
    output wire  re_dec
);
    wire [2:0] sum_a = acs_pm_a + {1'b0, bmu_bm_a};
    wire [2:0] sum_b = acs_pm_b + {1'b0, bmu_bm_b};

    wire [3:0] pm_diff  = {1'b0, acs_pm_a} - {1'b0, acs_pm_b};
    wire pls_flip = bmu_bm_a[1] & pm_diff[2] & pm_diff[1];
    wire sub_flip = bmu_bm_b[1] & ~pm_diff[2] & ~pm_diff[1];
    assign re_dec = ~(pm_diff[3] ^ pls_flip ^ sub_flip);

    wire [2:0] cand_pm = re_dec ? sum_b : sum_a;

    wire [1:0] init_bm = (bmu_bm_a < bmu_bm_b) ? bmu_bm_a : bmu_bm_b;
    wire [2:0] init_pm = init_vld ? {1'b0, bmu_bm_a} : {1'b1, init_bm};

    always @(posedge clk) begin
        if (acs_en_dec) acs_mp_pm <= acs_init_flag ? init_pm : cand_pm;
    end
endmodule
EOF

cat << 'EOF' > re.v
module re (
    input  wire clk,
    input  wire re_en,
    input  wire re_dec0,
    input  wire re_dec1,
    input  wire re_dec2,
    input  wire re_dec3,
    input  wire [1:0] re_best_st,
    output reg [7:0] ou_din
);
    reg [7:2] r_s0, r_s1, r_s2, r_s3;

    always @(posedge clk) begin
        if (re_en) begin
            r_s0[2] <= re_dec0;
            r_s1[2] <= re_dec1;
            r_s2[2] <= re_dec2;
            r_s3[2] <= re_dec3;

            r_s0[7:3] <= re_dec0 ? r_s1[6:2] : r_s0[6:2];
            r_s1[7:3] <= re_dec1 ? r_s3[6:2] : r_s2[6:2];
            r_s2[7:3] <= re_dec2 ? r_s1[6:2] : r_s0[6:2];
            r_s3[7:3] <= re_dec3 ? r_s3[6:2] : r_s2[6:2];
        end
    end

    always @* begin
        case (re_best_st)
            2'd0: ou_din = {r_s0[7:2], 2'b00};
            2'd1: ou_din = {r_s1[7:2], 2'b10};
            2'd2: ou_din = {r_s2[7:2], 2'b01};
            2'd3: ou_din = {r_s3[7:2], 2'b11};
        endcase
    end
endmodule
EOF

cat << 'EOF' > mp.v
module mp (
    input  wire clk,
    input  wire mp_ou_out_flag,
    input  wire [2:0] acs_mp_pm0,
    input  wire [2:0] acs_mp_pm1,
    input  wire [2:0] acs_mp_pm2,
    input  wire [2:0] acs_mp_pm3,
    output reg  [1:0] re_best_st
);
    wire c10 = acs_mp_pm1 < acs_mp_pm0;
    wire c20 = acs_mp_pm2 < acs_mp_pm0;
    wire c30 = acs_mp_pm3 < acs_mp_pm0;
    wire c21 = acs_mp_pm2 < acs_mp_pm1;
    wire c31 = acs_mp_pm3 < acs_mp_pm1;
    wire c32 = acs_mp_pm3 < acs_mp_pm2;

    wire win1   = c10 & ~c21 & ~c31;
    wire win2   = c20 &  c21 & ~c32;
    wire win3   = c30 &  c31 &  c32;
    wire [1:0] sel_st = {win2 | win3, win1 | win3};

    always @(posedge clk) begin
        if (mp_ou_out_flag) re_best_st <= sel_st;
    end
endmodule
EOF

cat << 'EOF' > ou.v
module ou (
    input  wire clk,
    input  wire rstn,
    input  wire mp_ou_out_flag,
    input  wire [7:0] ou_din,
    output wire [7:0] output_data,
    output reg output_done
);
    always @(posedge clk or negedge rstn) begin
        if (!rstn) begin
            output_done <= 1'b0;
        end else begin
            output_done <= mp_ou_out_flag;
        end
    end

    assign output_data = {8{output_done}} & ou_din;
endmodule
EOF

cat << 'EOF' > cnt.v
module cnt (
    input  wire clk,
    input  wire rstn,
    input  wire viterbi_enable,
    output wire piso_load_flag,
    output reg  mp_ou_out_flag,
    output wire re_en,
    output wire acs_en_dec,
    output wire acs_init_flag
);
    reg busy;
    reg [2:0] step_idx;
    wire last_step = (step_idx == 3'd7);
    wire rdy_int = rstn & (~busy | last_step);

    assign piso_load_flag = rdy_int & viterbi_enable;
    assign acs_en_dec = rstn & busy;
    assign re_en = acs_en_dec & (step_idx != 3'd0);
    assign acs_init_flag = acs_en_dec & (step_idx == 3'd0);

    always @(posedge clk or negedge rstn) begin
        if (!rstn) begin
            busy <= 1'b0;
            step_idx <= 3'd0;
            mp_ou_out_flag <= 1'b0;
        end else begin
            mp_ou_out_flag <= busy & last_step;
            if (piso_load_flag) begin
                busy <= 1'b1;
                step_idx <= 3'd0;
            end else if (busy) begin
                step_idx <= step_idx + 3'd1;
                if (last_step) busy <= 1'b0;
            end
        end
    end
endmodule
EOF
```

### 1.3. Tạo 3 Wrapper Hard Macro (`blk_piso_bmu.v`, `blk_acs.v`, `blk_mp_ou.v`) và `viterbi_top.v`

```bash
cd "$WORK/RTL"

cat << 'EOF' > blk_piso_bmu.v
module blk_piso_bmu (
    input  wire        clk,
    input  wire        piso_load_flag,
    input  wire        acs_en_dec,
    input  wire [15:0] input_data,
    output wire [1:0]  acs_bm00, acs_bm11, acs_bm10, acs_bm01
);
    wire [1:0] bmu_din;
    piso u_piso (.clk(clk), .piso_load_flag(piso_load_flag), .acs_en_dec(acs_en_dec), .input_data(input_data), .bmu_din(bmu_din));
    bmu  u_bmu  (.bmu_din(bmu_din), .acs_bm00(acs_bm00), .acs_bm11(acs_bm11), .acs_bm10(acs_bm10), .acs_bm01(acs_bm01));
endmodule
EOF

cat << 'EOF' > blk_acs.v
module blk_acs (
    input  wire       clk,
    input  wire       acs_en_dec,
    input  wire       acs_init_flag,
    input  wire [1:0] acs_bm00, acs_bm11, acs_bm10, acs_bm01,
    output wire [2:0] acs_mp_pm0, acs_mp_pm1, acs_mp_pm2, acs_mp_pm3,
    output wire       re_dec0, re_dec1, re_dec2, re_dec3
);
    wire [2:0] pm0, pm1, pm2, pm3;
    acs #(.init_vld(1)) u_acs0 (.clk(clk), .acs_en_dec(acs_en_dec), .acs_init_flag(acs_init_flag), .bmu_bm_a(acs_bm00), .bmu_bm_b(acs_bm11), .acs_pm_a(pm0), .acs_pm_b(pm1), .acs_mp_pm(pm0), .re_dec(re_dec0));
    acs #(.init_vld(0)) u_acs1 (.clk(clk), .acs_en_dec(acs_en_dec), .acs_init_flag(acs_init_flag), .bmu_bm_a(acs_bm10), .bmu_bm_b(acs_bm01), .acs_pm_a(pm2), .acs_pm_b(pm3), .acs_mp_pm(pm1), .re_dec(re_dec1));
    acs #(.init_vld(1)) u_acs2 (.clk(clk), .acs_en_dec(acs_en_dec), .acs_init_flag(acs_init_flag), .bmu_bm_a(acs_bm11), .bmu_bm_b(acs_bm00), .acs_pm_a(pm0), .acs_pm_b(pm1), .acs_mp_pm(pm2), .re_dec(re_dec2));
    acs #(.init_vld(0)) u_acs3 (.clk(clk), .acs_en_dec(acs_en_dec), .acs_init_flag(acs_init_flag), .bmu_bm_a(acs_bm01), .bmu_bm_b(acs_bm10), .acs_pm_a(pm2), .acs_pm_b(pm3), .acs_mp_pm(pm3), .re_dec(re_dec3));
    assign acs_mp_pm0 = pm0; assign acs_mp_pm1 = pm1; assign acs_mp_pm2 = pm2; assign acs_mp_pm3 = pm3;
endmodule
EOF

cat << 'EOF' > blk_mp_ou.v
module blk_mp_ou (
    input  wire       clk, rstn, mp_ou_out_flag,
    input  wire [2:0] acs_mp_pm0, acs_mp_pm1, acs_mp_pm2, acs_mp_pm3,
    input  wire [7:0] ou_din,
    output wire [1:0] re_best_st,
    output wire [7:0] output_data,
    output wire       output_done
);
    mp u_mp (.clk(clk), .mp_ou_out_flag(mp_ou_out_flag), .acs_mp_pm0(acs_mp_pm0), .acs_mp_pm1(acs_mp_pm1), .acs_mp_pm2(acs_mp_pm2), .acs_mp_pm3(acs_mp_pm3), .re_best_st(re_best_st));
    ou u_ou (.clk(clk), .rstn(rstn), .mp_ou_out_flag(mp_ou_out_flag), .ou_din(ou_din), .output_data(output_data), .output_done(output_done));
endmodule
EOF

cat << 'EOF' > viterbi_top.v
module viterbi_top (
    input  wire        clk,
    input  wire        rstn,
    input  wire        viterbi_enable,
    input  wire [15:0] input_data,
    output wire [7:0]  output_data,
    output wire        output_done
);
    wire piso_load_flag, mp_ou_out_flag, re_en;
    wire acs_en_dec, acs_init_flag;
    wire [1:0] acs_bm00, acs_bm11, acs_bm10, acs_bm01;
    wire [2:0] acs_mp_pm0, acs_mp_pm1, acs_mp_pm2, acs_mp_pm3;
    wire re_dec0, re_dec1, re_dec2, re_dec3;
    wire [1:0] re_best_st;
    wire [7:0] ou_din;

    blk_piso_bmu u_blk_piso_bmu (
        .clk(clk), .piso_load_flag(piso_load_flag), .acs_en_dec(acs_en_dec),
        .input_data(input_data),
        .acs_bm00(acs_bm00), .acs_bm11(acs_bm11), .acs_bm10(acs_bm10), .acs_bm01(acs_bm01)
    );

    blk_acs u_blk_acs (
        .clk(clk), .acs_en_dec(acs_en_dec), .acs_init_flag(acs_init_flag),
        .acs_bm00(acs_bm00), .acs_bm11(acs_bm11), .acs_bm10(acs_bm10), .acs_bm01(acs_bm01),
        .acs_mp_pm0(acs_mp_pm0), .acs_mp_pm1(acs_mp_pm1), .acs_mp_pm2(acs_mp_pm2), .acs_mp_pm3(acs_mp_pm3),
        .re_dec0(re_dec0), .re_dec1(re_dec1), .re_dec2(re_dec2), .re_dec3(re_dec3)
    );

    cnt u_blk_cnt (
        .clk(clk), .rstn(rstn), .viterbi_enable(viterbi_enable),
        .piso_load_flag(piso_load_flag), .mp_ou_out_flag(mp_ou_out_flag),
        .re_en(re_en), .acs_en_dec(acs_en_dec), .acs_init_flag(acs_init_flag)
    );

    re u_blk_re (
        .clk(clk), .re_en(re_en),
        .re_dec0(re_dec0), .re_dec1(re_dec1), .re_dec2(re_dec2), .re_dec3(re_dec3),
        .re_best_st(re_best_st), .ou_din(ou_din)
    );

    blk_mp_ou u_blk_mp_ou (
        .clk(clk), .rstn(rstn), .mp_ou_out_flag(mp_ou_out_flag),
        .acs_mp_pm0(acs_mp_pm0), .acs_mp_pm1(acs_mp_pm1), .acs_mp_pm2(acs_mp_pm2), .acs_mp_pm3(acs_mp_pm3),
        .ou_din(ou_din), .re_best_st(re_best_st),
        .output_data(output_data), .output_done(output_done)
    );
endmodule
EOF
```

### 1.4. Tạo file `sky130_9T.map` (ánh xạ lớp GDSII) & Testbench Xcelium kiểm tra RTL

```bash
cat << 'EOF' > "$WORK/common/sky130_9T.map"
DIEAREA  ALL    235 4
li1      NET    67  20
li1      SPNET  67  20
li1      PIN    67  16
li1      NAME   67  5
mcon     VIA    67  44
met1     NET    68  20
met1     SPNET  68  20
met1     PIN    68  16
met1     NAME   68  5
via      VIA    68  44
met2     NET    69  20
met2     SPNET  69  20
met2     PIN    69  16
met2     NAME   69  5
via2     VIA    69  44
met3     NET    70  20
met3     SPNET  70  20
met3     PIN    70  16
met3     NAME   70  5
via3     VIA    70  44
met4     NET    71  20
met4     SPNET  71  20
met4     PIN    71  16
met4     NAME   71  5
via4     VIA    71  44
met5     NET    72  20
met5     SPNET  72  20
met5     PIN    72  16
met5     NAME   72  5
EOF

cat << 'EOF' > "$WORK/sim/tb_viterbi.v"
`timescale 1ns/1ps
module tb_viterbi;
  reg clk=0, rstn=0, viterbi_enable=0;
  reg [15:0] input_data=0;
  wire [7:0] output_data;
  wire output_done;
  viterbi_top dut(.clk(clk),.rstn(rstn),.viterbi_enable(viterbi_enable),.input_data(input_data),.output_data(output_data),.output_done(output_done));
  always #2.475 clk = ~clk;
  function [15:0] enc; input [7:0] m; integer i; reg s1,s0,u; begin
    s1=0; s0=0; enc=0;
    for(i=7;i>=0;i=i-1) begin u=m[i]; enc[2*i+1]=u^s1^s0; enc[2*i]=u^s0; s0=s1; s1=u; end
  end endfunction
  task run_t; input [7:0] exp; input [15:0] err; reg [15:0] c; begin
    c = enc(exp) ^ err;
    @(negedge clk); input_data=c; viterbi_enable=1;
    @(negedge clk); viterbi_enable=0;
    @(posedge output_done); @(negedge clk);
    if (output_data===exp) $display("[PASS] exp=0x%02h err=0x%04h -> got=0x%02h", exp, err, output_data);
    else                   $display("[FAIL] exp=0x%02h err=0x%04h -> got=0x%02h", exp, err, output_data);
  end endtask
  initial begin
    $dumpfile("viterbi_rtl_202mhz.vcd"); $dumpvars(0, tb_viterbi.dut);
    repeat(4) @(negedge clk); rstn=1;
    run_t(8'h00,16'h0000); run_t(8'hB4,16'h0000); run_t(8'h5A,16'h0000);
    run_t(8'hB4,16'h0100); run_t(8'h5A,16'h0020);
    repeat(6) @(negedge clk); $finish;
  end
endmodule
EOF

# Chay kiem chung RTL bang Xcelium (phai ra du 5/5 [PASS] & sinh file VCD!)
cd "$WORK/sim"
xrun -64bit -access +rwc tb_viterbi.v "$WORK"/RTL/*.v
ls -lh viterbi_rtl_202mhz.vcd
```

---

## Bước 2 — Tổng hợp Logic 5 Block bằng Cadence Genus *(Mục 4.2 & 4.3 báo cáo)*

### Hiểu bản chất
- **Đầu vào:** 11 file RTL + thư viện góc chậm nhất `sky130_ss_1.62_125_nldm.lib` (`1.62V, 125°C`) + ràng buộc thời gian `T = 4.95 ns` (`202 MHz`, `uncertainty = 0.10 ns`).
- **Tối ưu công suất:** Bật `lp_insert_clock_gating true` và mở khóa cell `*ICGX*` để Genus tự động chèn cổng ngắt clock `ICGX1` vào các cụm thanh ghi (`blk_acs`, `blk_piso_bmu`, `re`, `cnt`).
- **3 lệnh cốt lõi của Genus:**
  1. `syn_generic`: dịch RTL thành cổng logic chung (chưa phụ thuộc thư viện).
  2. `syn_map`: ánh xạ cổng logic chung thành cell vật lý thật trong `sky130_scl_9T`.
  3. `syn_opt`: tối ưu timing, công suất và diện tích.
- **Đầu ra mỗi khối:** `synth_out/<blk>_netlist.v`, `synth_out/<blk>.sdc` và 4 báo cáo trong `reports/` (`synth_timing.rpt`, `synth_power.rpt`, `synth_area.rpt`, `synth_qor.rpt`).

### 2.1. Tạo script tổng hợp Genus (`run_synth_1blk.tcl`)

```bash
cat << 'EOF' > "$WORK/common/run_synth_1blk.tcl"
set BLK  $env(BLK_NAME)
set HDLS $env(BLK_HDLS)
set WORK $env(WORK)
set PDK  $env(PDK)
file mkdir synth_out reports

set_db init_lib_search_path "$PDK/lib"
set_db init_hdl_search_path "$WORK/RTL"
read_libs sky130_ss_1.62_125_nldm.lib

# Cam Scan FF & Delay; mo khoa ICGX de chen Clock Gating
foreach p {*SDFF* *DLY*} { catch { set_db [get_db lib_cells $p] .avoid true } }
foreach lc [get_db lib_cells *ICGX*] {
  catch { set_db $lc .avoid false }
  catch { set_db $lc .preserve false }
}
set_db lp_insert_clock_gating true
catch { set_db design_power_effort high }
catch { set_db opt_leakage_to_dynamic_ratio 0.0 }

read_hdl $HDLS
elaborate $BLK

create_clock -name clk -period 4.95 -waveform {0 2.475} [get_ports clk]
set C [get_clocks clk]
set_clock_transition -rise 0.1 $C
set_clock_transition -fall 0.1 $C
set_clock_uncertainty 0.1 $C
set_load 0.015 [all_outputs]

if {$BLK eq "blk_piso_bmu"} {
  set_input_delay  -max 0.5 -clock $C [get_ports input_data*]
  set_input_delay  -max 2.3 -clock $C [get_ports {piso_load_flag acs_en_dec}]
  set_output_delay -max 3.2 -clock $C [get_ports acs_bm*]
} elseif {$BLK eq "blk_acs"} {
  set_input_delay  -max 1.6 -clock $C [get_ports acs_bm*]
  set_input_delay  -max 2.0 -clock $C [get_ports {acs_en_dec acs_init_flag}]
  set_output_delay -max 2.5 -clock $C [get_ports acs_mp_pm*]
  set_output_delay -max 1.8 -clock $C [get_ports re_dec*]
} elseif {$BLK eq "re"} {
  set_input_delay  -max 3.2 -clock $C [get_ports re_dec*]
  set_input_delay  -max 2.0 -clock $C [get_ports re_en]
  set_input_delay  -max 1.7 -clock $C [get_ports re_best_st*]
  set_output_delay -max 2.0 -clock $C [get_ports ou_din*]
  set_load 0.025 [get_ports ou_din*]
} elseif {$BLK eq "blk_mp_ou"} {
  set_input_delay  -max 0.5 -clock $C [get_ports rstn]
  set_input_delay  -max 1.5 -clock $C [get_ports {acs_mp_pm* mp_ou_out_flag}]
  set_input_delay  -max 3.5 -clock $C [get_ports ou_din*]
  set_output_delay -max 3.5 -clock $C [get_ports re_best_st*]
  set_load 0.025 [get_ports re_best_st*]
  set_output_delay -max 0.6 -clock $C [get_ports {output_data* output_done}]
} elseif {$BLK eq "cnt"} {
  set_input_delay  -max 0.5 -clock $C [get_ports {rstn viterbi_enable}]
  set_output_delay -max 2.6 -clock $C [all_outputs]
}

set_db syn_generic_effort high
set_db syn_map_effort     high
set_db syn_opt_effort     high
syn_generic
syn_map
syn_opt

report_timing > reports/synth_timing.rpt
report_power  > reports/synth_power.rpt
report_area   > reports/synth_area.rpt
report_qor    > reports/synth_qor.rpt
write_hdl     > synth_out/${BLK}_netlist.v
write_sdc     > synth_out/${BLK}.sdc
puts "=== SYNTH $BLK DONE ==="
exit
EOF
```

### 2.2. Chạy tổng hợp cả 5 khối (~2–3 phút) & xem kết quả

```bash
run_syn() {
  echo ">>> SYNTHESIZING $1 <<<"
  cd "$WORK/blocks/$1"
  BLK_NAME="$1" BLK_HDLS="$2" genus -no_gui -batch -files "$WORK/common/run_synth_1blk.tcl" </dev/null
}
run_syn cnt          "cnt.v"
run_syn blk_piso_bmu "piso.v bmu.v blk_piso_bmu.v"
run_syn blk_acs      "acs.v blk_acs.v"
run_syn re           "re.v"
run_syn blk_mp_ou    "mp.v ou.v blk_mp_ou.v"

# Kiem tra so luong cell Clock Gating ICGX da duoc chen vao 5 netlist
grep -c "ICGX" "$WORK"/blocks/*/synth_out/*_netlist.v
```

> 📸 **Chụp ảnh cho Mục 4.2 & 4.3:**
> - **Hình 4.1:** Chụp file `blocks/blk_acs/synth_out/blk_acs.sdc` (hoặc `top_constrain.sdc`).
> - **Hình 4.2:** Chụp file `common/run_synth_1blk.tcl`.
> - **Hình 4.3:** Chụp cửa sổ Terminal khi chạy Genus.
> - **Hình 4.4, 4.5, 4.6:** Mở và chụp `blocks/blk_acs/reports/synth_timing.rpt`, `synth_power.rpt`, `synth_area.rpt` *(kèm bảng tổng hợp số liệu cả 5 khối)*.

---

## Bước 3 — Tạo 5 Hard Macro bằng Innovus Stylus (`M1–M3`) *(Mục 4.4 — phần Hard Macro!)*

### Hiểu bản chất phân tầng kim loại (cực quan trọng khi bảo vệ!)
- Bên trong 5 Hard Macro: **khóa cứng chỉ dùng `met1`, `met2`, `met3`** (`design_top_routing_layer 3` + `route_design_top_routing_layer 3` + xuất LEF với `-top_layer met3`).
- Nhờ vậy toàn bộ tầng **`met4` và `met5` phía trên nóc 5 Macro trống hoàn toàn** → khi ghép lên Top ở Bước 4 sẽ không bị chập/tắc dây!

### 3.1. Thực hành BẰNG TAY trên GUI cho khối đầu tiên **`cnt`** (nhỏ nhất, chạy cực nhanh ~3–5 phút)

Chạy trên Terminal để tạo `mmmc_blk.view` và mở GUI Innovus:

```bash
cd "$WORK/blocks/cnt"
mkdir -p pnr_out reports

cat << EOF > mmmc_blk.view
create_library_set -name max_timing -timing {$PDK/lib/sky130_ss_1.62_125_nldm.lib}
create_library_set -name min_timing -timing {$PDK/lib/sky130_ff_1.98_0_nldm.lib}
create_timing_condition -name tc_wc -library_sets max_timing
create_timing_condition -name tc_bc -library_sets min_timing
create_rc_corner -name rccorners -pre_route_res 1 -pre_route_cap 1 -post_route_res 1 -post_route_cap 1 -post_route_cross_cap 1 -pre_route_clock_res 0 -pre_route_clock_cap 0 -qrc_tech $PDK/qrc/qrcTechFile_RCgen
create_delay_corner -name max_delay -timing_condition {tc_wc} -rc_corner rccorners
create_delay_corner -name min_delay -timing_condition {tc_bc} -rc_corner rccorners
create_constraint_mode -name sdc_cons -sdc_files {synth_out/cnt.sdc}
create_analysis_view -name wc -constraint_mode sdc_cons -delay_corner max_delay
create_analysis_view -name bc -constraint_mode sdc_cons -delay_corner min_delay
set_analysis_view -setup wc -hold bc
EOF

innovus -stylus
```

Khi cửa sổ **GUI Innovus** mở lên, làm lần lượt đúng **11 bước** sau *(nhấn phím **`F`** trên màn hình layout sau mỗi bước để phóng vừa khung hình)*:

1. **Import Design** — Menu `File → Import Design`:
   - **Verilog:** chọn `synth_out/cnt_netlist.v`, Top Cell: `cnt`.
   - **LEF Files** *(chọn đủ 3 file theo đúng thứ tự trong `$PDK/lef/`)*:
     1. `sky130_scl_9T.tlef` *(luật công nghệ — luôn chọn đầu tiên!)*
     2. `sky130_scl_9T.lef` *(hình học standard cell)*
     3. `sky130_scl_9T_phyCells.lef` *(cell vật lý `FILL*`, `ANTENNA`)*
   - **Power Nets:** `VDD` | **Ground Nets:** `VSS`.
   - **MMMC View Definition File:** chọn `mmmc_blk.view` → bấm **OK**.

2. **Khóa nút công nghệ 130 nm & khóa trần đi dây `met3`** — gõ ở Terminal `@innovus>`:
   ```tcl
   set_multi_cpu_usage -local_cpu 4
   set_db design_process_node 130
   catch { set_db design_power_effort high }
   catch { set_db opt_leakage_to_dynamic_ratio 0.0 }
   foreach p {*SDFF* *DLY*} { catch { set_db [get_db base_cells $p] .dont_use true } }
   catch { set_db [get_db base_cells *ICG*] .dont_use false }
   set_db design_top_routing_layer 3
   set_db route_design_top_routing_layer 3
   ```

3. **Floorplanning cho Macro `cnt`** — Menu `Floorplan → Specify Floorplan`:
   - Chọn `Core Size by Aspect Ratio`: `Ratio (H/W) = 1.0`, `Core Utilization = 0.86`.
   - `Core Margins by: Core to Die Boundary`: điền **`0`** cho cả 4 cạnh *(Macro con không cần lề ngoài để ghép sát lên Top tiết kiệm diện tích)* → bấm **OK**.

4. **Lưới nguồn nội bộ (`met2` dọc + `met3` ngang + `SRoute`)**:
   - Gõ ở `@innovus>` để nối chân nguồn logic:
     ```tcl
     connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
     connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
     connect_global_net VDD -type tiehi
     connect_global_net VSS -type tielo
     ```
   - Menu `Power → Power Planning → Add Stripes`:
     - Lần 1: Net `VDD VSS`, Layer **`met2`**, Direction **Vertical**, Width `0.4`, Spacing `0.4`, Number of sets `2`, Start `2.0`, Stop `2.0` → bấm **Apply**.
     - Lần 2: Net `VDD VSS`, Layer **`met3`**, Direction **Horizontal**, Width `0.5`, Spacing `0.5`, Number of sets `2`, Start `2.0`, Stop `2.0` → bấm **OK**.
   - Menu `Route → Special Route`:
     - Net `VDD VSS`, tích **`Follow Pins`** *(bỏ các ô khác)*, Top Layer **`met3`**, Bottom Layer **`met1`**, Allow Layer Change = ON, Allow Jogging = ON → bấm **OK**.

5. **Đặt chân IO cho Macro & kiểm tra** — gõ ở `@innovus>`:
   ```tcl
   assign_io_pins
   check_pin_assignment
   ```

6. **Placement (đặt 27 standard cell vào hàng `CoreSite`)** — gõ ở `@innovus>`:
   ```tcl
   place_opt_design
   ```

7. **Clock Tree Synthesis (CTS)** — gõ ở `@innovus>`:
   ```tcl
   set_db cts_buffer_cells   {CLKBUFX2 CLKBUFX4}
   set_db cts_inverter_cells {CLKINVX1 CLKINVX2 CLKINVX4}
   create_clock_tree_spec
   clock_opt_design
   ```

8. **Detail Route** — Menu `Route → NanoRoute → Route`:
   - Tích `Global Route`, `Detail Route`, `Timing Driven`, bỏ tích `SI Driven` → bấm **OK**.
   - Xong gõ phân tích Timing:
     ```tcl
     set_db timing_analysis_type ocv
     time_design -post_route
     time_design -post_route -hold
     ```

9. **Add Filler** — Menu `Place → Physical Cell → Add Filler`:
   - Chọn `FILL64`, `FILL32`, `FILL16`, `FILL4`, `FILL2`, `FILL1` → bấm **OK**.
   - Nối nguồn lại cho filler & dọn dây:
     ```tcl
     connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
     connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
     route_eco
     ```

10. **Kiểm tra vật lý & xuất báo cáo Macro `cnt`**:
    ```tcl
    check_drc          -out_file reports/drc.rpt
    check_connectivity -out_file reports/connectivity.rpt
    check_antenna      -out_file reports/antenna.rpt
    report_timing > reports/timing.rpt
    report_area   > reports/area.rpt
    report_power  > reports/power.rpt
    ```
    > 📸 **Chụp ảnh giao diện GUI bên trong Hard Macro `cnt` hoàn chỉnh** để đưa vào Mục 4.4!

11. **ĐÓNG GÓI HARD MACRO (xuất đủ 4 định dạng `.lef`, `_wc/_bc.lib`, `_pnr.v`, `.gds`)**:
    ```tcl
    # 1) Xuat LEF hop den (giu chan nguon met2/met3, khoa top_layer met3 de mo trong met4/met5!)
    write_lef_abstract -5.7 -stripe_pins -pg_pin_layers {met2 met3} -top_layer met3 pnr_out/cnt.lef

    # 2) Xuat thu vien timing .lib cho 2 goc wc va bc (bat ca 2 view truoc de tranh loi TAMODEL-314)
    set_analysis_view -setup {wc bc} -hold {wc bc}
    write_timing_model -view wc pnr_out/cnt_wc.lib
    write_timing_model -view bc pnr_out/cnt_bc.lib
    set_analysis_view -setup {wc} -hold {bc}

    # 3) Xuat netlist sau P&R & GDSII cua rieng Macro cnt
    write_netlist pnr_out/cnt_pnr.v
    write_stream pnr_out/cnt.gds -map_file "$env(WORK)/common/sky130_9T.map" -units 1000 -mode all
    write_db pnr_out/cnt_final.db
    exit
    ```
    > 📸 **Chụp danh sách file trong `blocks/cnt/pnr_out/` và 25 dòng đầu của `cnt.lef`** để minh chứng đã đóng gói Hard Macro thành công!

### 3.2. Chạy tự động 4 Hard Macro còn lại (`blk_piso_bmu`, `blk_acs`, `re`, `blk_mp_ou`)

Sau khi đã làm tay và hiểu trọn 11 bước ở `cnt`, tạo script tổng quát (dùng `$env(PDK)` và `$env(WORK)` nên chạy đúng trên mọi laptop) rồi chạy 4 khối còn lại:

```bash
cat << 'EOF' > "$WORK/common/run_block_9T_innovus.tcl"
set BLK  $env(BLK_NAME)
set PDK  $env(PDK)
set WORK $env(WORK)
file mkdir pnr_out reports

set fp [open "mmmc_blk.view" w]
puts $fp "create_library_set -name max_timing -timing [list $PDK/lib/sky130_ss_1.62_125_nldm.lib]"
puts $fp "create_library_set -name min_timing -timing [list $PDK/lib/sky130_ff_1.98_0_nldm.lib]"
puts $fp "create_timing_condition -name tc_wc -library_sets max_timing"
puts $fp "create_timing_condition -name tc_bc -library_sets min_timing"
puts $fp "create_rc_corner -name rccorners -pre_route_res 1 -pre_route_cap 1 -post_route_res 1 -post_route_cap 1 -post_route_cross_cap 1 -pre_route_clock_res 0 -pre_route_clock_cap 0 -qrc_tech $PDK/qrc/qrcTechFile_RCgen"
puts $fp "create_delay_corner -name max_delay -timing_condition {tc_wc} -rc_corner rccorners"
puts $fp "create_delay_corner -name min_delay -timing_condition {tc_bc} -rc_corner rccorners"
puts $fp "create_constraint_mode -name sdc_cons -sdc_files [list synth_out/${BLK}.sdc]"
puts $fp "create_analysis_view -name wc -constraint_mode sdc_cons -delay_corner max_delay"
puts $fp "create_analysis_view -name bc -constraint_mode sdc_cons -delay_corner min_delay"
puts $fp "set_analysis_view -setup wc -hold bc"
close $fp

set_multi_cpu_usage -local_cpu 4
set_db init_power_nets  {VDD}
set_db init_ground_nets {VSS}
read_mmmc mmmc_blk.view
read_physical -lef [list "$PDK/lef/sky130_scl_9T.tlef" "$PDK/lef/sky130_scl_9T.lef" "$PDK/lef/sky130_scl_9T_phyCells.lef"]
read_netlist synth_out/${BLK}_netlist.v -top $BLK
init_design

set_db design_process_node 130
catch { set_db design_power_effort high }
catch { set_db opt_leakage_to_dynamic_ratio 0.0 }
foreach p {*SDFF* *DLY*} { catch { set_db [get_db base_cells $p] .dont_use true } }
catch { set_db [get_db base_cells *ICG*] .dont_use false }
set_db design_top_routing_layer 3
set_db route_design_top_routing_layer 3

create_floorplan -site CoreSite -core_density_size 1.0 0.86 0.0 0.0 0.0 0.0
connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
connect_global_net VDD -type tiehi
connect_global_net VSS -type tielo
add_stripes -nets {VDD VSS} -layer met2 -direction vertical   -width 0.4 -spacing 0.4 -number_of_sets 2 -start_from left   -start_offset 2.0 -stop_offset 2.0
add_stripes -nets {VDD VSS} -layer met3 -direction horizontal -width 0.5 -spacing 0.5 -number_of_sets 2 -start_from bottom -start_offset 2.0 -stop_offset 2.0
route_special -connect {core_pin} -nets {VDD VSS} -layer_change_range {met1 met3} -allow_layer_change 1 -allow_jogging 1
assign_io_pins

place_opt_design
set_db cts_buffer_cells   {CLKBUFX2 CLKBUFX4}
set_db cts_inverter_cells {CLKINVX1 CLKINVX2 CLKINVX4}
create_clock_tree_spec
clock_opt_design
set_db route_design_with_timing_driven true
set_db route_design_with_si_driven false
set_db route_detail_end_iteration 35
route_design
set_db timing_analysis_type ocv
time_design -post_route
time_design -post_route -hold

set_db add_fillers_with_drc false
set_db add_fillers_cells {FILL64 FILL32 FILL16 FILL4 FILL2 FILL1}
add_fillers
connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
route_eco

check_drc          -out_file reports/drc.rpt
check_connectivity -out_file reports/connectivity.rpt
check_antenna      -out_file reports/antenna.rpt
report_timing > reports/timing.rpt
report_area   > reports/area.rpt
report_power  > reports/power.rpt

write_lef_abstract -5.7 -stripe_pins -pg_pin_layers {met2 met3} -top_layer met3 pnr_out/${BLK}.lef
set_analysis_view -setup {wc bc} -hold {wc bc}
write_timing_model -view wc pnr_out/${BLK}_wc.lib
write_timing_model -view bc pnr_out/${BLK}_bc.lib
set_analysis_view -setup {wc} -hold {bc}
write_netlist pnr_out/${BLK}_pnr.v
write_stream pnr_out/${BLK}.gds -map_file "$WORK/common/sky130_9T.map" -units 1000 -mode all
puts "=== 9T HARD MACRO $BLK READY ==="
exit
EOF

for b in blk_piso_bmu blk_acs re blk_mp_ou; do
  echo ">>> BUILDING HARD MACRO: $b <<<"
  cd "$WORK/blocks/$b"
  BLK_NAME="$b" DISPLAY= innovus -stylus -no_gui -files "$WORK/common/run_block_9T_innovus.tcl" </dev/null
done

# Xem kich thuoc thuc te cua ca 5 Hard Macro (ghi vao bang Muc 4.4.3!)
grep -H "SIZE " "$WORK"/blocks/*/pnr_out/*.lef
```

---

## Bước 4 — Tích hợp 5 Hard Macro lên `viterbi_top` trên GUI Innovus *(Mục 4.5 — đủ 10 bước & bộ ảnh chuẩn!)*

### 4.1. Tạo `top_constrain.sdc` & `mmmc_top.view`, rồi mở GUI Innovus

```bash
cd "$WORK/top"
mkdir -p outputs reports

cat << 'EOF' > top_constrain.sdc
create_clock -name clk -period 4.95 -waveform {0 2.475} [get_ports clk]
set_clock_transition -rise 0.1 [get_clocks clk]
set_clock_transition -fall 0.1 [get_clocks clk]
set_clock_uncertainty 0.1 [get_clocks clk]
set_input_delay  -max 0.5 -clock [get_clocks clk] [remove_from_collection [all_inputs] [get_ports clk]]
set_output_delay -max 0.5 -clock [get_clocks clk] [all_outputs]
set_load 0.015 [all_outputs]
EOF

cat << EOF > mmmc_top.view
create_library_set -name max_timing -timing { $PDK/lib/sky130_ss_1.62_125_nldm.lib $WORK/blocks/blk_piso_bmu/pnr_out/blk_piso_bmu_wc.lib $WORK/blocks/blk_acs/pnr_out/blk_acs_wc.lib $WORK/blocks/cnt/pnr_out/cnt_wc.lib $WORK/blocks/re/pnr_out/re_wc.lib $WORK/blocks/blk_mp_ou/pnr_out/blk_mp_ou_wc.lib }
create_library_set -name min_timing -timing { $PDK/lib/sky130_ff_1.98_0_nldm.lib $WORK/blocks/blk_piso_bmu/pnr_out/blk_piso_bmu_bc.lib $WORK/blocks/blk_acs/pnr_out/blk_acs_bc.lib $WORK/blocks/cnt/pnr_out/cnt_bc.lib $WORK/blocks/re/pnr_out/re_bc.lib $WORK/blocks/blk_mp_ou/pnr_out/blk_mp_ou_bc.lib }
create_timing_condition -name tc_wc -library_sets max_timing
create_timing_condition -name tc_bc -library_sets min_timing
create_rc_corner -name rccorners -pre_route_res 1 -pre_route_cap 1 -post_route_res 1 -post_route_cap 1 -post_route_cross_cap 1 -pre_route_clock_res 0 -pre_route_clock_cap 0 -qrc_tech $PDK/qrc/qrcTechFile_RCgen
create_delay_corner -name max_delay -timing_condition {tc_wc} -rc_corner rccorners
create_delay_corner -name min_delay -timing_condition {tc_bc} -rc_corner rccorners
create_constraint_mode -name sdc_cons -sdc_files {top_constrain.sdc}
create_analysis_view -name wc -constraint_mode sdc_cons -delay_corner max_delay
create_analysis_view -name bc -constraint_mode sdc_cons -delay_corner min_delay
set_analysis_view -setup wc -hold bc
EOF

innovus -stylus
```
> 📸 **Chụp:** file `mmmc_top.view` (`Hình 4.7`), Terminal mở `innovus -stylus` (`Hình 4.8`), giao diện GUI trống (`Hình 4.9`).

### 4.2. Thực hiện 10 bước trên GUI Innovus cấp Top (vừa làm vừa chụp ảnh!)

1. **Import Design** — Menu `File → Import Design` *(📸 chụp hộp thoại → `Hình 4.10`)*:
   - **Verilog:** `$WORK/RTL/viterbi_top.v`, Top Cell: `viterbi_top`.
   - **LEF Files** *(chọn đủ **8 file** — 3 file PDK trước, 5 file `.lef` Hard Macro sau)*:
     - `$PDK/lef/sky130_scl_9T.tlef`, `sky130_scl_9T.lef`, `sky130_scl_9T_phyCells.lef`
     - `$WORK/blocks/blk_piso_bmu/pnr_out/blk_piso_bmu.lef`
     - `$WORK/blocks/blk_acs/pnr_out/blk_acs.lef`
     - `$WORK/blocks/cnt/pnr_out/cnt.lef`
     - `$WORK/blocks/re/pnr_out/re.lef`
     - `$WORK/blocks/blk_mp_ou/pnr_out/blk_mp_ou.lef`
   - **Power/Ground:** `VDD` / `VSS` | **MMMC:** `mmmc_top.view` → bấm **OK** *(📸 chụp kết quả có 5 khối Hard Macro hộp đen → `Hình 4.11`)*.
   - Gõ nhanh cài đặt ở `@innovus>`:
     ```tcl
     set_multi_cpu_usage -local_cpu 4
     set_db design_process_node 130
     catch { set_db design_power_effort none }
     foreach p {*SDFF* *DLY* BUFX8 BUFX16 INVX8 INVX16} { catch { set_db [get_db base_cells $p] .dont_use true } }
     set_db design_bottom_routing_layer 2
     set_db route_design_bottom_routing_layer 2
     ```

2. **Floorplanning + Đặt cố định 5 Hard Macro + Placement Halo**:
   - Menu `Floorplan → Specify Floorplan` *(📸 chụp hộp thoại → `Hình 4.12`)*:
     - Chọn **Die Size by Dimension**: `Width = 96.14`, `Height = 72.68`.
     - `Core Margins by: Core to Die Boundary`: điền **`2.30`** cho cả 4 cạnh → bấm **OK**.
     *(Lưu ý: `96.14 × 72.68 = 6,987.45 µm² ≤ 7,000 µm²`!)*
   - Gõ lệnh đặt cố định 5 Hard Macro & tạo Halo bảo vệ ở `@innovus>`:
     ```tcl
     place_inst u_blk_acs      {2.30  2.30}  R0 -fixed
     place_inst u_blk_re       {51.98 2.30}  R0 -fixed
     place_inst u_blk_cnt      {2.30  49.68} R0 -fixed
     place_inst u_blk_mp_ou    {25.76 45.54} R0 -fixed
     place_inst u_blk_piso_bmu {57.50 41.40} R0 -fixed
     create_place_halo -all_blocks -halo_deltas {0.46 0.46 0.46 0.0}
     ```
     *(Nhấn **`F`** → 📸 chụp kết quả Floorplan thấy 5 Hard Macro xếp gọn trong Die → `Hình 4.13`! Lưu ý: nếu kích thước 5 `.lef` trên máy mới hơi chênh 1–2 µm và bị chồng nhẹ, bạn chỉnh tọa độ `x`/`y` lên bội số `0.46` / `4.14` sao cho 5 hộp không đè nhau.)*

3. **Đặt chân IO & kiểm tra (`Pin Assignment`)**:
   ```tcl
   assign_io_pins
   check_pin_assignment
   ```
   *(📸 Chụp GUI có các tam giác vàng ở biên Die → `Hình 4.14`, và chụp bảng `checkPinAssignment Summary` `0 illegal` ở Terminal → `Hình 4.15`.)*

4. **Thiết kế lưới nguồn cấp Top (`Add Stripes met4/met5` + `connect_global_net` + `SRoute`)**:
   - Nối nguồn logic *(📸 chụp Terminal → `Hình 4.20`)*:
     ```tcl
     connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
     connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
     connect_global_net VDD -type tiehi
     connect_global_net VSS -type tielo
     ```
   - Menu `Power → Power Planning → Add Stripes` *(📸 chụp hộp thoại → `Hình 4.18`)*:
     - Lần 1: Net `VDD VSS`, Layer **`met4`**, Vertical, Width `1.2`, Spacing `0.6`, Number of sets **`3`**, Start `12.0`, Stop `12.0`, Extend to **Design boundary** → **Apply**.
     - Lần 2: Net `VDD VSS`, Layer **`met5`**, Horizontal, Width `1.6`, Spacing `1.6`, Number of sets **`2`**, Start `14.0`, Stop `14.0`, Extend to **Design boundary** → **OK** *(📸 chụp GUI có sọc nguồn đỏ/vàng phủ qua 5 Macro → `Hình 4.19`)*.
   - Menu `Route → Special Route` *(📸 chụp hộp thoại → `Hình 4.21`)*:
     - Net `VDD VSS`, tích **`Block Pins`** và **`Follow Pins`**, Top Layer **`met4`**, Bottom Layer **`met1`**, Allow Layer Change = ON, Allow Jogging = OFF → **OK** *(📸 chụp GUI sau SRoute → `Hình 4.22`)*.

5. **Placement cấp Top**:
   ```tcl
   place_opt_design
   ```
   *(📸 Chụp Terminal → `Hình 4.23` và GUI thấy các cell đệm nằm gọn trong khe giữa 5 Macro → `Hình 4.24`.)*

6. **Clock Tree Synthesis – CTS cấp Top**:
   ```tcl
   set_db cts_buffer_cells   {CLKBUFX2 CLKBUFX4}
   set_db cts_inverter_cells {CLKINVX2 CLKINVX4}
   create_clock_tree_spec
   clock_opt_design
   ```
   *(📸 Chụp Terminal kết quả CTS → `Hình 4.25`.)*

7. **Detail Route (NanoRoute nối dây giữa 5 Hard Macro)**:
   - Menu `Route → NanoRoute → Route` *(📸 chụp hộp thoại → `Hình 4.26`)*: tích `Global Route`, `Detail Route` (End Iteration `40`), `Timing Driven`, bỏ tích `SI Driven` → bấm **OK**.
   - *(📸 Chụp GUI sau NanoRoute → `Hình 4.27`; nên chụp thêm 1 tấm đã tắt `Power/Ground/Special Net` và `met5` để nhìn siêu rõ dây nối tín hiệu giữa 5 block!)*

8. **Add Filler**:
   - Menu `Place → Physical Cell → Add Filler` *(📸 chụp hộp thoại → `Hình 4.28`)*: chọn `FILL64`, `FILL32`, `FILL16`, `FILL4`, `FILL2`, `FILL1`, tích **Check DRC** → bấm **OK**.
   - Chạy nối nguồn cho filler & `route_eco`:
     ```tcl
     connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
     connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
     route_eco
     ```
   - *(📸 Chụp GUI sau Add Filler → `Hình 4.29`.)*

9. **Kiểm tra vật lý (`DRC`, `Connectivity`, `Antenna`)**:
   ```tcl
   check_drc          -out_file reports/drc.rpt
   check_connectivity -type regular -out_file reports/conn_reg.rpt
   check_antenna      -out_file reports/antenna.rpt
   ```
   - **Nếu `check_drc` còn sót vài lỗi short** (ví dụ 1–6 lỗi giữa vài dây trên `met4`), gõ đoạn dọn tự động sau ở `@innovus>` để đưa về **`0 Viols`**:
     ```tcl
     set_db design_bottom_routing_layer 1
     set_db route_design_bottom_routing_layer 1
     set_db route_design_with_timing_driven false
     set_db route_detail_end_iteration 80
     set bn [list]
     foreach mk [get_db markers] {
       foreach obj [get_db $mk .objects] {
         if {[get_db $obj .obj_type] eq "net"} {
           set nn [get_db $obj .name]
           if {$nn ne "VDD" && $nn ne "VSS" && [lsearch -exact $bn $nn] < 0} { lappend bn $nn }
         }
       }
     }
     if {[llength $bn] > 0} { delete_routes -net $bn; route_global_detail }
     catch { delete_markers }
     check_drc -out_file reports/drc.rpt
     check_connectivity -type regular -out_file reports/conn_reg.rpt
     ```
   - *(📸 Chụp 3 màn hình Terminal báo `0 Viols` → `Hình 4.30`, `Hình 4.31`, `Hình 4.32`!)*

10. **Xuất file GDSII hợp nhất & Báo cáo Timing / Area / Power sau Layout**:
    - Menu `File → Save → GDS/OASIS` *(📸 chụp hộp thoại → `Hình 4.33`)*:
      - Format: **GDSII/Stream**
      - Output File: `outputs/viterbi_top.gds`
      - Map File: `$WORK/common/sky130_9T.map`
      - **Merge Files:** chọn đủ **5 file `.gds`** của 5 Hard Macro (`blk_piso_bmu.gds`, `blk_acs.gds`, `cnt.gds`, `re.gds`, `blk_mp_ou.gds`)!
      - Units: `1000` | Mode: `ALL` → bấm **OK**.
    - Gõ xuất báo cáo & lưu database ở `@innovus>`:
      ```tcl
      set_db timing_analysis_type ocv
      time_design -post_route
      time_design -post_route -hold
      report_timing > reports/report_timing.rpt
      catch { report_timing -early -view bc > reports/report_hold.rpt }
      report_area   > reports/report_area.rpt
      report_power  > reports/report_power.rpt
      write_netlist outputs/viterbi_top_pnr.v
      write_db postRouteOpt_top
      puts "=== TOP DIE BBOX: [get_db current_design .bbox] ==="
      exit
      ```
    - *(📸 Chụp `top/reports/report_timing.rpt` → `Hình 4.34`!)*

---

## Bước 5 — Đo Công suất thật toàn chip 3 góc `SS / TT / FF` bằng VCD 202 MHz *(Mục 4.6)*

### Tại sao cần bước này?
Trên cấp Top ở Bước 4, 5 Hard Macro chỉ là 5 hộp đen `.lib`, nên `report_power` trên Top **chưa tính đủ công suất đóng cắt bên trong cả 5 Macro**. Để có báo cáo **Power 3 góc PVT thật chính xác (`SS 1.62V/125°C`, `TT 1.80V/25°C`, `FF 1.98V/0°C`)** và **Area phẳng thật (`true_flat_area.rpt`)**, ta nạp phẳng cả 5 file `*_pnr.v` + `viterbi_top_pnr.v` cùng file hoạt động `viterbi_rtl_202mhz.vcd`:

```bash
cd "$WORK/sim"
mkdir -p flat_nets reports

# Doi ten module RC_CG_MOD rieng cho tung khoi de khong bi trung ten khi nap phang
for b in blk_piso_bmu blk_acs cnt re blk_mp_ou; do
  sed "s/RC_CG_MOD/RC_CG_MOD_${b}/g" "$WORK/blocks/$b/pnr_out/${b}_pnr.v" > "flat_nets/${b}_pnr.v"
done
cp "$WORK/top/outputs/viterbi_top_pnr.v" flat_nets/

cat << EOF > mmmc_flat_3corner.view
create_library_set -name lib_ss -timing {$PDK/lib/sky130_ss_1.62_125_nldm.lib}
create_library_set -name lib_tt -timing {$PDK/lib/sky130_tt_1.8_25_nldm.lib}
create_library_set -name lib_ff -timing {$PDK/lib/sky130_ff_1.98_0_nldm.lib}
create_timing_condition -name tc_ss -library_sets lib_ss
create_timing_condition -name tc_tt -library_sets lib_tt
create_timing_condition -name tc_ff -library_sets lib_ff
create_rc_corner -name rccorners -pre_route_res 1 -pre_route_cap 1 -post_route_res 1 -post_route_cap 1 -post_route_cross_cap 1 -pre_route_clock_res 0 -pre_route_clock_cap 0 -qrc_tech $PDK/qrc/qrcTechFile_RCgen
create_delay_corner -name dc_ss -timing_condition {tc_ss} -rc_corner rccorners
create_delay_corner -name dc_tt -timing_condition {tc_tt} -rc_corner rccorners
create_delay_corner -name dc_ff -timing_condition {tc_ff} -rc_corner rccorners
create_constraint_mode -name sdc_cons -sdc_files {$WORK/top/top_constrain.sdc}
create_analysis_view -name view_ss -constraint_mode sdc_cons -delay_corner dc_ss
create_analysis_view -name view_tt -constraint_mode sdc_cons -delay_corner dc_tt
create_analysis_view -name view_ff -constraint_mode sdc_cons -delay_corner dc_ff
set_analysis_view -setup {view_ss view_tt view_ff} -hold {view_ff view_tt view_ss}
EOF

cat << 'EOF' > run_3corner_vcd_power.tcl
set PDK  $env(PDK)
set WORK $env(WORK)
set FDIR "$WORK/sim/flat_nets"

set_multi_cpu_usage -local_cpu 4
set_db init_power_nets {VDD}; set_db init_ground_nets {VSS}
read_mmmc mmmc_flat_3corner.view
read_physical -lef [list "$PDK/lef/sky130_scl_9T.tlef" "$PDK/lef/sky130_scl_9T.lef" "$PDK/lef/sky130_scl_9T_phyCells.lef"]
read_netlist [list $FDIR/blk_piso_bmu_pnr.v $FDIR/blk_acs_pnr.v $FDIR/cnt_pnr.v $FDIR/re_pnr.v $FDIR/blk_mp_ou_pnr.v $FDIR/viterbi_top_pnr.v] -top viterbi_top
init_design
set_db design_process_node 130
foreach c [get_db base_cells *ICG*] { catch { set_db $c .dont_use false } }
create_floorplan -site CoreSite -die_size {96.14 72.68 2.30 2.30 2.30 2.30}
connect_global_net VDD -type pg_pin -pin_base_name VDD -inst_base_name *
connect_global_net VSS -type pg_pin -pin_base_name VSS -inst_base_name *
place_design
route_early_global
extract_rc

read_activity_file -reset
read_activity_file -format VCD -scope tb_viterbi/dut "$WORK/sim/viterbi_rtl_202mhz.vcd"
file mkdir reports
foreach {vname rpt} {view_ss vcd_power_SS_1p62V_125C.rpt view_tt vcd_power_TT_1p80V_25C.rpt view_ff vcd_power_FF_1p98V_0C.rpt} {
  catch { set_analysis_view -setup {view_ss view_tt view_ff} -hold {view_ff view_tt view_ss} -leakage $vname -dynamic $vname }
  catch { set_db power_view $vname }
  report_power > reports/$rpt
}
report_area > reports/true_flat_area.rpt
exit
EOF

DISPLAY= innovus -stylus -no_gui -files run_3corner_vcd_power.tcl </dev/null

# In bang chot so cuoi cung
echo "================ CHOT SO CUOI ================"
grep -H "^Path 1:" "$WORK/top/reports/report_timing.rpt"
tail -n 4 "$WORK/top/reports/drc.rpt" "$WORK/top/reports/conn_reg.rpt"
cat "$WORK/sim/reports/true_flat_area.rpt"
for r in vcd_power_SS_1p62V_125C.rpt vcd_power_TT_1p80V_25C.rpt vcd_power_FF_1p98V_0C.rpt; do
  echo ">>> $r <<<"
  grep -E "Total (Internal|Switching|Leakage) Power:|Total Power:" "$WORK/sim/reports/$r"
done
```

> 📸 **Chụp ảnh cho Mục 4.6.2 & 4.6.3:**
> - `sim/reports/vcd_power_SS_1p62V_125C.rpt`, `vcd_power_TT_1p80V_25C.rpt`, `vcd_power_FF_1p98V_0C.rpt` *(Hình 4.35a/b/c)*
> - `sim/reports/true_flat_area.rpt` *(Hình 4.36 — hiện đủ 342 cell & 4 `RC_CG_MOD`)*

---

## Bảng Checklist đầy đủ ảnh cần chụp cho Chương 4

| Mục báo cáo | Ảnh cần chụp | Nguồn / Bước lấy ảnh |
|---|---|---|
| **4.2.2–4.2.3** | File `.sdc`, script `run_synth_1blk.tcl`, Terminal chạy Genus | Bước 2 |
| **4.3.1–4.3.3** | `synth_timing.rpt`, `synth_power.rpt`, `synth_area.rpt` (của `blk_acs` + bảng 5 khối) | Bước 2 |
| **4.4 (Hard Macro)** | GUI tạo Hard Macro `cnt` (`Floorplan` → `PG met2/met3` → `Route M1–M3 + Filler`), danh sách `pnr_out/`, đoạn `cnt.lef` (`SIZE`, `PIN`, `OBS met3`) | Bước 3.1 & 3.2 |
| **4.5.1–4.5.3** | File `mmmc_top.view`, mở `innovus -stylus`, hộp thoại `Import Design` (8 file `.lef`) & GUI có 5 Macro | Bước 4.1 & 4.2 (mục 1) |
| **4.5.4** | Hộp thoại `Specify Floorplan` (`96.14×72.68`), GUI đặt 5 Macro cố định, `Pin Assignment` + `check_pin_assignment`, `Add Stripes met4/met5` + GUI, `connect_global_net`, `SRoute` + GUI | Bước 4.2 (mục 2–4) |
| **4.5.5–4.5.8** | Terminal `place_opt_design` + GUI Placement, Terminal CTS, hộp thoại `NanoRoute` + GUI nối dây 5 block (tắt lưới nguồn), hộp thoại `Add Filler` + GUI sau Filler | Bước 4.2 (mục 5–8) |
| **4.5.9–4.5.10** | Terminal `check_drc (0 Viols)`, `check_connectivity (0 Viols)`, `check_antenna (0 Viols)`, hộp thoại `GDS/OASIS Export` (có 5 file Merge GDS) | Bước 4.2 (mục 9–10) |
| **4.6.1–4.6.3** | `report_timing.rpt` (`MET +0.329 ns`), 3 báo cáo `vcd_power_SS/TT/FF.rpt`, `true_flat_area.rpt` | Bước 4.2 (mục 10) & Bước 5 |

---

### Mẹo mở lại Layout Top bất kỳ lúc nào sau khi tắt máy
```bash
source ~/setup_env.sh
cd ~/Desktop/viterbi_9T_laptop/top
innovus -stylus -execute "read_db postRouteOpt_top; gui_show; gui_fit"
```
