# Responsive checklist

Branch: `ui/mobile-responsive`. Scope: presentation only (CSS + purely presentational Blade). See RESPONSIVE_REPORT.md for details.

Legend: `[ ]` todo · `[x]` done · `[-]` skipped (reason given inline). **page** = full page (`@extends`), **modal** = rendered into a Bootstrap modal, partials are covered through their parent page.

Note: `Modules/` is not present on disk even though `modules_statuses.json` lists 22 modules, so there are no module views to cover. See the report.


## 1. Layout (header, sidebar, footer, global)

- [x] Global: Viewport meta in every layout
- [x] Global: Header / navbar overflow at 320px
- [x] Global: Sidebar off-canvas on mobile
- [x] Global: No horizontal page scroll at 320px
- [x] Global: Box / panel padding on xs
- [x] Global: Box header tool buttons wrap
- [x] Global: Modals near full-width, scrollable body
- [x] Global: Form inputs full-width (16px font not applied)
- [x] Global: Select2 width / dropdown inside viewport
- [x] Global: Datepicker / daterangepicker visible on xs
- [x] Global: Touch targets (main buttons and pagination 36-44px; small in-table buttons unchanged)
- [x] Global: Tooltips / popovers on-screen
- [x] Global: DataTables controls stack on xs; tables scroll in own container
- [x] Global: Row "Actions" dropdowns not clipped
- [x] Global: Filter boxes: 1 col xs / 2 col sm
- [ ] Global: RTL check (rules use logical properties; not tested in a browser)
- Partials covered by parent pages (29): `components/avatar`, `components/document_help_text`, `components/filters`, `components/static`, `components/widget`, `layouts/app`, `layouts/auth2`, `layouts/auth`, `layouts/guest`, `layouts/home`, `layouts/install`, `layouts/partials/calculator`, `layouts/partials/error`, `layouts/partials/footer`, `layouts/partials/footer_pos`, `layouts/partials/footer-restaurant`, `layouts/partials/header-auth`, `layouts/partials/header`, `layouts/partials/header-notifications`, `layouts/partials/header-pos`, `layouts/partials/header-restaurant`, `layouts/partials/home_header`, `layouts/partials/language_btn`, `layouts/partials/logo`, `layouts/partials/module_form_part`, `layouts/partials/notification_list`, `layouts/partials/search_settings`, `layouts/partials/sidebar`, `layouts/restaurant`

## 2. Auth (login / register / password)

- [x] page: `auth/login.blade.php`
- [x] page: `auth/passwords/email.blade.php`
- [ ] page: `auth/passwords/reset.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `auth/register.blade.php`
- [x] page: `business/register.blade.php`
- [ ] modal: `business/partials/terms_conditions.blade.php` (not individually re-checked; covered by the global rules only)
- Partials covered by parent pages (1): `business/partials/register_form`

## 3. Dashboard

- [-] page: `dashboard_configurator/edit.blade.php` (no records in the local database to open it with)
- [x] page: `home/calendar.blade.php`
- [x] page: `home/index.blade.php`
- [ ] modal: `home/notification_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `home/todays_profit_modal.blade.php`
- Partials covered by parent pages (11): `dashboard_configurator/partials/row`, `dashboard_configurator/partials/row_options`, `dashboard_configurator/partials/widget`, `home/partials/expense`, `home/partials/invoice_due`, `home/partials/net`, `home/partials/purchase_due`, `home/partials/total_purchase`, `home/partials/total_purchase_return`, `home/partials/total_sell`, `home/partials/total_sell_return`

## 4. Users & Roles

