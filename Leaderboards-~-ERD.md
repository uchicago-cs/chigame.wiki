# Entity-Relationship Diagram for Leaderboards

## Entity-Relationship Diagram (Visual Diagram)
Note: This visual diagram was created in a [Google Drawing](https://docs.google.com/drawings/d/1YbF1L-9oKuP4pAime-949Atyg_joY-kbfg9YHhawxvE/edit?usp=sharing).

Note: This is the ERD as of 4-27-25 : 1:13 PM

<img width="898" alt="Screen Shot 2025-04-27 at 1 01 59 PM" src="https://github.com/user-attachments/assets/fb91c4dc-b3f0-42db-a323-b8bbdaf74334" />

## Entity-Relationship Diagram (Written)

Note: For the entities that are already existing, I am just writing down the new relationships that they will have with the new entities. I am not going to describe the already existing entities again.

### Leaderboard
* Attributes
* * ID - PK
* * Name - String
* * Description - String
* Relationships
* * Leaderboard to Game (N:1) - ForeignKey for Game
* * Leaderboard to Leaderboard_Entry (1:N)

### Leaderboard_Entry
* Attributes
* * ID - PK
* * Rank - Integer
* Relationships
* * Leaderboard_Entry to User (N:1) - ForeignKey for User
* * Leaderboard_Entry to Leaderboard (N:1) - ForeignKey for Leaderboard
* * Leaderboard_Entry to Metric_Score (1:N)

### Metric
* Attributes
* * ID - PK
* * Name - String
* * Unit - String
* * Description - String
* Relationships
* * Metric to Game (N:1) - ForeignKey for Game
* * Metric to Metric_Score (1:N)

### Metric_Score
* Attributes
* * ID - PK
* * Score - Integer
* Relationships
* * Metric_Score to Leaderboard_Entry (N:1) - ForeignKey for Leaderboard_Entry
* * Metric_Score to User (N:1) - ForeignKey for User
* * Metric_Score to Metric (N:1) - ForeignKey for Metric
* * Metric_Score to Match (N:1) - ForeignKey for Match

### Region
* Attributes
* * ID - PK
* * Continent - String
* * Country - String
* * Region - String
* Relationships
* * Region to User (1:N)

### Game (Existing Entity)
* Relationships
* * Game to Leaderboard (1:N)
* * Game to Metric (1:N)

### User (Existing Entity)
* Relationships
* * User to Leaderboard_Entry (1:N)
* * User to Metric_Score (1:N)
* * User to Region (N:1) - ForeignKey for Region

### Match (Existing Entity)
* Relationships
* * Match to Metric_Score (1:N)
