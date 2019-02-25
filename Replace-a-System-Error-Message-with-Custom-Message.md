Sometimes your users will receive generic system error messages that do not have the option to be localized.

In such a case, you can choose to replace the contents of the message based on its ID and a string that it contains.

In the following example, the element ID is _ValidationSummary1_ with the string that we are looking for is _IncludeExceptionDetailInFaults_ and the message that will be displayed is _"Please contact your representative."_

The _if_ condition also checks that the element is not null or undefined, in order to avoid possible errors.

````html
<script type="text/javascript">
$( document ).ready(function() {
	var elem = document.getElementById('ValidationSummary1');
	if(typeof elem !== 'undefined' && elem !== null && elem.innerHTML.indexOf("IncludeExceptionDetailInFaults") !== -1) {
		elem.innerHTML = "Please contact your representative.";
	}
});
</script>
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").