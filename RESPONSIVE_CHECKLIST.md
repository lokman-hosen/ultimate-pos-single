# Responsive checklist

Branch: `ui/mobile-responsive`. Scope: presentation only (CSS + purely presentational Blade). See RESPONSIVE_REPORT.md for details.

Legend: `[ ]` todo · `[x]` done · `[-]` skipped (reason given inline). **page** = full page (`@extends`), **modal** = rendered into a Bootstrap modal, partials are covered through their parent page.

Note: `Modules/` is not present on disk even though `modules_statuses.json` lists 22 modules, so there are no module views to cover. See the report.


## 1. Layout (header, sidebar, footer, global)

- [ ] Global: Viewport meta in every layout
- [ ] Global: Header / navbar overflow at 320px
- [ ] Global: Sidebar off-canvas on mobile
- [ ] Global: No horizontal page scroll at 320px
- [ ] Global: Box / panel padding on xs
- [ ] Global: Box header tool buttons wrap
- [ ] Global: Modals near full-width, scrollable body
- [ ] Global: Form inputs full-width, 16px font on mobile
- [ ] Global: Select2 width / dropdown inside viewport
- [ ] Global: Datepicker / daterangepicker visible on xs
- [ ] Global: Touch targets ~40px
- [ ] Global: Tooltips / popovers on-screen
- [ ] Global: DataTables controls stack on xs; tables scroll in own container
- [ ] Global: Row "Actions" dropdowns not clipped
- [ ] Global: Filter boxes: 1 col xs / 2 col sm
- [ ] Global: RTL check
- Partials covered by parent pages (29): `components/avatar`, `components/document_help_text`, `components/filters`, `components/static`, `components/widget`, `layouts/app`, `layouts/auth2`, `layouts/auth`, `layouts/guest`, `layouts/home`, `layouts/install`, `layouts/partials/calculator`, `layouts/partials/error`, `layouts/partials/footer`, `layouts/partials/footer_pos`, `layouts/partials/footer-restaurant`, `layouts/partials/header-auth`, `layouts/partials/header`, `layouts/partials/header-notifications`, `layouts/partials/header-pos`, `layouts/partials/header-restaurant`, `layouts/partials/home_header`, `layouts/partials/language_btn`, `layouts/partials/logo`, `layouts/partials/module_form_part`, `layouts/partials/notification_list`, `layouts/partials/search_settings`, `layouts/partials/sidebar`, `layouts/restaurant`

## 2. Auth (login / register / password)

- [ ] page: `auth/login.blade.php`
- [ ] page: `auth/passwords/email.blade.php`
- [ ] page: `auth/passwords/reset.blade.php`
- [ ] page: `auth/register.blade.php`
- [ ] page: `business/register.blade.php`
- [ ] modal: `business/partials/terms_conditions.blade.php`
- Partials covered by parent pages (1): `business/partials/register_form`

## 3. Dashboard

- [ ] page: `dashboard_configurator/edit.blade.php`
- [ ] page: `home/calendar.blade.php`
- [ ] page: `home/index.blade.php`
- [ ] modal: `home/notification_modal.blade.php`
- [ ] modal: `home/todays_profit_modal.blade.php`
- Partials covered by parent pages (11): `dashboard_configurator/partials/row`, `dashboard_configurator/partials/row_options`, `dashboard_configurator/partials/widget`, `home/partials/expense`, `home/partials/invoice_due`, `home/partials/net`, `home/partials/purchase_due`, `home/partials/total_purchase`, `home/partials/total_purchase_return`, `home/partials/total_sell`, `home/partials/total_sell_return`

## 4. Users & Roles

- [ ] page: `manage_user/create.blade.php`
- [ ] page: `manage_user/edit.blade.php`
- [ ] page: `manage_user/index.blade.php`
- [ ] page: `manage_user/show.blade.php`
- [ ] page: `role/create.blade.php`
- [ ] page: `role/edit.blade.php`
- [ ] page: `role/index.blade.php`
- [ ] page: `sales_commission_agent/index.blade.php`
- [ ] page: `user/profile.blade.php`
- [ ] modal: `sales_commission_agent/create.blade.php`
- [ ] modal: `sales_commission_agent/edit.blade.php`
- Partials covered by parent pages (4): `role/partials/module_permissions`, `user/edit_profile_form_part`, `user/form`, `user/show_details`

