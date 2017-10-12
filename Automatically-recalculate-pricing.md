On the finalize step when adding a product to the cart, uStore provides a link for the user to click to update the calculated price after they change the quantity or product properties.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/recalculatePriceLink.jpg "Update Pricing link")

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/autoRecalculatePrices.js) can update the price automatically when the quantity or properties change to save your customer from wearing out their mouse button.

Note that you will have to update the string arrays of the property dial ids used by your product.

````html
<script type="text/javascript">
$(document).ready(function() { 

  // product property dial ids:
  var ddlAutoCalc = ["10809"]; // array of Dropdown list dial ids
  var txtAutoCalc = ["10810"]; // array of Text field dial ids

  var pathname = window.location.pathname.toLowerCase(); 
  if (pathname.indexOf("orderfinalstep.aspx") > 0) { 
    // update if dropdown quantity changes
    $("#ctl00_cphMainContent_ddlNumCopies").on('change', function() {
      autoRecalculate(); 
    });
  
    // update if text input quantity changes
    $("#ctl00_cphMainContent_txtNumCopies").on('input', function() {
      autoRecalculate(); 
    });
    
    //update if drop-down list product properties change
    $.each(ddlAutoCalc, function( index, value ) {
      $("#ctl00_cphMainContent_ctl11_Duc" + value + "_DropDownList").on('change', function() {
        autoRecalculate(); 
      });
    });
    
    //update if text product properties change
    $.each(txtAutoCalc, function( index, value ) {
      $("#ctl00_cphMainContent_ctl11_Duc" + value + "_StringTextBox").on('blur', function() {
        autoRecalculate(); 
      });
    }); 

    //update if a gallery list view property is changed
    $(".FieldOptionItem").on('click', function() {
      autoRecalculate(); 
    });
  }
});

function autoRecalculate () {
	if ($("#ctl00_cphMainContent_btnRecalculate").attr("href").length > 0)    
		window.location.href = 'javascript:WebForm_DoPostBackWithOptions(new WebForm_PostBackOptions("ctl00$cphMainContent$btnRecalculate", "", true, "", "", false, true))';
}
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").