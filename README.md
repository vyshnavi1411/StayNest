# 🏨 StayNest – Accommodation Booking Platform

StayNest is a full-stack web application inspired by Airbnb, built using Node.js, Express.js, MongoDB, and EJS. It allows users to browse, view, create, and book accommodations such as PGs, rooms, and rental properties. The platform provides a simple and efficient way for students and working professionals to find suitable accommodation.

🔗 **GitHub Repository:** https://github.com/vyshnavi1411/StayNest

---

## 📌 Problem Statement

Finding suitable accommodation can be difficult due to unverified listings, unclear pricing, and limited search options. StayNest addresses these challenges by providing a centralized platform with property listings, image uploads, authentication, and map-based location visualization.

---

## 💡 Features

- User authentication and authorization using Passport.js
- Secure login and session management
- Browse and view property listings
- Create, update, and delete property listings
- Image upload and storage using Cloudinary
- Map-based location display using Mapbox
- Booking functionality
- Server-side rendering using EJS
- RESTful routing and MVC architecture
- MongoDB database integration

---

## 🛠️ Tech Stack

**Backend:** Node.js, Express.js  
**Frontend:** EJS, HTML, CSS, Bootstrap  
**Database:** MongoDB, Mongoose  

### Integrations
- Cloudinary – Image storage and management
- Passport.js – User authentication
- Mapbox – Maps and location services

### DevOps & Deployment
- Docker – Containerization
- Kubernetes (Amazon EKS) – Container orchestration
- Terraform – Infrastructure provisioning
- Jenkins – CI/CD automation
- AWS – Cloud infrastructure
- Git & GitHub – Version control

### Tools
Postman, Nodemon, Render, Docker Desktop, AWS CLI

---

## 🏗️ Architecture

**Application Architecture:**

Client (Browser) → Node.js + Express Server → MongoDB Database

**DevOps Deployment Architecture:**

GitHub → Jenkins CI/CD Pipeline → Docker Image → Amazon ECR → Amazon EKS → Application Deployment

Terraform is used to provision and manage AWS infrastructure.

---

## 📂 Project Structure

```text
StayNest/
├── models/          # Database schemas
├── routes/          # Application routes
├── controllers/     # Business logic
├── views/            # EJS templates
├── public/           # CSS, JavaScript, static files
├── app.js            # Application entry point
├── package.json
└── README.md
```

---

## 📡 Routes (Sample)

| Method | Route | Description |
|---|---|---|
| GET | / | Home page |
| GET | /listings | View all properties |
| GET | /listings/:id | View property details |
| POST | /listings | Create a new listing |
| POST | /login | User login |
| POST | /register | User registration |

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/vyshnavi1411/StayNest.git
cd StayNest
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
MONGO_URI=your_mongodb_connection_string
SESSION_SECRET=your_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

MAPBOX_TOKEN=your_mapbox_token
```

### 4. Run the Application

```bash
nodemon app.js
```

The application will be available at:

```text
http://localhost:3000
```

---

## ⚠️ Challenges

- Implementing authentication and authorization using Passport.js.
- Integrating Cloudinary for image uploads.
- Configuring Mapbox for location visualization.
- Managing server-side rendering using EJS.
- Structuring the application using MVC architecture.
- Containerizing the application using Docker.
- Deploying containers using Kubernetes on Amazon EKS.
- Automating infrastructure provisioning using Terraform.
- Configuring Jenkins pipelines for CI/CD automation.

---

## 🚀 Future Improvements

- Ratings and reviews system
- Payment gateway integration
- Advanced search and filtering
- Admin dashboard
- Booking history and management

---

## 🎯 Learning Outcomes

- Backend development using Node.js and Express.js.
- Authentication and authorization using Passport.js.
- MongoDB database design and integration.
- Third-party API integration.
- MVC architecture implementation.
- Docker containerization.
- Kubernetes-based application deployment.
- AWS cloud infrastructure management.
- Infrastructure as Code using Terraform.
- CI/CD pipeline automation using Jenkins.

---

## 👩‍💻 Author

**Vaishnavi (Vyshnavi Kusukuntla)**

GitHub: https://github.com/vyshnavi1411

Project Repository: https://github.com/vyshnavi1411/StayNest

---

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub!
