If you want to have a drop down list that shows values from a MS SQL table and if one value selected it filles the text input fields of uStore with those values from the MS SQL Table row selected please use the following how to:
Example:
![Animation of the result](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-animation.gif)


<iframe width="1261" height="719" src="https://www.youtube.com/embed/nx4BZ9u4rMQ" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>





1. Add your MS SQL database to a table.
   ![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/Javascript_Instruction.png)
2. Add the database to uStore admin ![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-datasource1.png) ![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-datasource2.png)
3. Add all needed dials in the customization wizard


3a. For every child value we need an additional placeholder dial 

4. Open it in the uStore frontend and write down the ids of the child dropdown list and the text field the value needs to be 

![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-1.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-2.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-3.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-4.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-5.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-6.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-7.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-8.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-9.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-10.jpg)
![](https://raw.githubusercontent.com/xmpie-users/uStore-js/master/images/prepopulation-dropdown-11.jpg)





Javascript for the HTML Generic window:

```<script type="text/javascript">
//Definition of the parent drop down list id without #
var ParentDD = 'ctl00_cphMainContent_ucDialCustomization_Duc23927_DropDownList';
//First value is the dropdown list id and the second value is the id of the visible text box
var ChildDD = [
['ctl00_cphMainContent_ucDialCustomization_Duc23930_DropDownList','ctl00_cphMainContent_ucDialCustomization_Duc23922_StringTextBox'],
['ctl00_cphMainContent_ucDialCustomization_Duc23931_DropDownList','ctl00_cphMainContent_ucDialCustomization_Duc23923_StringTextBox'],
['ctl00_cphMainContent_ucDialCustomization_Duc23932_DropDownList','ctl00_cphMainContent_ucDialCustomization_Duc23924_StringTextBox'],
['ctl00_cphMainContent_ucDialCustomization_Duc23933_DropDownList','ctl00_cphMainContent_ucDialCustomization_Duc23925_StringTextBox']
];
//javascript: console.log('Amount of values found : ' + ChildDD.length); // 1
var ParentDDElement = document.getElementById(ParentDD);
//Parent Dropdownlist where the customer selects a value
ParentDDElement.addEventListener('change', function() 
{
	//output of the selected users email address
	//Javascript: console.log(this.value);
	//text that was selected as parent value that should be used everywhere
	const SelectedParentValue = this.value;
	for (var i = 0; i < ChildDD.length; i++) {
		// Iterate over numeric indexes from 0 to 5, as everyone expects.
		//console.log(ChildDD[i][0]);
		
		//Child dropdown list that is made hidden
		const dd = document.getElementById (ChildDD[i][0]);
		
		//Letting the Childbox select the same value as the Parent dropdown list
		dd.selectedIndex = ParentDDElement.selectedIndex; //Selecting by Index of ParentDD and using the same value for all other DD
		
		//writing the value of the hidden dd value into a variable
		var ValueFromHiddenDD = dd.value;
		
		//setting the visible text box to the fetched value of the hidden dropdown list
		document.getElementById(ChildDD[i][1]).value = ValueFromHiddenDD ;
		//javascript: console.log('Output value' + ValueFromHiddenDD );			
	}	
}, false);
</script>```