# Shopify App Review — Testing Guide
## WFS & MCS Integration by Foviatech

**App name:** WFS & MCS Integration  
**Submission type:** Shopify App Store review  
**Testing environment:** DEMO MODE (pre-seeded with realistic data, no real Walmart API calls required)

---

## Overview

This app connects a Shopify store to **Walmart's fulfillment network** in two modes that can run simultaneously:

| Mode | What it does |
|---|---|
| **MCS (Multichannel Solutions)** | Fulfills Shopify orders using Walmart's warehouse — like Amazon MCF but Walmart. Seller submits the Shopify order to Walmart; Walmart picks, packs, and ships it. |
| **WFS (Walmart Fulfillment Services)** | Syncs orders placed on Walmart.com back into Shopify as new orders, and writes Walmart tracking back to the Shopify order when shipped. |

### What DEMO MODE provides automatically

When the app is installed on a demo store with `DEMO_MODE=true`, the following are seeded before the reviewer lands on the app:

- **Walmart credentials** pre-configured (demo keys, no real API calls made)
- **Both MCS and WFS enabled** with all settings pre-filled
- **Real Shopify products** imported from the store's own catalog (first 50 products)
- **5 Shopify variants auto-mapped** to demo Walmart SKUs
- **7 demo Walmart products** seeded (5 matched, 2 intentionally unmatched to demonstrate the workflow)
- **8 demo orders** across various statuses (RECEIVED, PROCESSING, SHIPPED, DELIVERED, CANCELLED, EXCEPTION)
- **2 demo returns** (IN_TRANSIT, RECEIVED)
- **Import job history** showing completed Shopify import, Walmart import, and SKU matching runs

> **Background sync processes** run every 15 minutes automatically via a cron job. For immediate results during testing, every sync action can also be triggered manually using the **Sync** button on individual orders or through the **Manual Sync** function described in each section below.

---

## Section 1 — Settings

**Navigation:** App sidebar → **Settings**

Settings is organized into four sequential steps.

---

### Step 1 — Connect Walmart Account

The **Walmart API Credentials** card shows the connection status.

**In DEMO MODE:** The account is pre-connected (green "Connected" badge). The API permission banner shows "All required API permissions verified." No action is needed.

