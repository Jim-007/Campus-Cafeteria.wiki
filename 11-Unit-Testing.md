## 11.1 Results
The project has **63 tests**. The command coverage run --source=accounts,menu,orders,kitchen manage.py test followed by coverage report showed **94% statement coverage** (710 statements, 44 not run, excluding tests, migrations and app config). The only file at 0% is the seed_menu data helper. 

![Screenshot 1](images/11-unit-testing-01.png)
## 11.2 Quality: the four kinds of case

| Kind | Test | What it verifies |
| --- | --- | --- |
| Normal | test_counter_checkout_creates_order | The full student flow creates an order and empties the cart |
| Normal | test_staff_moves_order_through_all_steps | Accept, prepare, ready and handed over update the status in order |
| Boundary | test_exact_stock_is_allowed | Ordering exactly the remaining stock works and leaves zero |
| Boundary | test_slot_full_at_limit_and_cancelled_frees_it | A slot is open one order below the limit, full at the limit, and a cancelled order frees it |
| Invalid input | test_cannot_order_more_than_stock | One more than the stock is refused and nothing is saved |
| Invalid input | test_duplicate_email_is_rejected | The same email cannot register twice, even with different letters |
| Invalid input | test_price_must_be_positive | A zero price is refused |
| Exceptional | test_failed_payment_cancels_order_and_returns_stock | A payment failure cancels the order and restores the stock |
| Exceptional | test_status_must_follow_the_order | Skipping a step, or changing a finished order, raises an error |
| Security | test_cannot_register_as_admin | The admin role cannot be chosen at registration |
| Security | test_students_only_see_their_own_orders | Another student's order returns 404 |

## 11.3 Two example tests

```python
def test_exact_stock_is_allowed(self):
    """Boundary: ordering exactly the stock works and leaves zero."""
    self.place(qty=5)
    self.item.refresh_from_db()
    self.assertEqual(self.item.stock, 0)

def test_cannot_order_more_than_stock(self):
    """Boundary: asking for one more than the stock is refused."""
    with self.assertRaises(OrderError):
        self.place(qty=6)
    self.assertEqual(Order.objects.count(), 0)
```