## 5. Contacts (customers / suppliers / groups)

- [ ] page: `contact/contact_map.blade.php`
- [ ] page: `contact/import.blade.php`
- [ ] page: `contact/index.blade.php`
- [ ] page: `contact/show.blade.php`
- [ ] page: `customer_group/index.blade.php`
- [ ] modal: `contact/create.blade.php`
- [ ] modal: `contact/edit.blade.php`
- [ ] modal: `customer_group/create.blade.php`
- [ ] modal: `customer_group/edit.blade.php`
- [ ] modal: `documents_and_notes/create.blade.php`
- [ ] modal: `documents_and_notes/edit.blade.php`
- [ ] modal: `documents_and_notes/show.blade.php`
- [ ] modal: `ledger_discount/create.blade.php`
- [ ] modal: `ledger_discount/edit.blade.php`
- Partials covered by parent pages (12): `contact/contact_basic_info`, `contact/contact_more_info`, `contact/contact_payment_info`, `contact/contact_tax_info`, `contact/partials/contact_info_tab`, `contact/partials/contact_payments_tab`, `contact/partials/documents_and_notes_tab`, `contact/partials/ledger_tab`, `contact/partials/payment_row`, `contact/partials/stock_report_tab`, `contact/partials/subscriptions`, `documents_and_notes/index`

## 6. Products (list, add/edit, variations, import, labels UI, stock)

- [ ] page: `barcode/create.blade.php`
- [ ] page: `barcode/edit.blade.php`
- [ ] page: `barcode/index.blade.php`
- [ ] page: `brand/index.blade.php`
- [ ] page: `import_opening_stock/index.blade.php`
- [ ] page: `import_products/index.blade.php`
- [ ] page: `labels/show.blade.php`
- [ ] page: `opening_stock/add.blade.php`
- [ ] page: `product/add-selling-prices.blade.php`
- [ ] page: `product/bulk-edit.blade.php`
- [ ] page: `product/create.blade.php`
- [ ] page: `product/edit.blade.php`
- [ ] page: `product/index.blade.php`
- [ ] page: `product/stock_history.blade.php`
- [ ] page: `selling_price_group/index.blade.php`
- [ ] page: `selling_price_group/update_product_price.blade.php`
- [ ] page: `taxonomy/index.blade.php`
- [ ] page: `unit/index.blade.php`
- [ ] page: `variation/index.blade.php`
- [ ] page: `warranties/index.blade.php`
- [ ] modal: `brand/create.blade.php`
- [ ] modal: `brand/edit.blade.php`
- [ ] modal: `opening_stock/ajax_add.blade.php`
- [ ] modal: `product/partials/edit_product_location_modal.blade.php`
- [ ] modal: `product/partials/quick_add_product.blade.php`
- [ ] modal: `product/partials/toggle_woocommerce_sync_modal.blade.php`
- [ ] modal: `product/view-modal.blade.php`
- [ ] modal: `product/view-product-group-prices.blade.php`
- [ ] modal: `selling_price_group/create.blade.php`
- [ ] modal: `selling_price_group/edit.blade.php`
- [ ] modal: `taxonomy/create.blade.php`
- [ ] modal: `taxonomy/edit.blade.php`
- [ ] modal: `unit/create.blade.php`
- [ ] modal: `unit/edit.blade.php`
- [ ] modal: `variation/create.blade.php`
- [ ] modal: `variation/edit.blade.php`
- [ ] modal: `warranties/create.blade.php`
- [ ] modal: `warranties/edit.blade.php`
- Partials covered by parent pages (23): `labels/partials/show_table_rows`, `opening_stock/form-part`, `product/partials/bulk_edit_product_row`, `product/partials/bulk_edit_variation_row`, `product/partials/combo_product_details`, `product/partials/combo_product_entry_row`, `product/partials/combo_product_form_part`, `product/partials/edit_product_variation_row`, `product/partials/edit_single_product_form_part`, `product/partials/edit_variable_product_form_part`, `product/partials/product_list`, `product/partials/product_stock_details`, `product/partials/product_variation_row`, `product/partials/product_variation_template`, `product/partials/quick_product_opening_stock`, `product/partials/single_product_details`, `product/partials/single_product_form_part`, `product/partials/variable_product_details`, `product/partials/variable_product_form_part`, `product/partials/variation_value_row`, `product/show`, `product/stock_history_details`, `taxonomy/ajax_index`