**In a real store (for reference):**
1. Go to [developer.walmart.com](https://developer.walmart.com) → My Account → API Key Management
2. Copy the **Client ID** and **Client Secret**
3. Paste them into the two fields and click **Connect Walmart**
4. The app verifies the credentials against the Walmart token endpoint and checks which API scopes are enabled

**Scope verification:** After connecting, the app automatically checks for three required permissions:
- **Item Catalog** — needed for product import
- **WFS/MCS Inventory** — needed for inventory sync
- **Multichannel Solutions (MCS) Orders** — needed for MCS order fulfillment

If any are missing, a warning banner lists exactly which permissions to enable in the Walmart Developer Portal, with a **Re-check Permissions** button to re-verify after the seller updates their portal settings.

To disconnect: click **Disconnect Walmart** (red button). This removes the stored credentials and disables all sync.

---

### Step 2 — Enable Fulfillment Services

Two service cards are shown side by side:

| Card | Description |
|---|---|
| **Walmart MCS** (marked Primary) | Fulfill Shopify orders via Walmart's warehouse network |
| **Walmart WFS** | Sync Walmart.com orders and returns back to Shopify |

**In DEMO MODE:** Both are pre-enabled (green "Enabled" buttons). Each card shows a green confirmation banner when active.

To toggle: click the **Enable / Enabled** button on each card. At least one must be enabled to use the app; the **Save Settings** button is disabled if neither is on.

Both modes can run simultaneously on the same store.

---

### Step 3 — Configure Services

This section appears only when at least one service is enabled. Each enabled service has its own settings card.

---

#### MCS Settings

| Field | What it does |
|---|---|
| **MCS Sales Channel ID** | Your Walmart Seller Center MCS channel ID (found under Multichannel Solutions → Sales Channels). Required to submit orders to Walmart. In DEMO MODE: pre-filled as `DEMO-CH-001`. |
| **Default Shipping Method** | The Walmart shipping tier used when no mapping rule matches. Options: **Value** (standard ground) or **Expedited**. |
| **Shipping Method Mapping** | Rules that translate Shopify shipping line titles to Walmart's VALUE or EXPEDITED tier. Each rule accepts multiple comma-separated Shopify titles (e.g. "Free Shipping, Standard Shipping") mapped to a single Walmart method. If no rule matches, the Default Shipping Method is used. Click **+ Add rule** to add a row; click **×** to remove it. |
| **Auto-process returns** | When checked, Shopify REFUNDS_CREATE webhook events automatically trigger a return submission to Walmart. When unchecked, returns must be submitted manually. |

---

#### WFS Settings

| Field | What it does |
|---|---|
| **Default Shipping Method** | Fallback Walmart shipping tier for WFS orders where no mapping rule matches. |
| **Low Inventory Threshold** | Alert level (units). When WFS available-to-sell stock falls below this number, a hold is placed on the Shopify fulfillment order. |
| **Polling Interval** | How frequently the background cron syncs new Walmart.com orders and statuses (default 15 min). |
| **Inventory Sync** | Controls whether Walmart WFS stock quantities are written to a Shopify location. Options: **Disabled** or **Enabled — Walmart WFS stock syncs into Shopify**. |
| **Target Shopify Location** | Appears when Inventory Sync is enabled. Select the Shopify location where WFS quantities will be written. The app's own managed location is pre-selected and labeled "Recommended." |
| **Assign Products to WFS Location** | After selecting a location, click this button to activate all mapped SKU inventory items at that location. Shopify requires `inventoryActivate` before quantities can be written. Safe to run multiple times; skips already-assigned items. |
| **Auto-create Shopify orders from WFS** | When checked, new Walmart.com orders are automatically mirrored as Shopify orders. When unchecked, no Shopify orders are created (use this if you only want tracking/inventory sync). |
| **Create Shopify order when WFS status is** | Checkboxes for RECEIVED, PROCESSING, SHIPPED. Controls which Walmart order statuses trigger Shopify order creation. Default: RECEIVED (earliest possible, recommended). |
| **Auto-process returns** | Same as MCS — toggles automatic Walmart return submission on Shopify refund events. |
| **Custom WFS Order Tags** | Up to 3 tags added to every Shopify order created from a WFS Walmart.com order. Useful for filtering in Shopify admin (e.g. "walmart-channel"). Click **Add** or press Enter to add a tag; click **×** to remove it. |
| **Shipping Method Mapping (Walmart → Shopify)** | Maps Walmart's shipping method codes (Value, Standard, Express, OneDay, Freight, WhiteGlove, Pickup) to a Shopify shipping line title and price shown on the created Shopify order. Price is typically $0.00 since Walmart collected the shipping fee. Click **+ Add rule** to add a row. |

---

### Product Matching

Located below the service settings cards.

| Option | Behavior |
|---|---|
| **Match by SKU** | Exact match between the Shopify variant SKU and the Walmart item SKU |
| **Match by Barcode** | Matches Shopify variant barcode against Walmart item UPC or GTIN |
| **Barcode first, then SKU** | Tries barcode first; falls back to SKU for any unmatched variants |

This strategy is applied automatically after every product import and when **Run Matching** is clicked on the Catalog page.

**In DEMO MODE:** Pre-set to "Match by SKU."

---

### Saving Settings

Click **Save Settings** (top-right primary action or bottom of page). A green success banner confirms the save. Settings take effect immediately for all subsequent sync operations.

---

## Section 2 — Catalog

**Navigation:** App sidebar → **Catalog**

The Catalog page manages product data for SKU matching. It has four tabs and three action buttons.

---

### Action Buttons

| Button | What it does |
|---|---|
| **Import Shopify Products** | Fetches all product variants from the Shopify store via GraphQL and saves them to the app's database. Triggers SKU matching automatically when complete. |
| **Import Walmart Products** | Fetches all active WFS items from the Walmart Items API and saves them locally. Triggers SKU matching automatically when complete. |
| **Run Matching** | Compares Shopify variants against Walmart items using the strategy from Settings → Product Matching. Marks each variant as Matched or Unmatched and creates/updates SKU mappings for matched pairs. |

All three operations run asynchronously via the queue worker. The page polls every 3 seconds while a job is running and updates the display automatically.

**In DEMO MODE:**
- "Import Shopify Products" fetches **your real Shopify products** (the demo seeder already imported them on install; clicking this re-imports the latest state)
- "Import Walmart Products" fetches the **demo Walmart catalog** (7 pre-seeded WFS items)
- "Run Matching" uses the strategy in Settings; the first 5 variants are pre-matched, the remaining are unmatched

---

### Tab 1 — Import Jobs

Shows a history of all import runs. Each job card displays:
- Job type (SHOPIFY IMPORT, WALMART IMPORT, SKU MATCHING)
- Status badge: QUEUED → PROCESSING (with progress bar) → COMPLETED / FAILED
- Counts: Total, Processed, Matched (green), Unmatched (red), Skipped
- Timestamp

**In DEMO MODE:** Three completed jobs are shown from the initial seed — Shopify import, Walmart import, and SKU matching.

To re-run: click any of the three action buttons above the job list. A new job card appears and updates in real-time.

---

### Tab 2 — Shopify Products

A table of all Shopify product variants imported into the app.

| Column | Content |
|---|---|
| Product | Product title |
| Variant | Variant title (e.g. "Black, Large") |
| SKU | Shopify variant SKU |
| Inventory | Available quantity in Shopify |
| Matched | Green "Matched" or red "Unmatched" badge |
| Via | How the match was made: "SKU", "Barcode", or "Not matched" |

**In DEMO MODE:** Populated with the store's **real Shopify products**. The first 5 (sorted by product title) show green "Matched" badges; the rest are "Unmatched."

---

### Tab 3 — Walmart Products

A table of all Walmart WFS items imported into the app.

| Column | Content |
|---|---|
| Product Name | Item name from Walmart |
| Walmart SKU | The SKU used in all Walmart API calls |
| Price | Listed price on Walmart.com |
| WFS Enabled | Green "Yes" if the item is enrolled in WFS |

**In DEMO MODE:** 7 demo Walmart SKUs are shown, all with WFS Enabled = Yes.

---

### Tab 4 — Unmatched

Lists all Shopify variants that have a SKU but no Walmart match after running the matching job.

Shows: Product, Variant, Shopify SKU.

A warning banner at the top shows the count and includes a **Go to SKU Mappings** link.

**In DEMO MODE:** The variants beyond the first 5 appear here. This demonstrates the manual mapping workflow — a reviewer can go to SKU Mappings and manually pair them with any of the remaining demo Walmart SKUs.

**Resolution options:**
1. Update the Shopify variant SKU to match the Walmart SKU exactly, then re-run "Import Shopify Products" + "Run Matching"
2. Manually add a mapping in the SKU Mappings page (see Section 3)

---

## Section 3 — SKU Mappings

**Navigation:** App sidebar → **SKU Mappings**

SKU Mappings is the authoritative link between a Shopify variant and its Walmart SKU. The Catalog matching job creates these automatically; this page lets you add, view, and remove them manually.

---

### Mappings Table

| Column | Content |
|---|---|
| Product | Product name and variant |
| Shopify Variant ID | Shopify's numeric variant ID |
| Walmart SKU | The matched Walmart SKU |
| Action | "Remove" button to delete the mapping |

**In DEMO MODE:** 5 mappings are shown — one for each of the first 5 real Shopify variants, each mapped to a demo Walmart SKU (WFS-YOGA-MAT-BLK, WFS-PROTEIN-VAN-2LB, etc.).

---

### Adding a Mapping Manually

1. Click **Add Mapping** (top-right)
2. In the modal: select a Shopify variant from the dropdown (shows product name, variant, and SKU)
3. Type the Walmart SKU into the text field
4. Click **Save**

The mapping is immediately active — the next order for that variant will route to the entered Walmart SKU.

---

### Removing a Mapping

Click **Remove** on any row. The mapping is deleted immediately. If an active order exists for that variant, it will fail on the next sync attempt (the order page will show a ⚠ error indicator on the status badge).

---

## Section 4 — MCS: New Order Fulfillment

**Navigation:** App sidebar → **Orders**

MCS fulfills orders that originate **in Shopify**. When a customer places an order on your Shopify store, the app automatically submits it to Walmart MCS for pick, pack, and ship.

---

### How to create a test MCS order

1. Go to **Shopify Admin → Orders → Create order** (or use any existing test order)
2. Add a product that has a SKU mapping (visible in the SKU Mappings page)
3. Add a shipping address (required — MCS is a physical fulfillment service)
4. Click **Create order**

The Shopify `ORDERS_CREATE` webhook fires immediately and the app processes it.

---

### What happens automatically

**Step 1 — Order received (seconds)**

The queue worker picks up the webhook event and calls:
- SKU lookup — maps each Shopify variant ID to its Walmart SKU
- MCS channel ID validation — checks that Settings → MCS → MCS Sales Channel ID is configured
- `POST /v3/fulfillment/orders-fulfillments` on the Walmart MCS API

**Step 2 — Walmart order ID assigned**

Walmart returns a `fulfillmentOrderId`. The app stores it in the orders database and the order appears in the **Orders page** with:
- Status: **RECEIVED**
- Mode badge: **MCS** (blue)
- Fulfillment ID: the Walmart MCS order ID (e.g. `MCS-20240405-XXXX`)

A fulfillment hold is placed on the Shopify order simultaneously ("Being fulfilled by Walmart MCS — do not fulfill manually") — this prevents the seller or any 3PL from double-fulfilling.

**To verify:** Go to **Orders page → MCS tab** and confirm the new order appears with status RECEIVED and a Walmart fulfillment ID in the "Fulfillment ID" column.

---

### How tracking syncs back to Shopify

Walmart ships the order and updates its status to SHIPPED. The app polls every 15 minutes via cron.

**Automatic sync:** Wait up to 15 minutes. When the cron runs, the app calls `GET /v3/fulfillment/orders-fulfillments/{id}` for each RECEIVED/PROCESSING MCS order, detects the SHIPPED status, then calls `fulfillmentCreateV2` in Shopify to write the tracking number, carrier, and URL.

**Manual sync (immediate):** On the Orders page, find the MCS order and click **Sync**. The app queries Walmart for the latest status immediately and writes any available tracking back to Shopify in real time.

**In DEMO MODE:** The 4 MCS orders are pre-seeded at various statuses (SHIPPED with tracking numbers, DELIVERED, etc.) to demonstrate the full lifecycle without waiting for real cron cycles.

**To verify tracking in Shopify:** Go to Shopify Admin → Orders → find the order → the fulfillment section shows the tracking number and carrier name.

---

### Order failure handling

If the MCS submission fails (e.g. invalid channel ID, SKU not found on Walmart), the order appears in the Orders page with:
- Status: **FAILED** or **EXCEPTION**
- A **⚠** warning icon next to the status badge — click it to see the exact error message from Walmart

Fix the root cause (e.g. update the channel ID in Settings, add the missing SKU mapping) then click **Sync** on the order to retry.

---

## Section 5 — MCS: Cancellations, Refunds, and Returns

---

### Order Cancellation

**Triggered by:** Customer or merchant cancelling the Shopify order.

The Shopify `ORDERS_CANCELLED` webhook fires. The app calls `POST /v3/fulfillment/orders-fulfillments/{id}/cancel` on Walmart MCS (only if the order is in RECEIVED or PROCESSING status — if it's already SHIPPED, the order cannot be cancelled and the buyer must initiate a return instead).

The order status in the app updates to **CANCELLED**.

**To test:**
1. Create an MCS order as described in Section 4
2. In Shopify Admin → Orders, find the order → click **Cancel order**
3. Return to the app's Orders page — status updates to CANCELLED within seconds

---

### Refund / Return

**Triggered by:** Merchant issuing a refund in Shopify Admin on an order that was fulfilled by MCS.

The Shopify `REFUNDS_CREATE` webhook fires. If **Auto-process returns** is enabled in Settings → MCS (default: on), the app:
1. Maps the refunded line items to their Walmart SKUs
2. Calls `POST /v3/fulfillment/return-order` with the SKUs, quantities, and return reason
3. Creates a return record in the app database

The return only proceeds if the original order status is SHIPPED or DELIVERED (a refund on an unfulfilled order does not generate a Walmart return).

If **Auto-process returns** is disabled, the refund webhook is ignored — the merchant handles the Walmart return manually.

**To test:**
1. Use one of the pre-seeded DELIVERED MCS orders (e.g. order in the MCS tab with status DELIVERED)
2. In Shopify Admin → Orders → find the order → click **Refund** → select a line item → click **Refund**
3. The return is submitted to Walmart automatically
4. The app logs the event in the Dashboard → Recent Activity as `RETURN_SUBMITTED`

Return status updates (IN_TRANSIT → RECEIVED → COMPLETED) sync back automatically every 15 minutes via cron, or immediately by clicking **Sync** on the associated order.

---

## Section 6 — WFS: Walmart.com Order Sync to Shopify

WFS mode handles orders placed by **customers on Walmart.com** (not Shopify). When someone buys your WFS-listed item on Walmart.com, Walmart creates a Purchase Order (PO). The app detects this PO and creates a corresponding Shopify order so the seller has a unified view of all their orders.

---

### How WFS orders appear in Shopify

**Automatic (every 15 minutes):** The cron script runs `poll_wfs_orders.py`, which enqueues a `QUEUE_WFS_ORDER_SYNC` job per store. The queue worker calls `GET /v3/orders?shipNodeType=WFSFulfilled` with a 5-minute overlap window to guarantee no orders are missed between polling cycles. For each new Walmart.com order found, it:

1. Looks up Walmart SKUs → Shopify variant IDs via SKU mappings
2. Calls `orderCreate` GraphQL mutation to create the Shopify order with the customer's Walmart shipping address, line items, and shipping line (mapped via WFS Shipping Method Mapping in Settings)
3. Saves the order record linking the Walmart `purchaseOrderId` ↔ Shopify order ID
4. Places a fulfillment hold on the Shopify order ("Fulfilled by Walmart WFS — do not fulfill manually") to prevent double-fulfillment
5. Updates `wfs_last_order_sync` timestamp for the next polling window

**Manual sync (immediate):** On the Orders page → WFS tab, click **Sync** on any order to trigger a status check immediately.

**In DEMO MODE:** 6 WFS orders are pre-seeded (statuses: RECEIVED, PROCESSING, SHIPPED ×2, DELIVERED, CANCELLED, EXCEPTION). They appear immediately in the Orders page under the WFS tab without waiting for cron.

**To verify:** Go to **Orders page → WFS tab**. Each row shows:
- Order (Shopify order name)
- Mode: **WFS** (green badge)
- Fulfillment ID: the Walmart `purchaseOrderId`
- Status badge
- Tracking number (if shipped)
- Date

---

### How tracking syncs from Walmart WFS to Shopify

When Walmart ships the order (status → SHIPPED), the app writes tracking back to Shopify automatically.

**Automatic:** Same cron run — after syncing new orders, it calls `sync_wfs_tracking()` which polls `GET /v3/orders/{purchaseOrderId}` for each RECEIVED/PROCESSING WFS order, detects SHIPPED, then calls `fulfillmentCreateV2` in Shopify with the carrier name, tracking number, and tracking URL.

**Manual:** Click **Sync** on any WFS order in the Orders page.

**To verify tracking:**
1. Go to the Orders page → WFS tab → find a SHIPPED order (tracking number visible in the Tracking column)
2. Go to Shopify Admin → Orders → find the corresponding order → fulfillment section shows the tracking number

---

### Order failure handling

If Shopify order creation fails for a WFS order (e.g. no SKU mapping for one of the items, Shopify GraphQL error), the app:
- Records the failure with the error message
- Shows the order in the Orders page with status **FAILED** and a **⚠** icon
- Prevents infinite retry by tracking the failed `purchaseOrderId`

Click ⚠ on any order to read the full error. Fix the root cause, then click **Sync** to retry.

---

## Section 7 — WFS: Cancellations, Refunds, and Returns

---

### WFS Order Cancellation

**Walmart-initiated:** If Walmart cancels a WFS order (e.g. inventory exception, buyer cancelled on Walmart.com), the app detects the `CANCELLED_BY_WFS` status during the next tracking sync and:
1. Cancels the corresponding Shopify order via `orderCancel` mutation
2. Updates the order status to **CANCELLED** in the app
3. Logs the event in Dashboard → Recent Activity as `ORDER_CANCELLED_BY_WALMART`

**Merchant-initiated (from Shopify):** If the merchant cancels a Shopify order that was created from a WFS Walmart.com order, the `ORDERS_CANCELLED` webhook fires and the app calls `POST /v3/fulfillment/cancel-order` on Walmart (only possible if status is RECEIVED or PROCESSING).

**To test (merchant-initiated):**
1. Find a RECEIVED WFS order in the Orders page
2. Go to Shopify Admin → Orders → cancel that order
3. Return to the app Orders page — status updates to CANCELLED

---

### Refund / Return

The return flow for WFS is identical to MCS (Section 5). Both WFS and MCS use the same Walmart endpoint: `POST /v3/fulfillment/return-order`.

**Triggered by:** Merchant issuing a refund in Shopify Admin on a WFS-created order.

The `REFUNDS_CREATE` webhook fires. If **Auto-process returns** is enabled in Settings → WFS (default: on), the app maps refunded variants to Walmart SKUs and submits the return to Walmart.

**To test:**
1. Find a DELIVERED WFS order in the Orders page (pre-seeded order o5 or o3)
2. In Shopify Admin → find and refund the order with a line item
3. Check Dashboard → Recent Activity for `RETURN_SUBMITTED` event

Return status polling (IN_TRANSIT → RECEIVED → COMPLETED) runs every 15 minutes via cron, or immediately via the **Sync** button. When a return is RECEIVED or COMPLETED, the app adds a Shopify order tag (`return-received` or `return-completed`) to the original order.

---

## Section 8 — Dashboard

**Navigation:** App sidebar → **Dashboard**

The Dashboard shows a real-time summary of all orders and recent activity for the store.

---

### Stats Row

Five metric cards across the top:

| Card | What it shows |
|---|---|
| **Total Orders** | All orders in the app database (WFS + MCS combined) |
| **Pending** | Orders in RECEIVED or PROCESSING status (attention/yellow) |
| **Shipped** | Orders with status SHIPPED (info/blue) |
| **Delivered** | Orders confirmed delivered (success/green) |
| **Exceptions** | Orders in EXCEPTION status requiring manual review (critical/red) |

**In DEMO MODE:** Shows counts from the 8 pre-seeded orders (1 RECEIVED, 1 PROCESSING, 2 SHIPPED, 2 DELIVERED, 1 CANCELLED, 1 EXCEPTION).

If any orders have EXCEPTION status, a yellow warning banner appears at the top: **"X order(s) need attention"** with a **View Orders** link.

---

### Recent Activity

A table of the last 10 activity log events, newest first.

| Column | Content |
|---|---|
| Event | System event type (e.g. `TRACKING_SYNCED`, `MCS_ORDER_FAILED`, `RETURN_SUBMITTED`) |
| Description | Human-readable detail about what happened |
| Time | Timestamp |

Events are logged automatically for every significant operation: order submission, tracking sync, inventory sync, cancellation, return, errors, and credential checks. This gives the reviewer a full audit trail of what the app has done.

**In DEMO MODE:** Activity log starts empty (populated only by real actions taken during the review session). Every button click and sync operation appends entries here.

---

## Section 9 — Orders Page

**Navigation:** App sidebar → **Orders**

The Orders page is the central view for all fulfillment activity.

---

### Tabs

| Tab | Shows |
|---|---|
| **All** | Every order regardless of mode |
| **MCS** | Only MCS orders (shown when MCS is enabled) |
| **WFS** | Only WFS orders (shown when WFS is enabled) |

---

### Filters

- **Search:** Filter by Shopify order name, Shopify order ID, or Walmart fulfillment ID
- **Status filter:** Dropdown to filter by RECEIVED, PROCESSING, SHIPPED, DELIVERED, CANCELLED, EXCEPTION

---

### Order Row

| Column | Content |
|---|---|
| Order | Shopify order name (e.g. #1001) or ID |
| Mode | MCS (blue) or WFS (green) badge |
| Fulfillment ID | Walmart order ID / MCS order ID |
| Status | Colored status badge. If the order has a failure error, a **⚠** icon appears next to the badge — click it to see the exact error message in a popover. |
| Tracking | Tracking number if available |
| Date | Order creation date |
| (Action) | **Sync** button to manually trigger a status + tracking update |

---

### Manual Sync Button

Clicking **Sync** on any order:
- For **MCS** orders: calls `GET /v3/fulfillment/orders-fulfillments/{id}` and writes tracking if SHIPPED
- For **WFS** orders: calls `GET /v3/orders/{purchaseOrderId}` and writes tracking if SHIPPED
- Displays a toast: "Synced: tracking written to Shopify" or "Already up to date"

This is the fastest way to demonstrate tracking sync during a review without waiting for cron.

**In DEMO MODE:** Pre-seeded orders at SHIPPED status already have tracking numbers. Clicking Sync on them returns "Already up to date."

---

## Section 10 — Background Processes (Cron + Queue Worker)

The app uses two always-running background processes:

---

### Queue Worker (`queue_worker.py`)

Runs continuously. Consumes jobs from the Redis queue every 2 seconds. Handles:
- Shopify product import
- Walmart product import  
- SKU matching
- Inventory sync
- MCS tracking polling
- WFS order sync + tracking polling
- Return status polling
- Webhook-triggered order processing (new orders, cancellations, refunds)

All webhook events (order created, cancelled, refund) are processed through the queue worker, making them durable — if the server restarts mid-processing, the job is retried.

---

### Cron Dispatcher (`poll_wfs_orders.py`)

Runs every **15 minutes** via system cron. For each active store with Walmart connected, it enqueues:

| Job | Condition |
|---|---|
| `QUEUE_WFS_ORDER_SYNC` | WFS enabled → syncs new Walmart.com orders + polling tracking updates |
| `QUEUE_MCS_TRACKING_SYNC` | MCS enabled → polls all pending MCS orders for shipping updates |
| `QUEUE_INVENTORY_SYNC` | WFS enabled + inventory sync direction = "walmart_to_shopify" + location configured |
| `QUEUE_RETURN_SYNC` | WFS or MCS enabled + at least one pending return exists |

A Redis distributed lock prevents concurrent dispatcher runs. If the previous dispatch cycle hasn't finished, the new invocation exits immediately.

**During testing:** Rather than waiting 15 minutes for cron, use the **Sync** button on individual orders (instant) or the **Import / Run Matching** buttons on the Catalog page to trigger those specific operations on demand.

---

## Quick Reference — Demo Testing Checklist

Use this checklist to verify all features in a single session:

**Settings**
- [ ] Open Settings — Walmart shows "Connected" (green badge)
- [ ] Both MCS and WFS show "Enabled"
- [ ] MCS Settings card visible with Channel ID `DEMO-CH-001`
- [ ] WFS Settings card visible with Inventory Sync, Custom Tags, Shipping Mapping sections
- [ ] Product Matching strategy shows "Match by SKU"
- [ ] Click "Save Settings" — green success banner appears

**Catalog**
- [ ] Open Catalog — Import Jobs tab shows 3 completed jobs
- [ ] Click "Import Shopify Products" — new SHOPIFY IMPORT job appears, completes, Shopify Products tab count updates
- [ ] Shopify Products tab — real store products listed, first 5 show green "Matched" badge
- [ ] Walmart Products tab — 7 demo Walmart SKUs listed, all WFS Enabled = Yes
- [ ] Unmatched tab — variants beyond the first 5 listed with warning banner
- [ ] Click "Run Matching" — new SKU MATCHING job completes, matched/unmatched counts shown

**SKU Mappings**
- [ ] Open SKU Mappings — 5 pre-seeded mappings visible
- [ ] Click "Add Mapping" — modal opens, dropdown shows real Shopify variants
- [ ] Add a mapping for an unmatched variant + any demo Walmart SKU → click Save — new row appears

**MCS Order Flow**
- [ ] In Shopify Admin: create a test order with a mapped product + shipping address
- [ ] Return to app Orders page → MCS tab — new order appears with status RECEIVED and Walmart ID
- [ ] Click "Sync" on the order — toast shows result
- [ ] Pre-seeded SHIPPED MCS orders show tracking numbers in the Tracking column
- [ ] Pre-seeded DELIVERED orders visible
- [ ] In Shopify Admin: cancel the test order → return to Orders — status updates to CANCELLED
- [ ] In Shopify Admin: refund a DELIVERED MCS order → Dashboard Recent Activity shows RETURN_SUBMITTED

**WFS Order Flow**
- [ ] Orders page → WFS tab — 6 pre-seeded orders visible across various statuses
- [ ] SHIPPED orders show tracking numbers
- [ ] Click "Sync" on a SHIPPED order — "Already up to date" toast
- [ ] Click ⚠ on the EXCEPTION order — error popover shows failure reason
- [ ] In Shopify Admin: cancel a RECEIVED WFS order → status updates to CANCELLED in app

**Dashboard**
- [ ] Open Dashboard — 5 stat cards show order counts
- [ ] Warning banner visible (1 EXCEPTION order)
- [ ] Click "View Orders" — navigates to Orders page
- [ ] Recent Activity table shows events from test actions performed above

---

## Technical Notes for the Review Team

- **No real Walmart API calls are made** in DEMO MODE. The demo Walmart credentials (`demo-client-id`, `demo-client-secret`) are recognized by the app and handled with a demo token bypass — all Walmart service calls short-circuit and return pre-defined demo responses.
- **Real Shopify API calls are made** — product imports, order creates, fulfillment updates, and tracking writes all use the store's real Shopify access token and real Shopify GraphQL API.
- **Orders created via the MCS flow** during testing are real Shopify draft orders created via `orderCreate` mutation. They will appear in Shopify Admin → Orders.
- **All data is scoped per shop** — if multiple demo stores are installed, their orders, mappings, and products never overlap.
- **Re-seeding:** If you want to reset the demo data, uninstall and reinstall the app. The seeder runs on OAuth callback and is idempotent (real Shopify product data is preserved across re-seeds; only demo orders, returns, and Walmart catalog are re-created).
