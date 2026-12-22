---
sidebar_position: 2
title: Setup
description: Guide to setting up the SQL X-Store App
slug: /integration/xstore/setup
tags: ["e-Commerce", "X-Store", "Setup"]
---

## Configurations

This guide walks you through the complete setup of the **SQL X-Store** App — from creating a company to syncing data from **E-commerce platforms** and **SQL Account**.

### Step 1: Create Company

1. Click **Create Company** on the Company List page

    ![create-company](../../../static/img/xstore/setup/create-company.png)

2. Enter the **Company Name**, **Email**, and **Phone Number**

3. Click **Create Company**

    ![input-company-info](../../../static/img/xstore/setup/input-company-info.png)

4. Select the newly created company

    ![select-company](../../../static/img/xstore/setup/select-company.png)

5. The system will navigate to the **Company Profile** page

    ![company-profile](../../../static/img/xstore/setup/company-profile.png)

### Step 2: Link Store

Connect E-commerce stores to sync **store**, **product**, **order**, and **payment** data.

1. Click **Stores** in the sidebar

    ![store-sidebar](../../../static/img/xstore/setup/store-sidebar.png)

2. Click **Link Store**

    ![link-store](../../../static/img/xstore/setup/link-store.png)

> 📌 For detailed instructions on linking a store, navigate to **Integration > XStore > [Stores](./stores.md)**

:::info
**Auto-Sync Behavior**

- After linking, the system **automatically syncs the past 3 days** of product, order, and payment data.
<!-- - Sync actions are locked for **10 minutes** to prevent server overload. -->
<!-- - After 10 minutes, manual sync becomes available. -->
:::

### Step 3: Configure SQL Account Settings

1. Click **Settings > Company** in the sidebar

    ![company-sidebar](../../../static/img/xstore/setup/company-sidebar.png)

2. Click **Edit**

    ![add-key](../../../static/img/xstore/setup/add-key.png)

3. Copy the **Access Key** and **Secret Key** from SQL Account and paste them into the respective fields to enable SQL sync. Then, click **Test Connection**

    ![input-key](../../../static/img/xstore/setup/input-key.png)

4. Click **Save**

    ![save-key](../../../static/img/xstore/setup/save-key.png)

### Step 4: Set X-Store Conversion Date

The **X-Store Conversion Date** is the date your company starts using X-Store to manage orders. Orders created before this date are treated as already deducted from your stock in SQL Account, so their quantity is **not included** in the stock quantity calculation.

:::warning
   Check this date before you sync orders, as an incorrect date results in incorrect stock quantities:

   - **Too early**: old orders may be deducted twice, so the stock quantity is lower than the actual quantity.
   - **Too late**: some orders are not deducted, so the stock quantity is higher than the actual quantity and you may oversell.
:::

1. Click **Settings > Company** in the sidebar

    ![company-sidebar](../../../static/img/xstore/setup/company-setting.png)

2. In the **Company Setting** section, click **Edit**

    ![company-x-store-conversion](../../../static/img/xstore/setup/company-x-store-conversion.png)

3. Select the **X-Store Conversion Date**. This field is required and is filled in automatically, usually with the date your company was created in X-Store

    <!-- ![xstore-conversion-date](../../../static/img/xstore/setup/xstore-conversion-date.png) -->

4. Click **Save**, then click **Continue** to confirm

:::info
**What This Date Affects**

