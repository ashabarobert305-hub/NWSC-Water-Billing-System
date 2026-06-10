# NWSC-Water-Billing-System

## Project Title
National Water and Sewerage Corporation (NWSC) Water Billing System

## Project Description
This Java application automates the preparation of monthly water bills for customers based on their monthly water consumption in cubic meters (m³). The system determines the customer's tariff band, applicable rate, service charge, and total bill according to the NWSC tariff structure.

The application also processes multiple customers, generates billing summaries, and handles invalid user input using exception handling.

---

## Features

- Accepts customer water consumption input.
- Determines customer band automatically.
- Calculates monthly water bill.
- Processes six customers using a loop.
- Stores customer information using an ArrayList.
- Uses a Customer class to demonstrate encapsulation.
- Generates billing statistics and summary reports.
- Handles invalid input gracefully through exception handling.

---

## Tariff Structure

| Consumption (m³) | Band          | Rate (UGX) | Service Charge (UGX) |
| ---------------- | ------------- | ---------- | -------------------- |
| 0 – 5            | LIFELINE      | 1,000      | 2,000                |
| 6 – 20           | DOMESTIC LOW  | 2,500      | 4,000                |
| 21 – 50          | DOMESTIC HIGH | 3,800      | 7,500                |
| 51 – 100         | COMMERCIAL    | 4,500      | 15,000               |
| 101 – 300        | INDUSTRIAL    | 5,200      | 40,000               |
| Above 300        | INSTITUTIONAL | 6,000      | 90,000               |


## Formula Used

Total Bill = (Consumption × Rate per m³) + Fixed Service Charge

---

## Technologies Used

- Java
- Object-Oriented Programming (OOP)
- ArrayList Collection Framework
- Exception Handling
- Git & GitHub

---

## Project Structure


NWSC-Water-Billing-System/
Project root

src/

Source files

Customer.java

WaterBillingSystem.java

OOP class

Main driver

screenshots/

SingleCustomerOutput.png

SixCustomerInput.png

BillingSummary.png

ExceptionHandling.png

SourceCode.png
README.md

Evidence

docs/

Assignment_Report.pdf

LICENSE

 














