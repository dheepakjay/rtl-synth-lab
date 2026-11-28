# rtl-synth-lab

Companion code for article 4 of *Logic Synthesis from the Ground Up* by Dheepak Jayaraman.

One small block, `alu_stage` (8-bit, four operations, registered result), written well, with every register reset, and then broken in four ways, and then written ten more ways that change what synthesis gives you. Yosys shows what each mistake does. The combinational part is also mapped to the open Nangate 45 nm library and timed with a small table-based calculator.

## Run in the browser
Open `rtl-synth-lab.ipynb` in Google Colab and run the cells from top to bottom.

## Open in Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dheepakjay/rtl-synth-lab/blob/main/rtl-synth-lab.ipynb)


## Notes
- The Yosys version is pinned. Another version may print different counts or messages.
- The ten case results are single runs of one tool on small blocks. The direction is reliable and the exact numbers are not. Nothing was run in a commercial or sign-off tool.
- Gate counts are generic gates before library mapping. Delay is not sign-off timing, so compare rows with each other.
