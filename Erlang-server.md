## Introduction
The Erlang server is a module that supports the dashboard service. It implements the `gen_server`callbacks and uses the **Mnesia database** to store data. It interacts with an Erlang client deployed in the webserver. Communication happens through **Erlang OTP**.

The dashboard page is shown in the figure.

<img src="https://github.com/seraogianluca/football-reservations/blob/main/docs/webserver/dashboards.png"  alt="Login" width="700px"/>

## Data
The messages of the dashboards are stored in the following format. The table "messages" of the type bag is persisted on disk. Thus, many elements can have the same key (a read on that key returns the list of elements).

```
-record(messages, {game_id, username, time, message}).
```

In the same way, we store the dashboards that are deleted.
```
-record(dashboards, {status, game}).
```

## Operations
The operations allowed on the database are:
* Insert a new message.
* Read messages of a dashboard.
* Delete a dashboard.

## Garbage collector
A garbage collector removes from the database the deleted dashboards and the related messages periodically. 

