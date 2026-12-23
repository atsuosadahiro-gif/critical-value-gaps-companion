# Sharp local recovery of a tail coefficient from finitely many critical-value gaps

Atsuo Sadahiro · [Hexagon 2612.06391v1](https://hexagonmath.org/2612.06391v1) · Verification package v1.0.0

The submitted main.tex and all 18 ancillary files in anc/ are unchanged. See anc/README.json for the original commands and environment. The manifest alongside the ZIP covers the archive. The manifest inside covers the individual files.

## Reproduce the numerical checks

Extract QSPACE-LANGLANDS-02-P1-v1.0.0.zip. Run the following from its root in a fresh environment. The reference platform was Linux with CPython 3.12.16. Keep assertions enabled.

```sh
sha256sum -c SHA256SUMS
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements.txt
work=$(mktemp -d)
cp -R anc "$work/anc"
(cd "$work/anc" && sh -s) < run.sh > replay.txt && diff -u reference.txt replay.txt
cmp anc/budget.csv "$work/anc/budget.csv"
cmp anc/edge.csv "$work/anc/edge.csv"
```

The working copy preserves the original CSVs. The full run refits the model and compares it and four tables with the submitted data. The comparator uses relative tolerance 1e-9 and absolute tolerance 5e-12. check_tables.py checks Section 8. The remaining scripts test phase, poles, prefix, budget and edge calculations. Floating-point output can differ between platforms. For a shorter check with the saved fit, run python3 companion/reproduce.py from anc/.

These numerical tests do not certify the analytic proofs. OpenAI ChatGPT contributed extensively to the mathematical arguments, manuscript and numerical checks. See the manuscript for the disclosure.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
