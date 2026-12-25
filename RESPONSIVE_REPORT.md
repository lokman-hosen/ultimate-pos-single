# Responsive report

Branch `ui/mobile-responsive`. Presentation only: CSS plus wrapper `div`s and classes in Blade.
No JS, routes, text or receipt templates were changed; two small view bugs were fixed (see below). Per-view status is in RESPONSIVE_CHECKLIST.md.

## How it was checked

- 115 pages (every sidebar link plus edit/view pages) loaded with real data at 320px and 375px: no page scrolls sideways.
- Sidebar pages at 768px and 1024px; the pages changed in the last round also at 1280px.
- POS at 667x375 and 844x390 (landscape).
- About 55 modals opened at 375px, plus the modals embedded in 21 pages.
- Date range picker, Select2 and the row Actions menu opened at 375px.
- Browser: Chrome with resized frames. Not tested: real phones, Safari/iOS.

## Fixed in the last round

| Where | Problem | Fix |
|---|---|---|
| Tax report | Whole page scrolled sideways below 1200px | Tables without their own scroller now scroll in place |
| Open/close register, activity log in views | Tables cut off at the right edge of the modal | Scroll wrapper |
| Purchase add/edit (tablet) | "Add new product" widened the page | Link wraps |
| Product list (tablet) | Search box 3px too wide | Capped width |
| Purchase edit | Line tax dropdown 25px wide | 90px minimum |
| Product add/edit | Price and variation inputs 37-60px wide | 80px minimum, table scrolls |
| Edit sale | Payment row stuck out; customer "+" button off-screen at 320px | Margins and flex row |
| Import pages, Modules, contact ledger, product description editor | Too wide at 320px | Scroll wrapper / max width |

## Final round (2026-12-25)

All views left open in the checklist were checked, plus RTL and all 80 sidebar links again at 320px.
Views hidden by settings or missing data were rendered with sample data on a temporary server outside the repo.

| Where | Problem | Fix |
|---|---|---|
| Header notifications | Panel cut off by 88px at 320px | Fixed panel that fits the screen |
| Bulk edit products | Page up to 356px too wide | Scroll wrapper |
| Import sales preview | Page up to 271px too wide | Scroller is now positioned, so hidden selects stay inside |
| Customer display | 29px too wide at 320px, totals squeezed | Full-width columns, totals two per row |
| Opening stock (page and modal) | Inputs 22-50px wide | 90-140px minimum |
| Stock transfer/adjustment, purchase return | Quantity and price fields under 60px | 80px minimum |
| Balance sheet, trial balance | Date field 56px wide | Full width on phones |
| RTL header menus and dashboard filter | Partly off-screen | Mirrored anchors; filter shrinks |

## Existing bugs found

1. **Payment popups returned a 500 error: fixed** (approved separately).
   Add payment, edit payment and pay contact due failed when cash denomination was on for "all screens" with no
   payment methods selected. `payment_row`, `edit_payment_row` and `pay_supplier_due_modal` in
   `resources/views/transaction_payment/` now use the variable that already defaults to an empty list.

2. **Suspended Sales popup returned a 500 error once there was a suspended sale: fixed** (approved separately).
   Two links in `sale_pos/partials/suspended_sales_modal.blade.php` pointed to `edit-pos-payment` without its `id`.

Not fixed:

3. `php artisan route:list` fails: `routes/web.php:135` refers to a `PaymentAccountController` that does not exist.
4. `php artisan view:cache` fails: the `custom_views` directory does not exist.

## Known limits

- Edit sale does not use the card layout that Add sale has on phones; that needs the page's JavaScript.
- While an Actions menu is open on a table with fewer than 4 rows, the app's own JS lets the table spill out so the menu is not cut off.
- RTL on desktop: the profile and notifications menus open partly off-screen; left alone because desktop must not change.
- `Modules/` is not on disk, so no module pages were covered.
