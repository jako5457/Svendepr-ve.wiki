# Datalayer
## Indhold
- KlasseDiagram

## Klassediagram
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
