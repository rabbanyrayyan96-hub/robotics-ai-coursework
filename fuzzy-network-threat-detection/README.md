# Network Threat Detection with Mamdani Fuzzy Logic

**Paper:** *An Intelligent Network Threat Detection System Using Fuzzy Logic* (`Laporan_Fuzzy_IDS.docx`, English). Artificial Intelligence final project, Group 12.

## Problem
Can a *simple* Mamdani fuzzy inference system, with only three flow features and eight rules, separate normal and attack traffic, and does the rule polarity usually assumed in the fuzzy-IDS literature hold on real data?

## Approach
- Data: CIC-IDS style benchmark, 851,388 flows, 53 features, binary label; 5,000 cleaned samples (`random_state=42`)
- Features: Flow Duration, Flow Packets/s, Flow Bytes/s, rescaled with a **rank-percentile transform** (min-max squashed >90% of the data near zero because of heavy skew)
- System: Low/Medium/High membership functions, 8 IF-THEN rules, centroid defuzzification, risk score >= 60 means attack
- Key step: a **correlation analysis against the attack label** before writing the rules. Duration correlated positively (+0.32), packets/s and bytes/s negatively. This points to slow port-scan behaviour, the opposite of the usual flood/DoS assumption

## Results

| Rule base | Accuracy |
|---|---|
| Initial, flood/DoS-style assumptions | 49.42% (about random) |
| Empirically validated polarity | **67.24%** (precision 0.7376, recall 0.5344 for the Attack class) |

Conclusion: validating rule polarity against data matters far more than assuming it from the literature, though a three-feature, eight-rule system is not production-ready.

## Files
- `Laporan_Fuzzy_IDS.docx`: full paper
- `File_Pendukung.pdf`: cover page with team list and a link to the supporting files (code and data) on Google Drive

## Stack
Python, scikit-fuzzy, scikit-learn

## Team
Benaya Joma Pangellah, Rachel Pinandhita, Rayyan Rabbani Basith, Zill Fauzi Ramadhani
