## 2.1 Overall Design
The system is a Django web application with four apps and a shared template layer.

| App | Responsibility |
| --- | --- |
| accounts | Custom user with role, registration, login, access control |
| menu | Menu items, menu page, owner screens, sales report |
| orders | Cart, pickup slots, orders, payments, student screens, business rules |
| kitchen | Staff queue, order actions, notifications |

## 2.2 UML Use Case Diagram
![Screenshot 1](images/2-sds-01.png)

UML use case diagram · 5 actors, 16 use cases

Each line joins an actor to a use case it performs. The Payment Gateway takes part only in Choose Payment Method, and the system itself sends notifications. Place Order includes Select Food Items, Select Time Slot, and Choose Payment Method.
## 2.3 Use Case Narratives
Use case IDs UC01 to UC11 come from the team's analysis draft; UC12 to UC16 cover the tracking, status, menu management, notification, and report requirements. Every use case except Register and Login needs the user to be logged in.

| Use Case ID: UC01 |
| --- |
| **Use Case Name:** Register |
| **Issued By:** Student/User, Cafeteria Staff, Cafeteria Owner |
| **Description:** The user creates a new account by providing personal details and a role. |
| **Pre Condition:** The system is running and the user has no account and is not logged in. |
| **Post Condition:** A new user account is created with the chosen role. |
| **Basic path:** User opens the registration form → enters name, ID, email, role, and password (staff and owner also enter the access code) → system validates the details → system saves the account → success message is shown. |
| **Alternative path:** Email already exists → system shows an error. Access code is wrong → system refuses a staff or owner account. Input is invalid or passwords differ → system highlights the fields. |

| Use Case ID: UC02 |
| --- |
| **Use Case Name:** Login |
| **Issued By:** Student/User, Cafeteria Staff, Cafeteria Manager |
| **Description:** The user logs in to the system with registered credentials. |
| **Pre Condition:** The user has a registered account and the system is running. |
| **Post Condition:** The user is authenticated and sees the start page for their role. |
| **Basic path:** User opens the login page → enters username and password → system verifies the credentials → system opens the menu (student), order queue (staff), or sales report (owner). |
| **Alternative path:** Credentials are wrong → system shows an error and asks the user to retry. |

| Use Case ID: UC03 |
| --- |
| **Use Case Name:** Logout |
| **Issued By:** Student/User, Cafeteria Staff, Cafeteria Manager |
| **Description:** The user ends the current session securely. |
| **Pre Condition:** The user is logged in to the system. |
| **Post Condition:** The session is ended and access is removed. |
| **Basic path:** User clicks Sign out → system ends the session → system redirects to the login page. |
| **Alternative path:** Session already expired → system redirects to the login page. Request fails → user stays logged in and an error is shown. |

| Use Case ID: UC04 |
| --- |
| **Use Case Name:** View Menu |
| **Issued By:** Student/User |
| **Description:** The user browses the available food items and their details. |
| **Pre Condition:** The user is logged in to the system. |
| **Post Condition:** Menu items with price, availability, and dietary tags are displayed. |
| **Basic path:** User opens the menu → system retrieves the items → system displays them grouped by category → user may search or filter by category and dietary tag. |
| **Alternative path:** No item matches the search → system shows "No items match your search". |

| Use Case ID: UC05 |
| --- |
| **Use Case Name:** Select Food Items |
| **Issued By:** Student/User |
| **Description:** The user chooses food items and quantities for the cart. |
| **Pre Condition:** The user is logged in and the menu is displayed. |
| **Post Condition:** The selected items are in the cart with an updated total. |
| **Basic path:** User presses Add to cart on an item → system adds it → user opens the cart → changes quantities → system updates the total. |
| **Alternative path:** Item is sold out → system does not add it and shows a message. Quantity set to 0 → item is removed. |

| Use Case ID: UC06 |
| --- |
| **Use Case Name:** Select Time Slot |
| **Issued By:** Student/User |
| **Description:** The user chooses a pickup time slot. |
| **Pre Condition:** The user is logged in and the cart is not empty. |
| **Post Condition:** A pickup time slot is reserved for the order. |
| **Basic path:** User opens checkout → system shows upcoming 30-minute slots with places left → user picks a slot → system reserves it when the order is placed. |
| **Alternative path:** Slot is full or has started → system refuses it and the user picks another. User does not collect within 10 minutes after the slot starts → the no-show command cancels the order. |

