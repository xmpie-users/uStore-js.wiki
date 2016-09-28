# Setting orders search to advanced by default

When a customer clicks into the Order history area of My Account, there is a search option at the top which allows the user to search through previous orders. By default only the basic or simple search options are shown by default, and the user needs to click the "advanced" link to see the advanced search settings.

Some customers want the advanced search settings shown when the user browses to the page.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/advancedOrderSearch.jpg "Advanced settings")

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/advancedSearchDefault.js) can be added to the relevant store to achieve this:

````html
<script type="text/javascript">
  $(document).ready(function (){
    if (window.location.href.toLowerCase().indexOf ("orderhistory") > -1)
      ChangeSearchType(3);
  })
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").