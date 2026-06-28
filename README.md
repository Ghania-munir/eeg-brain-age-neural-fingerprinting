# Resting-State EEG Neural Fingerprints of Aging
### Spectral analysis of 202 subjects from the LEMON Mind-Brain-Body Dataset

---

## Research Question

What resting-state EEG spectral features most reliably distinguish young 
(20-35) from elderly (55-80) brains, which brain regions drive this 
distinction, and are these signatures independent of mood and lifestyle confounders?

---

## Dataset

- **Source:** MPI-Leipzig Mind-Brain-Body (LEMON) Dataset
- **Subjects:** 202 healthy individuals (young n=137, elderly n=65)
- **Age groups:** Young adults (20-35 years) vs Elderly (55-80 years)
- **EEG:** 59-channel resting-state, eyes-closed condition, ~8 minutes
- **Metadata:** Age, gender, Hamilton depression scale, alcohol use (AUDIT)
- **Citation:** Babayan et al. (2019), Scientific Data

---

## Methods

### Feature Extraction (29 features per subject)
- **Band powers:** Delta (1-4Hz), Theta (4-8Hz), Alpha (8-13Hz), 
  Beta (13-30Hz), Gamma (30-45Hz) — relative power per channel
- **Regional analysis:** Frontal, Central, Parietal, Occipital regions
- **Alpha peak frequency:** Dominant frequency within alpha band
- **Theta/alpha ratio:** Cognitive aging marker
- **Frontal alpha asymmetry:** Mood-related lateralization index
- **Delta/alpha ratio:** Arousal and cognitive load marker

### Classification
Three classifiers evaluated with 5-fold stratified cross-validation:
Random Forest, Gradient Boosting, and SVM (RBF kernel)

### Confounder Analysis
Spearman correlations between key EEG features and metadata variables 
(Hamilton depression, AUDIT alcohol score) with FDR correction 
(Benjamini-Hochberg method)

---

## Results

### Finding 1 — High Classification Accuracy

| Classifier | Accuracy | ROC-AUC |
|---|---|---|
| Random Forest | 0.832 ± 0.045 | 0.873 ± 0.056 |
| Gradient Boost | 0.841 ± 0.027 | 0.875 ± 0.032 |
| SVM (RBF) | 0.841 ± 0.037 | **0.913 ± 0.046** |

Chance level: 32.2% (elderly proportion)

### Finding 2 — Spectral Aging Fingerprint

Top correlations with age (all p < 0.001):

| Feature | r | Direction |
|---|---|---|
| Central beta power | +0.573 | Increases with age |
| Mean beta power | +0.522 | Increases with age |
| Frontal beta power | +0.503 | Increases with age |
| Parietal beta power | +0.490 | Increases with age |
| Frontal theta power | -0.487 | Decreases with age |
| Central theta power | -0.426 | Decreases with age |
| Alpha peak frequency | -0.203 | Decreases with age (p=0.0037) |

**Key pattern:** Beta power elevation is consistent across ALL brain 
regions, while theta decline is concentrated frontally — suggesting 
distinct regional mechanisms underlying neural aging.

### Finding 3 — Independence from Confounders
No EEG aging feature survived FDR correction when correlated with 
Hamilton depression scores or AUDIT alcohol use scores. This confirms 
that the beta elevation and theta decline reflect neural aging 
specifically, not mood or lifestyle factors.

---

## Key Figure

![EEG Aging Fingerprints](eeg_aging_fingerprints.png)

*Top row: Classifier performance (SVM ROC-AUC=0.913), feature importance 
ranking, central beta vs age scatter. Bottom row: Frontal theta vs age, 
alpha peak frequency vs age, theta/alpha ratio comparison.*

---

## Conclusion

Resting-state EEG provides a reliable spectral fingerprint of neural 
aging, achieving 91.3% ROC-AUC with simple band-power features. 
The dominant signature — beta elevation across all regions combined 
with frontal theta decline — is robust across classifiers and 
independent of depression and alcohol use confounders.

The regional specificity of these effects (central beta strongest, 
frontal theta decline) suggests distinct neural mechanisms: widespread 
cortical hyperactivation in aging combined with selective frontal 
cognitive slowing — with direct implications for non-invasive 
biomarker development for cognitive aging assessment.

---

## Clinical Relevance

These findings support resting-state EEG as a low-cost, non-invasive 
biomarker for neural aging — potentially useful for early detection 
of cognitive decline trajectories in clinical settings where MRI 
is unavailable or impractical.

---

## Tools and Libraries
- Python 3.12
- MNE-Python 1.12.1
- pycrostates (LEMON data loader)
- scikit-learn (classification)
- scipy, statsmodels (statistics, FDR correction)
- pandas, matplotlib, seaborn

---

## How to Reproduce

git clone https://github.com/Ghania-munir/eeg-aging-neural-fingerprints
cd eeg-aging-neural-fingerprints
pip install mne pycrostates pymatreader scikit-learn scipy statsmodels matplotlib seaborn
jupyter notebook EEG_Brain_Age_Neural_Fingerprinting.ipynb

Data downloads automatically via pycrostates from the LEMON FTP server.

---

## SOP Summary

Extracted 29 resting-state EEG spectral features from 202 subjects 
in the LEMON Mind-Brain-Body dataset, demonstrating that young and 
elderly brains are separable with 91.3% ROC-AUC using an SVM classifier. 
Central beta elevation (r=+0.573) and frontal theta decline (r=-0.487) 
emerged as the dominant aging signatures — independent of depression 
and alcohol use confounders — supporting resting-state EEG as a 
non-invasive biomarker for neural aging with potential clinical 
applications in cognitive decline screening.
