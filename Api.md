# Api

# Dokumentation
* [OpenApi dokumentation](https://svendproveapi.azurewebsites.net/swagger)

# Api Beskrivelse
| Endpoint             | Scopes                                     |  Beskrivelse                                                           |
| -------------------- | :----------------------------------------: | ---------------------------------------------------------------------- |
| /api/Company         | company_read company_write                 | Ineholder et eller flere firmaer.                                      |
| /api/Driver          | driver_read driver_write                   | Ineholder chauffører.                                                  |
| /api/Employee        | employee_read employee_write               | Indeholder ansatte.                                                    |
| /api/Order           | order_read order_write                     | Indeholder ordre.                                                      |
| /api/Product         | product_read product_write                 | Indeholder Produkter.                                                  |
| /api/ProductRequest  | product_request_read product_request_write | Indeholder Produkt forespørgsler.                                      |
| /api/Warehouse       | warehouse_read warehouse_write             | Indeholder Varehuse.                                                   |
| /api/Tracking        | order_read order_write                     | Indeholder trackinginformation om en specifik ordre.                   |

## SekvensDiagrammer
### Tracking
> Hvis du ikke kan se diagrammet kan du se det [her](https://mermaid.live/view#pako:eNp9Uk1vwjAM_StWroM_0AMSG5ymXWDHXtzEA4vmg9RlmhD_fSlp6bpq8ynxe_F7tnNV2htShWro3JLTtGE8RLSlgxTCUlMBa3sO8OqtbR2fUNi7DAeMwpoDOgHrK64JsIG3_hTCnFVFf6LYsXZYVSxvZ3i-p-bUdeB5coOCFTaUkay5XK2ect0CXrxzpAU-WY6gIxlywlg3mZ9ZHT-_LCDna-8D7MmZdNL3_sAkoQz2FvIQdK7_mMAQcyfzcjB9gqnMBYV6V1PQ-QREPhwF_AcMNXdkOHby7gAsIH4c0hBjiwkaX_zqpwtD_zp4gBOJ1NR4mZq86-3xQn8NMRGSr-WwwrSs3Xb9vh0JPxwlbj-upKgWylK0yCb902uXLpUcyVKp0gaVwXgqVeluideGpElbw-KjKiS2tFDYit9_OT3cM6f_5zl5-waOnfd9) 

```mermaid
sequenceDiagram
    title: Amqp Kommunikation
    participant mobile as Mobile app
    participant broker as RabbitMq Broker
    participant Api
    participant Database
    mobile->>+broker: Connect with credentials
    broker->>+mobile: 
    loop Send location data
        par Amqp connection
            mobile->>+broker: Send location data 
            activate broker
            note right of broker: Redirecting it to Api
            broker->>+Api: Redirect data
            deactivate broker
            activate Api
        end
        note right of Api: Save location data
        Api->>-Database: CREATE
        deactivate Api 
    end
```