- [x] page: `manage_user/create.blade.php`
- [x] page: `manage_user/edit.blade.php`
- [x] page: `manage_user/index.blade.php`
- [x] page: `manage_user/show.blade.php`
- [x] page: `role/create.blade.php`
- [ ] page: `role/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `role/index.blade.php`
- [x] page: `sales_commission_agent/index.blade.php`
- [x] page: `user/profile.blade.php`
- [x] modal: `sales_commission_agent/create.blade.php`
- [-] modal: `sales_commission_agent/edit.blade.php` (no records in the local database to open it with)
- Partials covered by parent pages (4): `role/partials/module_permissions`, `user/edit_profile_form_part`, `user/form`, `user/show_details`

## 5. Contacts (customers / suppliers / groups)

- [ ] page: `contact/contact_map.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `contact/import.blade.php`
- [x] page: `contact/index.blade.php`
- [x] page: `contact/show.blade.php`
- [x] page: `customer_group/index.blade.php`
- [x] modal: `contact/create.blade.php`
- [x] modal: `contact/edit.blade.php`
- [x] modal: `customer_group/create.blade.php`
- [x] modal: `customer_group/edit.blade.php`
- [x] modal: `documents_and_notes/create.blade.php`
- [-] modal: `documents_and_notes/edit.blade.php` (no records in the local database to open it with)
- [-] modal: `documents_and_notes/show.blade.php` (no records in the local database to open it with)
- [ ] modal: `ledger_discount/create.blade.php` (not individually re-checked; covered by the global rules only)
- [-] modal: `ledger_discount/edit.blade.php` (no records in the local database to open it with)
- Partials covered by parent pages (12): `contact/contact_basic_info`, `contact/contact_more_info`, `contact/contact_payment_info`, `contact/contact_tax_info`, `contact/partials/contact_info_tab`, `contact/partials/contact_payments_tab`, `contact/partials/documents_and_notes_tab`, `contact/partials/ledger_tab`, `contact/partials/payment_row`, `contact/partials/stock_report_tab`, `contact/partials/subscriptions`, `documents_and_notes/index`

## 6. Products (list, add/edit, variations, import, labels UI, stock)

- [x] page: `barcode/create.blade.php`
- [-] page: `barcode/edit.blade.php` (no records in the local database to open it with)
- [x] page: `barcode/index.blade.php`
- [x] page: `brand/index.blade.php`
- [x] page: `import_opening_stock/index.blade.php`
- [x] page: `import_products/index.blade.php`
- [x] page: `labels/show.blade.php`
- [ ] page: `opening_stock/add.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] page: `product/add-selling-prices.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] page: `product/bulk-edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `product/create.blade.php`
- [x] page: `product/edit.blade.php`
- [x] page: `product/index.blade.php`
- [x] page: `product/stock_history.blade.php`
- [x] page: `selling_price_group/index.blade.php`
- [ ] page: `selling_price_group/update_product_price.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `taxonomy/index.blade.php`
- [x] page: `unit/index.blade.php`
- [x] page: `variation/index.blade.php`
- [x] page: `warranties/index.blade.php`
- [x] modal: `brand/create.blade.php`
- [x] modal: `brand/edit.blade.php`
- [ ] modal: `opening_stock/ajax_add.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] modal: `product/partials/edit_product_location_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `product/partials/quick_add_product.blade.php`
- [ ] modal: `product/partials/toggle_woocommerce_sync_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `product/view-modal.blade.php`
- [x] modal: `product/view-product-group-prices.blade.php`
- [x] modal: `selling_price_group/create.blade.php`
- [-] modal: `selling_price_group/edit.blade.php` (no records in the local database to open it with)
- [x] modal: `taxonomy/create.blade.php`
- [ ] modal: `taxonomy/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `unit/create.blade.php`
- [x] modal: `unit/edit.blade.php`
- [x] modal: `variation/create.blade.php`
- [-] modal: `variation/edit.blade.php` (no records in the local database to open it with)
- [x] modal: `warranties/create.blade.php`
- [-] modal: `warranties/edit.blade.php` (no records in the local database to open it with)
- Partials covered by parent pages (23): `labels/partials/show_table_rows`, `opening_stock/form-part`, `product/partials/bulk_edit_product_row`, `product/partials/bulk_edit_variation_row`, `product/partials/combo_product_details`, `product/partials/combo_product_entry_row`, `product/partials/combo_product_form_part`, `product/partials/edit_product_variation_row`, `product/partials/edit_single_product_form_part`, `product/partials/edit_variable_product_form_part`, `product/partials/product_list`, `product/partials/product_stock_details`, `product/partials/product_variation_row`, `product/partials/product_variation_template`, `product/partials/quick_product_opening_stock`, `product/partials/single_product_details`, `product/partials/single_product_form_part`, `product/partials/variable_product_details`, `product/partials/variable_product_form_part`, `product/partials/variation_value_row`, `product/show`, `product/stock_history_details`, `taxonomy/ajax_index`

