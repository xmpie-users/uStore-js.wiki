
Variable: "SQLAbfrage"


`@{ustore}: `
`SELECT [uStore].[dbo].[DeliveryTentative].[DeliveryServiceID]`
`FROM [uStore].[dbo].[DeliveryTentative] `
`Where [uStore].[dbo].[DeliveryTentative].[OrderID] = `
`(`
	`SELECT [uStore].[dbo].[Orders].[OrderID]`
	`FROM [uStore].[dbo].[Orders]`
	`Where [uStore].[dbo].[Orders].[EncryptedOrderId] = @{OrderIDFromUstore}`
`)`



Ador for the view of what delivery provider was selected:

if (@{SQLAbfrage} = 10000)
{
	"Express Versand wurde ausgewählt"
}
else if (@{SQLAbfrage} = 3)
{
	"Standardversand wurde ausgewählt"
}
else
{
	"Diese Information wird erst nach der Bestellung dieses Produktes eingedruckt"
}
