# Entities

## LiveChat

Attributes:
- channel (string)

## LiveChatMessages

Attributes:
- sent_at (datetime)
- message_content (string)

## LiveChatUser

Attributes
- None

## LiveChatMessageReaction

Attributes
- content (char)

# Relationships

- LiveChatUsers (N) can join many LiveChats (N)
- LiveChatMessage (1) is in a LiveChat (1)
- LiveChatMessage (1) is sent by LiveChatUser (1)
- LiveChatUsers (N) can react to LiveChatMessages (N) with a LiveChatMessageReaction (1)