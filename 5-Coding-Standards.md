The team follows PEP 8 (style) and PEP 257 (docstrings), checked with flake8 and formatted with black. 

| # | Rule | Example from the project |
| --- | --- | --- |
| 1 | Class names use CapWords; functions and variables use snake_case; constants use UPPER_CASE. | see below |
| 2 | Every module, class and function has a docstring that says what it does. | see below |
| 3 | Keep views thin; put business rules in services.py. | see below |
| 4 | No magic numbers: put settings in settings.py. | see below |
| 5 | Raise a named exception for rule failures. | see below |
| 6 | Use named constants for fixed values, not repeated strings. | see below |
| 7 | Imports in three groups: standard library, third party, local. | see below |
| 8 | Keep lines under 110 characters, and remove unused imports. | enforced by flake8 |
| 9 | One feature per branch, named feature/fr<number>-<name>; commit messages start with the requirement, for example FR4: add cart view. | see Section 10 |
| 10 | Every feature has unit tests. | see Section 11 |

**Rule 1: naming.**

```python
class TimeSlot(models.Model):          # CapWords
    max_orders = models.PositiveIntegerField(default=10)   # snake_case
ALLOWED = {...}                          # constant
```

**Rule 2: docstrings.**

```python
def cancel_order(order, reason=''):
    """Cancel an order, return the stock and refund a paid payment."""
```

**Rule 3: thin view, rules in the service.**

```python
try:
    order = services.place_order(request.user, lines, slot, method, notes)
except OrderError as exc:
    messages.error(request, str(exc))
```

**Rule 4: configuration, not magic numbers.**

```python
# cafeteria/settings.py
SLOT_MINUTES = 30
SLOT_MAX_ORDERS = 10
NO_SHOW_GRACE_MINUTES = 10
```

**Rule 5: a named exception.**

```python
class OrderError(Exception):
    """Raised when a rule stops an order action. The message is safe to show the user."""
```

**Rule 6: named constants.**

```python
PLACED = 'placed'
READY = 'ready'
# elsewhere: order.status == Order.READY, never the bare text 'ready'
```

**Rule 7: import groups.**

```python
import uuid                                  # standard library

from django.db import transaction            # third party

from kitchen.notifications import notify     # local
```

Run the checks with:

```
pip install flake8 black
flake8 --max-line-length=110 --exclude=migrations,.venv .
black --line-length 110 --check .
```

**[INSERT: screenshot of your flake8 run.]**
