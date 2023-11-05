![chigame-forum-ERD-v1 1](https://github.com/uchicago-cs/chigame/assets/59244307/19ffeb48-79a4-447a-b88f-30cdff6bec3b)
Forums Entity Relationship Diagram (ERD) v1.1

# Entities

## User

Attributes:
- user name (string)
- first name (string)
- last name (string)
- email (string)

## Thread

Attributes:
- title (string)
- timestamp (datetime)

## Post

Attributes:
- text (string)
- timestamp (datetime)

## Subforum

Attributes:
- title (string)
- category (string)

# Relationships

- User and Thread
  - A user (1) **makes** many threads (N)

- User and Post
  - A user (1) **makes** many posts (N)
  - Many users (N) **like** many posts (M)

- Thread and Post
  - Many posts (N) are made **in** a thread (1)

- Thread and Community
  - A community (1) **has** many threads (N)