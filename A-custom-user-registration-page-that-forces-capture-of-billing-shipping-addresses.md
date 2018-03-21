uStore's default user registration page requires only firstname, lastname and email address. In some cases, you may want to force customers to enter billing and/or shipping addresses at the time of registration:

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/regoWithAddressUI.jpg "Registration with Address")

Two advantages of capturing the billing address at the time of registration:

1. it is possible to pre-populate customization dials with the user's address details to save time and improve accuracy of information on personalized products.

2. if desired, you can also hide the billing/shipping addresses on the cart checkout to prevent unauthorized changes after the user has registered. (Refer to the storefront JavaScript tips.)

Note that this customization is implemented via uStore's API dll and requires files to be copied to the uStore server, and manual modifications to the web.config file. Refer to Documentation PDF (below) for information on how to install/configure the registration page.

The customization has been tested with uStore v9.0 and v9.1. Changes may be required for it to work with later versions.

## Documentation ##

Documentation showing how the page works, how to install, setup and customize the registration page is available [here](https://github.com/xmpie-users/uStore-js/blob/master/UserRegistrationWithAddress/RegoWithAddress%20Documentation%20v1.2.pdf)

## Required files ##

Files required for installation are:

[dll](https://github.com/xmpie-users/uStore-js/blob/master/UserRegistrationWithAddress/RegoWithAddress.dll)

[aspx](https://github.com/xmpie-users/uStore-js/blob/master/UserRegistrationWithAddress/RegoWithAddress.aspx)

[jpg](https://github.com/xmpie-users/uStore-js/blob/master/UserRegistrationWithAddress/Rego_page_header_background.jpg)

Please refer to the Documentation PDF (above) for more information on the installation/configuration required.

## DLL source code ##

For those who are interested in the source code of the dll, a code listing is provided below. If you wish to modify or create your own uStore user registration page, please obtain the uStore API SDK from XMPie Support and refer to the sample registration page provided in the SDK and the API documentation.

````csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Configuration;
using System.Data;
using System.Data.SqlClient;
using System.Web.UI;
using System.Web.UI.WebControls;
using uStoreAPI;

namespace uStoreAPI.RegoWithAddress
{
    public partial class RegoWithAddress : System.Web.UI.Page
    {
        private static readonly string ConnectionString = ConfigurationManager.ConnectionStrings["uStore"].ConnectionString;
        private int cultureID = 1; //will get it from url query string variable
        private int storeID = 0; //will get it from url query string variable
        private bool storeHasShipping; //will get it from ustore api
        private int groupID; //group id of the store's registered users - will get from ustore api

        protected void Page_Load(object sender, EventArgs e)
        {
            //get storeid from url
            storeID = int.TryParse(Request.QueryString["StoreId"], out storeID) ? storeID : 0;
            
            //get some info about the store
            uStoreAPI.Store store = uStoreAPI.Store.GetStore(storeID, cultureID);
            groupID = store.RegisteredUsersGroupId;
            storeHasShipping = store.HasDelivery;
            LogAPI.WriteInfo("RegoWithAddress found storeID: " + storeID + " uses registered user groupID: " + groupID + " and shipping is: " + storeHasShipping.ToString());

            if (!IsPostBack)
            {
                //check for storeid in url and abort if not provided
                if (storeID < 1)
                {
                    lblLogicError.Text = "Page must be called as a custom registration page. No StoreID provided in the query string.";
                    lblLogicError.Visible = true;
                    panel_login.Visible = false;
                    panel_billing.Visible = false;
                    panel_shipping.Visible = false;
                    panel_buttons.Visible = false;
                }
                else
                {
                    //update culture id if provided
                    cultureID = int.TryParse(Request.QueryString["CultureId"], out cultureID) ? cultureID : 1;

                    //set default country/state combinations on page load
                    ds_country.SelectParameters["storeid"].DefaultValue = storeID.ToString();
                    ds_country.SelectParameters["cultureid"].DefaultValue = cultureID.ToString();
                    ds_country.DataBind();
                    ds_state.SelectParameters["cultureid"].DefaultValue = cultureID.ToString();
                    ds_state.SelectParameters["countryid"].DefaultValue = ddlCountry.SelectedValue;
                    ds_state.DataBind();

                    //show shipping address if necessary
                    if (storeHasShipping)
                    {
                        panel_shipping.Visible = true;
                        ds_countryS.SelectParameters["storeid"].DefaultValue = storeID.ToString();
                        ds_countryS.SelectParameters["cultureid"].DefaultValue = cultureID.ToString();
                        ds_countryS.DataBind();
                        ds_stateS.SelectParameters["cultureid"].DefaultValue = cultureID.ToString();
                        ds_stateS.SelectParameters["countryidS"].DefaultValue = ddlCountryS.SelectedValue;
                        ds_stateS.DataBind();
                    }
                }
            }
            else
            {
                //page is postback - re-enter the provided pwd
                string Password = txtPassword.Text;
                txtPassword.Attributes.Add("value", Password);
                txtConfirmPassword.Attributes.Add("value", Password);
            }
        }

        protected void ddlCountry_databound(object sender, EventArgs e)
        {
            //update billing state based on initial country settime (future updates handled by controlparameter)
            ds_state.SelectParameters["cultureid"].DefaultValue = cultureID.ToString();
            ds_state.SelectParameters["countryid"].DefaultValue = ddlCountry.SelectedValue;
            ds_state.DataBind();
        }

        protected void ddlCountryS_databound(object sender, EventArgs e)
        {
            //update shipping state based on initial country settime (future updates handled by controlparameter)
            ds_stateS.SelectParameters["cultureid"].DefaultValue = cultureID.ToString();
            ds_stateS.SelectParameters["countryidS"].DefaultValue = ddlCountryS.SelectedValue;
            ds_stateS.DataBind();
        }

        protected void btnRegister_Click(object sender, EventArgs e)
        {
            int storeID = int.Parse(Request.QueryString["StoreID"]);
            try
            {
                //add the new user to the "all" stores
                int newUserID = uStoreAPI.User.AddUser(txtFirstname.Text, txtLastname.Text, txtEmail.Text, txtPassword.Text, null);
                LogAPI.WriteInfo("RegoWithAddress added new user: '" + txtEmail.Text + "' as id: " + newUserID + ". About to add user to group id: " + groupID);

                //assign user to the right group
                UserGroup.AddUserToGroup(newUserID, groupID);
                LogAPI.WriteInfo("RegoWithAddress added new user id " + newUserID + " to group id: " + groupID + ". About to update user table.");

                //add user details fields
                User newUser = uStoreAPI.User.GetUser(newUserID);
                newUser.FaxNumber = txtFax.Text;
                newUser.PhoneNumber = txtPhone.Text;
                uStoreAPI.User.UpdateUserDetails(newUser);
                LogAPI.WriteInfo("RegoWithAddress updated user table for: " + txtEmail.Text + ". About to insert addresses.");

                //trigger the new customer registration email
                Trigger.InvokeCustomerRegistrationEvent(newUserID, storeID, cultureID);
                LogAPI.WriteInfo("RegoWithAddress triggered new customter registration event for: " + txtEmail.Text);

                //build the billing address
                Address newBillAddress = new Address();
                newBillAddress.Address1 = txtAddress1.Text;
                newBillAddress.Address2 = txtAddress2.Text;
                newBillAddress.AddressTypeID = 2;
                newBillAddress.City = txtCity.Text;
                int bc = -1;
                Int32.TryParse(ddlCountry.SelectedValue, out bc);
                newBillAddress.CountryID = bc;
                newBillAddress.DisplayName = "Registration Bill Address";
                newBillAddress.Email = txtEmail.Text;
                newBillAddress.Fax = txtFax.Text;
                newBillAddress.PersonName = txtFirstname.Text + " " + txtLastname.Text;
                newBillAddress.Phone = txtPhone.Text;
                int bs = -1;
                Int32.TryParse(ddlState.SelectedValue, out bs);
                newBillAddress.StateID = bs;
                newBillAddress.UserID = newUserID;
                newBillAddress.Zip = txtZip.Text;
                Address.AddAddress(newBillAddress);
                LogAPI.WriteInfo("RegoWithAddress added billing address for: " + txtEmail.Text);

                //build the shipping address if entered
                if (useShippingAdd.Checked == true && storeHasShipping)
                {
                    Address newShipAddress = new Address();
                    newShipAddress.Address1 = txtAddress1S.Text;
                    newShipAddress.Address2 = txtAddress2S.Text;
                    newShipAddress.AddressTypeID = 1;
                    newShipAddress.City = txtCityS.Text;
                    int sc = -1;
                    Int32.TryParse(ddlCountryS.SelectedValue, out sc);
                    newShipAddress.CountryID = sc;
                    newShipAddress.DisplayName = "Registration Ship Address";
                    newShipAddress.Email = txtEmail.Text;
                    newShipAddress.Fax = txtFaxS.Text;
                    newShipAddress.PersonName = txtFirstname.Text + " " + txtLastname.Text;
                    newShipAddress.Phone = txtPhoneS.Text;
                    int ss = -1;
                    Int32.TryParse(ddlStateS.SelectedValue, out ss);
                    newShipAddress.StateID = ss;
                    newShipAddress.UserID = newUserID;
                    newShipAddress.Zip = txtZipS.Text;
                    Address.AddAddress(newShipAddress);
                    LogAPI.WriteInfo("RegoWithAddress added custom shipping address for: " + txtEmail.Text);
                }
                else if (useBillingAdd.Checked == true && storeHasShipping) // if store has shipping, and shipping not checked, then use billing address for shipping
                {
                    Address newShipAddress = new Address();
                    newShipAddress.Address1 = txtAddress1.Text;
                    newShipAddress.Address2 = txtAddress2.Text;
                    newShipAddress.AddressTypeID = 1;
                    newShipAddress.City = txtCity.Text;
                    int sc = -1;
                    Int32.TryParse(ddlState.SelectedValue, out sc);
                    newShipAddress.CountryID = sc;
                    newShipAddress.DisplayName = "Registration Ship Address";
                    newShipAddress.Email = txtEmail.Text;
                    newShipAddress.Fax = txtFax.Text;
                    newShipAddress.PersonName = txtFirstname.Text + " " + txtLastname.Text;
                    newShipAddress.Phone = txtPhone.Text;
                    int ss = -1;
                    Int32.TryParse(ddlState.SelectedValue, out ss);
                    newShipAddress.StateID = ss;
                    newShipAddress.UserID = newUserID;
                    newShipAddress.Zip = txtZip.Text;
                    Address.AddAddress(newShipAddress);
                    LogAPI.WriteInfo("RegoWithAddress added same shipping address for: " + txtEmail.Text);
                }

                //redirect to store homepage with single signon
                string url = uStoreAPI.User.GetSingleSignonUrlToWelcomePage(txtEmail.Text, storeID, cultureID, null, null, null, 0);
                Response.Redirect(url);
            }
            catch (Exception ex)
            {
                lblLogicError.Visible = true;
                lblLogicError.Text = ex.Message.ToString();
            }
        }

        protected void useBilling_CheckedChanged(object sender, EventArgs e)
        {
            if (useBillingAdd.Checked == true)
            {
                panel_shippingAddress.Visible = false;
            }
            else
            {
                panel_shippingAddress.Visible = true;
            }
        }
    }
}
````