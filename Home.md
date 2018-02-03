## Welcome to the Discussion-Forum wiki!

This is a simple discussion forum built with Django 2.0, mainly for educational purposes.

### Watch the demo on youtube: [link](https://youtu.be/w75sF3tcfXs)

### How to test run the project:

1. Clone the project 
2. Go to the project root directory and run `pip install -r requirements.txt` to install all the required packages
3. Go to the `src` folder and run the `python manage.py migrate` to create the database
4. Now run `python manage.py createsuperuser` and fill in the forms to create an admin account
5. Now run `python manage.py runserver` to start the development server
6. visit `localhost:8000/forum` to see the web app running.
7. You can visit `localhost:8000/admin` and login with the admin account you created earlier. (Boards can only be created from here)