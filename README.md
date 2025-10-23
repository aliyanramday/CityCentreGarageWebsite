# 🚗 City Centre Garage — Static Website

A responsive multi-page **HTML/CSS** website built for a **vehicle service and repair garage**.  
The website provides customers with online booking, contact options, and admin/mechanics dashboards to manage appointments.

---

## 🏗️ Project Overview

The **City Centre Garage Website** simulates a real-world garage booking system where customers can:
- Book services and select preferred times
- View garage locations and available packages
- Contact the garage directly through an online form

Administrators and mechanics can log in to manage inquiries, appointments, and availability — all handled locally using **browser `localStorage`** (no server required).

---

## 🧠 Features

### 👥 User Interface
- Modern, responsive front-end using HTML5, CSS3, and basic JavaScript
- Interactive booking system with real-time validation
- Dynamic appointment display based on stored user data

### 🔧 Admin Panel
- Displays all customer inquiries and bookings
- Simulated admin login for data review (stored in browser)

### 👨‍🔧 Mechanics Dashboard
- Mechanics can log in and mark their availability
- Displays assigned customer bookings dynamically

### 📬 Contact Page
- Users can send inquiries, which are stored locally
- Instant confirmation message upon submission

---

## 📄 Pages Included

| File | Description |
|------|--------------|
| `index.html` | Homepage – introduces the garage and services |
| `booking.html` | Booking form with service options and time-slot validation |
| `contact.html` | Contact page for user inquiries |
| `admin.html` | Admin dashboard displaying inquiries and appointments |
| `mechanics.html` | Mechanics page with login and assigned work |
| `style1.css` | CSS file handling layout, colors, and responsiveness |

---

## 🖼️ Assets

All image files are located in the `img/` directory and are referenced directly in the HTML/CSS.

| File | Usage |
|------|--------|
| `afd.png` | Footer/logo section |
| `calender.png` | Calendar icon on booking page |
| `CityCentre.jpeg` | Garage front image (homepage) |
| `clock.png` | Time selection icon |
| `ExtMech.jpeg` | Mechanic image (services section) |
| `LisencePlate.jpeg` | Vehicle registration image |
| `mot.jpeg` | MOT service banner |
| `photo-1551522435-a13afa10f103.avif` | Background image |
| `repairs1.webp` | Repair service illustration |
| `trusted.jpeg` | Customer testimonial banner |
| `tyres2.jpg` | Tyre service image |

---

## 🧾 Documentation

- `CityCentreGarage_Report.docx` — Full project documentation including planning, design, implementation, and evaluation.

---

## ▶️ How to Run the Website

### Option 1: Run directly
1. Open the folder `CityCentreGarageWebsite`
2. Double-click **`index.html`**
3. The website will open in your browser

### Option 2: Use a local server (recommended)
```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## 🧩 Project Structure

```
CityCentreGarageWebsite/
│
├── img/
│   ├── afd.png
│   ├── calender.png
│   ├── CityCentre.jpeg
│   ├── clock.png
│   ├── ExtMech.jpeg
│   ├── LisencePlate.jpeg
│   ├── mot.jpeg
│   ├── photo-1551522435-a13afa10f103.avif
│   ├── repairs1.webp
│   ├── trusted.jpeg
│   └── tyres2.jpg
│
├── admin.html
├── booking.html
├── contact.html
├── index.html
├── mechanics.html
├── style1.css
└── CityCentreGarage_Report.docx
```

---

## 🧠 Technologies Used

- **HTML5** – Page structure and content  
- **CSS3** – Styling and responsive layout  
- **JavaScript (localStorage)** – Simulated database functionality  
- **Visual Studio Code** – Development environment  

---

## 🧾 License

This project is open-source for educational and portfolio purposes.  
You may use or modify it with proper credit.

---

**Developed by:**  
👨‍💻 **Aliyan Ali Ramday**  
_Aston University – IYO BSc (Hons) Computer Science_
