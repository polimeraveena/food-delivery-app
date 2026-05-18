# FoodExpress - Food Delivery Application

🚀 **Live Website:** [Click here to open FoodExpress](https://food-express-8zv8.onrender.com)

Welcome to **FoodExpress**, a full-stack food delivery application designed to seamlessly connect users with their favorite meals. 

## 🛠️ Technologies Used

- **Backend:** Java 17, Spring Boot, Spring MVC
- **Database:** Spring Data JPA with a file-based **H2 Database** for persistent local storage
- **Frontend:** Thymeleaf (Server-Side Templating), HTML, CSS
- **Tools:** Maven, Lombok

## ✨ Key Features

- **User Authentication:** Secure login and signup for both customers and administrators.
- **Role-Based Access Control:** Dedicated Admin Dashboard for managing the application, separated from the standard customer view.
- **Shopping Cart:** Add, remove, and manage items easily before checkout.
- **Dynamic UI:** Server-side rendered pages using Thymeleaf to present real-time data from the database.

## ⚙️ How It Works (Process)

1. **User Browsing:** Customers can browse through the available menus dynamically fetched from the H2 database.
2. **Authentication:** Users must sign up or log in to place an order or manage their cart. The system validates credentials securely.
3. **Cart Management:** Users can add food items to their cart, which is temporarily managed during their session.
4. **Admin Privileges:** Users with the `ROLE_ADMIN` designation can access a special dashboard to oversee users and application data.
5. **Data Persistence:** Even though H2 is often used as an in-memory database, this app configures it as a file-based database, ensuring no data is lost when the application is restarted.

## 🚀 Running the Project Locally

If you'd like to run this application on your local machine:

1. Clone this repository.
2. Ensure you have **Java 17** and **Maven** installed.
3. Open the project in your favorite IDE (IntelliJ IDEA, Eclipse, or VS Code).
4. Run the `FooddeliveryApplication` main class.
5. Access the application in your browser at `http://localhost:8081`.
