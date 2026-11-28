## 9.1 Tools
- **GitHub pull request reviews:** every change was reviewed by a teammate before merging (branch protection requires one approval).

- **flake8:** style and error checks.
## 9.2 Findings (at least five)
Record only issues your own scan reports. A flake8 run on the delivered code reported 12 findings, so you will likely see these kinds of issues:

| # | Finding | Type | Corrective action |
| --- | --- | --- | --- |
| 1 | **[File and line]** unused import (F401), for example Payment in kitchen/tests.py | Code smell | Remove the import |
| 2 | **[File and line]** unused import (F401) in orders/tests.py | Code smell | Remove the import |
| 3 | **[File and line]** line longer than 110 characters (E501), for example orders/models.py line 86 | Style | Wrap the line |
| 4 | **[Sonar finding]** hard-coded password in test files | Security hotspot | Accepted: test-only data, or move to a constant |
| 5 | **[Sonar finding]** DEBUG = True and the secret key in settings.py | Security hotspot | Read both from environment variables for production |
