# CMSC 22000 Final report

**Quarter**: Spring 2025

**Feature**: Live Chat

## Design and Implementation

We built the live chat feature using Django `channels`, opting for WebSockets instead of server polling (utilized in the existing chat features present in the Chigame app) to make messaging truly live. To make this happen, we added the `channels` and `daphne` libraries.

This feature stands out from the rest of the Chigame app, so we've put together dedicated external documentation for the finer details. The info present in this final report gives more of a high-level overview, we recommend checking out the existing documentation if any further clarification is needed.

### Models

The basic live chat feature and functionality relies on the following models:

`LiveChat`
- `id` (Autoincrementing Primary Key)
- `name` (String)
- `users` (ManyToManyField to User)

`LiveChatMessage`
- `id` (Autoincrementing Primary Key)
- `live_chat` (Foreign Key to LiveChat)
- `user` (Foreign Key to User)
- `sent_at` (DateTimeField)
- `content` (String)
- `reply_to` (Foreign Key to Self)

`LiveChatUser`
- `id` (Autoincrementing Primary Key)
- `user` (Foreign Key to User)
- `live_chat` (Foreign Key to LiveChat)

Each LiveChat has many messaages, and many users can belong to many live chats. We implement this to create a robust way of being able to add users and remove them from a live chat, also meaning that the size of a live chat is dynamic (supporting group chats out of the box). A feature we did not yet add was group chat creation, although, our models will support this.

Other than that, the rest of this is standard, though you may notice `reply_to` - this model is self-referential - allowing single replies to be made. This is part of the message repliyng feature we implemented, akin to 'quoting' a message on other platforms (something that you can achieve on Github in github comments by adding the `>` char and writing the user's message after). This is not necessarily ideal or bad, so in the future this could certainly improved by adding threads. We believe the model would need to be changed for this, perhaps into having `LiveChatThread` as a seperate model.

The rest of the models we added were these:

`LiveChatMessageReaction`
id (Autoincrementing Primary Key)
user (Foreign Key to User)
message (Foreign Key to LiveChatMessage)
content (validated Char, max=10)

`LiveChatPollOption`
id (Autoincrementing Primary Key)
content (String)

`LiveChatPoll`
id (Autoincrementing Primary Key)
live_chat (Foreign Key to LiveChat)
question (String)
options (ManyToManyField to LiveChatPollOption)
created_at (DateTimeField)
updated_at (DateTimeField)

`LiveChatPollVote`
id (Autoincrementing Primary Key)
poll (Foreign Key to LiveChatPoll)
option (Foreign Key to LiveChatPollOption)
user (Foreign Key to User)



## Next Steps

<Write the Next Steps section here>