# Instagram Thrift & Handmade Store — Database Design

## Business Overview

A small creator runs an Instagram-based store selling **thrifted fashion items** and **handmade products**. Orders are received through Instagram DMs and WhatsApp. The database is designed to manage products, track inventory, handle customer orders, and maintain payment and shipping information.

---

## Entities

| Entity | Purpose |
|--------|---------|
| `Customer` | Stores customer name and phone number for WhatsApp/Instagram contact |
| `Product` | Base table for all products with common fields |
| `ThriftedProduct` | Thrifted-specific details — unique piece, condition |
| `HandmadeProduct` | Handmade-specific details — quantity and batch size |
| `Order` | Tracks which customer placed which order |
| `OrderItem` | Junction table — links orders to products (many-to-many) |
| `Payment` | Payment method, amount and status per order |
| `Shipping` | Delivery address, tracking and status per order |

---

## Table Designs

### Customer
```
customer_id      SERIAL          PK
name             VARCHAR(50)     NOT NULL
phone_number     VARCHAR(15)     UNIQUE NOT NULL
```

### Product
```
product_id    SERIAL          PK
name          VARCHAR(100)    NOT NULL
price         DECIMAL         NOT NULL
color         VARCHAR(30)     NULL
size          VARCHAR(20)     NULL
type          VARCHAR(20)     NOT NULL    CHECK(type IN ('thrifted','handmade'))
```

### ThriftedProduct
```
thrifted_id    SERIAL          PK
product_id     INT             FK → Product
condition      VARCHAR(30)     NULL    CHECK(condition IN ('new','like new','good','worn'))
```

### HandmadeProduct
```
handmade_id    SERIAL    PK
product_id     INT       FK → Product
quantity       INT       NOT NULL    CHECK(quantity >= 0)
batch_size     INT       NULL        CHECK(batch_size > 0)
```

### Order
```
order_id      SERIAL          PK
customer_id   INT             FK → Customer
order_date    DATE            NOT NULL
status        VARCHAR(20)     NOT NULL    CHECK(status IN ('pending','confirmed','cancelled'))
```

### OrderItem
```
orderitem_id    SERIAL    PK
order_id        INT       FK → Order
product_id      INT       FK → Product
quantity        INT       NOT NULL    CHECK(quantity >= 1)
```

### Payment
```
payment_id      SERIAL          PK
order_id        INT             FK → Order
amount          DECIMAL         NOT NULL    CHECK(amount > 0)
method          VARCHAR(20)     NOT NULL    CHECK(method IN ('upi','cod','bank_transfer'))
status          VARCHAR(20)     NOT NULL    CHECK(status IN ('pending','completed','failed'))
payment_date    DATE            NULL
```

### Shipping
```
shipping_id       SERIAL          PK
order_id          INT             FK → Order
address           VARCHAR(100)    NOT NULL
city              VARCHAR(50)     NOT NULL
state             VARCHAR(50)     NOT NULL
pincode           VARCHAR(10)     NOT NULL
status            VARCHAR(20)     NOT NULL    CHECK(status IN ('pending','shipped','delivered'))
tracking_number   VARCHAR(50)     NULL
delivery_date     DATE            NULL
```

---

## Relationships

| Relationship | Type | Reason |
|-------------|------|--------|
| Customer → Order | One-to-Many | Ek customer multiple orders place kar sakta hai |
| Order → OrderItem | One-to-Many | Ek order mein multiple products |
| Product → OrderItem | One-to-Many | Ek product multiple orders mein |
| Order → Payment | One-to-One | Har order ka ek payment record |
| Order → Shipping | One-to-One | Har order ka ek shipping record |
| Product → ThriftedProduct | One-to-One | Thrifted specific details |
| Product → HandmadeProduct | One-to-One | Handmade specific details |

---

## Relationship Lines (Eraser.io)

```
customer.customer_id     < orders.customer_id
orders.order_id          < orderItem.order_id
products.product_id      < orderItem.product_id
orders.order_id          - payment.order_id
orders.order_id          - shipping.order_id
products.product_id      - thriftedproduct.product_id
products.product_id      - handmadeproduct.product_id
```

---

## Key Design Decisions

- **Phone number over email** — Business runs on WhatsApp/Instagram, phone is the primary contact
- **Address in Shipping, not Customer** — Same customer can ship to different addresses per order
- **3 Product tables** — Thrifted and Handmade are fundamentally different; business is growing so clean separation future-proofs the design
- **CHECK constraints** — Used instead of ENUM for portability across databases
- **OrderItem as junction table** — Handles many-to-many between Order and Product
- **Payment and Shipping status separate from Order status** — Each tracks its own lifecycle independently

---

## Business Flow

```
Customer
  └── places Order
        ├── contains Products (via OrderItem)
        │     ├── ThriftedProduct (unique piece, condition)
        │     └── HandmadeProduct (quantity, batch)
        ├── has Payment (upi/cod/bank_transfer)
        └── has Shipping (address, tracking, delivery)
```

---

## Tools Used

- **Eraser.io** — ER Diagram design
