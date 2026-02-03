# Kasatria Internship Assignment: 3D Data Visualizer

An interactive 3D visualization project that renders personnel data in a periodic table style. This application is a modified version of the Three.js Periodic Table demo, retrieves live data from a Google Sheet, secures access via Google Sign-In, and offers multiple 3D geometric layouts.

Live Demo: https://amiruladam1.github.io/periodic-table-assignment/)

## 🚀 Features

* **Google Authentication:** Secure login screen using Google Identity Services.
* **Live Data Integration:** Fetches and parses data dynamically from a published Google Sheet CSV.
* **Dynamic Color Coding:** Tiles are color-coded based on Net Worth:
    * 🔴 **Red:** < $100k
    * 🟠 **Orange:** $100k - $200k
    * 🟢 **Green:** > $200k.
* **Interactive 3D Views:**
    * **Table:** A classic $20 \times 10$ periodic table arrangement.
    * **Sphere:** A 3D spherical formation.
    * **Helix:** A custom Double Helix arrangement.
    * **Grid:** A structured $5 \times 4 \times 10$ 3D block.
* **Card Details:** Displays Name, Photo, Age, Country, Interest, and Net Worth.

## 🛠️ Technologies Used

* **Three.js:** For 3D rendering and CSS3DObject management.
* **Tween.js:** For smooth animation transitions between layouts.
* **Google Identity Services:** For authentication.
* **HTML5/CSS3:** For interface styling.

## ⚙️ Setup & Installation

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/periodic-table-assignment.git](https://github.com/your-username/periodic-table-assignment.git)
cd periodic-table-assignment
```

### 2. Configure Google Cloud Credentials
To make the login work, you need a Google Cloud Project:
1. Go to the Google Cloud Console.
2. Create a Client ID for a Web Application.
3. Add your hosting URL (e.g., http://localhost:5500 or https://yourname.github.io) to Authorized JavaScript origins.
4. Copy the Client ID.

### 3. Update the Code
Open `index.html` (the login page) and replace the placeholder with your actual Client ID:

```html
<div id="g_id_onload"
     data-client_id="YOUR_ACTUAL_CLIENT_ID_HERE"
     ... >
</div>
```

### 4. Run Locally
This project fetches external data, so it must run on a local server (not by double-clicking the file) to avoid CORS errors.
* VS Code: Install the "Live Server" extension, right-click index.html, and select "Open with Live Server".
* Python: Run python -m http.server 8000 in the directory.

## 📂 File Structure
* `index.html`: The landing page containing the Google Login.
* `app.html`: The main 3D visualization application (formerly index.html).

## 📝 License & Disclaimer
This project was developed as a preliminary skills assignment for the **Kasatria Technologies** internship application.
* **Code:** Developed by Muhammad Amirul Adam bin Mohd Nazri.
* **Assets:** Data and image resources provided by Kasatria.
* **Usage:** For evaluation purposes only.
