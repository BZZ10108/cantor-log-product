# Finite products from a Cantor-type set

A proof that every nonzero real number is a finite product of numbers whose decimal expansion uses only the digits `0` and `1` (allowing an integer part `0` or `1`, and allowing a sign).

This repository contains:

- a complete elementary mathematical proof (`mathematical-proof.md`);
- a Lean 4 formalization (`FiniteProductElementary.lean`);
- a pinned Lean/Mathlib toolchain.

## Theorem

Let

\[
S=\left\{\sum_{i=1}^{\infty}a_i10^{-i}:a_i\in\{0,1\}\right\},
\]

\[
A_+=S\cup(1+S),\qquad
A=A_+\cup(-A_+)=\{\pm x:x\in A_+\}.
\]

Then every nonzero real \(x\) is a finite product of nonzero elements of \(A\).

## Proof idea

The proof avoids Cantor-set thickness and Astels' theorem. It uses only finite decimal prefix intervals.

1. Let \(K_n\) be the union of the \(n\)-th level closed prefix intervals of \(S\), and let \(L_n=\log(1+K_n)\). Then
   \[
   S=\bigcap_n K_n,\qquad L:=\log(1+S)=\bigcap_n L_n.
   \]
2. For a parent interval of length \(\delta\), the logarithmic left child, gap, and right child have lengths \(u,g,v\) satisfying
   \[
   u+g\le\frac{9\delta}{10},\qquad v\ge\frac{9\delta}{100},\qquad u\ge v.
   \]
3. A finite interval-cover lemma shows that ten child intervals cover the tenfold sum of their parent intervals. Hence
   \[
   10L_n=[0,10\log(10/9)]\qquad(n\ge0).
   \]
4. A compactness argument gives
   \[
   10L=[0,10\log(10/9)].
   \]
5. Taking logarithms back gives the product representation. The negative case is obtained by multiplying by \(-1\).

The full proof is in [`mathematical-proof.md`](mathematical-proof.md).

## Lean formalization status

The Lean file **compiles** with Lean `v4.37.0-rc1` and Mathlib `v4.37.0-rc1`, but it is **not yet a complete formalization**:

- `binary_interval_cover`: proved;
- the final reduction from logarithmic additive coverage to finite products: proved;
- `elementary_tenfold_log_interval`: **still a `sorry`**.

In other words, the only missing part is the core finite-prefix/compactness argument, which is exactly the content of Sections 2–5 of the mathematical proof.

The file was checked in [live.lean-lang.org](https://live.lean-lang.org/) (Latest Mathlib, Lean `v4.37.0-rc1`). The only diagnostic is:

```text
declaration uses `sorry`
```

This is intentional and is documented here rather than hidden.

## Files

| File | Description |
|---|---|
| `mathematical-proof.md` | Complete elementary proof in Chinese |
| `FiniteProductElementary.lean` | Lean 4 formalization (one `sorry`) |
| `lakefile.toml` | Lake project configuration |
| `lean-toolchain` | Pinned Lean version |
| `LICENSE` | MIT license for code |
| `LICENSE-math.md` | CC BY 4.0 notice for the mathematical text |

## Verify online

1. Open <https://live.lean-lang.org/>.
2. Select **Latest Mathlib**.
3. Paste the contents of `FiniteProductElementary.lean`.
4. The file should typecheck with a single `sorry` warning.

## Build locally

Requirements: Lean 4 and Lake.

```bash
git clone https://github.com/BZZ10108/cantor-log-product.git
cd cantor-log-product
lake update
lake build
```

The build is expected to succeed with a `declaration uses 'sorry'` warning. Once the `sorry` is replaced by a proof, the warning disappears.

## What is still needed

The main remaining task is to formalize:

1. the child-interval length estimates \(u,g,v\);
2. the induction \(10L_{n+1}=10L_n\);
3. the compactness step \(10L=\bigcap_n 10L_n\).

The current Lean file already contains the finite cover lemma and the final product reduction, so the remaining work is localized.

## License

- Lean code: MIT, see [`LICENSE`](LICENSE).
- Mathematical text: CC BY 4.0, see [`LICENSE-math.md`](LICENSE-math.md).

## Citation

If you use this material, please cite this repository:

```bibtex
@misc{cantor_log_product,
  title  = {Finite products from a Cantor-type set},
  author = {BZZ10108},
  year   = {2026},
  url    = {https://github.com/BZZ10108/cantor-log-product}
}
```
