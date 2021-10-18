# SQL Server
## Introduction

The SQL Server is a RESTful system that manages the incoming REST requests from the web server, forwarding them to the **SQL Database**. The module is implemented using JPA and Hibernate. 

## Tables 
The entities are:
* Player: **player_id**, password, username.
* Game: **game_id**, pitch_name, player_manager, time, version.

Both entities are mapped into a **Many To Many** relation.
```
//Player.java
 @ManyToMany(mappedBy = "players", fetch = FetchType.EAGER)
    @JsonBackReference
    private List<Game> games;
```
```
//Game.java
@ManyToMany(fetch = FetchType.EAGER)
    @JsonManagedReference
    @JoinTable(name = "match_booking", joinColumns = {
            @JoinColumn(name = "gameId") }, inverseJoinColumns = { @JoinColumn(name = "playerId") })
    private List<Player> players;
```
This relation is managed by JPA that creates the join table "match_booking".


<img src="https://github.com/seraogianluca/football-reserevations/blob/main/docs/sql_server/jointable.PNG" width="200" alt="Join Table">

## CRUD operations
The possible operations on the tables are:
* Browse a List of Games (GET)
* Add a new Game (POST)
* Book or unbook an existing Game (PUT)
* Delete an existing Game (DELETE)

Every GET/POST/PUT/DELETE request is mapped using the Java annotation **@Mapping.**

## Managing Concurrency

### Problem

A game can have at most 10 players booked, so we need to provide a system to manage consistently the situation in which a player tries to book a game that was available at search time, but full at booking time. 

### Solutions adopted

The application has a number of reading operations bigger than the writing ones. For this reason, we need an approach that maintains the status (i.e. version) of a given table's row concerning the last time it has been modified.

**Optimistic Locking** is the mechanism that helps us to manage concurrency.
```
//Game.java
 @Version
    private Long version;

```
 Through the @Version annotation, coded into the Game entity, every time a game is modified, the version field is updated. During each write operation, the field is checked and compared to the last version the writer saw. If the version is different, an exception is raised, and an error message is forwarded to the webserver in response to its request.


