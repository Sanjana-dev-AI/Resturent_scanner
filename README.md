<<<<<<< HEAD
# resturent_scanner
=======
# 🍽️ QR Restaurant Scanner

[![Node.js](https://img.shields.io/badge/Node.js-18.x-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-blue.svg)](https://expressjs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.x-black.svg)](https://socket.io/)
[![QRCode](https://img.shields.io/badge/QRCode-1.5.x-orange.svg)](https://www.npmjs.com/package/qrcode)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Revolutionize Your Restaurant Experience with Contactless Ordering!** 🚀

A cutting-edge, real-time restaurant ordering system that leverages QR code technology to provide a seamless, hygienic, and efficient dining experience. Customers can scan a QR code to access the menu, place orders instantly, and track their status in real-time. Owners get a powerful dashboard to manage orders effortlessly.

## ✨ Key Features

- 📱 **Contactless Ordering**: Scan QR code to access menu without physical menus
- ⚡ **Real-Time Updates**: Instant order notifications and status tracking via WebSockets
- 🎨 **Responsive Design**: Optimized for mobile, tablet, and desktop devices
- 🛒 **Intuitive UI**: Easy-to-use interface with visual feedback and animations
- 👨‍🍳 **Owner Dashboard**: Comprehensive order management with status updates
- 💳 **Secure Checkout**: Streamlined payment process with order confirmation
- 🔄 **Live Synchronization**: Orders update in real-time across all devices
- 🧹 **Auto-Cleanup**: Automatic removal of old orders after 24 hours
- 🎵 **Audio Feedback**: Beep sound for order confirmations (optional)
- 🌈 **Colorful Interface**: Randomized colors for a vibrant user experience

## 📸 Screenshots

<div align="center">



<hr><hr>
<img src="screenshots/qr_display.png" width="400" alt="QR Code Display">
<p><strong>QR Code Display - Contactless Access</strong></p>
<hr><hr>
<img src="screenshots/owner_dashboard.png" width="400" alt="Owner Dashboard">
<p><strong>Owner Dashboard - Manage Orders in Real-Time</strong></p>
<hr><hr>
<img src="screenshots/dashboard.png" width="400" alt="Dashboard View">
<p><strong>Customer Dashboard - Browse Menu & Place Orders</strong></p>
<hr>
</div>

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Quick Start
1. **Clone the repository**
   ```bash
   git clone https://github.com/sanjana012s/qr-restaurant-scanner.git
   cd qr-restaurant-scanner
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   ```

4. **Access the application**
   - Open your browser and go to `http://localhost:8080`
   - Scan the QR code displayed at `/qr` to access the customer menu

### Configuration
- **Port**: Default is 8080 (configurable in `server.js`)
- **Public URL**: Update the `PUBLIC_URL` in `server.js` for QR code generation (use ngrok or similar for public access)
- **Menu Items**: Edit the `menu` array in `server.js` to customize food items

## 📖 Usage Guide

### For Customers 👥
1. **Scan QR Code**: Use your phone's camera to scan the restaurant's QR code
2. **Browse Menu**: View the colorful menu with prices
3. **Select Items**: Click on items to add/remove from your order
4. **Enter Details**: Provide your name and table number
5. **Place Order**: Review total and confirm your order
6. **Track Status**: Receive real-time updates on order preparation

### For Restaurant Owners 👨‍🍳
1. **Access Dashboard**: Visit `/owner` to view all orders
2. **Monitor Orders**: See customer details, items ordered, and totals
3. **Update Status**: Change order status from Pending → Preparing → Served
4. **Real-Time Alerts**: Get instant notifications for new orders

## 🛠️ API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Redirect to dashboard |
| GET | `/dashboard` | Customer menu page |
| GET | `/owner` | Owner dashboard |
| GET | `/qr` | QR code display page |
| POST | `/checkout` | Process order checkout |
| POST | `/payment-success` | Confirm payment and create order |
| POST | `/update-status/:id` | Update order status |

## 🏗️ Project Structure

```
qr-restaurant-scanner/
├── server.js              # Main Express server
├── package.json           # Dependencies and scripts
├── orders.json            # Order data storage
├── .gitignore             # Git ignore rules
├── README.md              # Project documentation
├── public/                # Static assets
│   ├── script.js          # Client-side JavaScript
│   ├── style.css          # Additional styles
│   ├── beep.mp3           # Audio feedback
│   └── images/            # Menu item images
│       └── paneer.jpg     # Sample image
└── views/                 # EJS templates
    ├── dashboard.ejs      # Customer menu
    ├── checkout.ejs       # Payment page
    ├── owner.ejs          # Owner dashboard
    └── qr.ejs             # QR display
```

## 🛠️ Technology Stack

- **Backend**: Node.js, Express.js
- **Real-Time Communication**: Socket.IO
- **Templating**: EJS
- **QR Generation**: qrcode npm package
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Data Storage**: JSON file (easily replaceable with database)
- **Deployment**: Compatible with Heroku, DigitalOcean, etc.

## 🎯 Benefits

- **Increased Efficiency**: Faster order processing and reduced wait times
- **Cost Savings**: Eliminate printed menus and reduce staff workload
- **Hygiene**: Contactless ordering reduces touchpoints
- **Customer Satisfaction**: Real-time updates and easy ordering
- **Scalability**: Handle multiple tables and orders simultaneously
- **Analytics Ready**: Order data can be analyzed for insights

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support or questions, please open an issue on GitHub or contact the development team.

---

**Made with ❤️ for a better dining experience!** 🍴✨
