---
sidebar_position: 4
title: Dashboard
description: Guide to the X-Store Dashboard, covering filters, charts, payments, orders and products
slug: /integration/xstore/dashboard
tags: ["e-Commerce", "X-Store", "Dashboard"]
---

## Dashboard Overview

The **Dashboard** is the main page where you can see how your stores are doing. It shows you the latest information on your sales, orders and stock.

![dashboard-overview](../../../static/img/xstore/dashboard/dashboard-overview.png)

### Filter Options

1. **Currency Filter**

    - The currency options are based on orders created within the selected **Date Range**.

    - The selected currency is used to display amounts in the **Payments Section** and **Orders Section**.

    ![dashboard-currency](../../../static/img/xstore/dashboard/dashboard-currency.png)

2. **Date Range Filter**

    - You can quickly select a date range, such as *Today*, *Last Month* or *Last 3 Months*, or set a *Custom* range. **Last 3 Months** is selected by default. A *Custom* range can cover up to 3 months.

    - Based on the selected date range, the **Orders Section** filters data by **order creation date**, while the **Payments Section** filters data by **transaction date**.

    ![dashboard-daterange](../../../static/img/xstore/dashboard/dashboard-daterange.png)

### Store Filter

- You can filter the **Payment Graph** and **Orders Graph** by store.

- By default, all stores are selected and the graph shows the combined total of all stores.

- To compare stores, select the ones you need from the dropdown to view the data for each store.

![dashboard-store](../../../static/img/xstore/dashboard/dashboard-store.png)

### Chart Data

You can choose the data to view:

- **Amount**: Shows the total sales order amount for the selected time period and currency.

- **Count**: Shows the total number of sales orders for the selected time period.

![dashboard-data](../../../static/img/xstore/dashboard/dashboard-data.png)

### Chart Period

You can view data by chart period:

- **Days**: Shows data for each day.

- **Week**: Shows data grouped by week.

- **Month**: Shows data grouped by month.

![dashboard-days](../../../static/img/xstore/dashboard/dashboard-days.png)

### Chart Types

You can choose how to display your data:

- **Table**: Shows exact figures in a table.

- **Bar Chart**: Shows figures as vertical bars, so you can compare different periods.

- **Line Chart**: Shows a line, so you can see whether sales are going up or down.

- **Pie Chart**: Shows a circle divided into parts, so you can see which period had more sales.

![dashboard-chart](../../../static/img/xstore/dashboard/dashboard-chart.png)

## Payments Section

This section shows the transactions received from your platforms.

- **Total Transactions**: The total number of transactions within the selected date range.

- **Total Amount Received**: The total amount received within the selected date range, in the selected currency. Redirects to **Payment Management**.

- **Payment Graph**: Transaction data for your stores within the selected date range, in the selected currency.

![dashboard-payment](../../../static/img/xstore/dashboard/dashboard-payment.png)

## Orders Section

This section shows your orders and estimated order sales.

- **Total Orders**: The total number of orders created within the selected date range.

- **Total Revenue**: The estimated total sales from orders created within the selected date range, in the selected currency.

- **New Orders Today**: The total number of orders created today. Redirects to the **New Orders** tab in **Orders Management**.

- **Urgent To Ship**: The number of orders awaiting shipment that are overdue or due by the end of tomorrow, based on the **Ship By Date**.

- **Revenue Today**: The estimated sales from orders created today, in the selected currency.

- **Orders by Status**: The number of orders in each status within the selected date range.

- **Orders by Region**: The sales amount or number of orders for each region within the selected date range, in the selected currency.

![dashboard-ordercard](../../../static/img/xstore/dashboard/dashboard-ordercard.png)

- **Orders Graph**: Order data for your stores within the selected date range, in the selected currency.

![dashboard-ordergraph](../../../static/img/xstore/dashboard/dashboard-ordergraph.png)

## Products Section

This section shows your stock and how well your products are selling.

- **Total Products**: The total number of main products sold across all your platform stores. Redirects to **Product Management**.

- **Total SKUs**: The total number of product variations (such as different sizes or colours).

- **Total Stock Items**: The total number of stock items from SQL Account.

- **Total Mapped SKUs**: The total number of SKUs linked to SQL Account. Redirects to **Map Product Dialog** in **Stock Management**.

- **Top Selling Products**: A list of your most popular main products.

- **Top Returned Products**: A list of the main products that customers return most often. A high return rate may indicate a problem with the product.

![dashboard-product](../../../static/img/xstore/dashboard/dashboard-product.png)
