# Student 14 - FSD-II Practical Exam

## Program 1 (E10): Servlet Filter for Login Authentication

Folder: `Student14_P1`

Create a servlet filter that protects a URL such as /dashboard. In doFilter(), check whether the user's HttpSession contains a logged-in username. If the user is authenticated, continue the request with FilterChain.doFilter(); otherwise, redirect to the login page. Demonstrate access both before and after login, and explain init(), doFilter() and destroy().

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H03): Employee Management System Using JDBC DAO and Batch Processing

Folder: `Student14_P2`

Develop a console-based Employee Management System using Java, JDBC, MySQL and the DAO pattern. Create Employee model and EmployeeDAO classes with add, list, find-by-ID, update and delete methods. Provide a menu-driven interface and an option to insert multiple employees using addBatch() and executeBatch(). Use PreparedStatement, validate data, handle missing employees, and keep SQL statements inside the DAO layer.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
