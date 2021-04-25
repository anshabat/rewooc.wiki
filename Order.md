* parent_id
* status
* currency
* version
* prices_include_tax
* date_created
* date_modified
* discount_total
* discount_tax
* shipping_total
* shipping_tax
* cart_tax
* total
* total_tax
* customer_id
* order_key
* billing
  * first_name
  * last_name 
  * company   
  * address_1 
  * address_2 
  * city      
  * state     
  * postcode  
  * country   
  * email     
  * phone     
* shipping
  * first_name
  * last_name 
  * company   
  * address_1 
  * address_2 
  * city      
  * state     
  * postcode  
  * country   
* payment_method
* payment_method_title
* transaction_id
* customer_ip_address
* customer_user_agent
* created_via
* customer_note
* date_completed
* date_paid
* cart_hash

## Billing info
* set_customer_id(id: number)
* set_billing_first_name(name: string)
* 
## Cart items
* add_product(product: WC_Product, quantity: number)
* 

## Actions
* calculate_totals() - update total info after changing data
* save() - post order to database
* payment_complete() - set order as paid. Order must have an ID to work properly