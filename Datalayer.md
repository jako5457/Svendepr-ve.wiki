# Datalayer
## Indhold
- Entiteter
- KlasseDiagram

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

> Hvis du ikke kan se diagrammet kan du set det [her](https://mermaid.live/view#pako:eNqtV11v2yAU_SuIx66pltdoL1kSTZW6LtoqTdq8B2pYghJDhmFSFOW_jxiMAROHZvETPvfYPveLiw-w5JjACSy3qK7nFK0EqgoG9LWodlu-JwQU8K6AYDTSi_cPD2O9nvFqh9je8L4jQdZc1QHxPGspOFaljMnObugda9yy7nyWtQ-SLTxDkqy4sDrauyzyF4GJiJkNmPP9PtEL6dh3vmEOU-aC_m05Zp38nCG8CFRuKFs9st8cfNCMxjZx-EznPJD-lfxRpJZncpNyNusJSxr2LMVtqrF74mBQAN5RJh38iAPYlpuH1lJoZ8EzqkiMLSpEtzG4XHPmmKM3Xe5VVkVY_BpvMvDzl8lE7eDQeW0PAUs8-lGxbz7kOf854fwUY0HqOoZ_0F3pCuO2oXKPuwbWrrp1p6RNrba2y1QI3JNhEBzcD8OtXU4H_Ua1Eu9yXVkMBsNyLsfkhDfkjYzQacUVk3nu9OXGmzgACblJlRbM6905qUtBd5Jy5kyYq9ctAR_Vfilo2U_o9PnKHEVzQafCLmmyMt14idrTwsMO_qewgRqJyJeCn5acLyqcGKdKb8MSztdAY7MzhsoaKNJlhl8EJkbCXH_phVYEzATRS3y6d8ZPiuLENPRrbHv6zP7MvtGan3iJ_DrsBcSOan96e9uc0x2Oiay295k5-UzF8lK7h7L8E8a5XAcSjdeHa9KX1QIXwhhN20Caf0IKBfoWT-bFinnibEWlShh0hQR4WJm6errSTDVtdNJK5tpyUnt8UAiDTXH1ADjX9aG45EFvwOFMR134w068oq7eXGXpBPV61izgPayI0AcLrP-2Gt8KKNdE7_5wopcYiU0BC3bUPLXDOi8LTCUXcCKFIvcQKcm_7VnZ3huO_WEz4PEffCAa_g)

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
