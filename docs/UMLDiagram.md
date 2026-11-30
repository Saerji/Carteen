classDiagram
    direction TB

    class Product {
        -String name
        -double price
        -FoodCategory category
        -Shop shop

        +getName() String
        +getPrice() double
    }

    class CartItem {
        -Product cartProduct
        -int quantity

        +increaseQuantity() int
        +decreaseQuantity() int
        +getSubtotal() double
    }

    class Order {
        -int orderNumber
        -List~OrderItem~ items
        -LocalDateTime orderTime
        -double total

        +getTotal() double
    }

    class OrderItem {
        -String productName
        -double unitPrice
        -int quantity

        +getSubtotal() double
    }

    class MenuService {
        -ArrayList~Product~ products

        +getProductsByShop(Shop) List~Product~
    }

    class CartService {
        -List~CartItem~ cartItems

        +addProduct(Product) void
        +removeProduct(Product) void
        +getTotalPrice() double
        +clearCart() void
    }

    class CheckoutService {
        -CartService cartService
        -int nextOrderNumber

        +createOrder() Order
        +completeCheckout() void
    }

    class HistoryService {
        -List~Order~ orders

        +addOrder(Order) void
        +getOrders() List~Order~
    }

    class Shop {
        <<enumeration>>
        TENDER_JUICY
        FRUIT_JUICE
        SPOT_G
        CHOWKING
        CAFE_AROMATIKO
        POTATO_CORNER
        HAPPY_HAUS
        THE_EATERY
        JULIES_BAKESHOP
        WAFFLE_TIME
        RC_BEEF_SHAWARMA
        RR_SORELLAS
        FRIED_NOODLES_HAUS
    }

    class FoodCategory {
        <<enumeration>>
        MEAL
        DRINK
        PASTRY
        DESSERT
        SNACK
    }

    Product ..> Shop : uses
    Product ..> FoodCategory : uses
    CartItem --> Product : holds
    Order *-- OrderItem : contains
    OrderItem ..> Product : uses
    MenuService o-- Product : stores
    CartService o-- CartItem : stores
    HistoryService o-- Order : stores
    CheckoutService --> CartService : uses
    CheckoutService ..> Order : creates

    style Product fill:#f0fdf4,stroke:#4ade80,stroke-width:2px
    style CartItem fill:#f0fdf4,stroke:#4ade80,stroke-width:2px
    style Order fill:#f0fdf4,stroke:#4ade80,stroke-width:2px
    style OrderItem fill:#f0fdf4,stroke:#4ade80,stroke-width:2px
    style Shop fill:#fefce8,stroke:#facc15,stroke-width:2px
    style FoodCategory fill:#fef2f2,stroke:#f87171,stroke-width:2px
    style MenuService fill:#ecfeff,stroke:#22d3ee,stroke-width:2px
    style CartService fill:#ecfeff,stroke:#22d3ee,stroke-width:2px
    style CheckoutService fill:#ecfeff,stroke:#22d3ee,stroke-width:2px
    style HistoryService fill:#ecfeff,stroke:#22d3ee,stroke-width:2px
