The following script will verify that the user phone number is populated, and will show a popup and redirect a user to update it's profile if it isn't

`<script>`
    `$(document).ready (function () {`
        `if (xmp.sdk.storeFrontParams.currentUser.phoneNumber == "" && window.location.href.toLowerCase ().indexOf ("personalinformation") == -1)`
        `{`
	     `$("body").append ("<div style='position:absolute; z-index:100; background-color:silver; border:2px solid black;top:20px; left:400px; width:700px;height:300px'>you must update your phone number before moving forward <a href=\'/uStore/PersonalInformation\''>OK</a></div>");`
        `}`
    
   `});`
  
  `</script>`