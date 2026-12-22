# A balanced comparison between consecutive elements in expected-rank order

**Peiwei Wu and Qian Peng** · December 22, 2026 · Preprint 1.1.0  
Correspondence to [Qian Peng](mailto:qianpeng@student.unimelb.edu.au)

[Paper](main.pdf) · [LaTeX source](main.tex) · [Verifier and certificates](verify.py) · [Lean 4 archive](Poset167500Lean_4K.tar.gz) · [Repository](https://github.com/zxcipo753/poset-expected-rank-neighbor-balance)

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

The verifier checks rational inequalities, polynomial coefficients, the cut recurrence, coverage of three prefix trees and the finite conditions for the interleaving induction. The reduction, the induction and the entropy inequality on the full interval are proved in the paper. The stress tests use one deterministic order at ties. The entropy tests sample rational parameters. The argument for arbitrary ties and the continuous inequality are analytic.

## What Lean 4 proves

Lean 4 proves the reduction to connected components, exact spelling multiplicities for each exterior order, the single-branch exclusion that implies the wait bound, and certificate soundness for arbitrarily long continuations. An external coefficient check matches 97,840 of the 190,255 published terms to price formulas whose expectations Lean proves nonpositive under the stated hypotheses. The general Lean theorems on the one-third bound, stability at 167/500 and entropy still assume the applicable residual price inequalities and a checked archive, while verify.py checks the 27,857 leaves and 21,874,773 continuation nodes outside Lean.

The proofs of spelling multiplicities and the single-branch wait bound use neither residual price inequalities nor a checked archive. In `TheoremBundles.lean`, the remaining hypotheses concern the same input `U` in each theorem.

| Conclusion | Archive hypothesis | Price hypothesis |
| --- | --- | --- |
| One-third bound (`one_third`) | `U.archive.Checked` | `FirstTrees U` for the opening and repeated trees |
| Theorem 1, its strict bound and approximate ranks (`neighbor_balance`, `strict_outside`, `approximate_ranks`) | `U.archive.Checked` | `Interpretation U`, which adds the single tree under its branch conditions |
| Theorem 2 for neighbors and for all pairs (`entropy_cost`, `entropy_all_pairs`) | `U.archive.Checked` | `Interpretation U` |

The Lean project does not construct a checked input from the published data. The coefficient comparison in `external/direct_prices.py` leaves 92,415 terms unclassified. Section 10 supplies the analytic argument for the price inequalities. The finite checks in `verify.py` do not establish those signs.

### Checking the Lean archive

The project passed all four checks (4/4).

| Check | Result |
| --- | --- |
| Lean build with warnings treated as errors | 65 project modules built successfully |
| Standard replay with `leanchecker` | All 65 modules replayed |
| Paranoid replay with `leanchecker-paranoid` | All 65 modules replayed |
| Independent check with `nanoda_bin` | 45,452 declarations including dependencies, zero errors |

The axiom audit covered 1,460 declarations, including 43 specification locks in `SpecGate.lean`. Each lock uses Lean’s `rfl` to check a definition by reflexivity. The only axioms used were `propext`, `Classical.choice` and `Quot.sound`.

To check the supplied sources and logs, run the following from the release directory.

```sh
tar -xzf Poset167500Lean_4K.tar.gz
(
  cd Poset167500Lean_4K &&
  shasum -a 256 -c SHA256SUMS.txt &&
  python3 -I -B check.py
)
```

The archive has SHA-256 `8631e80ab01c471df0b5d087721972a9fbc0df16fa091b4dc7451150f5ff785d`. Its manifest lists 93 files. The separate `Audit.lean` driver prints axiom dependencies for the 1,460 declarations. The 65 modules counted above exclude that driver.

For a fresh build and replay, follow `REPORT.md` inside the archive. It specifies Lean 4.35.0 and the pinned Mathlib revision. The report records the manuscript hash at the time of the audit, before the verification section was revised. The archived `external/verify.py` is byte-for-byte identical to [verify.py](verify.py).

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
