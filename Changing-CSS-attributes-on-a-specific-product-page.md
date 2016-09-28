# Changing CSS attributes on a specific product page

Some customers have a particular product where they want or need to change one or more CSS attributes on the product page.

This JavaScript detects the page title (which uStore changes based on the site section and on the product) and enables you to change specific CSS attributes based on the page title.

Therefore, this example enables you to change the CSS for a particular product in the store.

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/changeCSSattributeForSpecificProduct.js) changes the background of the contentArea div to a JPG rather than the default white background - but only for a specific product:

````html
<script type="text/javascript">
  $(document).ready(function (){
    var pageTitle = document.title;
    if (pageTitle = "YOUR TITLE") //change to the title of your page
    {
      //change to the id or class of the object you want to change, and set the requied css attribute
      $("#contentArea").css("background","url(/uStore/Imags/skinName/image.jpg) no-repeat 0 0");
    } else {
      $("#contentArea").css("background-color","#ffffff");
    }
});
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").