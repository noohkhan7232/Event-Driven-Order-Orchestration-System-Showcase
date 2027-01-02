# Live Showcase walkthrough

A step-by-step tour of the system using a sample store, **404 Books Store**.

**[Watch the video](https://www.linkedin.com/feed/update/urn:li:activity:7545110171019071488/)** for a better understanding, then follow the steps below.

## 1. Sign in

**What you do:** enter your email and password, then sign in. New sellers can select **Create your store** first.

**What happens in the video:** the system checks the password and starts a session in a secure cookie that page scripts cannot read.

![Screenshot](../assets/ss1.png)

## 2. Seller workspace

**What you do:** use the left menu to move between orders, catalog, inventory and settings.

**What happens in the video:** only the signed-in store's data is shown. Stores are isolated from each other.

![Screenshot](../assets/ss2.png)

## 3. Catalog

**What you do:** select **Create product** and enter a SKU (unique product code), name, price and description.

**What happens in the video:** the product is saved, and order prices are taken from here. **Archive product** retires it without deleting its history.

![Screenshot](../assets/ss3.png)

## 4. Add a new book

**What you do:** open Catalog, select Create product and enter SKU BOOK-CN, name Computer Networks (6th Edition), price 1699.00, currency INR and a short description. Then select Save product.

**What happens in the video:** a Product saved notice confirms it. The book joins the titles added earlier, such as Operating System Concepts and System Design Handbook. SKU and currency cannot be changed after creation.

![Screenshot](../assets/ss4.png)

## 5. Create a warehouse

**What you do:** open Inventory, select Create warehouse and enter code BOOK-05, name Kanpur Book Depot and region North. Then confirm with Create warehouse.

**What happens in the video:** the warehouse becomes a place where this store can keep stock. Warehouses added earlier are listed behind the form.

![Screenshot](../assets/ss5.png)

## 6. Check warehouses and stock

**What you do:** review the stock table and the Warehouses list below it.

**What happens in the video:** a Warehouse created notice appears and BOOK-05 joins the list. Warehouses can share a name, so the code tells them apart. The table shows stock for books added earlier: Available is free to sell and Reserved is held for orders. The new book appears here after stock is added with Add inventory.

![Screenshot](../assets/ss6.png)

## 7. Add stock

**What you do:** open Inventory, select Add inventory and choose BOOK-CN with warehouse BOOK-05. Enter 150 available and a low-stock threshold of 40.

**What happens in the video:** an Inventory saved notice appears. Computer Networks shows 150 Available and 0 Reserved, along with the books added earlier.

![Screenshot](../assets/ss7.png)

## 8. Create an order

**What you do:** open Orders and select Create test order. Enter SKU BOOK-CN, quantity 8, payment Cash on delivery, reference BOOK-ORD-005 and the buyer's details. Then select Create test order.

**What happens in the video:** the API accepts the order and saves an event. Background workers then reserve the stock and start preparing the shipment.

> **Note:The phone number, name, and email address used in this project are fictional and have been provided for demonstration purposes only. They do not represent real personal information. 

![Screenshot](../assets/ss8.png)

## 9. Follow the order

**What you do:** review the order page. Use Copy tracking URL to share tracking with the buyer.

**What happens in the video:** BOOK-ORD-005 shows Preparing shipment with a total of ₹13,592.00 (8 × ₹1,699), payable on delivery. The page is marked Live, so status changes appear automatically. Rotate tracking link disables the old link, and Cancel order releases the reserved stock.

![Screenshot](../assets/ss9.png)

## 10. Shipment before tracking details

**What you do:** scroll down the order page to Order journey and Shipment.

**What happens in the video:** the journey shows Received → Stock reserved → Preparing shipment. The shipment is manual and has no tracking details yet. Edit tracking adds them, and Add shipment event records progress. Payment is still awaiting cash collection.

![Screenshot](../assets/ss10.png)

## 11. Buyer and seller views side by side

**What you do:** open the tracking link in a second window and place it next to the order page. Select Edit tracking and enter carrier Delhivery, number DL123456879, the carrier URL and estimated delivery Jan 5, 2027.

**What happens in the video:**

- **Left window (buyer):** shows the books ordered, carrier, tracking number and delivery date. No sign-in is needed.
- **Right window (seller):** shows the full order with controls to edit tracking and add shipment events.

The details saved by the seller appear for the buyer.

![Screenshot](../assets/ss11.png)

## 12. Order shipped

**What you do:** in the seller window, select Add shipment event and choose Shipped / in transit.

**What happens in the video:**

- **Right window (seller):** Shipped is added to the order journey and the shipment changes to Shipped / in transit.
- **Left window (buyer):** Shipped appears in the timeline automatically, without a refresh.

Both windows show the same time, 5:28 PM, for the update.

![Screenshot](../assets/ss12.png)

## 13. Order delivered

**What you do:** open Orders to see all orders in one list. You can search by order ID or reference, or filter by status and date.

**What happens in the video:** BOOK-ORD-005 (₹13,592.00) now shows Delivered. The other order, BOOK-ORD-004, is still Preparing shipment. The list is marked Live.

![Screenshot](../assets/ss13.png)

## 14. Stock after the order

**What you do:** open Inventory again.

**What happens in the video:** Computer Networks moved from 150 Available, 0 Reserved to 142 Available, 8 Reserved because of the 8-book order. The 8 units still show as reserved after delivery, which is a known limitation.

![Screenshot](../assets/ss14.png)

## 15. Create an API key

**What you do:** open API keys, select Create API key, name it and choose only the permissions it needs. Save the secret, tick I have saved it and select Done.

**What happens in the video:** an external book website can use this key to read and create orders. The full secret is shown only once; later only its public prefix is visible.

![Screenshot](../assets/ss15.png)

## 16. Revoke an API key

**What you do:** in the key list, select Revoke key for a key that is no longer needed or may have been exposed.

**What happens in the video:** the key shows Revoked and can no longer be used. Both showcase keys here have been revoked.

![Screenshot](../assets/ss16.png)

## 17. Prepare a webhook receiver

**What you do:** open webhook.site and copy the unique URL it gives you. Use it only with showcase data.

**What happens in the video:** this page stands in for the seller's own server. The inbox is empty and waiting for the first request.

![Screenshot](../assets/ss17.png)

## 18. Add the webhook endpoint

**What you do:** open Webhooks, select Add endpoint, paste the URL and choose Order received, Any order status change and Test ping.

**What happens in the video:** the endpoint shows Active with 0 failed attempts. From here you can view deliveries, send a test ping, rotate the signing secret or remove it.

In this showcase the same URL was added twice, so two identical endpoints appear. One is enough.

![Screenshot](../assets/ss18.png)

## 19. Create an order to trigger events

**What you do:** open Orders, select Create test order and enter SKU BOOK-CN, quantity 8, Cash on delivery and reference BOOK-ORD-006. Buyer details are optional.

**What happens in the video:** this order will produce events that are sent to the webhook endpoints.

![Screenshot](../assets/ss19.png)

## 20. Order accepted and processed

**What you do:** review the new order page.

**What happens in the video:** BOOK-ORD-006 (₹13,592.00) moves to Preparing shipment while the background workers process it.

![Screenshot](../assets/ss20.png)

## 21. Webhook requests received

**What you do:** go back to webhook.site and open a request.

**What happens in the video:** six signed POST requests arrive within a few seconds. Each carries an event type, a delivery ID, a signature and the order data.

The six requests are three events delivered to two endpoints:

| Event | First copy | Second copy (duplicate endpoint) |
|---|---|---|
| Order received | 5:32:39 PM | 5:32:40 PM |
| Status changed: stock reserved | 5:32:41 PM | 5:32:42 PM |
| Status changed: preparing shipment | 5:32:43 PM | 5:32:44 PM |

The second copies come from adding the same URL twice. With one endpoint, there would be three requests.

![Screenshot](../assets/ss21.png)

## Run it on your own system

This needs access to the private source code (see **Request code access** in the main README) and [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Open a terminal in the project folder.
2. Start the system:

```bash
docker compose up --build -d
```

3. Open http://localhost:3000, register a test store and follow the steps above.
4. When finished, stop it:

```bash
docker compose down
```

The local setup uses mock payment and shipping providers, so no real money is involved. Some screens and steps can differ from the Live Showcase.