# Lab 3 – Combinational-Circuit Building Blocks
Course: ECE 2300L – Digital Logic Design Laboratory
Board: Nexys A7-100T
Tools: Verilog, Xilinx Vivado

## Files
| File | Description |
|---|---|
| [`priority_encoder_generic.v`](verilog/design/priority_encoder_generic.v) | Starter: parameterized priority encoder |
| [`decoder_generic.v`](verilog/design/decoder_generic.v) | Starter: parameterized decoder |
| [`hex2sseg.v`](verilog/design/hex2sseg.v) | Starter: hex to seven-segment converter |
| [`mux_4x1_nbit.v`](verilog/design/mux_4x1_nbit.v) | Starter: parameterized 4x1 mux |
| [`prior_encoder_test.v`](verilog/design/prior_encoder_test.v) | Part 1 top module |
| [`first_sseg_driver.v`](verilog/design/first_sseg_driver.v) | Part 2 seven-segment driver module |
| [`first_sseg_driver_test.v`](verilog/design/first_sseg_driver_test.v) | Part 2 top module |
| [`simple_calc_first_sseg.v`](verilog/design/simple_calc_first_sseg.v) | Part 3 top module |
| [`full_adder.v`](verilog/design/full_adder.v) | Lab 2: 1-bit full adder |
| [`addsub_4bit.v`](verilog/design/addsub_4bit.v) | Lab 2: 4-bit adder/subtractor |
| [`csa_multiplier_4bit.v`](verilog/design/csa_multiplier_4bit.v) | Lab 2: 4x4 carry-save multiplier |
| [`simple_calc.v`](verilog/design/simple_calc.v) | Lab 2: simple calculator |
| [`bin2bcd.v`](verilog/design/bin2bcd.v) | Lab 2: binary to BCD converter |
| [`tb_prior_encoder_test.v`](verilog/sim/tb_prior_encoder_test.v) | Part 1 testbench |
| [`tb_first_sseg_driver.v`](verilog/sim/tb_first_sseg_driver.v) | Part 2 driver testbench |
| [`tb_first_sseg_driver_test.v`](verilog/sim/tb_first_sseg_driver_test.v) | Part 2 top-module testbench |
| [`tb_lab2_blocks.v`](verilog/sim/tb_lab2_blocks.v) | Lab 2 block testbench |
| [`tb_simple_calc_first_sseg.v`](verilog/sim/tb_simple_calc_first_sseg.v) | Part 3 testbench (exhaustive) |
| [`tb_simple_calc_first_sseg_simple.v`](verilog/sim/tb_simple_calc_first_sseg_simple.v) | Part 3 testbench (simplified) |
| [`part1_prior_encoder_test.xdc`](verilog/constraints/part1_prior_encoder_test.xdc) | Part 1 board constraints, Nexys A7-100T |
| [`part2_first_sseg_driver_test.xdc`](verilog/constraints/part2_first_sseg_driver_test.xdc) | Part 2 board constraints, Nexys A7-100T |
| [`part3_simple_calc_first_sseg.xdc`](verilog/constraints/part3_simple_calc_first_sseg.xdc) | Part 3 board constraints, Nexys A7-100T |

## Part 1 – Priority Encoder
Built a top module, `prior_encoder_test`, around the parameterized `priority_encoder_generic` so the switch inputs drive the encoder and its output shows on the board. Verified in simulation with `tb_prior_encoder_test`, then tested on the Nexys A7-100T.

Simulation screenshot:
![Simulation waveform](screenshots/part1_waveform.png)

Block diagram:
![Block diagram](screenshots/part1_blockdiagram.png)

Demo video:
[![Demo Video](screenshots/part1_demo_thumbnail.png)](PASTE_VIDEO_LINK_HERE)

## Part 2 – Seven-Segment Driver
Built `first_sseg_driver`, which uses `decoder_generic` to select the active digit's anode and `hex2sseg` to drive the segments. `first_sseg_driver_test` wraps it as the top module. Verified with `tb_first_sseg_driver` and `tb_first_sseg_driver_test`, then tested on the board.

Simulation screenshot:
![Simulation waveform](screenshots/part2_waveform.png)

Block diagram:
![Block diagram](screenshots/part2_blockdiagram.png)

Demo video:
[![Demo Video](screenshots/part2_demo_thumbnail.png)](PASTE_VIDEO_LINK_HERE)

## Part 3 – Calculator with Seven-Segment Output
Connected the Lab 2 simple calculator to the Part 2 seven-segment driver in `simple_calc_first_sseg`, so the calculator result appears on the display. Verified with exhaustive and simplified testbenches, then tested on the board.

Simulation screenshot:
![Simulation waveform](screenshots/part3_waveform.png)

Block diagram:
![Block diagram](screenshots/part3_blockdiagram.png)

Demo video:
[![Demo Video](screenshots/part3_demo_thumbnail.png)](PASTE_VIDEO_LINK_HERE)