| Use Case ID: UC07 |
| --- |
| **Use Case Name:** Place Order |
| **Issued By:** Student/User |
| **Description:** The user reviews the cart and places the order. |
| **Pre Condition:** The user is logged in, the cart is not empty, and a slot and payment method are chosen. |
| **Post Condition:** The order is saved with an order ID and status Placed, and the stock is lowered. |
| **Basic path:** User presses Place order → system checks the slot and stock → system saves the order and starts the payment (UC08) → system sends notifications (UC15) → order page is shown. |
| **Alternative path:** An item sold out or the slot is full → system shows an error and saves nothing. |

| Use Case ID: UC08 |
| --- |
| **Use Case Name:** Choose Payment Method |
| **Issued By:** Student/User, Payment Gateway |
| **Description:** The user selects how to pay for the order. |
| **Pre Condition:** The order is in the checkout stage. |
| **Post Condition:** The payment method is saved and the payment is Pending (counter) or Paid. |
| **Basic path:** System shows the methods (Visa/Mastercard, bKash, Nagad, Rocket, pay at counter) → user selects one → for online methods the gateway page is shown → user presses Pay now → system records the payment and a reference. |
| **Alternative path:** Payment fails → the order is cancelled, the stock returns, and the user is not charged. Pay at counter → payment stays Pending until staff hand the food over. |

| Use Case ID: UC09 |
| --- |
| **Use Case Name:** Cancel Order |
| **Issued By:** Cafeteria Staff (a student may cancel while the order is still Placed) |
| **Description:** An order is cancelled when a requested item cannot be prepared. |
| **Pre Condition:** The user is logged in and the order is not yet Collected or Cancelled. |
| **Post Condition:** The order is Cancelled, the stock returns, a paid payment is refunded, and the student is notified. |
| **Basic path:** Staff open the order in the queue → enter a reason → press Cancel → system updates the status, returns the stock, refunds any payment, and sends notifications (UC15). |
| **Alternative path:** No reason is written → system refuses. Order is already Collected or Cancelled → system refuses. |

| Use Case ID: UC10 |
| --- |
| **Use Case Name:** Confirm Pickup |
| **Issued By:** Student/User |
| **Description:** The user confirms that the order has been collected. |
| **Pre Condition:** The order status is Ready for Pickup. |
| **Post Condition:** The order status is Collected. |
| **Basic path:** User opens the order → presses I collected my food → system sets the status to Collected. |
| **Alternative path:** Order is not Ready → system refuses. User does not confirm → staff press Handed over (UC13). |

| Use Case ID: UC11 |
| --- |
| **Use Case Name:** Receive Order |
| **Issued By:** Cafeteria Staff |
| **Description:** Staff receive and accept a new order. |
| **Pre Condition:** Staff are logged in and an order has been placed (and paid, if online). |
| **Post Condition:** The order is Accepted and stays in the preparation queue. |
| **Basic path:** Staff open the queue → system shows new orders sorted by pickup time with an alert → staff review the items and notes → staff press Accept → system sets the status to Accepted. |
| **Alternative path:** No orders → system shows "No open orders". Order was cancelled meanwhile → system refuses the change. |

| Use Case ID: UC12 |
| --- |
| **Use Case Name:** Track Order Status and View History |
| **Issued By:** Student/User |
| **Description:** The user checks the live status of an order and reviews past orders. |
| **Pre Condition:** The user is logged in. |
| **Post Condition:** The user sees status, items, total, and pickup slot of their own orders. |
| **Basic path:** User opens My orders → system lists the user's orders → user opens one → system shows the details and a progress bar that refreshes every 8 seconds. |
| **Alternative path:** No orders yet → system shows an empty message. Order belongs to another user → system shows "not found". |

| Use Case ID: UC13 |
| --- |
| **Use Case Name:** Update Order Status |
| **Issued By:** Cafeteria Staff |
| **Description:** Staff move an accepted order through the preparation stages. |
| **Pre Condition:** Staff are logged in and the order has been accepted. |
| **Post Condition:** The order status is updated and the student is notified. |
| **Basic path:** Staff select an order → press Start preparing, Mark ready, then Handed over → system saves each status → system sends notifications (UC15). |
| **Alternative path:** A step is skipped → system refuses the change. Order was cancelled meanwhile → system shows a message. |

| Use Case ID: UC14 |
| --- |
| **Use Case Name:** Manage Menu Items |
| **Issued By:** Cafeteria Manager |
| **Description:** The owner adds, edits, hides, or deletes menu items. |
| **Pre Condition:** The owner is logged in. |
| **Post Condition:** The menu shows the change straight away. |
| **Basic path:** Owner opens Manage menu → chooses add, edit, mark sold out, or delete → enters name, price, category, tags, and stock → system validates and saves → updated list is shown. |
| **Alternative path:** Required field missing or price not above zero → system shows an error. Item is in past orders → it is hidden instead of deleted. |

