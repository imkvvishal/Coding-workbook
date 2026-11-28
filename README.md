# Coding Workbook

A portfolio collection of hands-on web development exercises covering browser interfaces, server-side programming, database access, and data exchange. Each folder is a standalone learning project using HTML, CSS, JavaScript, PHP, JavaServer Pages (JSP), Java Servlets, MySQL, XML, or AJAX.

> **Portfolio overview:** This repository documents practical work across core web engineering topics. The examples are independent exercises, not one combined application.

## Project highlights

| Project | What it demonstrates |
| --- | --- |
| **Community Water Request System** — Community_water_JSP_MYSQl/ | JSP pages for submitting, tracking, searching, updating, and deleting water requests, backed by MySQL/JDBC. |
| **Job Application Form** — Job portal regestration form using js/ | HTML form design with JavaScript checks for required fields, email, phone, password confirmation, resume extension, and terms selection. |
| **JSP Registration Example** — JSP User Registration/ | Passing form values to a JSP page and rendering a response. |
| **Online Order (JSP/JDBC)** — Online Order JSP JDBC/ | JSP form processing and MySQL access using JDBC prepared statements. |
| **Servlet Quiz** — Online quiz website using servlet/ | Reading quiz answers in a Java Servlet and calculating a score. |
| **Servlet Session Exercises** — Session Tracking/ | Introductory servlet request handling and visitor/session tracking examples. |
| **Servlet Database Form** — java servlet to store in db/ | Processing a form in a Java Servlet and inserting records through JDBC. |
| **PHP/MySQL Form** — PHP MYSQL web application/ | Receiving form data in PHP and connecting to MySQL. |
| **PHP Validation Form** — PHP Validation form/ | Server-side checks for password format, email, phone number, and card-number format. |
| **PHP/XML Book List** — PHP XML Data Display/ | Reading book records with PHP SimpleXML and displaying them in a table. |
| **XML/AJAX Order Display** — XML AJAX web application/ | Requesting XML data in the browser and rendering order details with JavaScript. |
| **Shopping Store Page** — online shopping cart using css/ | Static storefront layout, CSS styling, product imagery, drag-and-drop, and browser geolocation APIs. |
| **Railway Reservation Page** — railway reservation -simple website/ | Static train schedule and booking-form layout. |

The repository also contains screenshots and media assets for several exercises. Folder names are preserved as they appear in the repository.

## Technology areas

- **Frontend:** HTML, CSS, JavaScript, forms, DOM interaction, browser APIs
- **Java web:** JSP, Java Servlets, JDBC
- **PHP:** form processing, validation, SimpleXML
- **Data and persistence:** MySQL, XML, AJAX

## Running an exercise

There is no shared build system or one-command launch. Choose a project folder and use the runtime that matches the example:

1. **Static HTML projects:** open the folder's HTML file in a browser. Browser APIs such as geolocation may require a secure context and user permission.
2. **PHP projects:** run the files through PHP with a local web server. Database examples also need MySQL and the database/tables expected by the source.
3. **JSP and Servlet projects:** use a Java development environment and a compatible servlet container, such as Apache Tomcat. Add MySQL Connector/J where needed, then configure the database and schema expected by the example.
4. **XML/AJAX examples:** serve the files over HTTP so browser requests can load the XML resources correctly.

Setup varies between exercises. Before running one, inspect its source for the entry page, form fields, database name, expected tables, and connection settings.

## Security and scope

These are educational examples, not production-ready applications. Some database examples contain local connection values in source code, and some form exercises display submitted values directly. Use test data only; never enter real passwords, payment-card details, or other personal information. Before presenting or deploying an example, replace sample credentials and review how input and output are handled.

The projects vary in setup and completeness. Treat each folder as a focused record of practice, rather than as a deployable product.

## Repository layout

Each top-level folder contains one exercise and, where applicable, its stylesheets, sample data, screenshots, or other assets. Start with the folder that matches the concept you want to explore.
