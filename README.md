# DevHustle - Pricing & Authentication Portal

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Internship](https://img.shields.io/badge/Internship-Codveda-blue)
![Level](https://img.shields.io/badge/Level_2-Intermediate-orange)

## 📄 Project Overview
This project is a submission for **Level 2: Task 3 (CSS Frameworks)** of the Codveda Technology Internship. 

It is a responsive web interface featuring a dynamic **Pricing Strategy Page** and a secure **Login Portal**. The project demonstrates the ability to implement a modern CSS framework (**Tailwind CSS**) while strictly adhering to a specific brand identity through theme customization.

## 🎯 Task Objectives & Deliverables
This project fulfills the specific requirements outlined in the internship task list:

| Objective | Implementation Details |
| :--- | :--- |
| **Use a CSS Framework** | Built entirely using **Tailwind CSS** utility classes for rapid development. |
| **Customize Default Theme** | Configured `tailwind.config` to override default colors with the custom **Codveda Brand Palette** (`#006d33`). |
| **Responsive Design** | Utilized Mobile-First grid systems (`grid-cols-1 md:grid-cols-3`) to ensure perfect rendering on all devices. |
| **Consistent Design Language** | Maintained uniform typography (Inter font), spacing, and corner rounding across both views. |
| **Interactive Elements** | Implemented vanilla JavaScript to toggle between "Pricing" and "Login" views without page reloads, simulating a Single Page Application (SPA). |

## 🛠️ Technologies Used
* **HTML5**: Semantic structure.
* **Tailwind CSS (CDN)**: Styling and responsive layout.
* **Vanilla JavaScript**: DOM manipulation for view switching and animations.
* **Google Fonts**: 'Inter' typeface for modern typography.

## 🎨 Design Features
### 1. Custom Brand Theme
Instead of using default Tailwind colors, the configuration was extended to match the brand identity:
```javascript
colors: {
    codveda: {
        green: '#006d33',  // Primary Brand Color
        light: '#e6f4ea',  // Background Accent
        dark: '#0a2e18',   // Footer/Header Accent
    }
}
