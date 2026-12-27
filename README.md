# Frontspace and backspace bases for the three-point form factors of tr φ² and tr φ³

The folder `Reference/` contains the bases used in the paper
*Building Better Bases for the Amplitude Bootstrap*, [arXiv:2612.29851](https://arxiv.org/abs/2612.29851).
The spaces, the relations and the quantities listed in the file headers are
defined there.

## Files

| File | Space | Weights |
|---|---|---|
| `front_wt1-6` | frontspace (common to tr φ² and tr φ³) | 1 to 6 (saturated) |
| `front_wt7` | frontspace | 7 (538-dimensional unsaturated space; the saturated dimension is 519) |
| `back_phi2_wt1-8` | tr φ² backspace | 1 to 8 (saturated) |
| `back_phi2_wt9-10` | tr φ² backspace | 9 and 10 (490- and 854-dimensional unsaturated spaces; the saturated dimensions are 487 and 839) |
| `back_phi3_wt1-8` | tr φ³ backspace | 1 to 8 (saturated) |

## Reading order

`front_wt7` must be read after `front_wt1-6`, and `back_phi2_wt9-10` after
`back_phi2_wt1-8`. The other three files stand alone. No name is shared
between the three spaces, so all five files can be read in the same session.

## Format and notation

The files are plain-text Maple input (`read "Reference/front_wt1-6":`).

- `a, b, c, d, e, f` are the letters of the symbol alphabet.
- `SB(x1,...,xw)` is the coefficient of the string `x1...xw` at the front of
  the symbol (its first `w` letters). Weight-`w` strings are built by appending
  a letter to the independent strings of weight `w-1`.
- `E(x1,...,xw)` is the coefficient of the string `x1...xw` at the back of the
  symbol (its last `w` letters). Weight-`w` strings are built by prepending a
  letter to the independent strings of weight `w-1`.
- In both cases the letters are in the order in which they appear in the
  symbol.
- The prefixes are `fs` (frontspace), `phi2bs` (tr φ² backspace) and `phi3bs`
  (tr φ³ backspace).

## Functions

Below, `X` is one of the prefixes and `w` a weight.

- `apply_Xw_rels(x1,...,xn)` takes the letters of one string, applies the
  weight-`w` relations `Xw_rels` to its first `w` letters (frontspace) or its
  last `w` letters (backspaces), and leaves the other letters in place.
- `project2basis_Xw(expr)` applies the relations of weights 1, 2, ..., `w` in
  turn to every `SB(...)` (or `E(...)`) in `expr`. In the result, the first
  (or last) `w` letters of every string form an independent string of the
  weight-`w` basis.
- `append_fs_tail`, `prepend_phi2bs_head` and `prepend_phi3bs_head` are helpers
  of the `apply_..._rels` functions: they put the untouched letters back.

Example:

```
read "Reference/front_wt1-6":
project2basis_fs2(SB(c,b,a));     # returns SB(b,c,a)
```
