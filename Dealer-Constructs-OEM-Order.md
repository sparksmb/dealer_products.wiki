1. Dealer starts new order
    ```ruby
    GET /orders/new
    ```
1. Selects OEM
1. Form fills address and go to next step
    ```ruby
    o = Order.new(
      buyer: current_user,
      buyer_org_id: current_user.organization,
      seller_org_id: seller_org_id
      delivery_address_id: address
    )
    o.save! 
    ```
1. Browse OEM products
1. View product details
1. Add product to order
    ```ruby
    AddProductToOrder.execute(product_id, order_id)
    ```
1. View order details
    ```ruby
    order = Order.find(1)
    items = o.order_items
    ```
1. Change order item priority
    ```ruby
    item.move_lower
    ```
1. Set request date
    ```ruby
    item.update(requested_date: 15.days.from_now)
    ```
1. Submit order
    ```ruby
    loc = o.seller.best_manufacturing_location(o)
    o.seller.manufactorings << Manufacturing.create(sellable: o.product, location: loc)
    ```
1. OEM fulfills order
    ```ruby
    o.buyer.inventories << Iventory.create(sellable: o.product.sellable)
    ```

 