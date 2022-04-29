# Datalayer

## Entiteter
| Navn          | Beskrivelse                             |
| -------------- |-----------------------------------------|
| Company        | Firma som er registreret                |
| Employee       | Ansat                                   |
| Warehouse      | Et varehus der indeholder varer         |
| Product        | Produkter som er registreret            |
| Category       | En kategori af produkter                |
| Order          | Ordre der indeholder varer              |
| ProductRequest | Forspøgelsel på produkter               |
| Driver         | Chauffør som fragter varen(e)           |
| TrackingInfo   | Information om hvor ordren er.          |


## Klassediagram

> Hvis du ikke kan se diagrammet kan du set det [her](https://mermaid.live/view#pako:eNqtV8GO2jAQ_RXLx91lVa6oFwqoQtrdonalSm168MYuWCQ2dexKCPHvNYnj2I4JXgon581LeDPz7EkOMOeYwAnMC1RVc4rWApUZA_q3KHcF3xMCMniXQTAa6cWHx8exXs94uUNs3_C-I0E2XFUe8TxrJThWuQzJNt7QO9a4Zd25LBMfJBt4hiRZc2F0tFdJ5C8CExEyazDl__tEp6RjN_maOUyZC_q35TTr6N81hFeB8i1l6yX7zcFHzahjE4vPdM896V_JH0UqeaY3sWST7jCk4cxi3NqN3R2HBgXgnjJp4SX2YGM3B62k0MmCF1SSEFuUiBYhuNpwZpmjd_3so4wK3_warzvw81fTicrCfvI67gOGeHSrYp58SEv-OZL8FGNBqiqEf9Bdbo1x21LZ2-0G1qnadaekba2OtstYCeydfhEs3C_DrVOOF_1GXglPuc4Wg8UwnMs1OeE1eSsDdFpyxWRaOn254SEOQERuVKUB0_bunFS5oDtJObMhzNVbQcAntV8JmvcbOn25skfBXNCtMEsadaYdL8H2NPBwgv8pbMAjAflS8eOS00X5E-Pk9LYs_nz1NNYno6-shgJdzfALwMhIeOO8AMtqTooTn3SBuZbwSksCZoLoJT5d2-BnRXFkTLrmq5-3P3OgtOEnniPXoL1KmRnujnXn_LMJ-fMj6TxwmSmNjhX50jngy3JfPc6ZwJPYZH24pq9Je-NCGYMx7ElzX518gW7EkXnRMU-cralUkYB2iIf7ztTu6awZ283BK1i014YTO_w9Iwxuiqsnw7njwBcXfQMcSDgxUVt-fyde4at3uyzeoN6ebRbwAZZE6DcOrD_D6twyKDdEjwU40UuMxDaDGTtqntph3ZcFppILOJFCkQeIlOTf9ixvrxuO-ZJrwOM_ki4izw)

```mermaid
classDiagram
    Employee "*" -- "0..1" Company
    Warehouse "*" -- "1" Company
    WarehouseProduct "*" -- "1" Warehouse
    Product "1" -- "*" WarehouseProduct
    Product "1" -- "*" ProductCategory
    Category "1" -- "*" ProductCategory
    Order "1" -- "*" OrderProduct
    Product "1" -- "*" OrderProduct
    Employee "1" -- "1" Order
    Employee "1" -- "1" Driver
    Driver "1" -- "*" Order
    TrackingInfo <-- Order: TrackingCode
    ProductRequestProduct "*" -- "1" Product
    ProductRequestProduct "*" -- "1" ProductRequest
    Employee "1" -- "1" ProductRequest
    class Employee {
      +int EmployeeId
      +int CompanyId
      +string Name
      +string Email
      +string Phone
      ----------------------------------------------
      +Company Company
      +Order[] Orders
      +ProductRequest[] ProductRequests
    }
    class Company{
      +int CompanyId
      +string Mame
      +string Address
      +string Zipcode
      +string Email
      +string Phone
      ----------------------------------
      +Warehouse[] Warehouses
      +Employee[] Employees
    }
    class Warehouse{
      +int WarehouseId
      +string Address
      +string Zipcode
      +string Email
      +string Phone
      +int CompanyId
      --------------------------------------
      +Company Company
      +WarehouseProduct[] Products
    }
    class WarehouseProduct{
      +int WarehouseId
      +int ProduktId
      +int Amount
      ------------------------------
      +Warehouse Warehouse
      
    }
    class Product{
      +int ProductId
      +string Name
      +string Description
      +double BuyPrice
      +string EAN
      --------------------------------------
      +ProductCategory[] Categories
    }
    class Category {
      +int CategoryId
      +string Name
      ------------------------------------
      +ProductCategory[] Products
    }
    class ProductCategory{
      +int ProductId
      +int CategoryId
      --------------------------
      +Product Product
      +Category Category
    }
    class Order{
      +int OrderId
      +int DriverId
      +int EmployeeId
      +bool IsDelivered
      +DateTime CreatedDate
      +Guid TrackingCode
      +string DeliveryAddress
      +string DeliveryLocation
      --------
      +Driver Driver
      +Employee Employee
      +OrderProduct[] Products
    }
    class OrderProduct{
      +int ProductId
      +int OrderId
      +int Amount
      ------------------
      +Order Order
      +Product Product
    }
    class Driver{
      +int DriverId
      +int EmployeeId
      ----------------------------
      +Employee Employee
      +Order[] Orders
    }
    class TrackingInfo{
      +int TrackingInfoId
      +Guid TrackingCode
      +string Longitude
      +string Latitude
      +DateTime CreationDate
    }
    class ProductRequestProduct {
      +int ProductRequestId
      +int ProductId
      +DateTime CreatedDate
      +int Amount
      ------------------------------
      +Product Product
      +ProductRequest ProductRequest
    }
    class ProductRequest{
      +int ProductRequestId
      +string Location
      +int EmployeeId
      ------------------------------------------
      +Employee Employee
      +ProductRequestProduct Products
    }
```
