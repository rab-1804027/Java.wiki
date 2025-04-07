# Java Web Development: Servlet, JSP, JSTL, JDBC

This documentation covers the essential concepts and examples to help you learn how to build Java web applications using **Servlets**, **JSP**, **JSTL**, and **JDBC**.

---

## 📌 1. Servlet

### What is a Servlet?
A Servlet is a Java class that handles HTTP requests and generates responses, typically in web applications.

### Basic Servlet Example

```java
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<h1>Hello from Servlet</h1>");
    }
}
```

### Key Methods
- `doGet()` – handles GET requests.
- `doPost()` – handles POST requests.

---

## 📌 2. JSP (JavaServer Pages)

### What is JSP?
JSP allows you to write HTML and Java code in the same file. It’s used to build dynamic web pages.

### Basic JSP Example

```jsp
<%@ page contentType="text/html" %>
<html>
<head><title>Welcome</title></head>
<body>
    <h2>Welcome, <%= request.getParameter("user") %></h2>
</body>
</html>
```

---

## 📌 3. JSTL (JavaServer Pages Standard Tag Library)

### What is JSTL?
JSTL is a set of tags that simplify JSP development by replacing Java code with XML-like tags.

### JSTL Example (Core Tags)

Add this in your JSP file:

```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<c:if test="${not empty user}">
    <p>Hello, ${user}!</p>
</c:if>

<c:forEach var="item" items="${items}">
    <li>${item}</li>
</c:forEach>
```

---

## 📌 4. JDBC (Java Database Connectivity)

### What is JDBC?
JDBC is used to connect and interact with relational databases like MySQL.

### Basic JDBC Example

```java
String url = "jdbc:mysql://localhost:3306/todo_app";
String user = "root";
String password = "root";

Connection conn = DriverManager.getConnection(url, user, password);
PreparedStatement stmt = conn.prepareStatement("SELECT * FROM tasks");
ResultSet rs = stmt.executeQuery();

while (rs.next()) {
    System.out.println(rs.getString("task_name"));
}
```

---

## 📚 Resources

### 📺 Servlet & JSP Video Tutorials
- [Servlet Tutorial (Playlist)](https://www.youtube.com/watch?v=7TOmdDJc14s&list=PLsyeobzWxl7pUPF2xjjJiG4BKC9x_GY46)
- [Servlet ToDo Application (Full Project)](https://www.youtube.com/watch?v=-3m2_wHWXf4&t=3296s)

### 💻 My Project Code
- [GitHub – ToDo App Using Servlet](https://github.com/rab-1804027/Todo-Application-servlet-)

---

## ✅ Suggested Learning Order
1. Start with Servlet basics and lifecycle
2. Learn how to pass data between Servlet and JSP
3. Use JSTL to clean up your JSPs
4. Connect your app to a database using JDBC
5. Build a simple ToDo App

Happy Coding! 🎯
