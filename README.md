
# 🍗 kuku-jamboo-fast-food-ordering-system

A simple, lightweight, and fully functional online food ordering website built for fast food restaurants in Kenya. Customers can browse the menu, add items to cart, fill in delivery details, and place orders that are instantly sent to the restaurant's **WhatsApp** with a unique Order ID.

Perfect for small chicken grills, fries spots, burger joints, and other fast food businesses that want to receive orders digitally without monthly fees or high commissions.

## ✨ Features

- **Responsive Menu** – Browse food items with prices (works great on mobile)
- **Shopping Cart** – Add, view, and manage items with real-time total calculation
- **Customer Details Form** – Collects Name, Phone Number, Delivery Location, and Extra Notes
- **Delivery Fee Handling** – Automatically adds delivery fee to the total
- **Unique Order ID** – Generates a professional order number for every order (e.g., ORD-270326-045)
- **Direct WhatsApp Notification** – Sends a clean, well-formatted order summary straight to the restaurant's WhatsApp
- **Pay on Delivery** – Supports Cash or M-Pesa (no online payment integration yet)
- **Pure Vanilla JS** – No frameworks, very fast and easy to maintain

## 🛠️ Technologies Used

- HTML5
- CSS3 (with responsive design)
- Vanilla JavaScript (no React, no Bootstrap, no external libraries)

## 🚀 Live Demo

[View Live Demo](https://kukujamboo.netlify.app/)

> **Note**: The menu may not load properly on the current Netlify deployment due to file path issues. It works perfectly when opened locally (`index.html`).

## 📱 How It Works (Customer Flow)

1. Customer opens the website on their phone
2. Browses the menu and adds items to cart
3. Goes to checkout
4. Fills in name, phone number, delivery location, and notes
5. Clicks "Place Order"
6. Restaurant instantly receives a detailed message on WhatsApp with:
   - Unique Order ID
   - Full list of items
   - Subtotal + Delivery Fee + Grand Total
   - Customer contact and delivery info

## 🛠️ How to Customize for a New Restaurant (Easy Steps)

1. Make a copy of this folder
2. Replace the restaurant name (`Kuku Jamboo`) using Find & Replace
3. Edit the `menuItems` array in `js/script.js` with the new restaurant's menu and prices
4. Update the WhatsApp number in the JavaScript file
5. Replace images in the `images/` folder (optional but recommended)
6. Test locally by opening `index.html`
7. Deploy to Netlify (drag & drop the folder)

## 📂 Project Structure

