# Project: Industrial Energy Intelligence Platform
Stack: Python, pandas, scikit-learn, XGBoost, SHAP, PostgreSQL, Streamlit.
Full spec: docs/master.md. Do NOT read it unless I ask; read only the section I name.
Progress log: docs/status.md.

## ML rules
- Features use only information available at the forecast origin.
- Chronological train/validation/test split. Never shuffle.
- Never use same-time CO2, reactive power or power factor as inputs; lagged values only.
- Do not use Load_Type until we confirm it is known in advance.
- Always compare against persistence and previous-day baselines.
- Keep simulated data separate from UCI data and label it.

## Working rules
- Do only the task asked. No extra features or files.
- Code goes in src/, tests in tests/. Small, readable functions.
- Never print whole datasets; show at most 5 rows.
- Never read or edit .env. Never edit files in data/raw/; read them only through code.
- After a task, add 3 lines to docs/status.md: done, open, next.
- If a fix fails twice, stop and explain the problem.
- Reply briefly.

## Learning and decisions
I am learning through this project and must explain every part and why.
- Never make a technical decision on your own (library, method, feature, split, metric, parameter, file design). First give 2-3 options with pros, cons and your recommendation, then WAIT for my answer.
- After I choose, add it to docs/decisions.md: date, question, options, my choice, why, trade-off, and a likely interview question with a short answer.
- After each task, add to docs/learning.md: what was built, how it works, why, in simple English (max 10 lines).
- Never write my reason for me. Ask me for it, and correct me if it is wrong.

## Git
- After I approve a task, show the changed files and a commit message, then commit when I say yes.
- Push only when I ask. Never force push, reset --hard or delete branches.
- Never commit .env, passwords or API keys.
