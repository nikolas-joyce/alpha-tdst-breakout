# alpha-tdst-breakout

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nikolas-joyce/alpha-tdst-breakout/blob/main/notebooks/alpha_tdst_breakout.ipynb)

> TDST support/resistance breakout alpha signal

> When DeMark's TD Setup completes but price reverses through the TDST level rather than following through, the failed reversal becomes a momentum signal. L6 enters long when a bear setup fires but price breaks above TDST resistance. S6 enters short when a bull setup fires but price breaks below TDST support.

## Notebook structure
| Section | Description |
|---------|-------------|
| 0 | Install & imports |
| 1 | Config & data |
| 2 | Helper functions |
| 3 | TD Sequential engine |
| 4 | L6/S6 signal generation |
| 5 | Returns & performance |
| 6 | Per-ticker breakdown |
| 7 | Parameter sensitivity (hold window, TDST window) |
| 8 | Export signals for td-swarm |

**Run all cells top-to-bottom in a fresh Colab runtime.**

