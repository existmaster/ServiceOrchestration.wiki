Welcome to the ServiceOrchestration wiki!


## SDA -> SO 예제

~~~json
{
    "cmd": "Occ",
    "id": "ABC",
    "informations": [
        {
            "virtualObjectId": "AAB",
            "devices": [
                {
                    "id": "DEVICE001"
                },
                {
                    "id": "DEVICE002"
                }
            ],
            "properties": [
                {
                    "propertyType": "OptimalTemp",
                    "value": "30"
                }
            ]
        },
        {
            "virautlObjectId": "BBC",
            "devices": null,
            "properties": null
        }
    ]
}
~~~

## 가져오는 객체 값
~~~json
{"cmd":"Occ","id":"ABC","informations":[{"virtualObjectId":"AAB","devices":[{"id":"DEVICE001","conditions":null,"tasks":null},{"id":"DEVICE002","conditions":null,"tasks":null}],"properties":[{"id":null,"name":null,"value":"30","propertyType":"OptimalTemp"}]},{"virtualObjectId":"BBC","devices":null,"properties":null}]}
~~~