uStore has a feature which forces the customer to agree that they have viewed and approved the proof of the print product before they add the product to the cart.

In the uStore admin site, the settings are here:

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/forceProofApprovalAdminSide.jpg "Setting proof approval in uStore admin")

And in uStore client side, you can see the settings here:

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/forceProofApprovalClientSide.jpg "Proof approval in the uStore client")

However, there is nothing preventing the customer from simply checking the box and adding it to the cart without actually clicking to view the proof.

This JavaScript prevents the user from adding the product to the cart if they not actually clicked the proof button AND checked the approval box.

````html
<script type="text/javascript">
  $(document).ready(function(){
    (function ($) {
      var proofViewed = false;
      $('#ctl00_cphMainContent_ctl08_lbtnProof').click(function() { //this line for Legacy stores
      //$('#ctl00_cphMainContent_ctl09_lbtnProof').click(function() { //this line for uStore NG stores
        proofViewed = true;                       
      });
      $('#ctl00_cphMainContentFooter_WizardStepsNextPrev1_ButtonFinish').click(function() { 
	    if(!proofViewed) {
          alert("Please click to view the Proof first");
          return false;
        }
	  });
    }(jQuery));
  });
</script>