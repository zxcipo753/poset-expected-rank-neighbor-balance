# A balanced comparison between consecutive elements in expected-rank order

**Peiwei Wu and Qian Peng** · December 22, 2026 · Preprint 1.0.0  
Correspondence to [Qian Peng](mailto:qianpeng@student.unimelb.edu.au)

[Paper](main.pdf) · [LaTeX source](main.tex) · [Verifier and certificates](verify.py) · [Repository](https://github.com/zxcipo753/poset-expected-rank-neighbor-balance)

## The result

List the elements of a finite poset in increasing order of their expected ranks in a uniformly random linear extension. Break ties arbitrarily. For a neighboring pair, its balance is the smaller of the probabilities of the two relative orders. Write $N$ for the largest such balance, with an empty maximum equal to zero.

Let $B$ consist of a two-element chain and an isolated point. Theorem 1 gives the following trichotomy for every choice of the list.

| Poset | Neighbor balance |
| --- | --- |
| Chain, including the empty poset | $N=0$ |
| Ordinal sum of singletons and copies of $B$, with at least one copy of $B$ | $N=1/3$ |
| Every other finite poset | $N>167/500$ |

The same conclusion holds when each rank used for sorting has absolute error strictly below $0.3315$. Example 1.1 shows why restricting the comparison to neighbors matters. Among 420 extensions, one pair splits the extensions evenly, while the best neighboring pair splits them 206 to 214.

Theorem 2 keeps the list fixed by the uniform law $U$ on the extensions of a nonchain. If a law $\mu$ makes every neighboring balance at most $s$, where $499/1500\le s\le 1/3$, then
$$
D(\mu\Vert U)\ge d(2s\Vert 2/3),
$$
where $d$ is binary relative entropy with natural logarithms. For $s<1/3$, equality requires exactly one $B$ block and otherwise only singleton blocks. The isolated point is first, middle and last within its block with probabilities $s,1-2s,s$. At $s=1/3$, the equality cases are the uniform laws in the second row of the table.

## Reading the proof

Sections 2–7 bound the displacement of the sorted ranks under the hypothesis $N\le 167/500$. Sections 8–10 use this bound to restrict the initial labels and to assign inequalities to their possible orders. The number of remaining elements is unbounded. Section 11 proves an induction on interleavings that reduces all lengths to finite checks. Section 12 treats approximate ranks and entropy. Section 13 describes what the computation checks.

The verifier checks rational inequalities, polynomial coefficients, the cut recurrence, coverage of three prefix trees and the finite conditions for the interleaving induction. The reduction, the induction and the entropy inequality on the full interval are proved in the paper. The stress tests use one deterministic order at ties. The entropy tests sample rational parameters. The argument for arbitrary ties and the continuous inequality are analytic. The proof has no proof-assistant formalization.

## Reproducing the computation

Run the commands below in the directory containing [verify.py](verify.py). Python 3.8 or newer with the standard library, including `lzma`, suffices. The program contains all input data and needs no solver or network connection.

### Short check

This command runs the scalar, polynomial and entropy tests, checks the decompressed data, runs four rejection tests and verifies the first leaf yielded by each tree. It skips the cut recurrence, the full tree walks and the stress suite.

```sh
nice -n 20 python3 -I -B -W error - <<'PY'
import hashlib
import runpy
from types import SimpleNamespace

v = SimpleNamespace(**runpy.run_path("verify.py"))
for test in (v.ranks, v.constants, v.later, v.four_labels,
             v.insertion, v.check_trade, v.entropy_test):
    test()
data = v.lzma.decompress(v.base64.b64decode(v.PAYLOAD))
v.check(hashlib.sha256(data).hexdigest() ==
        "472dbab50a828f72f1f4e769ccb09626bec8801a5979b60bd2036ea7ed968be6")
trees = data.decode("ascii").split("\0")
v.check(len(trees) == 3)
v.controls(trees)
for k, tree in enumerate(trees):
    row, _ = next(v.consume(k, tree))
    v.prove_row(row, [0, 0, 0])
print("PASS short check")
PY
```

### Complete replay

Choose either command. A complete replay is substantially longer than the short check.

```sh
nice -n 20 python3 -I -B -W error verify.py
```

The default selects the embedded accelerator if `c++` is on the search path. It compiles in a temporary directory and requires C++17, signed and unsigned 128-bit integers, checked arithmetic builtins and `-ftrapv`. A compilation or verification failure stops the run. If no compiler is found, Python handles the entire calculation.

```sh
nice -n 20 python3 -O -I -B -W error verify.py --python
```

The second command explicitly selects Python with arbitrary-precision integers. Checks remain active under `-O`. Both commands end a successful run with `PASS all finite proof obligations and separate stress tests`.

### Interpreting the counts

The authors report complete runs with both implementations. The table gives the totals from Section 11.3. The single tree is called `opposed` in the program.

| Tree | Leaves | Multipliers | Splits | Continuation nodes | Maximum depth |
| --- | ---: | ---: | ---: | ---: | ---: |
| Opening | 2,204 | 11,311 | 0 | 148,800 | 120 |
| Single | 4,642 | 28,712 | 0 | 1,749,854 | 153 |
| Repeated | 21,011 | 150,232 | 1,316 | 19,976,119 | 187 |
| **Total** | **27,857** | **190,255** | **1,316** | **21,874,773** | **187** |

The opening has one surviving prefix. Neither later tree has a survivor. Python rejects uncovered prefixes at 13 marks. The accelerator uses the longest record of each tree, respectively 9, 12 and 13 marks. The node count includes attempted difference proofs and excludes calls rejected immediately for a negative completed score. Depth begins at one after the first exterior letter.

The two implementations try the cut estimates in different orders. Section 7.1 records both sequences of upper bounds. Each ends at $1.67383656<1.68$. The search totals and the observed minimum are diagnostics. The verifier separately checks the ten-element example with $N=37/106$.

## Building and citing the paper

Run `tectonic main.tex --keep-logs` to build [main.pdf](main.pdf). The bibliography is part of [main.tex](main.tex). Citation metadata are available in [CITATION.cff](CITATION.cff).
