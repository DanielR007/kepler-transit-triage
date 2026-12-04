# Kepler Transit Triage

A machine learning study by Daniel Rothman, UC Santa Cruz. Given the measurements for an existing Kepler signal, can a small neural network help decide which signals to review first?

**[Open the interactive demo](https://danielr007.github.io/kepler-transit-triage/)**

**[Read the illustrated project report](Kepler_Transit_Triage_Report.pdf)**

Start with **K01751.01** and switch between **Transit close-up** and **Full orbit**. Then pick **K00502.01** to see a convincing transit-like dip the catalog flagged as a false positive.

## Results on unseen stars

The test set contained 1,612 signals from 1,390 stars held out of training and validation. Both models used the same transit and host-star measurements. At cutoffs set on the validation set, the neural model sent **75 fewer signals to review**, a **7.2% smaller queue**, while retaining one fewer catalog candidate.

| Test result | Neural model | Matched logistic regression |
| --- | ---: | ---: |
| ROC-AUC | **0.927** | 0.861 |
| Signals sent to review | **960** | 1,035 |
| Catalog candidates retained | 758 of 808 | 759 of 808 |
| Catalog false positives set aside | **602 of 804** | 528 of 804 |

## How it works

The classifier is a small NumPy neural network trained on the Kepler DR25 catalog. It uses transit measurements such as period, depth, duration, and signal-to-noise, plus four host-star measurements. A Gaussian mixture fitted with expectation maximization groups transit profiles without catalog labels. Comparing errors across those groups helps explain when the classifier struggles.

For example, signal **K00502.01** has a visible dip in the measured light curve and a high model score. Kepler flagged a mismatch in where the dip appeared on the detector and a timing match with another signal. The report shows how those checks can change the interpretation of a plausible-looking dip.

This is an offline review experiment using existing Kepler catalog dispositions. The test measures how well the model prioritizes those signals. Planet confirmation requires independent evidence.

[Kepler catalog and documentation](https://exoplanet.ipac.caltech.edu/docs/Kepler_KOI_docs.html)
