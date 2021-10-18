## Introduction
The Erlang server is a module that offers the dashboard service. It implements the `gen_server`callbacks and uses the **Mnesia database** to store data. It interacts with an Erlang client deployed in the webserver. Communication happens through **Erlang OTP**.

## Data
The messages of the dashboards are stored in the following format. The message table is persisted on disk and is of type bag. Thus, many elements can have the same key (a read on that key returns the list of elements).

```
-record(messages, {game_id, username, time, message}).
```

## Operations
The operations allowed on the database are:
* Insert a new message.
* Read messages of a dashboard.

