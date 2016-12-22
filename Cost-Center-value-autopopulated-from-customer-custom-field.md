uStore provides a cost center clearing method for customers to use when ordering. This allows the customer to enter a cost center number at checkout and you can use this information in uStore reports when billing the customer later.

By default there is only one empty input box and no pre-population of users cost center.

[Show JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/CostCenterAutoPopulation.js) works by adding a default value to the existing cost center text box. The default value is populated from the Custom User Field (Custom1) of the purchasing customer.

Additional this examples shows how to append a Custom User Field (Custom1) to the Cost Center Clearing using the xmp JavaScript SDK.

````html
<script type="text/javascript">
if(window.location.pathname.indexOf("CheckoutPaymentSubmission.aspx") > 0){
   $( document ).ready(function() {
		document.getElementById("ctl00_cphMainContent_ctlClearingUserData10000_txtCostCenter").defaultValue = xmp.sdk.storeFrontParams.currentUser.custom1
   });
}
</script>
````

For information on how to add JavaScript to your store, [click here](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").