## 7. Purchases & Purchase Orders & Requisitions

- [x] page: `purchase/create.blade.php`
- [x] page: `purchase/edit.blade.php`
- [x] page: `purchase/index.blade.php`
- [x] page: `purchase_order/create.blade.php`
- [-] page: `purchase_order/edit.blade.php` (no records in the local database to open it with)
- [x] page: `purchase_order/index.blade.php`
- [ ] page: `purchase/partial-receive.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] page: `purchase/partial-receive-history.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `purchase_requisition/create.blade.php`
- [x] page: `purchase_requisition/index.blade.php`
- [-] modal: `purchase_order/edit_status_modal.blade.php` (no records in the local database to open it with)
- [-] modal: `purchase_order/show.blade.php` (no records in the local database to open it with)
- [x] modal: `purchase/partials/import_purchase_products_modal.blade.php`
- [ ] modal: `purchase/partials/update_purchase_status_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [-] modal: `purchase_requisition/show.blade.php` (no records in the local database to open it with)
- [x] modal: `purchase/show.blade.php`
- Partials covered by parent pages (10): `purchase/partials/edit_purchase_entry_row`, `purchase/partials/imported_purchase_product_rows`, `purchase/partials/keyboard_shortcuts`, `purchase/partials/keyboard_shortcuts_details`, `purchase/partials/purchase_entry_row`, `purchase/partials/purchase_order_lines`, `purchase/partials/purchase_table`, `purchase/partials/show_details`, `purchase_requisition/partials/purchase_requisition_lines`, `purchase_requisition/product_list`

## 8. Purchase Return

- [x] page: `purchase_return/add.blade.php`
- [x] page: `purchase_return/create.blade.php`
- [ ] page: `purchase_return/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `purchase_return/index.blade.php`
- [x] modal: `purchase_return/show.blade.php`
- Partials covered by parent pages (2): `purchase_return/partials/product_table_row`, `purchase_return/partials/purchase_return_list`

## 9. POS screen & POS sale list / drafts / quotations / subscriptions

