In some cases, store owners may want to set the billing address for each customer and prevent the customer from changing it.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/AddBillingAddressButton.jpg "Add billing address") 

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/hideAddAddressButton.js) will hide the Add Address button on the customer checkout:

````html
<script type="text/javascript"> 
  $(document).ready(function() { 
    $("#ctl00_cphMainContent_BillingAddress_lnkAddAddress").hide(); 
  }); 
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").