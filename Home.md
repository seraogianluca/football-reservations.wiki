## Football reservations

This football reservation system let a registered user create a new match in a given pitch. Any user can create matches or book other users' matches for the current day. A match and a booking can be deleted. Users booked to a match can exchange messages on a dashboard. One dashboard is associated with just one game.

In the following, there is a view of the system architecture.

<img src="https://github.com/seraogianluca/football-reservations/blob/main/docs/architecture.png" width="500" alt="system architecture">

Communication between the webserver and SQL server is performed via HTTP. Communication between the webserver and the Erlang server is performed using the Erlang OTP.

## Table of contents
1. [Web server](https://github.com/seraogianluca/football-reservations/wiki/Web-server)
2. [SQL server](https://github.com/seraogianluca/football-reservations/wiki/SQL-Server)
3. [Erlang server](https://github.com/seraogianluca/football-reservations/wiki/Erlang-server)