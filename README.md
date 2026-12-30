# Conditional scalar bounds from four doublets in the three-dimensional O(2) bootstrap

Computational companion **R4-RC1** by [Will Strinz](https://orcid.org/0009-0007-7682-8284).

[Download the replay ZIP](./Helium-O2-R4-RC1-Replay.zip) for the paper, TeX source, integer witnesses, verification programs and reference reports.

The paper derives conditional bounds on neutral scalar dimensions from four-point crossing for a single O(2) doublet. Theorem 5 gives three alternatives to a hard charged-scalar gap. Each specifies a measure, an integration cutoff and an external-dimension interval. The helium comparison also requires thermal identification and hyperscaling. The positive degree-37 projection establishes feasibility only for the specified finite system.

## Verify the calculation

The SHA-256 of `Helium-O2-R4-RC1-Replay.zip` is

```text
2e5ebbd8401661b4fdbfead2c2119bd5edf6ca00c6b06fb11ec011541570bd11
```

Extract that ZIP into an empty directory. Use CPython 3.10 or later with assertions enabled and `python-flint==0.9.0` installed in the same environment. From the extracted directory, run the full serial replay with

```sh
python -I -B -u replay.py all
```

Allow several hours. Require exit code zero and `PASS R4-RC1 all`. For a short audit of saved evidence, run `python -I -B replay.py recorded`. That mode takes the recorded block signs as premises. The enclosed README and checklist describe the individual tests and their assumptions.

## Licensing

- [MIT](https://opensource.org/license/mit) covers the original verification programs, including Python code inside the nested archives.
- [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) covers the original manuscript, TeX, documentation, reports and certificate data.

See `LICENSE-CODE.txt` and `LICENSE-TEXT.md` inside the ZIP for terms and attribution. Third-party literature, runtimes and libraries retain their own terms.
