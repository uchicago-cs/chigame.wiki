This page provides an example and walkthrough for testing the live chat features of Chigame. Since these features are newly introduced and involve creating various tables and relationships, we felt that a detailed guide would be beneficial.

# Walkthrough 📖

1. Create a Superuser

`python manage.py createsuperuser`

We will use this account to access the `/admin` routes.

2. Run chigame

`python manage.py runserver`

3. Navigate to `/admin` and login with the new Superuser you created

![image](https://github.com/user-attachments/assets/36b4485b-d88d-4ca3-87f6-f5c9f0ef35ab)

4. Create a new user

![image](https://github.com/user-attachments/assets/c1b55141-e156-4c0e-b1be-35def19f8fa7)

![image](https://github.com/user-attachments/assets/7ee250ed-bf06-4bad-a62d-f4c8c05f6963)

Once the message below is seen we are good to go:

![image](https://github.com/user-attachments/assets/6d1d7ec2-64e1-4a39-be36-84a7f35b6827)

Also add a username so we can find the user later:

![image](https://github.com/user-attachments/assets/fe5e4dcf-4978-44e0-9eb3-c1028b3b85ff)

5. Verify/confirm that user's email (without truly doing so)

Click on "Add" and make sure to tick "Verified" when creating this record:

![image](https://github.com/user-attachments/assets/b62adbba-1224-4ef7-ace8-fd762a9a657e)

![image](https://github.com/user-attachments/assets/e3efc699-6211-4da7-9dd4-2beba0f17be0)

The email we use must be the same as the email used for our user.

We must also select the user:

![image](https://github.com/user-attachments/assets/393d0099-253b-46c6-ba15-703993cf7c87)

![image](https://github.com/user-attachments/assets/cf71c599-9e89-4bc3-9344-26ef7aef0d63)

![image](https://github.com/user-attachments/assets/3f21955e-25e4-4ee7-95ba-4690b349ee99)

6. Create a chat and add the user to that chat

First, add the chat:

![image](https://github.com/user-attachments/assets/d36067fe-783f-4851-878c-c89b8336dc6f)

![image](https://github.com/user-attachments/assets/188fba44-ab8f-434a-a5df-183463793a8b)

Now, get the ID of that chat:

![image](https://github.com/user-attachments/assets/4400dbd0-5ac8-432f-8d86-974c384184c4)

![image](https://github.com/user-attachments/assets/b1a97bc3-af81-4c0c-8a18-3bbeca007c8a)

The URL should be something like this: `http://localhost:8000/admin/chat/livechat/2/change/`

The number in the URL is our chat ID, keep note of this, as later we will be using it.

Then, add the user we created to the chat:

![image](https://github.com/user-attachments/assets/df928a13-ea1a-4518-a79e-d9301e147bbc)

![image](https://github.com/user-attachments/assets/87680663-31f3-452e-85e1-cdda65e26f7c)

7. Finally, navigate to `chat/{ID}` (replacing {ID} with the ID we took note of earlier, in our case: `2`)

![image](https://github.com/user-attachments/assets/3329f619-40c2-43e0-96da-29c037f65358)

8. Send a message to test that it works

![image](https://github.com/user-attachments/assets/293f42cd-cb23-4728-856d-8e2684588899)









