# Project Files Explanation

This document provides a breakdown of each file in the `BigE-sRestaurantForCSDL` project and explains its purpose, specifically highlighting which files interact with **SQL**, **Redis**, or **Both**.

## 1. Database & Cache Layers
These files are the core communication channels to your data storage systems.

*   **SQL Only:**
    *   **`database.sql`**: The master SQL script for setting up the relational database (SQL Server). It contains:
        *   **Tables & Constraints:** Definitions for all tables (`Users`, `Tables`, `Orders`, etc.) and seed data.
        *   **Stored Procedures (PROCEDURE):** Contains procedures like `sp_GetDailyRevenueSummary` (for revenue reporting) and `sp_CancelBookingTransaction` (for handling cancellations).
        *   **Triggers (TRIGGER):** Contains `trg_AuditBillStatusChanges` which automatically logs any changes to a Bill's status into an `Audit_BillLog` table.
        *   **Transactions (TRANSACTION):** Used inside `sp_CancelBookingTransaction` (using `BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK`) to ensure that when a booking is canceled, BOTH the booking status is updated AND the table is freed up safely. If one fails, everything rolls back.
    *   **`database_dao.py`**: The Data Access Object (DAO) module. It acts as the bridge between the Python application and the SQL Server. Contains the `DatabaseDAO` class which implements all CRUD (Create, Read, Update, Delete) operations using raw SQL queries.

*   **Redis Only:**
    *   **`redis_cache.py`**: Manages the connection and interactions with the Redis server. It provides methods to get, set, and invalidate cached data (like real-time table statuses) to improve application responsiveness and reduce load on the SQL server.

## 2. Graphical User Interface (GUI) Modules
The application is built using **PyQt6**. Most UI modules require both SQL (for persistent data) and Redis (for real-time fast-changing data), while some only need SQL.

*   **Both SQL & Redis:**
    *   **`main_gui.py`**: The main entry point. It initializes both `DatabaseDAO` (SQL) and `RedisCache` (Redis) and passes them down to the other GUI modules. It orchestrates the application layout and navigation.
    *   **`gui_tables.py`**: Relies on **SQL** to load the physical table layout, but heavily uses **Redis** to fetch and update real-time table statuses (available, occupied, reserved) to keep the UI snappy for all staff.
    *   **`gui_order.py`**: Uses **SQL** to save the orders, order items, and read the menu/dishes. Uses **Redis** to update the cache when a table's state changes due to a new order.
    *   **`gui_kitchen.py`**: Uses **SQL** to read the list of dishes that need cooking and update their cook status. Uses **Redis** to potentially listen for new incoming orders or invalidate caches.
    *   **`gui_billing.py`**: Uses **SQL** to calculate the final bill, update the order status to paid, and save the transaction. Uses **Redis** to clear the table's active state, making it 'available' again.
    *   **`gui_booking.py`**: Uses **SQL** to save reservations and client details. Uses **Redis** to temporarily block or update table availability in the cache.
    *   **`gui_manager.py`**: Uses **SQL** to run heavy aggregation queries for reports (revenue, best-selling dishes, staff performance). Uses **Redis** to fetch live stats if necessary.

*   **SQL Only (No Redis):**
    *   **`gui_login.py`**: Handles user authentication. It only needs **SQL** (via the DAO) to verify usernames and password hashes. Caching is not necessary for this step.

## 3. Core Application & Configuration
These files do not connect to the databases directly but provide structure and configuration.

*   **Neither SQL nor Redis (Structural):**
    *   **`models.py`**: Defines Python `dataclasses` (Entities) that mirror the SQL database tables (e.g., `Restaurant`, `User`, `Table`, `Dish`). Used to structure data cleanly when passing it between the UI and Database layers.
    *   **`app_config.py`**: Contains global configuration settings, including connection strings for both SQL Server and Redis, as well as application metadata.
    *   **`HUONG_DAN_CAI_DAT.txt`**: Installation and setup instructions in Vietnamese.

## Directories
*   **`Redis-x64-3.0.504/`**: A local installation/portable version of the Redis server used for caching.
*   **`__pycache__/`**: Auto-generated directory by Python containing compiled bytecode files (`.pyc`).
*   **`venv/`**: The Python Virtual Environment directory containing all isolated dependencies (`PyQt6`, `pyodbc`, `redis`, etc.).

## 4. Redis Workflows & How to Test Them
Redis acts as the high-speed "nervous system" of the application, preventing the SQL Server from crashing under heavy load. You can test these exact workflows in real-time.

**Preparation:** Open your terminal, run `.\Redis-x64-3.0.504\redis-cli.exe`, and type `FLUSHDB` to clear out old garbage keys (like `product:1` from previous projects).

### Workflow 1: The Waiter & Chef Sync (Real-time updates)
This workflow demonstrates how Redis instantly passes messages between different employees without bogging down SQL.
*   **Where it happens in code:**
    *   **Waiter (`gui_order.py` - line ~397):** When a waiter hits "Xác nhận và gửi đến Bếp", the code calls `self.cache.invalidate_kitchen(self.rid)`. This deletes the old kitchen cache.
    *   **Chef (`gui_kitchen.py` - line ~85):** When the Chef opens their screen, it calls `self.cache.get_kitchen_queue()`. Because the cache was just deleted, it pulls the new dishes from SQL and saves them back to Redis.
*   **How to test:**
    1. In the app, act as a Waiter and place an order.
    2. Switch to the Chef tab.
    3. In `redis-cli`, type `KEYS *`. You will see the brand new key: `"restaurant:1:kitchen:queue"`.

### Workflow 2: The Manager's Heavy Reports (Time-To-Live feature)
This workflow demonstrates how Redis saves the database from crashing when running heavy math calculations by holding the answer in RAM temporarily.
*   **Where it happens in code:**
    *   **Manager (`gui_manager.py` - line ~553):** When requesting a report, it tries `self.cache.get_report_stats()`. 
    *   **Manager (`gui_manager.py` - line ~571):** If the cache is empty, it runs the heavy SQL math, then saves the final answer using `self.cache.set_report_stats()`.
    *   **Config (`app_config.py`):** The `CACHE_TTL_REVENUE_REPORT` limits how long this data stays in RAM (10 minutes).
*   **How to test:**
    1. In the app, go to "Báo cáo thống kê" and click "Xem báo cáo".
    2. In `redis-cli`, type `KEYS *`. You will see a massive key like: `"restaurant:1:report_stats:table_revenue:{...}"`.
    3. Type `TTL "restaurant:1:report_stats:... "` (paste your exact key name). You will see it counting down from ~600 seconds. The heavy report is safely stored in RAM!
