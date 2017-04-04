When you choose to show the pricing table, and don't define any Fixed Cost prices, it seems odd to show this column in the pricing table. 

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/hideFixedCostColumn.jpg "Pricing table")

It is very easy to hide the column with two lines of JavaScript:

````html
<script type="text/javascript"> 
  $(document).ready(function() { 
    $('table#ctl00_cphMainContent_ucPricingTable_ucPricingTablePricingTableUI_DGProductPricing_ctl00 thead th:nth-child(3)').hide();
    $('table#ctl00_cphMainContent_ucPricingTable_ucPricingTablePricingTableUI_DGProductPricing_ctl00 tbody td:nth-child(3)').hide();
  });
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").