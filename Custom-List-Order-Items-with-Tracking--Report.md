# Custom List Order Items with Tracking  Report

##How to add custom SQL reports to uStore 

Refer to the following knowledgebase article for information on how to [add custom SQL reports to uStore](https://help.xmpie.com/KBA/index.htm#t=0061%2F0061_Creating_Custom_uStore_Reports.htm) 

##Overview 

This report covers all the basic info typically required by shipping departments. It is a customization of standard report with the addition of:  

- Customer Name - uStore user 

- Billing Address information - can be different than the uStore user’s default as it is whatever was inputted during check out.  

- Product Information – Name, Id, qty, and cost 

- Order Information – Id, qty, cost, submitted date  

- Shipping Address – whatever was inputted during check out 

- Delivery Information – Method, service, ship date, and tracking number 

 

## Installing SQL Stored Procedure 

The store procedure below (<span style="color:green"><em>Report_ListOrderItems_Tracking</em></span>) has been tested against the uStore Database and is ready to have the @StoreID, @StartDate, and @EndDate parameters added to the WHERE statement in order to retrieve the necessary records. 

Installation steps: 

1. Open MS SQL Server Mngt Studio 

1. Connect to SQL 

1. Click on the + next to Databases 

1. Click on the + next to uStore 

1. Click on the + next to Programmability 

1. Click on the + next to Store Procedures 

1. Right click on anything in this section 

1. A pop-up menu will appear, click Stored Procedure… 

1. The main SQL window is now ready to accept the report code 

1. Click into the main SQL window 

1. Press ctrl+a to select all the text in the main window and then click backspace or the del key 

1. Copy the entire contents of the code at the end of the write up and paste it into the now blank SQL window 

1. 8 rows from the top you should see the word ALTER, change this to CREATE 

1. Remove any fields you do not wish to have in your report then click Execute in the SQL toolbar 

 

## Adding the Report Parameters 

1. Log into the admin portal and click presets at the top of the page 

1. Click System Setup 

1. Click Report 

1. Click Create New 

1. Name: Name the report 

1. Report Type: Stored-Procedure Query 

1. ParentReportID: No Selection 

1. DisplayOrder: This can be whatever you prefer, lower numbers will show up at the top of the list in the Reports section 

1. Status: Active 

1. Click Save 
![screenshot 1.png](/.attachments/screenshot%201-2a6f7f84-2f5d-4a64-8ab1-66e92571f82d.png)

1. Find your newly created report at the end of the System Setup- Report list 
![1.png](/.attachments/1-505d3427-048c-4c17-b504-8d8820686415.png)

1. Make note of your ReportID and click edit 

1. Click edit localized text 

1. Click new 
![2.png](/.attachments/2-4e10967d-c41d-4911-8238-5a4ae2f60af3.png)

1. ReportID: input your reportID if needed 

1. Culture: select whatever language you are using in your store from the drop down 

1. DisplayName: input your report name 

1. Description: input a description of your report if desired (optional) 

1. ReportComand: Report_ListOrderItems_Tracking 

1. Click save 
![3.png](/.attachments/3-f991e4eb-b453-4e23-a79f-780d6aea3c27.png)

1. From Presets Click System Setup 

1. Click Report Parameters 

1. Click Add New 
![4.png](/.attachments/4-993e54c8-40cb-4a49-a393-4f0498f74b31.png)
1. ReportID: Input your reportID 

1. Name: StoreID 

1. Description & Default Value can be left blank 

1. IsUserEditable: True 

1. DisplayOrder: 1 

1. Status: Active 

1. IsViewable: True 

1. ControlName: ParamListBox	 

1. ValueLookUpQuery: select 'Value' = S.StoreID, 'Name'=SC.Name, 'Selected' = 0 from Store S join Store_Culture SC on (S.StoreID=SC.StoreID and SC.CultureID=dbo.fn_StoreSetupCulture(S.StoreID)) JOIN fn_UserStores(@ActiveUserId, 12) US ON S.StoreID = us.StoreId Where S.StatusID <> 2 

1. Click save 
![5.png](/.attachments/5-e98ecf8c-f742-4068-b192-385e71f6370d.png)

1. Find your newly created report parameter at the end of the list 

1. Make a note of the ReportParameterID number and click edit 

1. Click edit localized text 

1. Click Add new 

1. ReportParameterID: Input your ReportParameterID number 

1. Culture: select whatever language you are using in your store from the drop down 

1. DisplayName: Store Name 

1. Click save 
![6.png](/.attachments/6-06e70adc-ee73-4e40-b8e4-2a032250285f.png)
1. Click back to list 

1. Click Add New 

1. ReportID: Input your reportID 

1. Name: StartDate 

1. Description & Default Value can be left blank 

1. IsUserEditable: True 

1. DisplayOrder: 1 

1. Status: Active 

1. IsViewable: True 

1. ControlName: ParamTextBox	 

1. ValueLookUpQuery:  

1. Click save 

1. Find your newly created report parameter at the end of the list 

1. Make a note of the ReportParameterID number and click edit 

1. Click edit localized text 

1. Click Add new 

1. ReportParameterID: Input your ReportParameterID number 

1. Culture: select whatever language you are using in your store from the drop down 

1. DisplayName: Start Date 

1. Click save 

1. Click back to list 

1. Click Add New 

1. ReportID: Input your reportID 

1. Name: EndDate 

1. Description & Default Value can be left blank 

1. IsUserEditable: True 

1. DisplayOrder: 1 

1. Status: Active 

1. IsViewable: True 

1. ControlName: ParamTextBox	 

1. ValueLookUpQuery:  

1. Click save 

1. Find your newly created report parameter at the end of the list 

1. Make a note of the ReportParameterID number and click edit 

1. Click edit localized text 

1. Click Add new 

1. ReportParameterID: Input your ReportParameterID number 

1. Culture: select whatever language you are using in your store from the drop down 

1. DisplayName: End Date 

1. Click save 

1. Click back to list 
![7.png](/.attachments/7-86d476eb-3db6-48cd-9957-e8a281dd17b0.png)
 

## uStore Custom Report 

1. From the Admin portal click Reports at the top of the window 

1. Pick your new report from the drop-down list 

1. From the store name drop down pick the store you want to run the report on. This can also be left blank. 

1. Input start and end dates for your report. These can be left blank. 

1. Click generate 
![8.png](/.attachments/8-ff647617-d918-468f-8cb3-32d39d0699c7.png)
1. Orders are selected based on order submitted date 

1. The report can be downloaded by clicking download in the upper righthand corner of the window 

 

## SQL Stored Procedure code 

~~~
USE [uStore] 

GO 

/****** Object:  StoredProcedure [dbo].[Report_ListOrderItems_Tracking]    Script Date: 3/14/2022 2:13:08 PM ******/ 

SET ANSI_NULLS ON 

GO 

SET QUOTED_IDENTIFIER ON 

GO 

 

ALTER PROCEDURE [dbo].[Report_ListOrderItems_Tracking] 

( 

@MallID int, 

@ActiveUserID int, 

@StoreID int = NULL, 

@StartDate datetime = NULL, 

@EndDate datetime = NULL 

) 

AS 

DECLARE @CultureID int 

SET @CultureID = dbo.fn_StoreSetupCulture(@StoreID) 

SELECT sc.Name as StoreName, 

u.FirstName + ' ' + U.LastName AS 'CustomerName', 

       O.EncryptedOrderId AS OrderID, 

       O.DateOrdersubmitted, 

O.Bill_Name, 

O.Bill_Company, 

O.Bill_Add1,  

O.Bill_Add2, 

O.Bill_AddressReference, 

O.Bill_City, 

Bill_StateName.Name AS 'Bill_State', 

O.Bill_Zip, 

Bill_CountryName.Name AS 'Bill_Country', 

O.Bill_Phone, 

O.Bill_Fax, 

O.Bill_Email, 

Pc.Name AS 'ProductName', 

       Op.OrderProductID AS 'Item ID', 

Pc.ProductID, 

OP.NumRecipients, 

ISNULL(CAST(DI.QuantityPerRecipient AS nvarchar(50)) 

+ ' ' + dbo.fn_GetProductUnitName(Di.QuantityPerRecipient, OP.ProductUnitID, @CultureID), 

'-') AS 'Quantity Per Recipient', 

OP.Cost AS 'Item Cost', 

OP.ProductPriceSubtotal, 

OP.PricePerRecipient, 

OP.TaxAmount AS 'Item Tax Amount', 

Op.TotalPrice AS 'Total Item Price', 

O.OrderAmount AS 'Subtotal Order Price', 

O.BillAmount AS 'Total Order Price', 

CASE 

WHEN DI.QuantityPerRecipient IS NULL 

THEN CAST(OP.TotalQuantity AS nvarchar(50)) + ' ' + dbo.fn_GetProductUnitName(OP.TotalQuantity, OP.ProductUnitID, @CultureID) 

ELSE CAST(OP.NumRecipients * DI.QuantityPerRecipient AS nvarchar(50)) + ' ' + dbo.fn_GetProductUnitName(Op.NumRecipients * DI.QuantityPerRecipient, OP.ProductUnitID, @CultureID) 

END AS 'Total Quantity', 

DM.Name AS 'Delivery Method', 

DPS.Name AS 'Delivery Service', 

D.ShipDate, 

       D.TrackingNumber AS 'Tracking Number', 

OP.ApprovalRejectNotes, 

DT.Ship_Name, 

DT.Ship_Company, 

DT.Ship_Add1, 

DT.Ship_Add2, 

DT.Ship_AddressReference, 

DT.Ship_City, 

Ship_StateName.Name AS 'Ship_State', 

DT.Ship_Zip, 

Ship_CountryName.Name AS 'Ship_Country', 

DT.Ship_Phone, 

DT.Ship_Fax 

 

FROM OrderProduct op 

JOIN Orders o ON O.OrderID = OP.OrderID 

Join Store_Culture sc on o.storeid = sc.storeid 

JOIN Product_Culture pc ON OP.ProductID = PC.ProductID AND PC.CultureID = 1 

JOIN DOC ON Doc.ProductID = OP.ProductID 

JOIN DeliveryItem di ON DI.OrderProductID = OP.OrderProductID 

join delivery d on d.deliveryid = di.deliveryid 

JOIN DeliveryTentative dt ON DT.DeliveryTentativeID = DI.DeliveryTentativeID 

JOIN DeliveryMethod dm ON DM.DeliveryMethodId = OP.DeliveryMethodId 

JOIN DeliveryProviderService DPS ON DPS.DeliveryProviderServiceID = Dt.DeliveryServiceId 

JOIN Users u ON U.UserID = O.UserID 

JOIN fn_UserStores(@ActiveUserId, 12) US ON O.StoreId = US.StoreID 

LEFT OUTER JOIN Province_Culture AS Bill_StateName ON Bill_StateName.ProvinceId =     O.Bill_State AND Bill_StateName.CultureId = @CultureID 

LEFT OUTER JOIN Province_Culture AS Ship_StateName ON Ship_StateName.ProvinceId = DT.Ship_State AND Ship_StateName.CultureId = @CultureID 

LEFT OUTER JOIN Country_Culture AS Bill_CountryName ON Bill_CountryName.CountryId = O.Bill_Country AND Bill_CountryName.CultureID = @CultureID 

LEFT OUTER JOIN Country_Culture AS Ship_CountryName ON Ship_CountryName.CountryId = DT.Ship_Country AND Ship_CountryName.CultureID = @CultureID 

 

WHERE	O.StatusID = 1 

AND o.IsCart = 0 

AND O.IsSaveForLater = 0 

AND OP.IsDraft = 0 

AND OP.StatusID = 1 

AND OP.ParentOrderProductID IS NULL 

AND (O.StoreID=@StoreID OR (ISNULL(@StoreID, -1) <= 0)) 

AND (@StartDate <= O.DisplayOrderDate OR @StartDate IS NULL OR @StartDate ='') 

AND (DATEADD(day, 1, @EndDate) >= O.DateOrderSubmitted OR @EndDate IS NULL OR @EndDate = '') 
~~~
 
