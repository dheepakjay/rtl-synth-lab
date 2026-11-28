# rtl-synth-lab

Companion code for article 4 of *Logic Synthesis from the Ground Up* by Dheepak Jayaraman.

One small block, `alu_stage` (8-bit, four operations, registered result), written well, with every register reset, and then broken in four ways, and then written ten more ways that change what synthesis gives you. Yosys shows what each mistake does. The combinational part is also mapped to the open Nangate 45 nm library and timed with a small table-based calculator.

## Run in the browser
Open `rtl-synth-lab.ipynb` in Google Colab and run the cells from top to bottom.

## Open in Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dheepakjay/rtl-synth-lab/blob/main/rtl-synth-lab.ipynb)

## Run locally
```
pip install yowasp-yosys==0.71.0.0.post1285
python3 run_variants.py
curl -sSL -o NangateOpenCellLibrary_typical.lib https://raw.githubusercontent.com/The-OpenROAD-Project/OpenROAD-flow-scripts/master/flow/platforms/nangate45/lib/NangateOpenCellLibrary_typical.lib
python3 cut_lib.py NangateOpenCellLibrary_typical.lib
python3 map_comb.py
python3 cmp_comb.py alu_comb.sv comb_shared.sv comb_lt_sep.sv comb_lt_shared.sv comb_prio.sv comb_onehot.sv comb_eq_sub.sv comb_eq_direct.sv
python3 check_equiv.py alu_comb.sv comb_shared.sv
```

## Files
- `alu_good.sv`: the block as designed.
- `alu_latch.sv`, `alu_unique_nodef.sv`, `alu_twodrv.sv`, `alu_partrst.sv`: the four broken variants.
- `alu_comb.sv`: the combinational part alone, for mapping and timing.
- `run_variants.py`, `map_comb.py`: the two experiments. `sta.py`, `cut_lib.py`, `c.constr`: helpers.

- `comb_*.sv`, `cmp_comb.py`, `check_equiv.py`: subpar and better versions of the same logic, a mapper comparison and a formal equivalence check (article 4, the four experiments).

## Ten styles that disrupt synthesis (article 4)
`run_disrupt.py` maps, proves and simulates ten cases and prints every number quoted in the article. It also writes `results_disrupt.txt`. It needs the library and the helpers from the steps above (`lib_full.lib` comes from `cut_lib.py`) and runs for a few minutes. The clock gate case needs Verilator (`pip install verilator`); without it that part is skipped.
```
pip install verilator
python3 run_disrupt.py
```
- `d00_base.sv` to `d03_shl_const.sv`: a four operation ALU where only the fourth operation changes (multiply, divide, divide by a constant, variable and constant shift).
- `d04_*.sv`: unsigned, signed and mixed signedness compare.
- `d05_stale.sv`, `d06_block.sv`, `d06_block_ok.sv`: a flag from the wrong signal, and blocking assignments in the two orders. Both are checked against `s_base.sv` with `seqeq.py`, a sequential equivalence check over 8 cycles.
- `d07_*.sv`, `tbv.cpp`: a clock gate written as an AND gate, with a latch, and with a latch that also runs during reset. `tbv.cpp` is the Verilator test bench.
- `d08_*.sv`, `d09_loop.sv`, `d10_*.sv`: a default of x, a combinational loop, an initial value in place of a reset.

## Notes
- The Yosys version is pinned. Another version may print different counts or messages.
- The ten case results are single runs of one tool on small blocks. The direction is reliable and the exact numbers are not. Nothing was run in a commercial or sign-off tool.
- Gate counts are generic gates before library mapping. Delay is not sign-off timing, so compare rows with each other.
