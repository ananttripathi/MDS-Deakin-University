# Contributing to MDS – Deakin University

This repo hosts **course projects** from the [Master of Data Science (Global)](https://www.mygreatlearning.com/ms-data-science-deakin-programme) — Deakin University × Great Learning.

---

## Adding a New Project

1. Create a folder under `projects/`, e.g. `projects/module-ml-regression/` or `projects/capstone/`.
2. Add a **`README.md`** (objective, how to run, dependencies) and **`requirements.txt`**.
3. Add your code (notebooks, scripts, etc.).
4. Optionally add an entry in `projects/README.md`.

---

## Running a Project

Each project has its own `README.md` and `requirements.txt`. Typical setup:

```bash
cd projects/<project-name>
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Follow the project-specific README for data and run instructions.

---

## Programme Links

- **Programme:** [MDS – Deakin × Great Learning](https://www.mygreatlearning.com/ms-data-science-deakin-programme)
- **Deakin MDS (Global):** [Deakin University](https://www.deakin.edu.au/course/master-data-science-global-international)

---

## Questions

Open a [GitHub Issue](https://github.com/ananttripathi/MDS-Deakin-University/issues).
