uStore customization step includes the Gallery Image Selector that allows customers to upload .EPS, .EPSF, .JPG, .JPEG, .TIFF, .TIF, and .PDF file types.

In some cases you may want to restrict the user from uploading a particular graphic file type.

[This JavaScript](https://github.com/xmpie-users/uStore-js/blob/master/preventTIFfileUpload.js) provides an example that prevents the user from uploading a .TIF file. You can modify for other file types as necessary:

````html
<script type="text/javascript"> 
var myDialId = 10342; //change this to your graphic dial id
var lastValue = ''; 
$(document).ready(function() { 
  window.setInterval(function() { 
    if(lastValue == '' || lastValue != $("#previewBig_"+myDialId).attr("fileextension")) { 
      lastValue = $("#previewBig_"+myDialId).attr("fileextension"); 
      if(lastValue == '.TIF') { 
        alert('TIF File Types are not allowed on this product.'); 
      } 
    } 
  }, 500); 
}); 
</script> 
````

For information on how to add JavaScript to your store, [click here.](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f "How to add JavaScript to your store").