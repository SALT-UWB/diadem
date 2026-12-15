# diadem
Ukázkový kód k datasetu DigiDiaDem Speech-Cognitive Dataset (DSCD) – projekt TAČR TQ01000332.

## Notebooky

| Notebook | Dataset | Účel |
|---|---|---|
| [`DSCD-CZ/Diadem_ieee_demo.ipynb`](DSCD-CZ/Diadem_ieee_demo.ipynb) <br> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SALT-UWB/diadem/blob/main/DSCD-CZ/Diadem_ieee_demo.ipynb) | DSCD-CZ-2 (371 vyšetření), http://hdl.handle.net/11234/1-6043 | experimenty z článku v IEEE Access: klasifikace podle řečových příznaků jednotlivých úloh, bez demografie i s ní, na pevném rozdělení train/test i křížovou validací (hlavní výsledek odpovídá tab. 7 a 8 článku) |
| [`DSCD-CZ/DigiDiadem_demo.ipynb`](DSCD-CZ/DigiDiadem_demo.ipynb) <br> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SALT-UWB/diadem/blob/main/DSCD-CZ/DigiDiadem_demo.ipynb) | DSCD-CZ v1 (268 vyšetření), http://hdl.handle.net/11234/1-5912 | výukový notebook k přednášce „Strojové učení pod lupou: praktický úvod na příkladu screeningu kognitivních poruch“ (LF MU, 2025) |

Notebooky pracují s **různými verzemi datasetu**, jejich výsledky proto nejsou přímo srovnatelné.

Data nejsou součástí repozitáře. Každý notebook si při prvním spuštění stáhne svou verzi datasetu z LINDAT do `DSCD-CZ/data/DSCD-CZ-2`, resp. `DSCD-CZ/data/DSCD-CZ-1` (adresář je v `.gitignore`).

## Spuštění

```bash
pip install -r requirements.txt jupyterlab
jupyter lab
```

V Google Colab stačí otevřít odkaz „Open in Colab“ u notebooku.

`Diadem_ieee_demo.ipynb` používá u logistické regrese solver `liblinear`, aby výsledky odpovídaly článku. scikit-learn ho od verze 1.10 označuje za zastaralý a ve verzi 1.12 ho má odstranit, proto `requirements.txt` omezuje verzi scikit-learn na `<1.12`.

Před commitem notebooku je vhodné spustit „Restart kernel & Run all“, aby uložené výstupy odpovídaly kódu.

## Citace
L. Šmídl et al., „The DigiDiaDem Speech-Cognitive Dataset: Initial Experiments on Detecting Cognitive Impairments From Speech“, IEEE Access, 2026, doi:[10.1109/ACCESS.2026.3662045](https://doi.org/10.1109/ACCESS.2026.3662045).

## Licence
Kód: Apache License 2.0 (viz [LICENSE](LICENSE)).
Data: CC BY-NC-ND 4.0 (pouze nekomerční výzkumné použití). Data nejsou součástí repozitáře, stahují se z LINDAT.
