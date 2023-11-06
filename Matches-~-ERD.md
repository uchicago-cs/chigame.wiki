# Entities

## Player

Attributes: 
- player_id (integer) PRIMARY KEY
- user (integer) FOREIGN KEY
- match (integer) FOREIGN KEY
- role (string) 
- team (string)

## Match

Attributes:
- match_id (integer) PRIMARY KEY
- game (integer) FOREIGN KEY
- lobby (integer) FOREIGN KEY
- date_played (date)  

# Relationships

- Player and Match 
	- Players (N) \*\*play\*\* Matches (M)