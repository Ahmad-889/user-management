# 👥 Angular User Management App  

A modern **User Management Application** built with **Angular 19** using **standalone components** and a **service-driven architecture**.  
It features **user listing, adding, editing, and deleting**, with a clean and responsive UI — a perfect CRUD-style Angular demo project.

---

## 🌐 Live Demo  

👉 [Click here to view the app](https://ahmad-889.github.io/user-management/)  

---

## 🎯 What I Built  


This project is structured with **standalone components** for each part of the app and a **User Service** that handles data fetching, state management, and CRUD operations.  

Here’s the breakdown:

* ✅ `UsersComponent`: Fetches and displays the list of users  
* ✅ `UsercardComponent`: Shows each user’s details with edit/delete actions  
* ✅ `UserformComponent`: Add new users using a simple form  
* ✅ `UserService`: Handles fetching, adding, editing, and deleting users  
* ✅ Fully responsive design, mobile-friendly, and styled with SCSS  

---

## 💡 Key Features  

* 📋 **User list** fetched from JSONPlaceholder API  
* ➕ **Add new user** with form validation  
* ✏️ **Edit user** details with a modal  
* ❌ **Delete user** directly from the list  
* 📱 Fully responsive UI for desktop & mobile  
* 🎨 Clean, minimal design  

---

## 🧱 Technologies Used  

* Angular 19 (Standalone Components)  
* TypeScript  
* SCSS (Responsive UI)  

---

## 📸 Screenshot  

![User Management App](public/Screenshot.png)  

---

## 📁 Project Structure  

```
src/
└── app/
├── components/
│ ├── users/
│ │ ├── users.component.ts # Fetch and display users
│ │ ├── users.component.html
│ │ └── users.component.scss
│ ├── usercard/
│ │ ├── usercard.component.ts # Each user card (view, edit, delete)
│ │ ├── usercard.component.html
│ │ └── usercard.component.scss
│ └── userform/
│ ├── userform.component.ts # Add new user form
│ ├── userform.component.html
│ └── userform.component.scss
├── models/
│ └── user.model.ts # User model
├── services/
│ └── user.service.ts # Handles CRUD & state
└── app.component.ts # Root component

```


## 🚀 Running the Project

Install Angular CLI if you haven't:

```bash
npm install -g @angular/cli
```

Install dependencies and serve:
```bash
npm install
ng serve
```

Visit `http://localhost:4200` to see the custom directives in action.
---



## 🔗 Author
Made with ❤️ by
Muhammad Ahmad


