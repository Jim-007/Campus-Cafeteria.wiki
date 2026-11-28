## 8.1 Tools

| Tool | Use |
| --- | --- |
| **Lighthouse** (built into Chrome DevTools) | Scores accessibility, best practices and performance, and lists failed checks such as low contrast or missing labels. |
| **WAVE** or **axe DevTools** (browser extensions) | Mark accessibility and usability errors directly on the page, for example missing form labels, empty buttons, poor contrast. |
| **Heuristic checklist** | The team reviews each main screen against the 10 heuristics and records problems. |

These tools find the problems that can be checked automatically (contrast, labels, structure). The checklist covers what tools cannot judge, such as whether messages make sense. Fix each reported issue, then run the tool again to confirm the score improved. **[Insert your Lighthouse score screenshot before and after fixes, and a WAVE or axe screenshot.]**
## 8.2 How the design meets the 10 heuristics

| Heuristic | Where it shows in the system |
| --- | --- |
| 1. Visibility of system status | Order progress bar, status badges, a page that refreshes every 8 seconds, unread alert count in the top bar, confirmation messages |
| 2. Match with the real world | Menu board with prices in taka, plain words such as Ready for Pickup and Sold out |
| 3. User control and freedom | Students cancel before staff accept; cart quantities can be changed or removed; Clear filters; Back to cart |
| 4. Consistency and standards | One shared layout, the same buttons, colors and fonts on every page |
| 5. Error prevention | Sold-out items cannot be added; full slots are disabled; quantity limit of 10; confirm box before delete and cancel; the status order cannot be skipped |
| 6. Recognition rather than recall | Filters show the available options; each role sees only its own links; dietary tags are visible on every dish |
| 7. Flexibility and efficiency | Reorder in one click; staff status buttons; search with filters; CSV export |
| 8. Aesthetic and minimalist design | Few elements per page, one accent color, whitespace |
| 9. Help users recover from errors | Messages say what to do, for example "That pickup slot is full. Choose another slot."; form errors appear beside the field |
| 10. Help and documentation | Hint text on forms (for example the access code field). **Known gap:** there is no help page; add one as a future improvement, or write it before submission. |
