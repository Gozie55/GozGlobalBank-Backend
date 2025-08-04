# GozGlobal - Spring Boot Banking Application

GozGlobal is a REST API-only banking application built with Spring Boot. It provides a secure and robust backend for handling core banking functionalities, including user registration, authentication, account management, and payment processing through Stripe.

## Features

- **Secure User Authentication**: Multi-step user registration with OTP (One-Time Password) email verification and JWT-based authentication for secure API access.
- **Account Management**: Users can view their account details and transaction history.
- **Payment Processing**: Integrated with Stripe for handling payments.
- **RESTful API**: A well-structured REST API for all banking operations.
- **Email Service**: Sends emails for OTP verification and other notifications.

## Technologies Used

- **Backend**: Java 23, Spring Boot 3.4.1
- **Database**: PostgreSQL
- **Authentication**: Spring Security, JSON Web Tokens (JWT)
- **Payments**: Stripe API
- **Build Tool**: Apache Maven
- **Utilities**:
  - Spring Data JPA for database interaction
  - Lombok to reduce boilerplate code
  - `dotenv-java` for environment variable management
  - Java Mail for sending emails

## Prerequisites

Before you begin, ensure you have the following installed:
- [Java Development Kit (JDK) 23](https://www.oracle.com/java/technologies/downloads/)
- [Apache Maven](https://maven.apache.org/download.cgi)
- [PostgreSQL](https://www.postgresql.org/download/)

## Getting Started

To get a local copy up and running, follow these simple steps.

### 1. Clone the Repository

```sh
git clone <repository-url>
cd GozGlobal
```

### 2. Set Up the Database

1.  Start your PostgreSQL server.
2.  Create a new user and database. The application is configured to use the username `gozglobal_db_user` by default, but you can change this in `src/main/resources/application.properties`.

    ```sql
    CREATE USER gozglobal_db_user WITH PASSWORD 'your_password';
    CREATE DATABASE gozglobal_db OWNER gozglobal_db_user;
    ```

### 3. Configure Environment Variables

Create a `.env` file in the root of the project directory. This file is used to store sensitive information.

```
# .env
DB_URL=jdbc:postgresql://localhost:5432/gozglobal_db
DB_PASSWORD=your_database_password

EMAIL_PASSWORD=your_gmail_app_password

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

See the [Configuration](#configuration) section for more details.

### 4. Build and Run the Application

You can build and run the application using the Maven wrapper included in the project.

```sh
# On Windows
./mvnw spring-boot:run

# On macOS/Linux
./mvnw spring-boot:run
```
The application will start on `http://localhost:8080`.

## API Endpoints

The API provides several endpoints for interacting with the banking service. Here is an example of the user registration flow:

### User Registration

1.  **`POST /register`**: Register a new user.
    -   **Body**:
        ```json
        {
            "name": "John Doe",
            "email": "john.doe@example.com",
            "phone": "1234567890",
            "role": "USER",
            "password": "a-strong-password"
        }
        ```
    -   **Response**: A confirmation that an OTP has been sent to the user's email.

2.  **`POST /validate-otp`**: Validate the OTP sent to the user's email.
    -   **Params**: `otp`
    -   **Response**: A success message if the OTP is correct.

3.  **`POST /set-pin`**: Set the user's transaction PIN.
    -   **Params**: `pin`
    -   **Response**: A success message confirming the PIN has been set.

Other available controllers include `LoginController`, `AccountController`, `CustomerController`, and `PaymentController` for handling authentication, account operations, and payments.

## Configuration

The application requires the following environment variables to be set in the `.env` file:

-   `DB_URL`: The full JDBC URL for your PostgreSQL database.
-   `DB_PASSWORD`: The password for the database user.
-   `EMAIL_PASSWORD`: The password for the Gmail account used to send OTP emails. The application is currently hardcoded to use `chigozieiwuchukwu@gmail.com`. **Note**: For Gmail, you may need to use an "App Password".
-   `STRIPE_SECRET_KEY`: Your secret API key from your Stripe dashboard.
-   `STRIPE_PUBLISHABLE_KEY`: Your publishable API key from your Stripe dashboard.
