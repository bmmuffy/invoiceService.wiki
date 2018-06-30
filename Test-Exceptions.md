To Test Exceptions with an invoiceId  which does not exist 
Request Url: GET localhost:8080/invoices/34562

***
Response Body:
```
{
    "timestamp": "2018-06-30T17:08:13.391+0000",
    "status": 404,
    "error": "Not Found",
    "message": "The invoice with this Id: 34562 Is not Found ",
    "path": "/invoices/34562"
}
```

*** 
Postman Screenshot:
![404](https://github.com/bmmuffy/invoiceService/blob/master/Get(404%20not%20found).png)