## 7. Purchases & Purchase Orders & Requisitions

- [ ] page: `purchase/create.blade.php`
- [ ] page: `purchase/edit.blade.php`
- [ ] page: `purchase/index.blade.php`
- [ ] page: `purchase_order/create.blade.php`
- [ ] page: `purchase_order/edit.blade.php`
- [ ] page: `purchase_order/index.blade.php`
- [ ] page: `purchase/partial-receive.blade.php`
- [ ] page: `purchase/partial-receive-history.blade.php`
- [ ] page: `purchase_requisition/create.blade.php`
- [ ] page: `purchase_requisition/index.blade.php`
- [ ] modal: `purchase_order/edit_status_modal.blade.php`
- [ ] modal: `purchase_order/show.blade.php`
- [ ] modal: `purchase/partials/import_purchase_products_modal.blade.php`
- [ ] modal: `purchase/partials/update_purchase_status_modal.blade.php`
- [ ] modal: `purchase_requisition/show.blade.php`
- [ ] modal: `purchase/show.blade.php`
- Partials covered by parent pages (10): `purchase/partials/edit_purchase_entry_row`, `purchase/partials/imported_purchase_product_rows`, `purchase/partials/keyboard_shortcuts`, `purchase/partials/keyboard_shortcuts_details`, `purchase/partials/purchase_entry_row`, `purchase/partials/purchase_order_lines`, `purchase/partials/purchase_table`, `purchase/partials/show_details`, `purchase_requisition/partials/purchase_requisition_lines`, `purchase_requisition/product_list`

## 8. Purchase Return

- [ ] page: `purchase_return/add.blade.php`
- [ ] page: `purchase_return/create.blade.php`
- [ ] page: `purchase_return/edit.blade.php`
- [ ] page: `purchase_return/index.blade.php`
- [ ] modal: `purchase_return/show.blade.php`
- Partials covered by parent pages (2): `purchase_return/partials/product_table_row`, `purchase_return/partials/purchase_return_list`

## 9. POS screen & POS sale list / drafts / quotations / subscriptions

- [ ] page: `sale_pos/create.blade.php`
- [ ] page: `sale_pos/display.blade.php`
- [ ] page: `sale_pos/draft.blade.php`
- [ ] page: `sale_pos/edit.blade.php`
- [ ] page: `sale_pos/index.blade.php`
- [ ] page: `sale_pos/partials/guest_payment_form.blade.php`
- [ ] page: `sale_pos/quotations.blade.php`
- [ ] page: `sale_pos/subscriptions.blade.php`
- [ ] modal: `sale_pos/partials/configure_search_modal.blade.php`
- [ ] modal: `sale_pos/partials/edit_discount_modal.blade.php`
- [ ] modal: `sale_pos/partials/edit_order_tax_modal.blade.php`
- [ ] modal: `sale_pos/partials/edit_shipping_modal.blade.php`
- [ ] modal: `sale_pos/partials/invoice_url_modal.blade.php`
- [ ] modal: `sale_pos/partials/mobile_product_suggestions.blade.php`
- [ ] modal: `sale_pos/partials/payment_modal.blade.php`
- [ ] modal: `sale_pos/partials/recent_transactions_modal.blade.php`
- [ ] modal: `sale_pos/partials/recurring_invoice_modal.blade.php`
- [ ] modal: `sale_pos/partials/row_edit_product_price_modal.blade.php`
- [ ] modal: `sale_pos/partials/service_staff_availability_modal.blade.php`
- [ ] modal: `sale_pos/partials/service_staff_replacement_modal.blade.php`
- [ ] modal: `sale_pos/partials/suspended_sales_modal.blade.php`
- [ ] modal: `sale_pos/partials/suspend_note_modal.blade.php`
- [ ] modal: `sale_pos/partials/weighing_scale_modal.blade.php`
- [ ] modal: `sale_pos/show.blade.php`
- Partials covered by parent pages (22): `sale_pos/partials/activity_row`, `sale_pos/partials/featured_products`, `sale_pos/partials/keyboard_shortcuts`, `sale_pos/partials/keyboard_shortcuts_details`, `sale_pos/partials/payment_row`, `sale_pos/partials/payment_row_form`, `sale_pos/partials/payment_type_details`, `sale_pos/partials/pos_form_actions`, `sale_pos/partials/pos_form`, `sale_pos/partials/pos_form_edit`, `sale_pos/partials/pos_form_totals`, `sale_pos/partials/pos_sidebar`, `sale_pos/partials/product_list`, `sale_pos/partials/product_list_box`, `sale_pos/partials/product_list_paginator`, `sale_pos/partials/recent_transactions`, `sale_pos/partials/recent_transactions_box`, `sale_pos/partials/right_div`, `sale_pos/partials/sale_line_details`, `sale_pos/partials/sales_table`, `sale_pos/partials/subscriptions_table`, `sale_pos/product_row`

