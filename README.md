# Price Quotation Application

A clean, responsive web application built with **ASP.NET Core MVC** that calculates price quotations based on subtotal amounts and discount percentages. 

This application demonstrates the core principles of the Model-View-Controller (MVC) architectural pattern, server-side and client-side data validation, and responsive UI design using Bootstrap.

---

## 📋 Table of Contents
- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## ✨ Features
- **Instant Price Calculation:** Automatically calculates the discount amount and final total based on user input.
- **Form Validation:** Ensures required fields are filled out and validates that inputs fall within acceptable numerical ranges (e.g., positive subtotals, valid discount percentages between 0% and 100%).
- **Clear/Reset Functionality:** Easily reset the form fields and calculated values back to their default states.
- **Responsive Design:** Styled with Bootstrap to ensure seamless usability across desktop, tablet, and mobile devices.

---

## 🛠 Technologies Used
- **Framework:** ASP.NET Core MVC (.NET 8.0 / .NET 9.0) <!-- Update with your specific .NET version -->
- **Language:** C#
- **Frontend:** Razor Views (`.cshtml`), HTML5, CSS3, Bootstrap 5
- **Validation:** Data Annotations & jQuery Unobtrusive Validation

---

## 📦 Prerequisites
Before running this project locally, ensure you have the following installed:
- [.NET SDK](https://dotnet.microsoft.com/download) (Version 8.0 or later recommended)
- An IDE such as [Visual Studio 2022](https://visualstudio.microsoft.com/), [JetBrains Rider](https://www.jetbrains.com/rider/), or [VS Code](https://code.visualstudio.com/) with the C# Dev Kit extension.

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/price-quotation-app.git
   cd price-quotation-app
   ```

2. **Restore dependencies:**
   ```bash
   dotnet restore
   ```

3. **Run the application:**
   ```bash
   dotnet run
   ```
   *Alternatively, open the `.sln` file in Visual Studio and press `F5` or `Ctrl + F5` to run.*

4. **Access the app:**
   Open your browser and navigate to `https://localhost:5001` or `http://localhost:5000` (check your terminal output for the exact port number).

---

## 💻 Usage

1. Enter the **Subtotal** amount (e.g., `500.00`).
2. Enter the **Discount Percent** (e.g., `20` for 20%).
3. Click the **Calculate** button to display the **Discount Amount** (`$100.00`) and the final **Total** (`$400.00`).
4. Click **Clear** to reset the form and start a new calculation.

---

## 📁 Project Structure

```text
PriceQuotationApp/
├── Controllers/
│   └── HomeController.cs       # Handles HTTP requests, calculation logic, and form resets
├── Models/
│   └── QuotationModel.cs       # Defines properties, calculation methods, and validation rules
├── Views/
│   ├── Home/
│   │   └── Index.cshtml        # Main UI for inputting data and displaying quotation results
│   └── Shared/
│       └── _Layout.cshtml      # Common layout wrapper (Bootstrap, Navbar, Footer)
├── wwwroot/
│   ├── css/                    # Custom stylesheets
│   └── lib/                    # Client-side libraries (Bootstrap, jQuery)
├── appsettings.json            # Application configuration settings
└── Program.cs                  # Application entry point and middleware configuration
```

---

## 🔮 Future Improvements
- [ ] Add tax rate calculation support.
- [ ] Implement a feature to export or print quotations as a PDF.
- [ ] Add database integration (Entity Framework Core) to save and view quote history.
- [ ] Support multiple line items per quotation.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
