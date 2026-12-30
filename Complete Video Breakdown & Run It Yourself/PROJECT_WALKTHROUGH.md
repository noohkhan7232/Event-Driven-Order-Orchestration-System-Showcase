# Demo walkthrough

A step-by-step tour of the system using a sample store, **404 Books Store**.

## 1. Sign in

**What you do:** enter your email and password, then sign in. New sellers can select **Create your store** first.

**What happens:** the system checks the password and starts a session in a secure cookie that page scripts cannot read.

![Screenshot](../assets/ss1.png)

## 2. Seller workspace

**What you do:** use the left menu to move between orders, catalog, inventory and settings.

**What happens:** only the signed-in store's data is shown. Stores are isolated from each other.

![Screenshot](../assets/ss2.png)

## 3. Catalog

**What you do:** select **Create product** and enter a SKU (unique product code), name, price and description.

**What happens:** the product is saved, and order prices are taken from here. **Archive product** retires it without deleting its history.

![Screenshot](../assets/ss3.png)

4. Add a new book

What you do: open Catalog, select Create product and enter SKU BOOK-CN, name Computer Networks (6th Edition), price 1699.00, currency INR and a short description. Then select Save product.

What happens: a Product saved notice confirms it. The book joins the titles added earlier, such as Operating System Concepts and System Design Handbook. SKU and currency cannot be changed after creation.

![Screenshot](../assets/ss4.png)

5. Create a warehouse

What you do: open Inventory, select Create warehouse and enter code BOOK-05, name Kanpur Book Depot and region North. Then confirm with Create warehouse.

What happens: the warehouse becomes a place where this store can keep stock. Warehouses added earlier are listed behind the form.

![Screenshot](../assets/ss5.png)

6. Check warehouses and stock

What you do: review the stock table and the Warehouses list below it.

What happens: a Warehouse created notice appears and BOOK-05 joins the list. Warehouses can share a name, so the code tells them apart. The table shows stock for books added earlier: Available is free to sell and Reserved is held for orders. The new book appears here after stock is added with Add inventory.

![Screenshot](../assets/ss6.png)