To add the shipping address to the email template please follow the instruction bellow.

The field name is `Ship_Name`.

In order to get the shipping information with a SQL query please use the following code:
Create a new Message Template SQL called `ShippingAddress` and add the following query in it:

 ````sql
exec('SELECT DT.Ship_Name,
DT.Ship_Company,
DT.Ship_Add1,
DT.Ship_Add2,
DT.Ship_City,
PC.Name As Ship_ProvinceName,
DT.Ship_Zip,
CC.Name as Ship_Country,
DT.Ship_Phone,
DT.Ship_Fax


From DeliveryTentative DT
JOIN Orders O ON O.OrderID = DT.OrderID
JOIN DeliveryMethod DM ON DT.DeliveryMethod = DM.DeliveryMethodId
LEFT OUTER JOIN Province_Culture PC ON PC.ProvinceId = DT.Ship_State AND PC.CultureID = ' + @CultureID + '
LEFT OUTER JOIN Country_Culture CC ON CC.CountryId = DT.Ship_Country AND CC.CultureID = ' + @CultureID + '
WHERE
DT.OrderID = ' + @OrderID + ' AND
DT.DeliveryServiceID <> 6')
 ````

After that you can work with all needed shipping data for example Company with Ship_Company or the country (translated) Ship_Country


`
<xsl:value-of select="//Sqls/ShippingAddress/Row/Ship_Company" />
`

`
<xsl:value-of select="//Sqls/ShippingAddress/Row/Ship_Nsme" /> 
`