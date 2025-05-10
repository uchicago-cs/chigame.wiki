This page provides an example and walkthrough for testing the live chat features of Chigame. Since these features are newly introduced and involve creating various tables and relationships, we felt that a detailed guide would be beneficial.

# Walkthrough 📖

1. Create a Superuser

`python manage.py createsuperuser`

We will use this account to access the `/admin` routes.

2. Run chigame

`python manage.py runserver`

3. Navigate to `/admin` and login with the new Superuser you created