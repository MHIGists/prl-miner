# PRL Miner

Windows build of the Pearl miner (CUDA, plus the CPU backend). On real pool work, submitting shares, it reaches about 85 TMAC/s on the RTX 5060 Ti this kernel was tuned for.

## GPUs

This executable's CUDA code is compiled for compute capability 12.0 only (`sm_120`, the RTX 50-series). Another RTX 50-series card that reports compute capability 12.0 can load the kernel. That path is untested, and the 85 TMAC/s figure belongs to the 5060 Ti.

An RTX 4090 reports compute capability 8.9, so this build's GPU kernel will not load on it. The driver rejects the kernel because the file has no image for that GPU. The same limit covers the RTX 40-series, 30-series, and 20-series. The CPU backend in this executable can still run on the machine, and it does not use the graphics card.

## Developer fee

1.5% of Pearl work is mined to the project wallet. The miner prints this at startup. `--mock` and Quantus stay on the wallet you set and pay no developer fee.

- Pool: `stratum+tcp://pearl-tr.luckypool.io:3360`
- Wallet: `prl1panjyh7nxs8neq93dkjuegnxrytdr9z94tv969mzrch5zrc6td07qgz9zpa+2rnQqCToSE8HjMC6QfTia2CqAHwzkJiyGXPahtf5vYK8oAKkLWE67DM`

Port 3360 is LuckyPool's lowest Pearl difficulty. The pool's own port list is:

| Port | Starting difficulty |
| --- | ---: |
| 3360 | 2,000,000 |
| 3361 | 4,000,000 |
| 3362 | 8,000,000 |

There is no lower port. At about 85 TMAC/s a share on 2,000,000 difficulty is about once every 100 seconds, so the fee runs as one short session of about that length (enough to submit a share) roughly every two hours. The other 98.5% uses the pool and wallet you pass on the command line.

## Run

Install a current NVIDIA driver and the [Microsoft Visual C++ 2015–2022 x64 redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). Then:

```
cppminer.exe --backend cuda --devices 0 --pool stratum+tcp://pearl-tr.luckypool.io:3360 --wallet YOUR_PRL1_ADDRESS --worker rig01
```
