# 📦 Stock Management System

A simple and modern web-based stock management system built with HTML, CSS, and JavaScript.

## Features

- 🔐 **Login System** - Secure authentication to protect your data
- 📊 **Dashboard** - View all stock items with statistics
- ➕ **Add & Delete** - Easily add new items or remove existing ones
- ✏️ **Modify** - Update stock item information
- 📁 **JSON Export/Import** - Backup and restore your data
- 💾 **Local Storage** - Data persists in your browser

## Pages

1. **Login Page** (`login.html`) - Authentication required to access the system
2. **Home Page** (`index.html`) - Main dashboard with navigation
3. **Dashboard** (`dashboard.html`) - View all stock items in a table
4. **Add & Delete** (`add-delete.html`) - Manage stock items
5. **Modify** (`modify.html`) - Update existing stock items

## Default Login Credentials

- **Username:** `admin`
- **Password:** `admin123`

## How to Use

1. Open `login.html` in your web browser
2. Enter the login credentials
3. Navigate between pages using the menu
4. Add, modify, or delete stock items
5. Export your data to JSON for backup
6. Import JSON files to restore data

## JSON Export/Import

- **Export:** Click "Export to JSON" on the Dashboard to download your stock data
- **Import:** Click "Import from JSON" to upload and restore data from a JSON file
- **Sample Data:** Use `sample-stock-data.json` as a template or test file

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- LocalStorage API

## File Structure

```
WEB G3/
├── index.html              # Home page
├── login.html              # Login page
├── dashboard.html          # Dashboard page
├── add-delete.html         # Add & Delete page
├── modify.html             # Modify page
├── styles.css              # All styles
├── auth.js                 # Authentication logic
├── login.js                # Login functionality
├── dashboard.js            # Dashboard functionality
├── add-delete.js           # Add/Delete functionality
├── modify.js               # Modify functionality
├── sample-stock-data.json  # Sample data file
└── README.md               # This file
```

## Browser Compatibility

Works on all modern browsers:
- Chrome
- Firefox
- Edge
- Safari
- Opera

## License

This project is open source and available for personal and commercial use.

## Author

Created for stock management purposes.

