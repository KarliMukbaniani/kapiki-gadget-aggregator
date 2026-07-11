# 🚀 Kapiki Akapikebula - Gadget Price Aggregator

**Kapiki Akapikebula** is a full-stack web platform (price aggregator) that allows users to compare electronics and gadget prices collected from various online stores in one place. The system automatically calculates the minimum and maximum market prices for each product and displays the best deals to the user.

---

## 🛠️ Tech Stack

* **Backend:** Java 17, Spring Boot (Data JPA, Spring Security, Web)
* **Frontend:** React, JavaScript (Vite)
* **Database:** MySQL
* **Authentication:** JWT (JSON Web Tokens)
* **Build Tool:** Maven

---

## 🌟 Key Features

* **User Authentication:** Secure registration with email verification link (UUID Tokens), login, password updating, and account soft-deletion using JWT tokens.
* **Smart Search:** Dynamic product searching by keywords with backend-powered pagination.
* **Advanced Filtering:** Filter search results by price range (min/max price) and sort them by price (ascending/descending) or name.
* **Clean UI:** Responsive web interface with Dark/Light mode compliance.

---

## 🧩 OOP Principles Applied (Object-Oriented Programming)

Since this project serves as a final work for Object-Oriented Programming, the following core concepts are implemented:
1. **Encapsulation:** Protecting data at the entity and DTO levels (e.g., `LoginRequest`, `AuthResponse`), where fields are `private` and accessed exclusively via getters and setters.
2. **Abstraction & Interfaces:** Utilizing Spring Data JPA interfaces (`UserRepository`, `ProductRepository`) to separate data access definitions from their underlying implementation.
3. **Separation of Concerns:** The application code is strictly organized into distinct layers: `Controller` (HTTP request handling), `Service` (business logic), `Repository` (database interaction), and `Security` (filters and authorization rules).

---

## 🔗 Main API Endpoints

### Authentication & Profile (`/api/auth`)
* `POST /register` - Register a new inactive user and send a verification email.
* `GET /registrationConfirm?token=...` - Activate user account using the token from the email.
* `POST /login` - Authenticate user and return a JWT token.
* `POST /change-password` - Update password for the currently authenticated user (Secured).
* `PUT /update-username` - Update username for the logged-in user (Secured).
* `DELETE /delete` - Soft-delete the user account by disabling it (Secured).

### Products & Search (`/api/products`)
* `GET /products` - Fetch paginated, filtered, and sorted search results for gadgets.

---

## 🚀 How to Run

To run this project locally, follow these steps:

### 1. Database Setup
1. Create a new SQL database named: `kapiki_db`
2. Open the backend configuration file `src/main/resources/application.properties` and provide your database credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/kapiki_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
### 2.Run the Backend
   mvn spring-boot:run
   
### 3. Run the Frontend (React + Vite)
   npm install
   npm run dev


[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/skmUAHf8)
# Final-Project
OOP ფინალური პროექტი


# 🚀 კაპიკი აკაპიკებულა (Kapiki akapikebula) - გაჯეტების ფასების აგრეგატორი

**კაპიკი აკაპიკებულა** არის ვებ-პლატფორმა (ფასების აგრეგატორი), რომელიც მომხმარებელს საშუალებას აძლევს სხვადასხვა ონლაინ მაღაზიიდან შეკრებილი ელექტრონიკისა და გაჯეტების ფასები ერთ სივრცეში შეადაროს. სისტემა ავტომატურად ითვლის თითოეული პროდუქტის მინიმალურ და მაქსიმალურ ფასებს ბაზარზე და მომხმარებელს აჩვენებს საუკეთესო შემოთავაზებებს.


---

## 🛠️ ტექნოლოგიური სტეკი (Tech Stack)

* **Backend:** Java 17, Spring Boot (Data JPA, Spring Security, Web)
* **Frontend:** React, JavaScript (Vite)
* **Database:** SQL / PostgreSQL (ან MySQL, რაც გაქვს ჩაწერე)
* **Authentication:** JWT (JSON Web Tokens)

---

## 🧩 გამოყენებული OOP პრინციპები (Object-Oriented Programming)

რადგან პროექტი წარმოადგენს ობიექტზე ორიენტირებული პროგრამირების ფინალურ ნამუშევარს, მასში გამოყენებულია შემდეგი კონცეფციები:
1. **Encapsulation (ინკაფსულაცია):** მონაცემთა დაცვა ენტების (Entities) და DTO-ების (მაგ. `LoginRequest`, `AuthResponse`) დონეზე, სადაც ველები არის `private` და წვდომა ხდება `getters/setters` მეთოდებით.
2. **Abstraction & Interfaces (აბსტრაქცია):** გამოყენებულია ინტერფეისები რეპოზიტორებისთვის (`UserRepository`, `ProductRepository`) და მონაცემთა ოპტიმიზირებული პროექციისთვის (`MatchedProductDTO`).
3. **Separation of Concerns:** კოდი დაყოფილია მკაფიო შრეებად: `Controller` (HTTP რექვესტები), `Service` (ბიზნეს ლოგიკა), `Repository` (მონაცემთა ბაზა) და `Security` (ფილტრები).

---

## 🚀 როგორ გავუშვათ პროექტი (How to Run)

პროექტის ლოკალურად გასაშვებად მიყევით ამ ნაბიჯებს:

### 1. მონაცემთა ბაზის მომზადება (Database)
1. შექმენით ახალი SQL ბაზა სახელით: `kapiki_db`
2. გახსენით ბექენდის ფაილი `src/main/resources/application.properties` და მიუთითეთ თქვენი ბაზის მონაცემები:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5123/kapiki_db
   spring.datasource.username=თქვენი_იუზერი
   spring.datasource.password=თქვენი_პაროლი
