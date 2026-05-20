MyStore eCommerce Platform (v2)

Full-stack eCommerce application built using the MERN stack (MongoDB, Express, React, Node.js) with Redux Toolkit.

🚀 Features
Shopping cart system
Product reviews & ratings
Top products carousel
Product search & pagination
User authentication (JWT)
User profile with order history
Admin panel (products, users, orders)
Checkout flow (Shipping → Payment → Place Order)
PayPal / Card payment integration
Database seeder

⚙️ Setup & Run
1. Create .env file
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
PAYPAL_CLIENT_ID=your_paypal_client_id
PAGINATION_LIMIT=8

2. Install dependencies
npm install
cd frontend
npm install

3. Run project
npm run dev
Frontend → http://localhost:3000
Backend → http://localhost:5000

🧪 Database (Optional)
npm run data:import
npm run data:destroy

🔑 Sample Login
Admin:
admin@email.com
123456

User:
john@email.com
123456

🛠 Tech Stack
Frontend: React, Redux Toolkit, Bootstrap
Backend: Node.js, Express
Database: MongoDB
Auth: JWT
Payments: PayPal
