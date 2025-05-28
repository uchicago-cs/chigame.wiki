# CMSC 22000 Final report

**Quarter**: Spring 2025

**Feature**: Live Chat

## Design and Implementation

We built the live chat feature using Django `channels`, opting for WebSockets instead of server polling (utilized in the existing chat features present in the Chigame app) to make messaging truly live. To make this happen, we added the `channels` and `daphne` libraries.

This feature stands out from the rest of the Chigame app, so we've put together dedicated external documentation for the finer details. The info present in this final report gives more of a high-level overview, we recommend checking out the existing documentation if any further clarification is needed.

### Features

Since LiveChat was a new feature, we kept things relatively simple and didn’t manage to polish every detail, but here’s what we did add:

- Core live chat functionality—joining a channel, seeing messages, sending messages, etc.
- Dedicated pages for individual live chats and an overview of all chats.
- Message search to quickly find past conversations.
- Replying & quoting similar to how other platforms handle message referencing.
- Message deletion so users can remove their own messages.
- Togglable profanity filtering for cleaner conversations.
- Context menu (right-click on a message) for some of the options described above.

Each of these ties into models, `consumers.py`, their own files, or dedicated views, all of which are covered in more depth throughout the rest of this report.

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

Each LiveChat handles multiple messages, and users can belong to multiple chats. We designed this to make adding and removing users seamless, ensuring that LiveChats remain dynamic, naturally supporting group chats from the start.

One feature we haven't implemented yet is group chat creation, though our existing models are built to support it.

Aside from that, everything else follows standard functionality. You might notice the `reply_to` field, making the model 'self-referential', allowing for single-message replies. This is part of our message replying feature, similar to "quoting" a message on other platforms (like how GitHub comments let you quote someone by adding `>` before their message before yours).

While this approach works, it's not necessarily the best or worst. In the future, we could improve it by introducing threads, likely requiring a model update—perhaps adding a `LiveChatThread` as a separate model.

The rest of the (not crucial) models we added were as follows:

`LiveChatMessageReaction`
- `id` (Autoincrementing Primary Key)
- `user` (Foreign Key to User)
- `message` (Foreign Key to LiveChatMessage)
- `content` (validated Char, max=10)

`LiveChatPollOption`
- `id` (Autoincrementing Primary Key)
- `content` (String)

`LiveChatPoll`
- `id` (Autoincrementing Primary Key)
- `live_chat` (Foreign Key to LiveChat)
- `question` (String)
- `options` (ManyToManyField to LiveChatPollOption)
- `created_at` (DateTimeField)
- `updated_at` (DateTimeField)

`LiveChatPollVote`
- `id` (Autoincrementing Primary Key)
- `poll` (Foreign Key to LiveChatPoll)
- `option` (Foreign Key to LiveChatPollOption)
- `user` (Foreign Key to User)

The models for these features are pretty straightforward, but just to clarify—we implemented models for **message reactions** and **polls**. While we got message reactions up and running, the polls feature didn’t quite make it to completion.  

That said, all the models are in place, so with some API routes and frontend work, this could be resolved fairly quickly. It’s definitely an interesting feature to explore! However, it’s worth noting that polls aren’t strictly a chat feature—they could eventually be moved to the **`user` app** of Chigame.  

For the latest details on models, check out [Live Chat - Chat App Tables](https://github.com/uchicago-cs/chigame/wiki/Live-Chat-~-Chat-App-Tables). If you have any questions about model relationships, refer to the [ERD](https://github.com/uchicago-cs/chigame/wiki/Live-Chat-~-Chat-App-ERD). Hopefully, future teams working on Chigame will keep these pages updated!  

## Next Steps

<Write the Next Steps section here>