Student Management REST API 🎓

A backend REST API built using Spring Boot to manage students and their enrolled courses. I started this project as part of my college lab experiments (Experiments 3 to 9) and took it all the way from a simple in-memory Java list to a secured, database-backed, cloud-deployed application.

🌐 Live Deployment

🔗 Live App Link: https://studentmanagement-c2n4.onrender.com

(Note: Replace the URL above with your actual Render deployment link. Since it is hosted on Render's free tier, the first request might take around 50–60 seconds to wake up the server.)

📖 About the Project

The Student Management System is a RESTful web service where you can create, read, update, and delete student records, search for students, paginate or sort large lists, and assign multiple courses to each student. To make sure the API is safe and reliable, I also added input validation, global error handling, and HTTP Basic Authentication using Spring Security.

🛠️ Tech Stack Used

Language: Java (JDK 24)

Framework: Spring Boot (Web MVC, Spring Data JPA, Spring Validation, Spring Security)

Database: PostgreSQL (Cloud-hosted on Neon) & MySQL (used during initial local lab testing)

Build Tool: Maven (mvnw)

Testing: JUnit 5, Spring Boot Test (MockMvc), and cURL via Windows CMD

Containerization & Deployment: Docker & Render

IDE & Version Control: IntelliJ IDEA, Git & GitHub

🚀 My Learning Journey (Step-by-Step Story)

Building this project across different lab experiments really helped me understand how real-world backend applications are put together step by step:

Starting with In-Memory CRUD (Experiment 3):

At first, I didn't use any database at all. I just stored Student objects inside a Java ArrayList in my controller. That taught me how @GetMapping, @PostMapping, @PutMapping, and @DeleteMapping work, and how Spring Boot automatically converts JSON into Java objects using default constructors and setters.

Connecting a Real Database with JPA (Experiment 4):

Since data in an ArrayList disappears every time the server restarts, I integrated Spring Data JPA and converted Student into an @Entity. Creating StudentRepository by extending JpaRepository showed me how Spring handles SQL queries behind the scenes without me writing INSERT or SELECT statements manually. Later, I switched my database to cloud-hosted Neon PostgreSQL so it works seamlessly in production.

Smart Searching, Pagination & Sorting (Experiment 5):

I learned about Derived Query Methods in Spring Data JPA—just naming a method findByNameContaining or findByEmail makes Spring generate the SQL query automatically. I also added Pageable and Sort so the API doesn't crash or slow down if there are thousands of records.

Linking Students and Courses (Experiment 6):

Next, I added a Course entity and built a One-to-Many relationship (One Student -> Many Courses). Here I learned a very practical lesson: bidirectional relationships cause infinite loops when converted to JSON! Using @JsonManagedReference and @JsonBackReference solved that cleanly.

Validation & Clean Error Messages (Experiment 7):

Users can send empty names or invalid emails, so I added @NotBlank and @Email annotations along with @Valid in the controller. Instead of letting Spring throw ugly stack traces, I created a GlobalExceptionHandler with @RestControllerAdvice to return clean 400 Bad Request JSON responses.

Testing Everything Properly (Experiment 8):

I tested every endpoint manually using cURL commands in CMD and also wrote automated integration tests using MockMvc in StudentManagementApplicationTests.java to verify status codes (200, 400, 404) automatically.

Securing the API & Deploying to the Cloud (Experiment 9 & Beyond):

Finally, I added Spring Security with a custom SecurityConfig class. I kept /hello open to everyone while locking down /students and /courses behind HTTP Basic Authentication. After moving my database credentials into environment variables (DB_URL, DB_USERNAME, DB_PASSWORD) so nothing secret gets leaked on GitHub, I wrote a Dockerfile and deployed the project on Render.

📌 API Endpoints

Public Endpoints (No Login Required)

Method

Endpoint

Description

GET

/hello

Health check / welcome message

Protected Endpoints (Requires HTTP Basic Auth)

Method

Endpoint

Description

GET

/students

Get all students along with their enrolled courses

GET

/students/{id}

Get a specific student by ID

POST

/students

Create a new student (with validation)

PUT

/students/{id}

Update an existing student's name and email

DELETE

/students/{id}

Delete a student by ID

GET

/students/page?page=0&size=2

Get paginated student records

GET

/students/sort/name

Get all students sorted alphabetically by name

GET

/students/search/name/{name}

Search students by exact name

GET

/students/search/name/contains/{keyword}

Search students whose name contains a keyword

GET

/students/search/email/{email}

Search students by email

GET

/courses

Get all courses

POST

/students/{studentId}/courses

Create a new course and assign it to a student

💻 How to Run Locally

1. Clone the Repository

git clone https://github.com/PiyushKumar888/StudentManagement.git
cd StudentManagement


2. Set Environment Variables

Create a .env file in the root directory (or configure environment variables in IntelliJ IDEA) with your PostgreSQL database details:

DB_URL=jdbc:postgresql://<your-neon-host>/studentdb?sslmode=require
DB_USERNAME=<your-db-username>
DB_PASSWORD=<your-db-password>


3. Run the Application

Using the Maven wrapper:

./mvnw spring-boot:run


The server will start on http://localhost:8081 (or whatever PORT is set in your environment).

🧪 Quick Testing with cURL

1. Check the public endpoint:

curl -i http://localhost:8081/hello


2. Access protected students endpoint (with credentials):

curl -i -u admin:admin123 http://localhost:8081/students


3. Add a new student:

curl -i -u admin:admin123 -X POST http://localhost:8081/students \
-H "Content-Type: application/json" \
-d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"


4. Assign a course to Student ID 1:

curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
-H "Content-Type: application/json" \
-d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"
