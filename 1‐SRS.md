## 1. Software Requirements Specification (SRS)
This section follows the SRS guideline outline: Introduction, Overall Description, Requirements. Requirements are written as user stories with confirmation criteria.
### 1.1 Introduction
#### 1.1.1 Purpose
This document specifies what the Online Food Pre-Order System for the campus cafeteria does and how it is expected to perform. The cafeteria used a walk-in model: during peak hours (9:15 AM to 3:00 PM) users waited 15 to 30 minutes to order at one counter, while class breaks last only 10 to 15 minutes. The system lets users order and pay before arriving, choose a pickup time, and collect food without queuing.
#### 1.1.2 Intended Audience
- **Developers and testers** build and verify the system from Sections 1 and 2.

- **Project supervisors** check scope, design, and traceability.

- **Cafeteria owner and staff** confirm that the system matches their daily work.

- **University administration** reviews the business goals.
#### 1.1.3 Intended Use
Developers and testers treat Section 1.3 as the binding list of requirements, and use the confirmation criteria to write test cases. Section 2 shows the same requirements as models (use cases, states, data flow). Requirements are numbered FR1 to FR12 so that code, tests, and diagrams can point back to them.
#### 1.1.4 Product Scope
The product is a web application that lets students and other campus users browse the menu, order food ahead, pay online or at the counter, choose a pickup slot, and track the order. Cafeteria staff receive and prepare orders from a live queue. The owner manages the menu and reads sales reports.

**Objectives:** remove counter queues for pre-order users; spread kitchen load through 30-minute pickup slots; avoid order mistakes by capturing orders digitally; offer cashless payment; give the owner demand data to reduce waste.

**Out of scope for this version:** home delivery, a native mobile app, and a real payment gateway (online payment is simulated).
#### 1.1.5 Risk Definitions


| ID | Risk | Impact | Addressed by |
| --- | --- | --- | --- |
| R1 | Payment fails, is charged twice, or is not refunded after cancellation | Financial loss, distrust | FR7, FR9, security and quality requirements |
| R2 | System slow or down at the lunch peak | Queues return, lost orders | Performance and quality requirements |
| R3 | Missing or wrong dietary tags and allergy notes | Health harm, religious dietary breach | FR3, FR8, safety requirements |
| R4 | Unauthorized access to accounts or staff screens | Privacy breach | FR1, FR2, security requirements |
| R5 | Orders accepted for items that are out of stock | Cancelled orders, frustration | FR4, FR8 |
| R6 | Low adoption by users unfamiliar with web ordering | Queues continue | FR3, quality requirements |
| R7 | Food never collected, or handed to the wrong person | Food waste, disputes | FR5, FR9, FR11 |
### 1.2 Overall Description
The product is a **new system** that replaces the manual walk-in process. It is built for the campus community because queues, order errors, cash handling, and poor demand forecasting lower the quality of cafeteria service.
#### 1.2.1 User Classes and Characteristics


| User class | Type | Characteristics |
| --- | --- | --- |
| Student / User | Primary | Largest group, comfortable with smartphones, has only 10 to 15 minute breaks. Faculty who order food use the same role. |
| Cafeteria Staff | Primary | Prepares and hands over orders in a busy kitchen; needs a simple live queue. |
| Cafeteria Owner / Administrator | Primary | Manages the menu, reads reports, and can also work the queue. |
| Payment Gateway | External system | Processes card and mobile banking payments (simulated in this version). |
#### 1.2.2 User Needs
- **Students:** know what is available before arriving, order fast, pay without cash, know exactly when to collect, and filter by dietary need.

- **Staff:** receive clear orders sorted by pickup time and update status in one click.

- **Owner:** control the menu and stock, and see sales and busy hours to plan preparation.
#### 1.2.3 Operating Environment
- **Users:** a current web browser (Chrome, Edge, Firefox) on a phone, tablet, or computer.

- **Server:** Python 3.14 with Django 6.1; SQLite database in development.

- **Frontend:** HTML, CSS, and a small JavaScript file for the live refresh.
#### 1.2.4 Constraints
- Online payment is simulated; no real card or mobile-banking data is handled.

- Each pickup slot has a maximum number of orders because of kitchen capacity.

- Development time was limited to the course project period.

- Personal data (name, email, student ID) is stored only for ordering and is protected by password login.
#### 1.2.5 Assumptions
- Most users have a smartphone or computer with internet access on campus.

- Staff have a computer or tablet at the counter.

- The owner keeps menu items, prices, and stock up to date.

- Users collect orders themselves; no delivery is provided.

- If any assumption proves false (for example, unreliable counter internet), the affected requirements must be revised.
### 1.3 Requirements
#### 1.3.1 Functional Requirements
**FR1. Register an Account**

*User story:* As a campus user, I want to register an account with my role so that I can order food or manage the cafeteria.

*Confirmation:*

- A valid form creates an account with the chosen role (Student, Cafeteria Staff, or Cafeteria Owner).

- A duplicate email is refused, even with different letter case.

- Mismatched or weak passwords are refused; passwords are stored hashed.

- Staff and owner accounts need the cafeteria access code; the Administrator role cannot be chosen.

**FR2. Log In and Log Out**

*User story:* As a registered user, I want to sign in and out securely so that only I can reach my pages.

*Confirmation:*

