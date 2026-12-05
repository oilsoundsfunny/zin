# <div align="center"> zin </div>

## features
- uci-compatible
- evaluation:
	- (768hmx16->1024pw)x2->(16x2->32->1)x8 neural net
	- fused+lazy updates
	- sparse matmul
	- dual activation on l2 (crelu+csrelu)
- search:
	- iterative deepening
	- aspiration windows
	- mate distance pruning
	- internal iterative reduction
	- reverse futility pruning
	- null move pruning
	- razoring
	- quiet / noisy history pruning
	- quiet / qsearch futility pruning
	- late move pruning / reduction
	- see pruning

## dependency
- zig 0.17.0

## building
```
$ git clone --depth 1 https://codeberg.org/oilsoundsfunny/zin && cd zin
$ zig build -Devalfile=EVALFILE --prefix PREFIX --release=fast
```

EVALFILE should be [main.bin](https://codeberg.org/oilsoundsfunny/zin-nets/src/branch/main/main.bin)

the program is output as $PREFIX/bin/zin

## thanks
- @JonathanHallstrom, author of [pawnocchio](https://github.com/JonathanHallstrom/pawnocchio), for training nets
- @urisinger for cleaning up tunables
- others in [Alpha-Beta](https://discord.gg/eGaMrVeXSj)