## 10. Sales (non-POS add/edit, sales list, sales order, shipments, import)

- [ ] page: `discount/index.blade.php`
- [ ] page: `import_sales/index.blade.php`
- [ ] page: `import_sales/preview.blade.php`
- [ ] page: `sales_order/index.blade.php`
- [ ] page: `sell/create.blade.php`
- [ ] page: `sell/edit.blade.php`
- [ ] page: `sell/index.blade.php`
- [ ] page: `sell/shipments.blade.php`
- [ ] page: `types_of_service/index.blade.php`
- [ ] modal: `discount/create.blade.php`
- [ ] modal: `discount/edit.blade.php`
- [ ] modal: `sales_order/edit_status_modal.blade.php`
- [ ] modal: `sell/partials/edit_shipping.blade.php`
- [ ] modal: `sell/view_media.blade.php`
- [ ] modal: `types_of_service/create.blade.php`
- [ ] modal: `types_of_service/edit.blade.php`
- [ ] modal: `types_of_service/pos_form_modal.blade.php`
- Partials covered by parent pages (5): `sell/partials/direct_sell_table_styles`, `sell/partials/media_table`, `sell/partials/payment_status`, `sell/partials/sell_list_filters`, `types_of_service/invoice_layout_settings`

## 11. Sell Return

- [ ] page: `sell_return/add.blade.php`
- [ ] page: `sell_return/index.blade.php`
- [ ] modal: `sell_return/show.blade.php`
- Partials covered by parent pages (2): `sell_return/partials/product_row`, `sell_return/partials/sell_return_list`

## 12. Stock Transfer

- [ ] page: `stock_transfer/create.blade.php`
- [ ] page: `stock_transfer/edit.blade.php`
- [ ] page: `stock_transfer/index.blade.php`
- [ ] modal: `stock_transfer/partials/update_status_modal.blade.php`
- [ ] modal: `stock_transfer/show.blade.php`
- Partials covered by parent pages (2): `stock_transfer/partials/details`, `stock_transfer/partials/product_table_row`

## 13. Stock Adjustment

- [ ] page: `stock_adjustment/create.blade.php`
- [ ] page: `stock_adjustment/index.blade.php`
- [ ] modal: `stock_adjustment/show.blade.php`
- Partials covered by parent pages (1): `stock_adjustment/partials/product_table_row`

## 14. Expenses

- [ ] page: `expense_category/index.blade.php`
- [ ] page: `expense/create.blade.php`
- [ ] page: `expense/edit.blade.php`
- [ ] page: `expense/import.blade.php`
- [ ] page: `expense/index.blade.php`
- [ ] page: `expense/show.blade.php`
- [ ] modal: `expense/add_expense_modal.blade.php`
- [ ] modal: `expense_category/create.blade.php`
- [ ] modal: `expense_category/edit.blade.php`
- Partials covered by parent pages (1): `expense/recur_expense_form_part`

## 15. Payment Accounts & Payments

