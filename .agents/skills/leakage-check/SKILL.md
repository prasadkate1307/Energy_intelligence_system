---
name: leakage-check
description: Checks forecasting features and data splits for target leakage. Use after changing features or training code. Do not use for UI or documentation work.
---
1. List every model input and the latest timestamp it uses.
2. Flag any input not available at the forecast origin.
3. Confirm the split is chronological and scalers are fitted on training data only.
4. Confirm the 60-minute target is 4 intervals ahead.
5. Report problems only. Do not change code without approval.