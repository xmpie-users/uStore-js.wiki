The uStore Admin application has a feature that allows you to download or print a job ticket for each item in an order:

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/jobTicketDownload.jpg "Download or Print Job Ticket")

While the job ticket includes a lot of information required for printing the job (eg properties), for dynamic products it does not list the **catalog number** of the uStore product.

![Alt](https://github.com/xmpie-users/uStore-js/blob/master/images/CatalogNumber-InProduct.png "Catalognumer definition in the uStore product")

You can modify a existing sql query and have the catalog number showing
Below are the instructions:

### Create a new Message Template SQL ###
1. Login to uStore admin
2. Click Presets -> System Setup -> Message Template SQL
3. Look for the Message Template SQL ID = 124
4. Add the value from the DB table that you want to get. In our case P.CatalogNo with a coma to separate it from the existing values https://www.screencast.com/t/hiYb2CNbHgL
5. Change the Message Template in the language you prefer to use. Or change all.
The Message Template ID = 27 for the job ticket.
Add the following code snippet to the body where you want it to be shown:<xsl:value-of select="//Sqls/Product/Row/CatalogNo" />
https://www.screencast.com/t/lqt8Tlok
6. Done. Please try if the job ticket shows the catalog number as defined.
https://www.screencast.com/t/b5xnkDWJuWn
