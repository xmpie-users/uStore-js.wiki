# Set Shipping address to "Use Billing Address" by default

When delivery is turned on for a store, the default checkout settings requests the customer to enter a shipping address.

Some customers want the shipping address to be set to "Use Billing Address" by default, and allow the cusotmer to manually change to another address only if they want to.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/UseBillingAddress.jpg "Use Billing Address")

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/useBillingAddress.js) can be added to the relevant store to achieve this:

````html
<script type="text/javascript">
  $(document).ready(function(){
    if (window.location.href.toLowerCase().indexOf ("checkoutfinal") > -1)
      $('#radAsBilling').prop('checked','checked');
  })
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").