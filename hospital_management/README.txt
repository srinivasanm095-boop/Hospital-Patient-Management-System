HOSPITAL PATIENT MANAGEMENT SYSTEM

Requirements:
- Java 17 or later
- Maven
- MySQL 8

1. Create the database:
   create database hospital_management;

2. Open this folder in VS Code or IntelliJ.
3. In src/main/resources/application.properties, update the MySQL username/password if needed.
4. Run HospitalApplication.java, or run:
   mvn spring-boot:run

Application:
   http://localhost:3018

Postman endpoints:

POST   http://localhost:3018/api/patients
GET    http://localhost:3018/api/patients
GET    http://localhost:3018/api/patients/1
PUT    http://localhost:3018/api/patients/1
DELETE http://localhost:3018/api/patients/1

POST/PUT JSON example:
{
  "patientName": "Padma",
  "age": 25,
  "gender": "Male",
  "phone": "9876543210",
  "disease": "Fever",
  "admissionDate": "2026-12-05"
}

Check database:
   use hospital_management;
   show tables;
   select * from patients;