- [x] page: `sale_pos/create.blade.php`
- [ ] page: `sale_pos/display.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `sale_pos/draft.blade.php`
- [ ] page: `sale_pos/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `sale_pos/index.blade.php`
- [ ] page: `sale_pos/partials/guest_payment_form.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `sale_pos/quotations.blade.php`
- [x] page: `sale_pos/subscriptions.blade.php`
- [x] modal: `sale_pos/partials/configure_search_modal.blade.php`
- [x] modal: `sale_pos/partials/edit_discount_modal.blade.php`
- [x] modal: `sale_pos/partials/edit_order_tax_modal.blade.php`
- [x] modal: `sale_pos/partials/edit_shipping_modal.blade.php`
- [x] modal: `sale_pos/partials/invoice_url_modal.blade.php`
- [ ] modal: `sale_pos/partials/mobile_product_suggestions.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `sale_pos/partials/payment_modal.blade.php`
- [x] modal: `sale_pos/partials/recent_transactions_modal.blade.php`
- [x] modal: `sale_pos/partials/recurring_invoice_modal.blade.php`
- [ ] modal: `sale_pos/partials/row_edit_product_price_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] modal: `sale_pos/partials/service_staff_availability_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] modal: `sale_pos/partials/service_staff_replacement_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] modal: `sale_pos/partials/suspended_sales_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] modal: `sale_pos/partials/suspend_note_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `sale_pos/partials/weighing_scale_modal.blade.php`
- [x] modal: `sale_pos/show.blade.php`
- Partials covered by parent pages (22): `sale_pos/partials/activity_row`, `sale_pos/partials/featured_products`, `sale_pos/partials/keyboard_shortcuts`, `sale_pos/partials/keyboard_shortcuts_details`, `sale_pos/partials/payment_row`, `sale_pos/partials/payment_row_form`, `sale_pos/partials/payment_type_details`, `sale_pos/partials/pos_form_actions`, `sale_pos/partials/pos_form`, `sale_pos/partials/pos_form_edit`, `sale_pos/partials/pos_form_totals`, `sale_pos/partials/pos_sidebar`, `sale_pos/partials/product_list`, `sale_pos/partials/product_list_box`, `sale_pos/partials/product_list_paginator`, `sale_pos/partials/recent_transactions`, `sale_pos/partials/recent_transactions_box`, `sale_pos/partials/right_div`, `sale_pos/partials/sale_line_details`, `sale_pos/partials/sales_table`, `sale_pos/partials/subscriptions_table`, `sale_pos/product_row`

## 10. Sales (non-POS add/edit, sales list, sales order, shipments, import)

- [x] page: `discount/index.blade.php`
- [x] page: `import_sales/index.blade.php`
- [ ] page: `import_sales/preview.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `sales_order/index.blade.php`
- [x] page: `sell/create.blade.php`
- [x] page: `sell/edit.blade.php`
- [x] page: `sell/index.blade.php`
- [x] page: `sell/shipments.blade.php`
- [x] page: `types_of_service/index.blade.php`
- [x] modal: `discount/create.blade.php`
- [-] modal: `discount/edit.blade.php` (no records in the local database to open it with)
- [-] modal: `sales_order/edit_status_modal.blade.php` (no records in the local database to open it with)
- [x] modal: `sell/partials/edit_shipping.blade.php`
- [-] modal: `sell/view_media.blade.php` (no records in the local database to open it with)
- [x] modal: `types_of_service/create.blade.php`
- [-] modal: `types_of_service/edit.blade.php` (no records in the local database to open it with)
- [-] modal: `types_of_service/pos_form_modal.blade.php` (no records in the local database to open it with)
- Partials covered by parent pages (5): `sell/partials/direct_sell_table_styles`, `sell/partials/media_table`, `sell/partials/payment_status`, `sell/partials/sell_list_filters`, `types_of_service/invoice_layout_settings`

## 11. Sell Return

- [x] page: `sell_return/add.blade.php`
- [x] page: `sell_return/index.blade.php`
- [x] modal: `sell_return/show.blade.php`
- Partials covered by parent pages (2): `sell_return/partials/product_row`, `sell_return/partials/sell_return_list`

## 12. Stock Transfer

- [x] page: `stock_transfer/create.blade.php`
- [ ] page: `stock_transfer/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `stock_transfer/index.blade.php`
- [ ] modal: `stock_transfer/partials/update_status_modal.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `stock_transfer/show.blade.php`
- Partials covered by parent pages (2): `stock_transfer/partials/details`, `stock_transfer/partials/product_table_row`

## 13. Stock Adjustment

- [x] page: `stock_adjustment/create.blade.php`
- [x] page: `stock_adjustment/index.blade.php`
- [x] modal: `stock_adjustment/show.blade.php`
- Partials covered by parent pages (1): `stock_adjustment/partials/product_table_row`

## 14. Expenses

