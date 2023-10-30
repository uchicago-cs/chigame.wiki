<img width="1106" alt="chigame-forum-ERD-v1" src="https://github.com/uchicago-cs/chigame/assets/59244307/0cc155de-2af8-4693-ae4d-cf436743f844">
Forums Entity Relationship Diagram (ERD) v1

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

## Comment

Attributes:
- text (string)
- timestamp (datetime)

## Community

Attributes:
- title (string)
- category (string)

# Relationships

- User and Thread
  - A user (1) **makes** many threads (N)

- User and Comment
  - A user (1) **makes** many comments (N)
  - Many users (N) **like** many threads (M)

- Thread and Comment
  - Many comments (N) are made **in** a thread (1)

- Thread and Community
  - A community (1) **has** many threads (N)