# Mathematical Relational Operators Using Silicon Photonics

Experimental data for the paper *Mathematical Relational Operators Using Silicon Photonics*, submitted to the IEEE Journal of Selected Topics in Quantum Electronics.

A single 4×4 silicon photonic crossbar (Xbar), fabricated in imec's iSiPP50G platform, performs the equality (=, ≠) and inequality (≥, ≤) relational operators at 20 Gb/s by changing only the symbol encoding. This repository holds the time traces, eye diagrams and error-rate results behind Figs. 4 and 5 of the paper.

| Folder | Operation | Paper figure |
| --- | --- | --- |
| [`Equality Check`](Equality%20Check/) | Equality check, 6 stored words | Fig. 4 |
| [`Inequality Check`](Inequality%20Check/) | Inequality check, 6 threshold functions | Fig. 5 |

## Repository structure

```
.
├── Equality Check/
│   ├── Equality check.txt     Q-factors, BERs and SERs
│   ├── Eye Diagrams/          inputs and outputs, PDF + PNG
│   └── Time traces/           inputs and outputs, PDF
└── Inequality Check/
    ├── Inequality check.txt   Q-factors, BERs and SERs
    ├── Eye diagrams/          inputs and outputs, PDF + PNG
    └── Time traces/           inputs and outputs, PDF + JPG
```

All plots were generated with Matplotlib. The PDF files are vector versions, and the PNG and JPG files are raster copies of the same plots.

- **Time traces** show the normalized optical power against the sample index. The equality output traces overlay the ideal (expected) signal on the measured one.
- **Eye diagrams** show the measured signal density over two symbol periods.

## File naming

| File name | Meaning in the paper |
| --- | --- |
| `MOD X1`, `MOD X2`, `MOD X3`, `MOD X4` | Encoded inputs X₁, X₁\*, X₂ and X₂\* driving the EAMs of Xbar rows 1 to 4 |
| `00`, `01`, `10`, `11`, `Χρ`, `ρΧ` (eye diagrams) and `case_00` … `case_ρΧ` (time traces) | Xbar output for each stored word in the equality check. `case_Xp` stands for Xρ. |
| `str. greater than N` | Output of the threshold function ≥N in the inequality check |
| `str. smaller than N` | Output of the threshold function ≤N in the inequality check |

## Measurement conditions

- 20 Gb/s line rate for all inputs and outputs.
- Continuous-wave laser at 1563 nm, coupled into the chip.
- Input sequences from an arbitrary waveform generator, amplified and applied to the four high-speed SiGe EAMs of the Xbar rows.
- Stored words and threshold functions set through the slow EAMs and thermo-optic phase shifters of the Xbar columns.
- Outputs amplified by an EDFA, filtered by an optical bandpass filter and recorded with a photodiode and a sampling oscilloscope.
- BER and SER calculated statistically from the distributions of the eye diagrams.

## Results

### Equality check (Fig. 4)

Inputs, from [`Equality check.txt`](Equality%20Check/Equality%20check.txt)

| Input | Q-factor | BER |
| --- | --- | --- |
| X₁ (`MOD X1`) | 7.3 | 1.8×10⁻¹³ |
| X₁\* (`MOD X2`) | 8.53 | 7.32×10⁻¹⁸ |
| X₂ (`MOD X3`) | 6.5 | 5.97×10⁻¹¹ |
| X₂\* (`MOD X4`) | 7.8 | 3.63×10⁻¹⁵ |

Xbar outputs

| Stored word | SER |
| --- | --- |
| 00 | 1.21×10⁻⁶ |
| 01 | 4.89×10⁻⁵ |
| 10 | 8.17×10⁻⁶ |
| 11 | 1.39×10⁻⁴ |
| Xρ | 5.78×10⁻⁶ |
| ρX | 1.47×10⁻⁵ |

### Inequality check (Fig. 5)

Inputs, from [`Inequality check.txt`](Inequality%20Check/Inequality%20check.txt)

| Input | Q-factor | BER |
| --- | --- | --- |
| X₁ (`MOD X1`) | 7.0 | 1.4×10⁻¹² |
| X₁\* (`MOD X2`) | 7.2 | 2.8×10⁻¹³ |
| X₂ (`MOD X3`) | 8.25 | 7.92×10⁻¹⁷ |
| X₂\* (`MOD X4`) | 8.31 | 4.79×10⁻¹⁷ |

Xbar outputs

| Threshold function | Output levels | Error rate |
| --- | --- | --- |
| ≥0 | Constant zero | No errors (all-zero weight vector) |
| ≥1 | 2 | BER 2.52×10⁻¹¹ (Q = 6.6) |
| ≥2 | 3 | SER 2.8×10⁻⁵ |
| ≤0 | 3 | SER 9.34×10⁻⁵ |
| ≤1 | 2 | BER 2.96×10⁻¹⁴ (Q = 7.5) |
| ≤2 | Constant zero | No errors (all-zero weight vector) |

## Related publication

The equality-check measurements were first reported in

A. Prapas *et al.*, "20 Gb/s quaternary content addressable memory using silicon photonics," in *Proc. Eur. Conf. Opt. Commun. (ECOC)*, 2025, pp. 1–4, doi: [10.1109/ECOC66593.2025.11263399](https://doi.org/10.1109/ECOC66593.2025.11263399).

## Citation

If you use these data, please cite the paper.

```bibtex
@article{prapas2026relational,
  author  = {Prapas, A. and Moschos, T. and Tsakyridis, A. and Kovaios, S. and Tsamis, G. and
             London, Y. and Buonanno, L. and Tossoun, B. and Van Vaerenbergh, T. and
             Pleros, N. and Moralis-Pegios, M.},
  title   = {Mathematical Relational Operators Using Silicon Photonics},
  journal = {IEEE Journal of Selected Topics in Quantum Electronics},
  year    = {2026},
  note    = {Submitted}
}
```

## Acknowledgment

This work was supported by the European Union's Horizon Europe project GATEPOST (101120938) and the Hellenic Foundation for Research and Innovation (H.F.R.I.) under the 3rd Call for H.F.R.I. Research Projects to Support Faculty Members and Researchers, project DeepL² (Project Number 25953).

## Contact

Antonios Prapas, Department of Informatics, Aristotle University of Thessaloniki, Greece (antoniosp@csd.auth.gr)