- [x] page: `expense_category/index.blade.php`
- [x] page: `expense/create.blade.php`
- [x] page: `expense/edit.blade.php`
- [x] page: `expense/import.blade.php`
- [x] page: `expense/index.blade.php`
- [ ] page: `expense/show.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `expense/add_expense_modal.blade.php`
- [x] modal: `expense_category/create.blade.php`
- [x] modal: `expense_category/edit.blade.php`
- Partials covered by parent pages (1): `expense/recur_expense_form_part`

## 15. Payment Accounts & Payments

- [x] page: `account/cash_flow.blade.php`
- [x] page: `account/index.blade.php`
- [x] page: `account_reports/balance_sheet.blade.php`
- [x] page: `account_reports/payment_account_report.blade.php`
- [x] page: `account_reports/trial_balance.blade.php`
- [-] page: `account/show.blade.php` (no records in the local database to open it with)
- [ ] page: `cash_register/create.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `cash_register/index.blade.php`
- [ ] page: `transaction_payment/index.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `account/create.blade.php`
- [-] modal: `account/deposit.blade.php` (no records in the local database to open it with)
- [-] modal: `account/edit_account_transaction.blade.php` (no records in the local database to open it with)
- [-] modal: `account/edit.blade.php` (no records in the local database to open it with)
- [-] modal: `account_reports/link_account_modal.blade.php` (no records in the local database to open it with)
- [-] modal: `account/transfer.blade.php` (no records in the local database to open it with)
- [x] modal: `account_types/create.blade.php`
- [-] modal: `account_types/edit.blade.php` (no records in the local database to open it with)
- [x] modal: `cash_register/close_register_modal.blade.php`
- [ ] modal: `cash_register/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `cash_register/register_details.blade.php`
- [ ] modal: `transaction_payment/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] modal: `transaction_payment/edit_payment_row.blade.php`
- [x] modal: `transaction_payment/payment_row.blade.php`
- [x] modal: `transaction_payment/pay_supplier_due_modal.blade.php`
- [x] modal: `transaction_payment/show_payments.blade.php`
- [x] modal: `transaction_payment/single_payment_view.blade.php`
- Partials covered by parent pages (6): `cash_register/payment_details`, `cash_register/register_product_details`, `transaction_payment/payment_business_details`, `transaction_payment/payment_type_details`, `transaction_payment/show_child_payments`, `transaction_payment/transaction_supplier_details`

## 16. Reports

- [x] page: `report/activity_log.blade.php`
- [x] page: `report/contact.blade.php`
- [x] page: `report/customer_group.blade.php`
- [x] page: `report/expense_report.blade.php`
- [ ] page: `report/gst_purchase_report.blade.php` (not individually re-checked; covered by the global rules only)
- [ ] page: `report/gst_sales_report.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/items_report.blade.php`
- [x] page: `report/lot_report.blade.php`
- [ ] page: `report/payment_by_age_report.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/product_purchase_report.blade.php`
- [x] page: `report/product_sell_report.blade.php`
- [ ] page: `report/product_stock_details.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/profit_loss.blade.php`
- [x] page: `report/purchase_payment_report.blade.php`
- [ ] page: `report/purchase_report.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/purchase_sale_product_report.blade.php`
- [x] page: `report/purchase_sell.blade.php`
- [x] page: `report/register_report.blade.php`
- [ ] page: `report/sale_report.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/sales_representative.blade.php`
- [x] page: `report/sell_payment_report.blade.php`
- [ ] page: `report/service_staff_report.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/stock_adjustment_report.blade.php`
- [x] page: `report/stock_expiry_report.blade.php`
- [x] page: `report/stock_report.blade.php`
- [ ] page: `report/table_report.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `report/tax_report.blade.php`
- [x] page: `report/trending_products.blade.php`
- [x] modal: `report/partials/stock_expiry_edit_modal.blade.php`
- Partials covered by parent pages (26): `activity_log/activities`, `report/partials/clossing_stock_report_table`, `report/partials/net_gross_profit_report_details`, `report/partials/opening_stock_report_table`, `report/partials/product_sell_report_by_brand`, `report/partials/product_sell_report_by_category`, `report/partials/profit_by_brands`, `report/partials/profit_by_categories`, `report/partials/profit_by_customer`, `report/partials/profit_by_date`, `report/partials/profit_by_day`, `report/partials/profit_by_invoice`, `report/partials/profit_by_locations`, `report/partials/profit_by_products`, `report/partials/profit_by_service_staff`, `report/partials/profit_loss_details`, `report/partials/purchase_sale_product_data`, `report/partials/sales_representative_commission`, `report/partials/sales_representative_expenses`, `report/partials/sales_representative_payments_with_cmmsn`, `report/partials/sales_representative_sales`, `report/partials/service_staff_line_orders_table`, `report/partials/service_staff_orders_table`, `report/partials/stock_report_table`, `report/partials/tax_details`, `report/stock_details`

