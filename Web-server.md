# Introduction

The webserver is the system front-end. It exposes a UI accessible via browser to let users interact with the system. It exploits two different backend services:

* An SQL database service via REST.
* A Mnesia database service (deployed on an Erlang server) via an Erlang client.

We developed this server using <img src="https://img.icons8.com/color/50/000000/spring-logo.png" width="15px"/> [Spring boot](https://spring.io/projects/spring-boot), <img src="https://img.icons8.com/color/48/000000/thymeleaf.png" width="15px"/> [Thymeleaf](https://www.thymeleaf.org) and <img src="https://img.icons8.com/color/48/000000/bootstrap.png" width="15px"/> [Bootstrap](https://getbootstrap.com).

## Login
Access to the application is granted only to registered users via the login page shown in the figure. The authentication service is provided by Spring security. As the project scope addresses communication and synchronization issues, we decided not to use encrypted passwords for simplicity.

<img src="https://github.com/seraogianluca/football-reserevations/blob/main/docs/webserver/login.png"  alt="Login" width="700px"/>