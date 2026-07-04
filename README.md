# Invoice Generator

A Streamlit-based web application for managing customers and generating invoices. This project provides an easy-to-use interface for adding customers, managing products, and creating invoice records.

## 📋 Project Overview

Invoice Generator is a Python application built with Streamlit that helps users:
- Add and manage customer information
- Maintain a product/service catalog
- Generate and manage invoices
- Store customer and product data in CSV format

## ✨ Features

### 🏠 Main Page
- Dashboard view
- Navigation to all features
- Entry point for the application

### 👤 Add Customer
- User-friendly form to add new customers
- Fields for:
  - Customer Name
  - Customer Address
  - Customer Email
  - Customer Phone Number
- Automatic validation of required fields
- Data persistence to CSV file
- View all customers in the system

### 🧾 Generate Invoice / Add Products
- Add new products/services to the catalog
- Fields for:
  - Product ID
  - Product Name
  - Product Description
  - Product Price
- Automatic validation of required fields
- Data persistence to CSV file
- View all products in the system

## 📁 Project Structure

```
Invoice-Grenerate/
├── main.py                          # Main application entry point
├── main1.py                         # Utility script for data processing
├── customers.csv                    # Customer database
├── products.csv                     # Product database
├── pages/
│   ├── add_customer.py             # Customer management page
│   └── generate_invoice.py         # Product/Invoice management page
└── README.md                        # Project documentation
```

## 🛠️ Technologies Used

- **Streamlit** - Web application framework
- **Pandas** - Data manipulation and CSV handling
- **Python** - Core programming language
- **FPDF** - PDF generation capabilities

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/samarthrana027/Invoice-Grenerate.git
cd Invoice-Grenerate
```

2. Install required dependencies:
```bash
pip install streamlit pandas fpdf
```

### Running the Application

To start the Invoice Generator application:

```bash
streamlit run main.py
```

The application will open in your default web browser at `http://localhost:8501`

## 📖 Usage Guide

### Adding a Customer

1. Navigate to the **"Add Customer"** section from the sidebar
2. Fill in the customer details:
   - Enter the customer's name
   - Enter the customer's address
   - Enter the customer's email
   - Enter the customer's phone number
3. Click the **"Add Customer"** button
4. The new customer will be added to `customers.csv`
5. A success message will confirm the addition

### Adding Products/Services

1. Navigate to the **"Generate Invoice"** section from the sidebar
2. Fill in the product details:
   - Enter the product ID
   - Enter the product name
   - Enter the product description
   - Enter the product price
3. Click the **"Add Product"** button
4. The new product will be added to `products.csv`
5. A success message will confirm the addition

## 📊 Data Files

### customers.csv
Contains customer information with the following fields:
- ID
- Name
- Address
- Mobile
- Email
- Phone

### products.csv
Contains product information with the following fields:
- ID
- Product Name
- Description
- Price

## ⚙️ Configuration

The application uses CSV files for data storage. No additional configuration is required for basic functionality.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements or new features.

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Samarth Rana**
- GitHub: [@samarthrana027](https://github.com/samarthrana027)

## 📧 Contact

For any questions or suggestions, feel free to reach out via email: samarthrana148@gmail.com

## 🐛 Known Issues

- File paths are relative; ensure the script is run from the project root directory
- CSV files are stored locally; consider implementing a database for production use

## 🔮 Future Enhancements

- [ ] PDF invoice generation
- [ ] Database integration (SQLite/PostgreSQL)
- [ ] Invoice search and filtering
- [ ] Data export functionality
- [ ] User authentication
- [ ] Advanced analytics and reporting
- [ ] Email integration for invoice delivery

## 📚 Useful Links

- [Streamlit Documentation](https://docs.streamlit.io/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Python Documentation](https://docs.python.org/3/)

---

**Last Updated:** July 2026

**Project Status:** Active
