# Team 05 — Lab 08 workspace

Leader: **M3 @tree312-coder**. Reference: [instructor Lab 08 materials](https://github.com/CSC10014-at-fit-hcmus/public_materials/tree/main/lab08).

This folder is a **verbatim snapshot** of the instructor's Lab 08 `starter/`, `practice/`, and `worksheets/`. It lives in a separate folder because the team's existing repository root still contains the Lab 02 assistant (`src/assistant/`), whereas the Lab 08 starter uses `src/assistant_core/` and `src/assistant_api/`. **Do not run Lab 08 commands from the repository root.**

## Windows PowerShell setup
```powershell
cd lab08/starter
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install -e .
Copy-Item .env.example .env
python -m pytest -q
python redteam/run_redteam.py
```

## Practice
```powershell
cd ../practice
python -m pytest -q test_grades_utils.py
```

## Work allocation
- **M1 @vinhdu1233-tech:** G1 injection guard — #55.
- **M2 @TuanTu2205:** three Week-7 regression tests — #56.
- **M3 @tree312-coder (leader):** starter integration, PR review, final verification — #54.
- **M4 @dmdung2520:** partner-team red-team cases and exchange — #57.
- **M5 @fumeneko:** security tests and tested mitigations — #58.
- **M6 @lnmthi:** failure catalogue, red-team exchange docs, H1/H2 — #59.

## Branch workflow
1. First merge the M3 starter-import PR (issue #54) into `main`; other member branches **must be created from main after this merge** (or based on the M3 branch with explicit coordination).
2. Each member edits only their assigned files; submit a PR with linked issue and test evidence.
3. For failures: reproduce, add failing regression test, implement mitigation, rerun and record proof.
4. Leader reviews and merges G1, regression tests, red-team cases and at least three **tested** mitigations.
5. After all passing checks and documentation, create tag `v0.8-tested` and submit PR/tag links according to the Lab 08 instructions.

## Expected baseline (from instructor tutorial, **not independently verified for this branch**)
- The unmodified starter has intentionally failing prompt-injection tests until G1 is implemented.
- The separate practice contains three intentionally seeded bugs.
- Do not mistake those intentional failures for an import issue; do not report a green suite until actually executed.

## Security
Use only placeholder secrets, local/staging systems with permission, no real personal data, and no request flooding.
