## Introduction

The SQL Server is a RESTful system that manages the incoming requests from the webserver. It interacts with the **SQL Database** using [Spring Data JPA](https://spring.io/projects/spring-data-jpa) and [Hibernate](https://hibernate.org). As the webserver, the module is developed using Spring boot. 

## Tables 
The entities are:
* Player (**player_id**, password, username).
* Game (**game_id**, pitch_name, player_manager, time, version).
* Notice (**noticeId**, player, noticeMessage).
* Message (private String username, private String message, private String timestamp).

  

Player and Game entities are mapped with a bidirectional **Many To Many** relation.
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

## Managing Concurrency

### Operations
The possible operations on the tables are:
* Browse a list of games (GET);
* Add a new game (POST);
* Book or unbook an existing game (PUT);
* Delete an existing game (DELETE).

HTTP requests are mapped in a **@RestController**.

### Problems
A game can have at most 10 players booked, so we need to provide a system to manage consistently the situation in which a player tries to book a game that was available at search time, but could be: 
* full at booking time (**avoid overbooking**); 
* deleted by the player manager;
* modified by another user that is booking the same game at the same time.

### Solutions
The application has more reading operations than the writing ones. For this reason, we need an approach that let users perform reading operations (non-blocking) and consistently allows writing operations. To this aim, we used the **optimistic concurrency control**. In the data, a version field is added. When trying to modify them, the system checks if the version is the most recent one, which means no change took place in the meantime. The change is only applied if no conflict is detected.

```
//Game.java
 @Version
    private Long version;

```

JPA fully manages the mechanism. Every time a game is modified, the version field is updated. In case of conflicts, JPA  raises an `ObjectOptimisticLockingFailureException`, then we return an error message to the webserver in response to the request.