- Correct credentials open the role's start page: menu for students, order queue for staff, sales report for owners.

- Wrong credentials show an error and no session starts.

- Logout ends the session; visitors who are not signed in are sent to the sign-in page.

- A role that opens a page meant for another role is sent home with a message.

**FR3. View, Search and Filter the Menu**

*User story:* As a student, I want to search and filter the menu by name, category, and dietary need so that I find suitable food quickly.

*Confirmation:*

- Each item shows name, description, price, category, dietary tags, and availability.

- Sold-out items are marked and cannot be added to the cart.

- Search by name ignores letter case; category and dietary filters can be combined.

- A search with no result shows a helpful message; typed text is never run as HTML.

**FR4. Pre-Order Food Online**

*User story:* As a student, I want to add food to a cart and place an order so that it is prepared before I arrive.

*Confirmation:*

- I can add items, change quantities (maximum 10 per item), and remove items; the total updates.

- Placing an order checks stock and slot in one database transaction, saves the order, lowers the stock, and shows an order ID.

- If an item sold out in the meantime, an error is shown and nothing is saved.

- I can add a note of up to 200 characters (for example allergies); an empty cart cannot be checked out.

**FR5. Choose a Pickup Time Slot**

*User story:* As a student with a short break, I want to choose a pickup slot so that I collect food when I am free.

*Confirmation:*

- Upcoming 30-minute slots are offered with the number of places left.

- A full slot cannot be chosen; a slot that has already started is refused.

- Orders not collected 10 minutes after the slot starts can be cancelled by the no-show command.

**FR6. View Order History and Reorder**

*User story:* As a student, I want to see my past orders and reorder so that I can repeat a meal quickly.

*Confirmation:*

- I see only my own orders, with date, pickup time, total, and status; another student's order returns "not found".

- Reorder fills the cart with the same items and skips items that are sold out.

**FR7. Pay Online or at the Counter**

*User story:* As a student, I want to pay by card, mobile banking, or at the counter so that I can use my preferred method.

*Confirmation:*

- Visa/Mastercard, bKash, Nagad, Rocket, and pay at counter are offered at checkout.

- A counter payment stays Pending until staff hand the food over, then becomes Paid.

- An online payment is Processing until the student presses Pay now; success gives a payment reference.

- A failed online payment cancels the order and returns the stock; cancelling a paid order marks the payment Refunded.

**FR8. Manage Menu Items**

*User story:* As the cafeteria owner, I want to add, edit, hide, and delete menu items so that the menu is always accurate.

*Confirmation:*

- Name, price, and category are required; a price of zero or less is refused.

- Changes show to students straight away; an item can be switched between available and sold out.

- An item that appears in past orders is hidden instead of deleted.

- Students and staff cannot open the management screens.

**FR9. Monitor and Control Incoming Orders**

*User story:* As cafeteria staff, I want to see incoming orders by pickup time and update their status so that food is prepared in order.

*Confirmation:*

- The queue shows items, notes, dietary tags, customer, and payment, sorted by pickup time.

- Status buttons follow the order Placed, Accepted, Preparing, Ready for Pickup, Collected; skipping a step is refused.

- Cancelling needs a written reason, returns the stock, refunds a paid order, and tells the student.

- Online orders appear in the queue only after they are paid.

**FR10. Staff Alerts for New Orders**

*User story:* As cafeteria staff, I want an alert when a new order arrives so that I never miss one.

*Confirmation:*

- A new order creates an alert for every staff member and owner, and the unread count shows in the top bar.

- The queue page refreshes every 8 seconds, shows a banner with the number of new orders, and beeps when one arrives.

**FR11. Track Order Status and Receive Notifications**

*User story:* As a student, I want live order status and alerts so that I know when to collect.

*Confirmation:*

- The order page shows progress steps and refreshes every 8 seconds until the order is finished.

- Each status change and payment result creates an alert for the student.

- When the order is Ready, I can confirm that I collected it; a cancelled order shows its reason.

**FR12. Sales Reports and Analytics**

*User story:* As the cafeteria owner, I want sales reports so that I can plan menus and purchasing.

*Confirmation:*

- The report covers today, the last 7 days, or the last 30 days.

- It shows revenue, number of orders, cancelled orders, top items, busiest hours, and the payment method split.

- Cancelled orders are left out of revenue; the report can be downloaded as CSV; only the owner can open it.
#### 1.3.2 Non-Functional Requirements
**Performance**

- Pages use plain HTML and one small stylesheet so they load quickly on campus connections.

- The order queue and order status pages refresh every 8 seconds with a small request, not a full reload.

**Safety**

- Dietary tags (Halal, Vegetarian, Vegan, Gluten-Free, Spicy) show on every menu item.

- The student's special instructions, such as allergies, show on the kitchen queue.

- Each slot has a maximum number of orders to avoid crowding at the counter.

**Security**

- Passwords are hashed; every form carries a CSRF token; actions that change data accept POST only.

- Role-based access control separates student, staff, owner, and administrator pages.

- Students can open only their own orders; staff and owner registration needs the access code.

- Card details are never stored (online payment is simulated).

**Quality**

- Business rules live in one service layer and are covered by 63 automated tests (94% statement coverage).

- Orders and stock change inside database transactions, so a failure leaves no half-saved order.

- Every function has a docstring; settings such as slot length and no-show time are configurable.