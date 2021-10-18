# Introduction

The SQL Server is a RESTful system that manages the incoming REST requests from the web server, forwarding them to the **SQL Database**. The module is implemented using JPA and Hybernate. 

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
This relation is managed by JPA that create the join table "match_booking".


<img src="https://github.com/seraogianluca/football-reserevations/blob/main/docs/sql_server/jointable.PNG" width="200" alt="Join Table">

### CRUD operations
The possible operations on these tables are:
* Browse a List of Games (GET)
* Add a new Game (POST)
* Book or unbook an existing Game (PUT)
* Delete an existing Game (DELETE)

Every request (GET, POST, DELETE, PUT) is mapped using the Java annotation **@mapping.**

Consistency con Version


