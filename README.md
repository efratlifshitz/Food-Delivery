# TOMATO - Food Ordering Website

This repository hosts the source code for TOMATO, a dynamic food ordering website built with the MERN Stack. It offers a user-friendly platform for seamless online food ordering.

## Demo

- User Panel: [https://food-delivery-frontend-s2l9.onrender.com/](https://food-delivery-frontend-s2l9.onrender.com/)
- Admin Panel: [https://food-delivery-admin-wrme.onrender.com/](https://food-delivery-admin-wrme.onrender.com/)

## Features

- User Panel
- Admin Panel
- JWT Authentication
- Password Hashing with Bcrypt
- Stripe Payment Integration
- Login/Signup
- Logout
- Add to Cart
- Place Order
- Order Management
- Products Management
- Filter Food Products
- Login/Signup
- Authenticated APIs
- REST APIs
- Role-Based Identification
- Beautiful Alerts

## Screenshots

![Hero](https://i.ibb.co/59cwY75/food-hero.png)
- Hero Section

![Products](https://i.ibb.co/JnNQPyQ/food-products.png)
- Products Section

![Cart](https://i.ibb.co/t2LrQ8p/food-cart.png)
- Cart Page

![Login](https://i.ibb.co/s6PgwkZ/food-login.png)
- Login Popup

## Run Locally

Clone the project

```bash
    git clone https://github.com/Mshandev/Food-Delivery
```
Go to the project directory

```bash
    cd Food-Delivery
```
Install dependencies (frontend)

```bash
    cd frontend
    npm install
```
Install dependencies (admin)

```bash
    cd admin
    npm install
```
Install dependencies (backend)

```bash
    cd backend
    npm install
```
Setup Environment Vaiables

```Make .env file in "backend" folder and store environment Variables
  JWT_SECRET=YOUR_SECRET_TEXT
  SALT=YOUR_SALT_VALUE
  MONGO_URL=YOUR_DATABASE_URL
  STRIPE_SECRET_KEY=YOUR_KEY
 ```

Setup the Frontend and Backend URL
   - App.jsx in Admin folder
      const url = YOUR_BACKEND_URL
     
  - StoreContext.js in Frontend folder
      const url = YOUR_BACKEND_URL

  - orderController in Backend folder
      const frontend_url = YOUR_FRONTEND_URL 

Start the Backend server

```bash
    nodemon server.js
```

Start the Frontend server

```bash
    npm start
```

Start the Backend server

```bash
    npm start
```

## Run the Backend with Docker

Create `backend/.env` with the environment variables listed above, then run these commands from the repository root:

```bash
docker build -t food-delivery-backend ./backend
docker run --name food-delivery-backend --env-file backend/.env -p 4000:4000 food-delivery-backend
```

The backend is available at `http://localhost:4000`. Configure `MONGO_URL` to point to a MongoDB instance reachable from the container. Uploaded images are stored in the container's `uploads` directory; mount a persistent volume there if uploads need to survive container replacement.

## Run the Frontend with Docker

With the backend running on port 4000, build and start the frontend from the repository root:

```bash
docker build -t food-delivery-frontend ./frontend
docker run --name food-delivery-frontend -p 8080:80 food-delivery-frontend
```

Open `http://localhost:8080`. The frontend image defaults to calling the backend at `http://localhost:4000` from your browser. To use a different backend, pass its browser-accessible URL when building, for example `docker build --build-arg VITE_API_URL=https://your-backend.example.com -t food-delivery-frontend ./frontend`.

## Run the Full Stack with Docker Compose

Make sure `backend/.env` contains the backend settings from the environment-variable section. From the repository root, start MongoDB, the backend, the customer frontend, and the admin panel together:

```powershell
docker compose up --build
```

Open the customer site at `http://localhost:8082` and the admin panel at `http://localhost:8083`. The backend is available at `http://localhost:4001`. Compose connects the backend to its MongoDB service and keeps database data and uploaded images in named volumes.

Stop the services with `Ctrl+C`, then run `docker compose down`. This keeps the data volumes. To remove the database and uploaded-image data as well, run `docker compose down -v`.

## Tech Stack
* [React](https://reactjs.org/)
* [Node.js](https://nodejs.org/en)
* [Express.js](https://expressjs.com/)
* [Mongodb](https://www.mongodb.com/)
* [Stripe](https://stripe.com/)
* [JWT-Authentication](https://jwt.io/introduction)
* [Multer](https://www.npmjs.com/package/multer)

## Deployment

The application is deployed on Render.

## Contributing

Contributions are always welcome!
Just raise an issue, and we will discuss it.

## Feedback

If you have any feedback, please reach out to me [here](https://www.linkedin.com/in/muhammad-shan-full-stack-developer/)
