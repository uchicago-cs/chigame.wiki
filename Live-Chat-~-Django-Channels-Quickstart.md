_This guide introduces how to use **Django Channels** to implement real-time live chat using WebSockets. It includes a high-level overview of Django Channels, how WebSockets work, and practical setup instructions for building or maintaining live chat functionality._

### What is Django Channels?
Django Channels extends the built-in Django abilities to handle not only HTTP but also protocols that require long-running connections, such as WebSockets, chatbots, IoT, and more. This makes it suitable for building real-time features like chat, notifications, or collaborative tools.

Unlike traditional Django (which uses WSGI and synchronous HTTP requests), Django Channels enables **long-lived, bidirectional connections** between client and server using **ASGI** (Asynchronous Server Gateway Interface).

For live chat, this means:
* Messages can be sent and received instantly, without polling
* Multiple users can connect to the same room and see messages update in real time
* The backend can manage group-based broadcasting and user-specific events easily

### What are WebSockets?
WebSockets are a communication protocol that provides full-duplex (two-way) communication over a single TCP connection.

In contrast to HTTP polling (which repeatedly asks the server for updates), WebSockets keep a connection open, so the server can push updates to the client as they happen. This is good for chat apps, where users expect messages to appear without delay.

### Channel Packages
* [Channels](https://github.com/django/channels/), the Django integration layer
* [Daphne](https://github.com/django/daphne/), the HTTP and Websocket termination server
* [asgiref](https://github.com/django/asgiref/), the base ASGI library
* [channels_redis](https://github.com/django/channels_redis/), the Redis channel layer backend (optional)

### Django Channels Setup
**1. Installed Required Packages**
* Installed `daphne` for ASGI support: `pip install daphne`
* Added `daphne` to `requirements/base.txt`

**2. Created a New App for Chat**
* Created a Django app named `chat`
* Registered it in `INSTALLED_APPS` in `settings.py`

**3. Enabled ASGI Support**
* Added `asgi.py` to the project root (alongside `settings.py`)
* Updated `asgi.py` to route WebSocket requests via `ProtocolTypeRouter` and `AuthMiddlewareStack`

**4. Created Routing and Consumer**
* Added `chat/routing.py` for URL patterns
* Created a `ChatConsumer` class in `chat/consumers.py`

### More Resources
* Official Django Channels Docs: [link](https://channels.readthedocs.io/en/latest/)
* TestDriven.io: Django Channels Guide: [link](https://testdriven.io/blog/django-channels/#private-messaging)
* GeeksforGeeks: Django Channels—Introduction and Basic Setup: [link](https://www.geeksforgeeks.org/django-channels-introduction-and-basic-setup/)