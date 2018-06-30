To View All Invoices  
Request Url: GET localhost:8080/invoices

***
Response Body:
```
[
    {
        "id": 1,
        "client": "Blessing",
        "vatRate": 15,
        "lineItems": [
            {
                "id": 1,
                "quantity": 1,
                "description": "Ford",
                "unitPrice": 82.9,
                "lineItemTotal": 82.9
            }
        ],
        "subTotal": 82.9,
        "vat": 12.44,
        "total": 95.34,
        "date": "2018-06-30T16:11:49.377+0000"
    },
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
    },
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
]
```

*** 
Postman Screenshot:






