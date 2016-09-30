By default, uStore allows you to set one or more clearing (payment) methods on a store. For example, Credit Card, Cost Center and Invoice. 

When multiple clearing methods are set on a store, the customer can select which payment method they want to use for each order they place. In most cases, store administrators will set one clearing method on each store to force the customer to use their preferred payment method.

Of course, it is easy to duplicate a store, and set one to use Credit Card clearing (maybe for public customers) and the other to use Invoice clearing (maybe for internal customers).

However, in some cases, the store administrator may want to manage only one store, but control which clearing method is available to the user based on their user group.

Today, the user group information is not exposed to the client-side API, so the first step is to copy and modify the master page.

1. Copy the default ThemedPageFullWidth.Master to your store's skin folder. (If you already have ThemedPageFullWidth.Master page in your store skin folder, back up your original file.) 

    ````html
    copy <installDrive>:\XMPie\uStore\App\CustomerApp\PageLayout\ThemedPageFullWidth.Master

    to <installDrive>:\XMPie\uStore\App\CustomerApp\images\<yourStoreSkinFolder>\ThemedPageFullWidth.Master
    ````

2. Edit the ThemedPageFullWidth.Master in your store's skin folder. Insert the below text in the position shown in the screen shot:

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/exposeUserGroupInMasterPage.jpg "Editing the master page")

    ````html
<% 
// check if we are on CheckoutPaymentSubmission page 
 if (Request.Url.AbsolutePath.IndexOf("CheckoutPaymentSubmission.aspx", StringComparison.OrdinalIgnoreCase)!= -1)
      { %>
   <%
         // get current user ID
          var UserGroupsByUser = uStoreAPI.UserGroup.GetUserGroupList(uStore.Common.BLL.CustomerInfo.Current.UserID);
          var serializer = new System.Web.Script.Serialization.JavaScriptSerializer();
         // get list of group ID's user belong
          var UserGroupsByUserArray = serializer.Serialize(UserGroupsByUser.Select(g => g.UserGroupID));
         // expose Javascript variable with list of group user ID's
   %>
   <script type="text/javascript">
       var UserGroupsByUserArray = <%= UserGroupsByUserArray %>;
   </script>
   <% } %>
````

3. You can then add the following JavaScript either to the same master page, or in the [Add JavaScript to storefront](https://gist.github.com/scouch1/f9787fbc4ab818600d2327bbe7dbec1f) dialog in uStore Admin:

    ````html
<script type="text/javascript">
  var UserGroupToClearingMapping = {}; 
  //mapping[group user id] = clearing ids
  //in this example User Group with ID 1 can see clearings with ID 1 , 2 and 10000
  //while User Group with ID 2 can only see clearing with ID 1 and 2
  //User group ID's and Clearing ID's can be found in the uStore Admin 
  UserGroupToClearingMapping[1] = [1,2,10000];
  UserGroupToClearingMapping[4]  = [1,2];

  if(typeof UserGroupsByUserArray !== 'undefined'){
    $(document).ready(function(){  
      var cls = $("input[id*='rdlClearingConfig']");
      if(cls.length > 0){
        $(cls).parent().hide();
        $.each(UserGroupToClearingMapping, function(groupId, clearings) {
          if($.inArray(parseInt(groupId), UserGroupsByUserArray) >= 0){
            $.each(clearings, function(index, value) {
              var elem = $(cls).filter("[value="+ value +"]");
              if(elem[0] != null) {
                $(elem).parent().show();
              }
            });
          }  
        });
        var checked = $(cls).filter(":checked");
        if(checked[0] != null){
          if(checked.parent().is(':visible') == false){
            var parent = $(cls).parent().filter(':visible')[0];
            if(parent != null){
              var input = $(parent).children("input[id*='rdlClearingConfig']");
              $(input).click();
            } else {
              $('td[class=ClearingConfigCell]').hide();
            }
          }
        }
        $("[id*=btnCheckout]").click(function(){
          var checked = $(cls).filter(":checked");
          if(checked[0] != null){
            if(checked.parent().is(':visible') == false){
              return false;
            }
          }
        });
      }
    });
  }
</script>
    ````

4. Edit the `UserGroupToClearingMapping` object to set your user group ids and clearing group ids as mentioned in the comments section of the script.