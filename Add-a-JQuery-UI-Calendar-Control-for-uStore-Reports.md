## Background
When creating uStore Reports using the inbuilt Calendar Control is not as flexible as other Calendar Control such as the JQuery UI Datepicker Calendar Control.

## Solution
Create a new ParamCtrl for use when creating uStore Reports.
Copy the existing ParamTextBox.ascx file to new file named ParamTextBoxCal.ascx.
installDrive:\XMPie\uStore\App\AdminApp\UIControls\ParamCtrl
Add the following [JavaScript code](https://github.com/xmpie-users/uStore-js/blob/master/adminMasterPageCSScontrol.js) to the end of the new ParamTextBoxCal.ascx file:
When creating uStore Reports set the ControlName Field to ParamTextBoxCal for the Report Parameter



````html
<script src="/uStoreAdmin/Js/jquery-ui-1.10.3.custom.min.js"></script>
    <link rel="stylesheet" href="/uStoreAdmin/Css/jquery-ui.custom.css">
	<script>
$( document ).ready(function() {
    $( '#<%= tbParam.ClientID %>').datepicker({ dateFormat: "dd/mm/yy" });	
  }); 
</script>
````

## Note / warning
Changes to the master pages will be overwritten if you repair or update the uStore software. So, take note of your changes and keep a backup file so you can edit the changes again after running the uStore installer. 