- [ ] page: `account/cash_flow.blade.php`
- [ ] page: `account/index.blade.php`
- [ ] page: `account_reports/balance_sheet.blade.php`
- [ ] page: `account_reports/payment_account_report.blade.php`
- [ ] page: `account_reports/trial_balance.blade.php`
- [ ] page: `account/show.blade.php`
- [ ] page: `cash_register/create.blade.php`
- [ ] page: `cash_register/index.blade.php`
- [ ] page: `transaction_payment/index.blade.php`
- [ ] modal: `account/create.blade.php`
- [ ] modal: `account/deposit.blade.php`
- [ ] modal: `account/edit_account_transaction.blade.php`
- [ ] modal: `account/edit.blade.php`
- [ ] modal: `account_reports/link_account_modal.blade.php`
- [ ] modal: `account/transfer.blade.php`
- [ ] modal: `account_types/create.blade.php`
- [ ] modal: `account_types/edit.blade.php`
- [ ] modal: `cash_register/close_register_modal.blade.php`
- [ ] modal: `cash_register/edit.blade.php`
- [ ] modal: `cash_register/register_details.blade.php`
- [ ] modal: `transaction_payment/edit.blade.php`
- [ ] modal: `transaction_payment/edit_payment_row.blade.php`
- [ ] modal: `transaction_payment/payment_row.blade.php`
- [ ] modal: `transaction_payment/pay_supplier_due_modal.blade.php`
- [ ] modal: `transaction_payment/show_payments.blade.php`
- [ ] modal: `transaction_payment/single_payment_view.blade.php`
- Partials covered by parent pages (6): `cash_register/payment_details`, `cash_register/register_product_details`, `transaction_payment/payment_business_details`, `transaction_payment/payment_type_details`, `transaction_payment/show_child_payments`, `transaction_payment/transaction_supplier_details`

## 16. Reports

- [ ] page: `report/activity_log.blade.php`
- [ ] page: `report/contact.blade.php`
- [ ] page: `report/customer_group.blade.php`
- [ ] page: `report/expense_report.blade.php`
- [ ] page: `report/gst_purchase_report.blade.php`
- [ ] page: `report/gst_sales_report.blade.php`
- [ ] page: `report/items_report.blade.php`
- [ ] page: `report/lot_report.blade.php`
- [ ] page: `report/payment_by_age_report.blade.php`
- [ ] page: `report/product_purchase_report.blade.php`
- [ ] page: `report/product_sell_report.blade.php`
- [ ] page: `report/product_stock_details.blade.php`
- [ ] page: `report/profit_loss.blade.php`
- [ ] page: `report/purchase_payment_report.blade.php`
- [ ] page: `report/purchase_report.blade.php`
- [ ] page: `report/purchase_sale_product_report.blade.php`
- [ ] page: `report/purchase_sell.blade.php`
- [ ] page: `report/register_report.blade.php`
- [ ] page: `report/sale_report.blade.php`
- [ ] page: `report/sales_representative.blade.php`
- [ ] page: `report/sell_payment_report.blade.php`
- [ ] page: `report/service_staff_report.blade.php`
- [ ] page: `report/stock_adjustment_report.blade.php`
- [ ] page: `report/stock_expiry_report.blade.php`
- [ ] page: `report/stock_report.blade.php`
- [ ] page: `report/table_report.blade.php`
- [ ] page: `report/tax_report.blade.php`
- [ ] page: `report/trending_products.blade.php`
- [ ] modal: `report/partials/stock_expiry_edit_modal.blade.php`
- Partials covered by parent pages (26): `activity_log/activities`, `report/partials/clossing_stock_report_table`, `report/partials/net_gross_profit_report_details`, `report/partials/opening_stock_report_table`, `report/partials/product_sell_report_by_brand`, `report/partials/product_sell_report_by_category`, `report/partials/profit_by_brands`, `report/partials/profit_by_categories`, `report/partials/profit_by_customer`, `report/partials/profit_by_date`, `report/partials/profit_by_day`, `report/partials/profit_by_invoice`, `report/partials/profit_by_locations`, `report/partials/profit_by_products`, `report/partials/profit_by_service_staff`, `report/partials/profit_loss_details`, `report/partials/purchase_sale_product_data`, `report/partials/sales_representative_commission`, `report/partials/sales_representative_expenses`, `report/partials/sales_representative_payments_with_cmmsn`, `report/partials/sales_representative_sales`, `report/partials/service_staff_line_orders_table`, `report/partials/service_staff_orders_table`, `report/partials/stock_report_table`, `report/partials/tax_details`, `report/stock_details`

