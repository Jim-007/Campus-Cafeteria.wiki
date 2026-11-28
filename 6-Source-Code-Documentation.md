**Tool:** Sphinx with the autodoc and napoleon extensions, which build HTML documentation from the docstrings.
## 6.1 Installation and setup

```
pip install sphinx
sphinx-quickstart -q -p "Campus Cafeteria" -a "Your Team Name" -r 1.0 --no-sep apidocs
```

Replace apidocs/conf.py with:

```python
import os
import sys

import django

sys.path.insert(0, os.path.abspath('..'))
os.environ['DJANGO_SETTINGS_MODULE'] = 'cafeteria.settings'
django.setup()

project = 'Campus Cafeteria'
author = 'Your Team Name'
extensions = ['sphinx.ext.autodoc', 'sphinx.ext.napoleon', 'sphinx.ext.viewcode']
html_theme = 'alabaster'
exclude_patterns = ['_build']
```

Replace apidocs/index.rst with:

```
Campus Cafeteria
================

.. toctree::
   :maxdepth: 2

   modules
```

Generate and build (run from the project root):

```
sphinx-apidoc -f -o apidocs . manage.py cafeteria apidocs .venv "*/migrations*" "*/tests*" "*/test_*"
cd apidocs
sphinx-build -b html . _build/html
```

Open apidocs/_build/html/index.html in a browser. Add apidocs/_build/ to .gitignore.
## 6.2 Documentation format and conventions
- **Format:** Google style docstrings, which napoleon reads. A short summary line, then Args:, Returns: and Raises: sections.

- Every module, class and public function has a docstring.

- The first line is one sentence in the present tense, ending with a full stop.

- Describe behaviour and rules, not the code line by line.
## 6.3 Sample documented code
The project's docstrings are short. For the report, show one function documented in the full Google style:

```python
@transaction.atomic
def place_order(user, lines, slot, method, instructions=''):
    """Create an order from cart lines.

    Checks the slot and stock, saves the order, lowers the stock and
    starts the payment. Counter payments are visible to staff straight
    away; online ones wait until paid.

    Args:
        user: The student placing the order.
        lines: Cart lines, each with an item and a quantity.
        slot: The chosen TimeSlot.
        method: A payment method key such as 'bkash' or 'counter'.
        instructions: Optional note for the kitchen (max 200 characters).

    Returns:
        The saved Order.

    Raises:
        OrderError: If the cart is empty, the slot is full or past, or an
            item is sold out.
    """
```
     """
## 6.4 Generated output
![Screenshot 1](images/6-source-code-documentation-01.png) ![Screenshot 2](images/6-source-code-documentation-02.png)
