# 📦 Excel Order Management System

An automated Excel-based Order Management System built using Microsoft Excel and VBA to streamline the order processing workflow. The workbook enables users to enter customer orders once and automatically generate professional invoices, delivery notes, PDF documents, and maintain a complete order history.

---

## 🚀 Features

- Product selection using drop-down lists
- Automatic Unit and Unit Price lookup
- Automatic line total and grand total calculations
- Dynamic Invoice generation
- Dynamic Delivery Note generation
- One-click **Process Order** button
- Automatic PDF export of Invoice and Delivery Note
- Automatic invoice numbering
- Automatic saving of processed invoices
- Invoice History database
- Invoice Items database
- Protected worksheets and locked formulas
- Data validation to minimize user errors

---

## 📂 Workbook Structure

| Worksheet | Purpose |
|-----------|---------|
| Products | Master product list and pricing |
| Order Entry | Enter customer orders |
| Invoice | Automatically generated invoice |
| Delivery Note | Automatically generated delivery note |
| Invoice History | Stores one record per processed invoice |
| Invoice Items | Stores every product sold for reporting |

---

## ⚙️ Technologies Used

- Microsoft Excel
- VBA (Visual Basic for Applications)
- Excel Tables
- Dynamic Array Functions
- Data Validation
- PDF Automation
- Workbook & Worksheet Protection

---

## 🔄 Workflow

1. Select products from the drop-down list.
2. Enter quantities.
3. Invoice and Delivery Note update automatically.
4. Click **Process Order**.
5. The workbook:
   - Saves the invoice to Invoice History.
   - Saves all line items to Invoice Items.
   - Generates Invoice PDF.
   - Generates Delivery Note PDF.
   - Opens both PDFs.
   - Increments the invoice number.
   - Clears the order form for the next transaction.

---

## 📸 Screenshots

### Order Entry

![Order Entry](Images/Order.png)

### Invoice

![Invoice](Images/Invoice.png)

### Delivery Note

![Delivery Note](Images/Delivery_Note.png)

### Invoice History

![Invoice History](Images/Invoice_History.png)

### Invoice Items

![Invoice History](Images/Invoice_Items.png)

---

## 💡 Skills Demonstrated

- Excel Automation
- VBA Programming
- Business Process Automation
- Dynamic Formulas
- Data Validation
- Relational Data Design
- Excel Tables
- PDF Generation
- User Interface Design
- Workflow Automation

---

## 📈 Future Improvements

- Customer database
- Inventory management
- Email invoices directly from Excel
- Sales dashboard with Pivot Tables
- Power BI integration
- Multi-user support

---

## 📁 Repository Structure

```
Excel-Order-Management-System
│
├── Workbook
│   └── Order_Management_System.xlsm
│
├── Images
│   ├── OrderEntry.png
│   ├── Invoice.png
│   ├── DeliveryNote.png
│   └── InvoiceHistory.png
│
│
└── README.md
```

---

## 📄 License

This project is shared for educational and portfolio purposes. Please do not redistribute or present it as your own work without appropriate attribution.

---

**Author**

**Ndinda Mulovi**