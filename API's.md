API's disponíveis na aplicação:

* Criar cliente: 
```
POST /api/customer/create
Exemplo de input:     
{
    "name": "Cliente Xannanna 3",
    "phone": "47 988553366",
    "registerId": "34.635.863/0001-57"
}
```
* Atualizar cliente:
```
PUT /api/customer
Exemplo de input:     
{
    "id": "8dd921e4-7521-4387-ad4b-6210c91e6851",
    "name": "Cliente Xanna33",
    "phone": "47 988553366",
    "registerId": "34.635.863/0001-57"
}
```
* Deletar cliente:
```
DELETE /api/customer/{id do cliente}

```
* Buscar cliente: 
```
Exemplo de input:     
{
//Expressão á ser buscada, nome, telefone ou Id do documento do cliente
    "q": "a",
    //página de registros que será buscada
    "page": "1",
    //tamanho da página
    "size": "10"
}
Exemplo de output:
{
    "data": {
        "registeredFound": 2,
        "customerDTOList": [
            {
                "id": "58efe3fb-cdf8-413a-a6b6-ae67c569ffc1",
                "name": "Cliente Xannanna",
                "phone": "47 988553366",
                "creationDate": "2018-11-10T13:10:19.866",
                "registerId": "34.635.863/0001-57"
            },
            {
                "id": "c6019837-c171-48dc-ba88-f7879016e53a",
                "name": "Cliente Xannanna",
                "phone": "47 988553366",
                "creationDate": "2018-11-10T13:10:20.911",
                "registerId": "34.635.863/0001-57"
            }
        ]
    },
    "errors": []
}
```


* Criar checkIn:
```
POST /api/checkIn/create
Exemplo de input:     
{
    "customerId": "58efe3fb-cdf8-413a-a6b6-ae67c569ffc1",
    "inDate": "2017-09-10T13:10:19.866",
    "outDate": "2018-10-11T19:17:19.866",
    "addictional": true
}
```
* Buscar clientes que não estão mais hospedados no hotel:
```
GET /api/checkIn/past-hosted-customers/{page}/{size}
Exemplo de output:     
{
    "data": {
        "registeredFound": 2,
        "pastHosted": [
            {
                "customerId": "58efe3fb-cdf8-413a-a6b6-ae67c569ffc1",
                "custmerName": "Cliente Xannanna",
                "registerId": "34.635.863/0001-57",
                "lastHostedValue": "38375,00",
                "allhostedValue": "74690,00"
            },
            {
                "customerId": "c6019837-c171-48dc-ba88-f7879016e53a",
                "custmerName": "Cliente Xannanna",
                "registerId": "34.635.863/0001-57",
                "lastHostedValue": "35235,00",
                "allhostedValue": "35235,00"
            }
        ]
    },
    "errors": []
}
```
* Buscar clientes que ainda estãohospedados no hotel:
```
GET /api/checkIn/hosted-customers/{page}/{size}
Exemplo de output:     
{
    "data": {
        "registeredFound": 1,
        "pastHosted": [
            {
                "customerId": "58efe3fb-cdf8-413a-a6b6-ae67c569ffc1",
                "custmerName": "Cliente Xannanna",
                "registerId": "34.635.863/0001-57",
                "lastHostedValue": "70470,00",
                "allhostedValue": "70470,00"
            }
        ]
    },
    "errors": []
}
```


## Exceções

* Cliente não encontrado:
```
{
    "data": null,
    "errors": [
        "{\"exception\":\"CUSTOMER_NOT_FOUND\",\"message\":\"The customer with ID: 8dd921e4-8521-4487-ad4b-6210c91e6851 has not found!\"}"
    ]
}
```
* Ao deletar um cliente, se o mesmo possui algum registro de checkin
```
{
    "data": null,
    "errors": [
        "{\"exception\":\"CUSTOMER_HAVE_CHECKIN\",\"message\":\"The customer Cliente Xannanna has Check In. the register can\\u0027t be deleted!\"}"
    ]
}
```