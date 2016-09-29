In some cases it may be useful to show the OrderProductId in the shopping cart.

For example, if the customer starts to configure a product in order to get a price (quote) and saves the partly completed order, they may want to refer to this as the Quote ID?

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/orderProductIdInCart.jpg "OrderProductId displayed in the cart")

````html
<script type="text/javascript">
$("document").ready(function() {
  if (document.title.indexOf("Cart") > -1) {
    $(".divNickName").each(function(key,value){
      $(this).prepend("JOB ID: " + $(this).attr("orderproductid") + " ");
    });
  }
});
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").