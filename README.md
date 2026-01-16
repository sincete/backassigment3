# Autorent - Fleet Management System (Assignment 3)

## 1. Project Overview
This project is a fully functional **CRUD API** based on the Autorent project. It has been migrated from local JSON storage to a **MongoDB** database to handle data persistence and complex object schemas efficiently.

## 2. Schema Design
The primary object in this system is the **Car**. The schema is designed using Mongoose to ensure data integrity.



### Car Schema Fields:
* **brand**: `String` (Required) — e.g., "Toyota"
* **model**: `String` (Required) — e.g., "Camry"
* **year**: `Number` (Required) — e.g., 2023
* **pricePerDay**: `Number` (Required)
* **available**: `Boolean` (Default: `true`)
* **timestamps**: Automatically includes `createdAt` and `updatedAt`.

---

## 3. API Endpoints
The following RESTful routes were developed for the car management system:

| Method | Endpoint | Description | Status Code |
| :--- | :--- | :--- | :--- |
| **POST** | `/cars` | Create a new car in MongoDB | `201 Created` |
| **GET** | `/cars` | Retrieve all entries | `200 OK` |
| **GET** | `/cars/:id` | Retrieve a single car by its MongoDB ID | `200 / 404` |
| **PUT** | `/cars/:id` | Update an existing car by its ID | `200 / 400` |
| **DELETE** | `/cars/:id` | Remove an entry from the database | `200 OK` |

---

## 4. Manual Testing (Postman)
All endpoints have been rigorously tested to ensure correct interaction with MongoDB and proper status code returns.

### POST Request
![img.png](img.png)

### GET All Cars
![img_1.png](img_1.png)

### GET By ID
![img_2.png](img_2.png)

### PUT Request (Update)
![img_3.png](img_3.png)

### DELETE Request
![img_4.png](img_4.png)


## 5. Interface
A basic front-end interface (HTML/JavaScript) was created to interact with the API, providing a user-friendly way to manage the fleet.

* **View Fleet**: Users can see a real-time list of cars fetched from the database.
* **Add Car**: A form allows users to submit new car data directly to the API.



![img_5.png](img_5.png)

---

## 6. Setup and Running

### Prerequisites
* Node.js installed
* MongoDB Atlas account or local MongoDB instance

### Installation Steps
1.  **Clone the repository**
2.  **Configure Environment**: Create a `.env` file in the root directory and add your connection string:
    ```env
    MONGO_URI=your_mongodb_connection_string_here
    PORT=3000
    ```
3.  **Install Dependencies**:
    ```bash
    npm install
    ```
4.  **Start the Server**:
    ```bash
    node index.js
    ```
    *The server will run on `http://localhost:3000`.*