| Use Case ID: UC15 |
| --- |
| **Use Case Name:** Send Notifications |
| **Issued By:** System (automated); recipients are Student/User and Cafeteria Staff |
| **Description:** The system sends alerts when an order or payment event occurs. |
| **Pre Condition:** An event has occurred: order placed, payment received, status changed, or order cancelled. |
| **Post Condition:** The recipient has an unread alert, and the count shows in the top bar. |
| **Basic path:** Event occurs → system builds the message → system saves it for the student or for all staff → recipient opens Alerts → messages are marked read. |
| **Alternative path:** User has no alerts → system shows "No alerts yet". |

| Use Case ID: UC16 |
| --- |
| **Use Case Name:** View Sales Reports |
| **Issued By:** Cafeteria Manager |
| **Description:** The owner reviews sales and order analytics. |
| **Pre Condition:** The owner is logged in. |
| **Post Condition:** The report for the chosen period is displayed or downloaded. |
| **Basic path:** Owner opens Reports → selects today, 7 days, or 30 days → system adds up orders and payments → system shows revenue, top items, busiest hours, and payment split → owner may download the CSV. |
| **Alternative path:** No sales in the period → system shows a message. Unknown period value → system uses today. |

## 2.4 UML State Diagrams
Four objects change state during ordering: the order, its payment, the menu item, and the pickup time slot.
### 2.4.1 Order
![Screenshot 2](images/2-sds-02.png)

state diagram · Order

The ALLOWED table in orders/services.py blocks skipped steps and any change after Collected or Cancelled. An order ends as Cancelled when staff mark an item unavailable (UC09) or the user does not show up within 10 minutes (UC06).
### 2.4.2 Payment
![Screenshot 3](images/2-sds-03.png)

state diagram · Payment

Online payments start as Processing and become Paid when the student presses Pay now; a failure cancels the order. Counter payments stay Pending until staff hand the food over. A paid order that is cancelled becomes Refunded.
### 2.4.3 Menu Item
![Screenshot 4](images/2-sds-04.png)

state diagram · Menu Item

An item can be ordered only while it is available and in stock. An item that appears in past orders is hidden instead of deleted.
### 2.4.4 Pickup Time Slot
![Screenshot 5](images/2-sds-05.png)

state diagram · Pickup Time Slot

A slot becomes Full when active orders reach its maximum, and opens again when an order is cancelled or released.
## 2.5 Data Flow Diagram (Level 0)
![Screenshot 6](images/2-sds-06.png)

DFD level 0 · 1 process, 5 external entities

The single process is the Online Food Pre-Order System. Users send registrations, orders, and menu changes; the system returns menus, status updates, receipts, and reports. Payment requests go to the gateway and results come back. The System Administrator sends roles and configuration and receives audit logs.
## 2.6 Data Design

| Relationship | Meaning |
| --- | --- |
| User 1 to many Order | A student places many orders |
| TimeSlot 1 to many Order | A slot holds many orders |
| Order 1 to many OrderItem | An order has several lines |
| MenuItem 1 to many OrderItem | An item appears in many orders |
| Order 1 to 1 Payment | Each order has one payment |
| User 1 to many Notification | Each user has their own alerts |

| Table | Main fields |
| --- | --- |
| User | username, email (unique), student_id, role, password (hashed) |
| MenuItem | name, description, price, category, dietary_tags, stock, is_available |
| TimeSlot | start_time, end_time, max_orders |
| Order | user, slot, status, special_instructions, cancel_reason, created_at, updated_at |
| OrderItem | order, item, quantity, unit_price |
| Payment | order, method, amount, status, transaction_ref |
| Notification | user, order, message, is_read, created_at |

OrderItem.unit_price stores the price at the time of ordering, so a later menu price change never alters an old order. Every non-key field depends only on its table's key, so the design is in third normal form.
## 2.7 Key Classes and Services

| Class or module | Role |
| --- | --- |
| accounts.models.User | Role field and the helpers is_student, is_kitchen, is_owner |
| orders.models.Order | Status values, total, progress (tracking steps) |
| orders.models.TimeSlot | booked, remaining, is_full |
| orders.services | place_order, pay_order, change_status, cancel_order, and the OrderError exception |
| orders.cart | Session based cart |
| kitchen.notifications | notify and notify_staff |
