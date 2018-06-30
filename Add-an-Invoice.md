To Add an Invoice  
Request Url: POST localhost:8080/invoices

***

Request Body:
```
  {
	"client": "Benedict",
	"vatRate": 15,
	"lineItems": [
		{
			"quantity": 1,
			"description": "Ford",
			"unitPrice": 11.99
		},
		{
			"quantity": 8,
			"description": "Mazda",
			"unitPrice": 10089.23
		}
	]
}
```
***
Response Body:
```
{
    "id": 3,
    "client": "Blessing",
    "vatRate": 15,
    "lineItems": [
        {
            "id": 4,
            "quantity": 1,
            "description": "Ford",
            "unitPrice": 82.9,
            "lineItemTotal": 82.9
        },
        {
            "id": 5,
            "quantity": 8,
            "description": "Mazda",
            "unitPrice": 10089.9,
            "lineItemTotal": 80719.2
        }
    ],
    "subTotal": 80802.1,
    "vat": 12120.32,
    "total": 92922.42,
    "date": "2018-06-30T16:55:43.006+0000"
}

```

*** 
Postman Screenshot:
![Create](https://github.com/bmmuffy/invoiceService/blob/master/post(Invoice).png)





