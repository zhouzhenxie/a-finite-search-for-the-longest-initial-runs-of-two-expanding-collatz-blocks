# P02 · A finite search for the longest initial runs of two expanding Collatz blocks

**两种扩张 Collatz 块的最长初始段搜索**

Consolidated draft · 合并草稿

[PDF](P02.pdf)　[TeX](main.tex)　[Code · 复算程序](checks/)　[Collection · 九篇合稿](https://github.com/zhouzhenxie/collatz-ab/blob/main/PAPERS.md)

The shortcut Collatz map records O for an odd input and E for an even input. Here A = OOOOEE and B = OOOOOEE. 以 O、E 标记简化 Collatz 映射每步输入的奇偶性。

Among positive starts at most $10^{110}$, the search reports a maximum of 67 complete A/B blocks. Four starts attain this length. The paper also records the least starts at depths 62 through 67. Verifying the four examples proves the lower bound. The upper bound depends on completeness of the search.

在 $1\le x_0\le10^{110}$ 的范围内，搜索得到最长初始段为 67 个完整块，恰有四个起点达到。文稿还给出深度 62 至 67 的最小起点。复验四个例子能确认下界，排除更长的初始段则依赖穷举的完整性。

## Reproduction · 复算

The [replay program](checks/replay.py) checks the [search certificate](history/collatz-switching-phase18-certificates.zip) against the manuscript. Each implementation reports 660 hits across four ranges, covering 655 distinct starts.

默认程序核对两套实现的记录、起点与轨迹。四个范围各自的命中数合计 660，去重后有 655 个起点。重新穷举需按压缩包内各程序的说明另行运行。

Run from the repository root with Python 3.12 and assertions enabled. 在仓库根目录执行以下命令，保留 Python 断言。

```sh
sha256sum -c SHA256SUMS --quiet
python3 -B verify_paper.py
```

Use `python3 -B verify_paper.py --build` to check the PDF against the TeX sources with Tectonic and Poppler. 已缓存 TeX 依赖时可加 `--offline` 离线重编。

## Research status · 研究状态

The manuscript discloses generative AI assistance and awaits independent human peer review. Whether one positive integer can generate infinitely many consecutive A/B blocks remains open.

文稿已披露生成式 AI 的使用，尚未经独立人工同行评议。单个正整数能否连续走完无穷多个 A/B 块仍未解决。

[Project · 总仓库](https://github.com/zhouzhenxie/collatz-ab)　[Combined PDF · 合订本](https://github.com/zhouzhenxie/collatz-ab/blob/main/Collatz-AB-nine-papers.pdf)　[Versions · 版本与勘误](https://github.com/zhouzhenxie/collatz-ab/blob/main/docs/VERSIONS.md)
