The interface uses one shared layout (templates/base.html) and one stylesheet with design tokens (colors and fonts as CSS variables), so every page looks the same. The menu is styled as a menu board, with dotted leaders joining each dish to its price.

| Screen | Who sees it | Function | Screenshot |
| --- | --- | --- | --- |
| Sign in | Everyone | Sign in; errors shown in plain words | **[7.1]** |
| Create account | Everyone | Choose a role; staff and owner enter the access code | **[7.2]** |
| Menu | All roles | Search and filter; Add to cart for students; sold-out badge | **[7.3]** |
| Cart | Student | Change quantity, see total | **[7.4]** |
| Checkout | Student | Choose slot and payment, add a note | **[7.5]** |
| Payment | Student | Simulated gateway: Pay now or Simulate failed payment | **[7.6]** |
| Order detail | Student | Live status steps, cancel, confirm collected, reorder | **[7.7]** |
| My orders | Student | History of past orders | **[7.8]** |
| Alerts | All roles | Order updates and new-order alerts | **[7.9]** |
| Order queue | Staff, owner | Live queue, status buttons, cancel with a reason | **[7.10]** |
| Manage menu | Owner | Add, edit, hide and delete items | **[7.11]** |
| Sales report | Owner | Revenue, top items, busiest hours, payment split, CSV | **[7.12]** |