- **Stock quantity**: the quantity of orders created before this date is not included in the calculation.
- **Order and payment sync**: dates before this date cannot be selected in the [Sync Dialog](#sync-order--payment-data). Older orders may still be synced if they were updated or paid after this date, but their quantity is not included.

This date is separate from the **System Conversion Date**, which is used when posting to SQL Account.
:::

#### Update X-Store Conversion Date

You can update the date at any time by repeating the steps above. The new date applies to later stock calculations and syncs. Orders that have already been synced are not removed.

:::warning
   Do not select a future date. Otherwise, the quantity of orders created before it will not be deducted from your stock.
:::

### Step 5: Sync Stock Items from SQL Account

Sync stock items from SQL Account for **product mapping** and **quantity control**.

:::info
   If an item has been mapped in the **SQL Account E-Commerce module** (using an **Alternative Code**), the mapping information will be used to automatically match the corresponding SKU in X-Store. You do not need to perform the mapping action again in **[Stock](./inventory/stocks.md#map-products)**.
:::

:::warning
   Ensure your store is mapped to the correct stock item location; otherwise, mapped items will not appear in **Stock Detail**.
:::

1. Click **Inventory > Stocks** in the sidebar

    ![stock-sidebar](../../../static/img/xstore/setup/stock-sidebar.png)

2. Click **Sync Stock**

    ![sync-stock](../../../static/img/xstore/setup/sync-stock.png)

3. A dialog will open:

    ![select-stockSync](../../../static/img/xstore/setup/select-stock-sync.png)

    1. Use the header checkbox to select all items, or select the checkboxes for the items you want to sync
    2. Click **Sync Selected**

4. The **Synced** count will increase after the items are synced successfully

    ![synced-stock](../../../static/img/xstore/setup/synced-stock.png)

5. Synced stock items will appear in the Data Table

    ![stock-items](../../../static/img/xstore/setup/stock-items.png)

:::info
   Failed items can be retried individually. Learn more in **[Retry Sync](#retry-sync)**.
:::

### Step 6: Code Mapping

Code mapping links the required SQL Account codes to the corresponding codes used for [**Post Order**](settings.md#post-order). These include **Location**, **Project**, **Voucher**, **Discount**, **Shipping**, **Transaction**, **Payment**, and **Customer** codes.

:::info
   Ensure that the **Voucher**, **Discount**, **Shipping**, and **Transaction** codes have been synced in [**Step 5**](#step-5-sync-stock-items-from-sql-account) so that they are available in the dropdown menu.
:::

1. Click **Stores** in the sidebar

    ![store-sidebar](../../../static/img/xstore/setup/store-sidebar.png)

2. Click the icon of any store

    ![store-config](../../../static/img/xstore/setup/store-config.png)

3. A dialog will open:

    1. Select the **code type** from the dropdown menu

    2. Click **Map Codes**

        ![map-codes](../../../static/img/xstore/setup/map-codes.png)

    3. Optional: Configure a default stock code to use when posting unmapped order items.

        ![default-code](../../../static/img/xstore/setup/default-code.png)

    4. Select **No Default Code** to clear the previously selected default code.

        ![no-code](../../../static/img/xstore/setup/no-code.png)

4. Click the **Refresh** icon to get the latest code data

    ![refresh-code](../../../static/img/xstore/setup/refresh-code.png)

5. When mapping codes for **China Merchant** or **Direct Shop**, choose one of the following options:

    1. **All**: Select and map codes once to apply them across all stores (shared codes).

    2. **Individual Store**: Select a specific store to map codes independently.

    ![map-group-codes](../../../static/img/xstore/setup/map-group-codes.png)

:::info
   Location Code is shared across all stores to ensure accurate stock quantities.
:::

## Manual Sync

You can manually sync product, order, and payment data using the steps below.

### Sync Product Data

1. Click **Inventory > Products** in the sidebar

    ![product-sidebar](../../../static/img/xstore/setup/product-sidebar.png)

2. Click the **Sync** icon

    ![sync-product](../../../static/img/xstore/setup/sync-product.png)

3. A dialog will open:

    ![select-product-sync](../../../static/img/xstore/setup/select-product-sync.png)

    1. Select the checkboxes to choose stores
    2. Click **Sync Selected**

4. A success message is displayed when the sync is completed. Then, click **Next Sync** to sync the next store.

    ![product-nextSync](../../../static/img/xstore/setup/product-nextSync.png)

### Sync Order / Payment Data

Order and Payment data are synced together using the same Sync Dialog. The dialog is accessible from both modules.

1. Click **Orders** or **Payments** in the sidebar

    ![order-sidebar](../../../static/img/xstore/setup/order-sidebar.png)

2. Click the **Sync** icon

    ![sync-order](../../../static/img/xstore/setup/sync-order.png)

3. A dialog will open:

    ![select-order-sync](../../../static/img/xstore/setup/select-order-sync.png)

    1. Select a **Sync Mode**:
       - **Sync by Created Date**: sync the orders based on the order creation date
       - **Sync by Updated Date**: sync the orders based on the order's latest updated date
       - **Sync by Payment Date**: sync the orders based on the order's settlement date (Shopify and WooCommerce stores are disabled in this mode)
    2. Set the **Date Range** for the data you want to sync. Use **Quick Select** to auto-fill common ranges. Dates before the [**X-Store Conversion Date**](#step-4-set-x-store-conversion-date) cannot be selected
    3. Select the checkboxes to choose stores
    4. Click **Sync Selected** to start the sync

### Retry Sync

![retry-fail](../../../static/img/xstore/setup/retry-fail.png)

If any sync operation fails, you can retry it by:

1. Select the rows that you would like to retry
2. Click **Retry Selected**

:::warning
   Sync results are retained for 3 hours after syncing and will be automatically deleted afterward.
:::
