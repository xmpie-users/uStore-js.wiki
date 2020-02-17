uStore provides a link for customers to click to get a preview dynamic products with their customizations.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/refreshPreviewLink.jpg "Refresh preview")

Sometimes a customer would prefer that the preview is created automatically rather than manually.

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/autoPreviewRefreshV1.js) automatically updates the preview to be created whenever a customization dial loses focus:

````html
<script type="text/javascript">
  var refreshURL;
  $(document).ready(function(){
    if (window.location.href.indexOf("Customization") > 1 ) {
      refreshURL = $("[nowaitingdiv]").attr("href");
      $(".Duc[dialid] [tabindex]").change(function(){
        if (refreshURL.length > 0)
          window.location.href=refreshURL;
      });
    }
  });
</script>
````

The following modified script has been tested on uStore NG theme v12.1 and handles both text field and Gallery Gridview Dial controls:

````html
<script type="text/javascript">
  $(document).ready(function(){
    if (window.location.href.indexOf("Customization") > 1 ) {
      $(".Duc[dialid] [tabindex]").change(function(){
          $('#ctl00_cphMainContent_ucDialCustomization_btnUpdateThumbnails').click();
      });
      $(".FieldOptionItem").click(function(){
          $('#ctl00_cphMainContent_ucDialCustomization_btnUpdateThumbnails').click();
      });
    }
  });
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").