## 4.1 Pattern chosen
**Model-View-Template (MVT)**, Django's version of Model-View-Controller (MVC), with an added **service layer**.

| MVC part | In this project | Example |
| --- | --- | --- |
| Model | models.py | Order, MenuItem, Payment |
| View (screen) | templates/*.html | templates/kitchen/_queue.html |
| Controller | views.py plus Django URL routing | orders/views.py::checkout |
| Business rules | services.py | orders/services.py::place_order |

## 4.2 Why this pattern
- It is the native structure of Django, so the framework's tools (admin, forms, authentication, migrations) work without workarounds.

- It separates data, screens and logic, so four members could work on different apps with few merge conflicts.

- The service layer keeps rules such as stock checks, slot limits, status order and refunds in one place. Views stay short, and the rules are tested directly without a web browser.

- Heavier patterns such as CQRS or ECB add classes and queues that a project of this size does not need.
## 4.3 How it is implemented: one request through the layers
1. The student presses **Place order**; the URL orders/checkout/ routes to the view checkout.

2. The view reads the cart and the form values, then calls services.place_order(...).

3. The service opens a database transaction, locks the slot and the items, checks stock and slot space, saves Order, OrderItem and Payment, lowers the stock, and creates the staff notifications.

4. If any rule fails, it raises OrderError; the transaction rolls back and the view shows the message.

5. On success the view redirects to a template that renders the order.
