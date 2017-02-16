By default, a sub-menu item will only be shown if you choose its parent menu item or choose it.

In case you always want to always show all items, then you can add some code to do it.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/ShowMenusAlways.png "Show all menu items")

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/ShowMenusAlways.js) can be added to the relevant store to achieve this:

````html
<script type="text/javascript">
  $(document).ready(function() {
    $(".rtUL").show();
  });
</script>
````

The same code can be altered to always show any item, according to its class or ID, by changing the ".rtUL" the following way:<br>
".ClassName"<br>
"#IDName"

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").