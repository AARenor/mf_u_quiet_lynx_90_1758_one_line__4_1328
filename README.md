# One-line cheeseburger recipe

This Python 3.13 program writes the submitted recipe to a single text file. It uses only the standard library and does not access the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR=out python3 main.py` selects the same kind of destination. If neither variable is set, the program uses `/output`. It creates the selected directory when necessary and prints the character count to standard error.

The result is `out/entry.txt` when `out` is selected, or `entry.txt` in the other selected directory. The file is encoded as UTF-8 and contains no trailing newline; the reported count is not added to the file.

[![make.fun · u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/AARenor/mf_u_quiet_lynx_90_1758_one_line__4_1328/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/leaderboard)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/AARenor/mf_u_quiet_lynx_90_1758_one_line__4_1328/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)