## 17. Notification templates

- [ ] page: `notification_template/index.blade.php`
- Partials covered by parent pages (2): `notification_template/partials/tabs`, `notification_template/partials/tags`

## 18. Settings (business, locations, invoice, barcode, printers, tax, etc.)

- [ ] page: `backup/index.blade.php`
- [ ] page: `business_location/index.blade.php`
- [ ] page: `business/settings.blade.php`
- [ ] page: `invoice_layout/create.blade.php`
- [ ] page: `invoice_layout/edit.blade.php`
- [ ] page: `invoice_layout/index.blade.php`
- [ ] page: `invoice_scheme/index.blade.php`
- [ ] page: `location_settings/index.blade.php`
- [ ] page: `printer/create.blade.php`
- [ ] page: `printer/edit.blade.php`
- [ ] page: `printer/index.blade.php`
- [ ] page: `tax_rate/index.blade.php`
- [ ] modal: `business_location/create.blade.php`
- [ ] modal: `business_location/edit.blade.php`
- [ ] modal: `invoice_scheme/create.blade.php`
- [ ] modal: `invoice_scheme/edit.blade.php`
- [ ] modal: `tax_group/create.blade.php`
- [ ] modal: `tax_group/edit.blade.php`
- [ ] modal: `tax_rate/create.blade.php`
- [ ] modal: `tax_rate/edit.blade.php`
- Partials covered by parent pages (18): `business/partials/settings_business`, `business/partials/settings_contact`, `business/partials/settings_custom_labels`, `business/partials/settings_dashboard`, `business/partials/settings_display_pos`, `business/partials/settings_email`, `business/partials/settings_modules`, `business/partials/settings_payment`, `business/partials/settings_pos`, `business/partials/settings_prefixes`, `business/partials/settings_product`, `business/partials/settings_purchase`, `business/partials/settings_reward_point`, `business/partials/settings_sales`, `business/partials/settings_sms`, `business/partials/settings_system`, `business/partials/settings_tax`, `business/partials/settings_weighing_scale`

## 19. Restaurant (tables, modifiers, kitchen, orders, bookings)

- [ ] page: `restaurant/booking/index.blade.php`
- [ ] page: `restaurant/kitchen/index.blade.php`
- [ ] page: `restaurant/modifier_sets/index.blade.php`
- [ ] page: `restaurant/orders/index.blade.php`
- [ ] page: `restaurant/table/index.blade.php`
- [ ] modal: `restaurant/booking/create.blade.php`
- [ ] modal: `restaurant/booking/show.blade.php`
- [ ] modal: `restaurant/modifier_sets/create.blade.php`
- [ ] modal: `restaurant/modifier_sets/edit.blade.php`
- [ ] modal: `restaurant/product_modifier_set/edit.blade.php`
- [ ] modal: `restaurant/product_modifier_set/modifier_for_product.blade.php`
- [ ] modal: `restaurant/table/create.blade.php`
- [ ] modal: `restaurant/table/edit.blade.php`
- Partials covered by parent pages (6): `restaurant/partials/invoice_layout`, `restaurant/partials/line_orders`, `restaurant/partials/pos_table_dropdown`, `restaurant/partials/show_orders`, `restaurant/product_modifier_set/add_selected_modifiers`, `restaurant/product_modifier_set/product_row`

## 20. Installer & payment gateway (low priority)

- [ ] page: `install/check-server.blade.php`
- [ ] page: `install/details.blade.php`
- [ ] page: `install/index.blade.php`
- [ ] page: `install/install-module.blade.php`
- [ ] page: `install/modules/index.blade.php`
- [ ] page: `install/success.blade.php`
- [ ] page: `install/update_confirmation.blade.php`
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
