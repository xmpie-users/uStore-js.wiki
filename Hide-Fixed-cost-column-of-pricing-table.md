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

Further: If you also want to hide the Fixed Price row from the summary table when the Fixed price is $0.00:

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/hideFixedCostRow.jpg "Price summary table")

You can use this script:

````html
<script type="text/javascript"> 
  $(document).ready(function() { 
    var fp = $('tr#OrderFinalStep_PriceReview_PriceTag td:nth-child(3)').text();
    if (fp == '$0.00') {
      $('tr#OrderFinalStep_PriceReview_PriceTag').hide();

      //you can uncomment the following the two lines to also hide the table column as described earlier.
      //$('table#ctl00_cphMainContent_ucPricingTable_ucPricingTablePricingTableUI_DGProductPricing_ctl00 thead th:nth-child(3)').hide();
      //$('table#ctl00_cphMainContent_ucPricingTable_ucPricingTablePricingTableUI_DGProductPricing_ctl00 tbody td:nth-child(3)').hide();
    }
  });
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").