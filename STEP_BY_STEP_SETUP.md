# STEP_BY_STEP_SETUP.md

## Introduction
This document provides a step-by-step guide on how to create various sheets in Google Sheets for managing option strategies with real market data.

### Requirements
- Google Account
- Access to Google Sheets
- Real-time market data source (15 minutes delayed)

---

## 1. Dashboard
- **Step 1: Create a new Google Sheet.**
- **Step 2: Rename the sheet to 'Dashboard'.**
- **Step 3: Add a header row** with the following columns: Date, Ticker, Strategy, Premium, Cost, and P&L.
- **Step 4: Input the market data** for the relevant options.
- **Step 5: Use formulas** to calculate metrics such as Total P&L and Cost.

---

## 2. Data Engine
- **Step 1: In the same Google Sheet, create a new tab and name it 'Data Engine'.**
- **Step 2: Set up data connection** by using Google Finance function or an external API for fetching data (like Yahoo Finance).
- **Step 3: Create columns** for Ticker, Current Price, Strike Price, Expiration Date, and Historical Prices.
- **Step 4: Implement formulas** to fetch and auto-update the data at specified intervals.

---

## 3. Covered Call
- **Step 1: Create a new tab named 'Covered Call'.**
- **Step 2: Add a column header** for Stock Ticker, Strike Price, Premium Received, and Net Profit.
- **Step 3: Input the respective formulas** to calculate profits based on market conditions.
- **Step 4: Reference the Data Engine** for live updates.

---

## 4. Long Butterfly
- **Step 1: Create a new tab named 'Long Butterfly'.**
- **Step 2: Create columns for Leg 1, Leg 2, Leg 3 with respective Strike Prices, Premiums, and Cost.**
- **Step 3: Use formulas** to calculate the max profit and loss scenarios based on stock movements.
- **Step 4: Link necessary data** from the Data Engine.

---

## 5. Bull Call Spread
- **Step 1: Create a new tab named 'Bull Call Spread'.**
- **Step 2: Set up columns for Lower Strike, Upper Strike, Premium Paid, Expiration Date and Max Profit.**
- **Step 3: Input formulas** for the max profit and loss calculations.
- **Step 4: Ensure all data is linked** to the Data Engine for live updates.

---

## 6. P&L & Payoff
- **Step 1: Create a new tab named 'P&L & Payoff'.**
- **Step 2: Set up a graph to illustrate P&L versus Stock Price.**
- **Step 3: Use data from Dashboard and other sheets** to calculate and populate P&L.
- **Step 4: Implement charting features** for visual analysis of strategies.

---

## Conclusion
Following these steps will help you set up a comprehensive options strategy tracker in Google Sheets, leveraging real market data for analysis.