## 17. Notification templates

- [x] page: `notification_template/index.blade.php`
- Partials covered by parent pages (2): `notification_template/partials/tabs`, `notification_template/partials/tags`

## 18. Settings (business, locations, invoice, barcode, printers, tax, etc.)

- [x] page: `backup/index.blade.php`
- [x] page: `business_location/index.blade.php`
- [x] page: `business/settings.blade.php`
- [x] page: `invoice_layout/create.blade.php`
- [ ] page: `invoice_layout/edit.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `invoice_layout/index.blade.php`
- [x] page: `invoice_scheme/index.blade.php`
- [ ] page: `location_settings/index.blade.php` (not individually re-checked; covered by the global rules only)
- [x] page: `printer/create.blade.php`
- [-] page: `printer/edit.blade.php` (no records in the local database to open it with)
- [x] page: `printer/index.blade.php`
- [x] page: `tax_rate/index.blade.php`
- [x] modal: `business_location/create.blade.php`
- [x] modal: `business_location/edit.blade.php`
- [x] modal: `invoice_scheme/create.blade.php`
- [x] modal: `invoice_scheme/edit.blade.php`
- [x] modal: `tax_group/create.blade.php`
- [x] modal: `tax_group/edit.blade.php`
- [x] modal: `tax_rate/create.blade.php`
- [x] modal: `tax_rate/edit.blade.php`
- Partials covered by parent pages (18): `business/partials/settings_business`, `business/partials/settings_contact`, `business/partials/settings_custom_labels`, `business/partials/settings_dashboard`, `business/partials/settings_display_pos`, `business/partials/settings_email`, `business/partials/settings_modules`, `business/partials/settings_payment`, `business/partials/settings_pos`, `business/partials/settings_prefixes`, `business/partials/settings_product`, `business/partials/settings_purchase`, `business/partials/settings_reward_point`, `business/partials/settings_sales`, `business/partials/settings_sms`, `business/partials/settings_system`, `business/partials/settings_tax`, `business/partials/settings_weighing_scale`

## 19. Restaurant (tables, modifiers, kitchen, orders, bookings)

- [x] page: `restaurant/booking/index.blade.php`
- [x] page: `restaurant/kitchen/index.blade.php`
- [x] page: `restaurant/modifier_sets/index.blade.php`
- [x] page: `restaurant/orders/index.blade.php`
- [x] page: `restaurant/table/index.blade.php`
- [ ] modal: `restaurant/booking/create.blade.php` (not individually re-checked; covered by the global rules only)
- [-] modal: `restaurant/booking/show.blade.php` (no records in the local database to open it with)
- [x] modal: `restaurant/modifier_sets/create.blade.php`
- [-] modal: `restaurant/modifier_sets/edit.blade.php` (no records in the local database to open it with)
- [-] modal: `restaurant/product_modifier_set/edit.blade.php` (no records in the local database to open it with)
- [-] modal: `restaurant/product_modifier_set/modifier_for_product.blade.php` (no records in the local database to open it with)
- [x] modal: `restaurant/table/create.blade.php`
- [-] modal: `restaurant/table/edit.blade.php` (no records in the local database to open it with)
- Partials covered by parent pages (6): `restaurant/partials/invoice_layout`, `restaurant/partials/line_orders`, `restaurant/partials/pos_table_dropdown`, `restaurant/partials/show_orders`, `restaurant/product_modifier_set/add_selected_modifiers`, `restaurant/product_modifier_set/product_row`

## 20. Installer & payment gateway (low priority)

- [-] page: `install/check-server.blade.php` (installer, not reachable on an installed app)
- [-] page: `install/details.blade.php` (installer, not reachable on an installed app)
- [-] page: `install/index.blade.php` (installer, not reachable on an installed app)
- [-] page: `install/install-module.blade.php` (installer, not reachable on an installed app)
- [x] page: `install/modules/index.blade.php`
- [-] page: `install/success.blade.php` (installer, not reachable on an installed app)
- [-] page: `install/update_confirmation.blade.php` (installer, not reachable on an installed app)
- Partials covered by parent pages (9): `install/partials/e_license`, `install/partials/i_service`, `install/partials/nav`, `myfatoorah/checkout`, `myfatoorah/error`, `myfatoorah/includes/sectionApplePay`, `myfatoorah/includes/sectionCards`, `myfatoorah/includes/sectionForm`, `myfatoorah/includes/sectionGooglePay`

## Untouched (listed separately, out of scope)


### Print / receipt / PDF templates (receipts must print exactly as before)

- `labels/partials/pdf.blade.php`
- `labels/partials/preview_2.blade.php`
- `labels/partials/preview.blade.php`
- `purchase_order/receipts/download_pdf.blade.php`
- `restaurant/partials/print_line_order.blade.php`
- `sale_pos/partials/show_invoice.blade.php`
- `sale_pos/receipts/classic.blade.php`
- `sale_pos/receipts/columnize-taxes.blade.php`
- `sale_pos/receipts/delivery_note.blade.php`
- `sale_pos/receipts/detailed.blade.php`
- `sale_pos/receipts/elegant.blade.php`
- `sale_pos/receipts/elegant_modified.blade.php`
- `sale_pos/receipts/english-arabic.blade.php`
- `sale_pos/receipts/packing_slip.blade.php`
- `sale_pos/receipts/partial/common_repair_invoice.blade.php`
- `sale_pos/receipts/slim2.blade.php`
- `sale_pos/receipts/slim.blade.php`
- `sell_return/receipt.blade.php`
- `stock_transfer/print.blade.php`

### Shared with PDF (mPDF) output: Blade edits are off-limits, CSS wrappers only

- `contact/ledger.blade.php`
- `contact/ledger_format_2.blade.php`
- `contact/ledger_format_3.blade.php`
- `contact/ledger_format_4.blade.php`
- `contact/partials/ledger_purchase_lines_details.blade.php`

### Email / notification bodies

- `emails/exception.blade.php`
- `emails/plain_html.blade.php`
- `notification/show_template.blade.php`

### Unused (not referenced by any controller/view)

- `sale_pos/create_old.blade.php`
- `sale_pos/edit_old.blade.php`
- `sell_return/tmp_create.blade.php`
- `welcome.blade.php`

### Non-visual (script/style/asset includes)

- `contact/partials/google_map_styles.blade.php`
- `install/envText.blade.php`
- `layouts/module-assets.blade.php`
- `layouts/partials/css.blade.php`
- `layouts/partials/extracss_auth.blade.php`
- `layouts/partials/extracss.blade.php`
- `layouts/partials/javascripts.blade.php`
- `purchase_order/common_js.blade.php`
- `sale_pos/partials/pos_layout_script.blade.php`
- `sale_pos/partials/sale_table_javascript.blade.php`
- `sale_pos/partials/subscriptions_table_javascript.blade.php`
- `sales_order/common_js.blade.php`
- `taxonomy/taxonomies_js.blade.php`

### Third-party published views
- `resources/views/vendor/**` (charts, mail, pagination, passport, nwidart menus): treated as vendor files, not edited.
