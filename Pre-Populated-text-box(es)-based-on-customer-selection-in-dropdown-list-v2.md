
````javascript
  <script type="text/javascript">
$(document).ready( function(){

var emploeDial = $('#Dial_10287');
let firstNameDD = $('#ctl00_cphMainContent_ucDialCustomization_Duc10288_DropDownList')
let firstNameInput = $('#ctl00_cphMainContent_ucDialCustomization_Duc10290_StringTextBox')

let lastNameDD = $('#ctl00_cphMainContent_ucDialCustomization_Duc10291_DropDownList')
let lastNameInput = $('#ctl00_cphMainContent_ucDialCustomization_Duc10289_StringTextBox')

console.log('Empty'); // 
console.log('Output Name: ' + emploeDial[0] ); 


emploeDial [0].addEventListener('change', function(event) 
{
var emploeDialValue = $("#ddlOptions", emploeDial )
if (emploeDialValue[0] !== event.target) return;
	console.log('Output Name: ' + emploeDial ); 
	console.log('Output Name: ' + emploeDialValue .val() ); 

firstNameDD[0].value = emploeDialValue.val();
firstNameInput.val(firstNameDD[0].options[firstNameDD[0].selectedIndex].text);

lastNameDD [0].value = emploeDialValue.val();
lastNameInput .val(lastNameDD [0].options[lastNameDD [0].selectedIndex].text);

}, false);
});

</script>
````