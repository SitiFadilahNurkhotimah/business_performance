# Business Performance Dashboard

Dashboard interaktif berbasis **Microsoft Excel** (dengan alur *Pivot Table*, *Pivot Chart*, dan navigasi multi-halaman) untuk menganalisis performa pendapatan (*revenue*), laba (*profit*), margin keuntungan, volume pesanan, pelanggan teratas, serta distribusi wilayah dan kategori produk pada periode **2025–2026**.

## Dashboard Preview

![Business Performance Dashboard](images/business_performance_dashboard.png)

## Key Metrics Overview

* **Total Revenue:** ₹12.74Cr
* **Total Profit:** ₹2.27Cr
* **Total Orders:** 35,293 pesanan
* **Total Customers:** 8,356 pelanggan
* **Total Margin:** 17.83%
* **Revenue vs Target:** ₹12.74Cr aktual vs ₹11.99Cr target (106.3% performa)

## Dashboard Features & Visual Breakdown

* **Navigation & Period Slicers:** Menu navigasi (*Home*, *Dashboard*, *Sales Analysis*, *Profit Analysis*, *Product Analysis*, *Customer Analysis*, *Region Analysis*, *Data Input*) serta filter tahun (`2025`, `2026`).
* **Revenue Trend & Monthly Profit Trend:** Grafik tren pendapatan bulanan (Jan–Dec, tertinggi di bulan Juni sebesar 16M dan April 15M) serta tren laba bulanan (kisaran 1M–2M).
* **Revenue by Category:** Komposisi pendapatan per kategori produk, dipimpin oleh **Electronics** (27.9%), **Furniture** (22.2%), **Clothing** (18.2%), dan **Accessories** (12.9%).
* **Top 5 Product by Revenue:** Peringkat 5 produk teratas berdasarkan pendapatan, yaitu **Smartphone X** (₹9.9M), **Laptop Pro** (₹8.1M), **Wireless Earbuds** (₹6.8M), **Bluetooth Speaker** (₹5.7M), dan **Smart Watch** (₹5.2M).
* **Revenue by Region:** Peta dan grafik batang pendapatan wilayah, tertinggi di **Northeast** (₹33M), **North** (₹30M), dan **South** (₹23M).
* **Order by Status:** Proporsi status dari total **35,293** pesanan—**Delivered** (65.4%), **Processing** (18.7%), **Shipped** (10.6%), dan **Cancelled** (5.3%).
* **Top Customers by Revenue:** Pelanggan dengan kontribusi pendapatan terbesar, dipimpin oleh **Amazon India** (₹11.5M), **Flipkart** (₹9.6M), **Reliance Digital** (₹8.6M), **Croma** (₹7.9M), dan **Myntra** (₹7.0M).
* **Key Insights:** Ringkasan temuan utama seperti kenaikan pendapatan bulanan 28.4%, dominasi wilayah *North* pada performa bulanan, serta kategori *Electronics* sebagai penyumbang pendapatan tertinggi.

## Dataset & Tools

* **Visualization & Modeling Tool:** Microsoft Excel (*Pivot Tables*, *Pivot Charts*, *Slicers*, *Dashboard Layout*)[cite: 4]
* **Dataset:** Data transaksi penjualan berbasis tabel terstruktur yang mencakup atribut `Order ID`, `Order Date`, `Year`, `Month`, `Customer ID`, `Customer Name`, `Product ID`, `Product Name`, `Category`, `Region`, `State`, `Sales Person`, `Order Status`, `Qty`, `Unit Price`, `Revenue`, `Cost`, `Profit`, `Target Revenue`, dan `Margin %`.
