# 🏆 NestJS Assignment 1 – Building Foundations in NestJS

This project is part of the **Tutedude NestJS Course – Assignment 1**.  
The goal of this assignment is to set up a NestJS development environment, understand the core architecture of NestJS, and create a custom controller with a new route.

---

## 📌 Assignment Objectives

- Set up a NestJS project using Nest CLI
- Understand the role of **Modules**, **Controllers**, and **Services**
- Run the NestJS development server
- Create a custom controller with a new route
- Test routes in the browser
- Maintain clean and well-structured code

---

## 🛠️ Tech Stack

- **Node.js (LTS)**
- **NestJS**
- **TypeScript**
- **npm**
- **VS Code**

---

## 📂 Project Structure

```

ASSIGNMENT 1
│
├── images
│   ├── initialization.png
│   ├── ScreenShot 1.png
│   └── ScreenShot 2.png
│
├── nest-practice
│   ├── src
│   │   ├── hello
│   │   │   ├── hello.controller.ts
│   │   │   └── hello.controller.spec.ts
│   │   ├── app.controller.ts
│   │   ├── app.module.ts
│   │   ├── app.service.ts
│   │   └── main.ts
│   │
│   ├── test
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
│
└── NestJS Assignment 1.pdf

````

---

## 🚀 Getting Started

### 1️⃣ Install Dependencies

Make sure Node.js (LTS) is installed, then run:

```bash
npm install
````

---

### 2️⃣ Run the Application

```bash
npm run start:dev
```

The server will start at:

```
http://localhost:3000
```

---

## 🔍 Available Routes

### Default Route

* **URL:** `/`
* **Method:** GET
* **Response:**

```text
Hello World!
```

📸 Screenshot included in `images/ScreenShot 1.png`

---

### Custom Hello Route

* **URL:** `/hello`
* **Method:** GET
* **Response:**

```text
Hello from HelloController!
```

📸 Screenshot included in `images/ScreenShot 2.png`

---

## 🧠 Understanding Controllers in NestJS

Controllers in NestJS are responsible for:

* Handling incoming HTTP requests
* Defining routes and endpoints
* Returning responses to the client

They act as an interface between the client and the application logic, keeping the code clean and modular by delegating business logic to services when required.

---

## 📸 Screenshots

| Description                    | File                        |
| ------------------------------ | --------------------------- |
| Project Initialization         | `images/initialization.png` |
| Default Route Output (`/`)     | `images/ScreenShot 1.png`   |
| Custom Route Output (`/hello`) | `images/ScreenShot 2.png`   |

---

## 🌐 Deployment

> **Netlify Deployment Link:**
> ⬇️ *Add your deployed Netlify link here*

```
https://your-netlify-deployment-link.netlify.app
```

⚠️ Note: NestJS is a backend framework. Deployment on Netlify may require additional configuration or serverless setup.

---

## 📤 Submission Details

* **Assignment:** NestJS Assignment 1
* **Course Platform:** Tutedude
* **Repository:** `nestjs-practice`
* **Status:** ✅ Completed

---

## ✅ Evaluation Checklist

* [x] NestJS project initialized successfully
* [x] Application runs without errors
* [x] `/` route returns "Hello World"
* [x] `/hello` route returns expected output
* [x] Clean and formatted code
* [x] Screenshots provided
* [x] README documentation completed

---

## 👨‍💻 Author

**Coderooz** : NestJS Learner | Backend Developer

---

## 📜 License

This project is created for educational purposes as part of the Tutedude NestJS course.

