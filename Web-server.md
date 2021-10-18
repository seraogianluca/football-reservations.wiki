# Introduction

The webserver is the system front-end. It exposes a UI accessible via browser to let users interact with the system. It exploits two different backend services:
An SQL database service via REST.
A Mnesia database service (deployed on an Erlang server) via an Erlang client.
We developed this server using <img src="https://img.icons8.com/color/50/000000/spring-logo.png" width="20px"/> Spring boot, <img src="https://img.icons8.com/color/48/000000/thymeleaf.png" width="20px"/> Thymeleaf and <img src="https://img.icons8.com/color/48/000000/bootstrap.png" width="20px"/> Bootstrap.