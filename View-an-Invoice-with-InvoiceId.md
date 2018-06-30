To View An Invoice with an invoiceId   
Request Url: GET localhost:8080/invoices/2

***
Response Body:
```
{
    "id": 2,
    "client": "Blessing",
    "vatRate": 15,
    "lineItems": [
        {
            "id": 2,
            "quantity": 1,
            "description": "Ford",
            "unitPrice": 82.9,
            "lineItemTotal": 82.9
        },
        {
            "id": 3,
            "quantity": 8,
            "description": "Mazda",
            "unitPrice": 10089.9,
            "lineItemTotal": 80719.2
        }
    ],
    "subTotal": 80802.1,
    "vat": 12120.32,
    "total": 92922.42,
    "date": "2018-06-30T16:16:37.848+0000"
}
```

*** 
Postman Screenshot:
![Postman Image ](https://github.com/bmmuffy/invoiceService/blob/master/get(invoice%20by%20Id).png)






