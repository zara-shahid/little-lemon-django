# Little Lemon – Interactive Restaurant Website

## Project Overview
**Little Lemon** is a Django-based web application for a Mediterranean restaurant. It allows users to view the menu, explore details of each menu item, and make reservations. This project demonstrates Django’s Model-View-Template (MVT) architecture, form handling, URL routing, and static file management for a responsive and user-friendly website.

---

## Features

- **Dynamic Menu Page**  
  View all menu items with names, prices, and links to detailed pages.

- **Menu Item Detail Page**  
  Displays the item name, full description, price, and image for each menu item.

- **Reservation System**  
  Users can submit bookings with details such as number of guests, date/time, and special requests. Data is saved in the database.

- **Reusable Components**  
  Base templates include header and footer for consistent layout across pages.

- **Responsive Design**  
  Layout adapts for both desktop and mobile users.

---

## Technologies Used

- **Backend:** Django, Python  
- **Frontend:** HTML, CSS, Django Templates  
- **Database:** SQLite (built-in Django database)  
- **Other:** Static files for images, favicon, and CSS  

---

## Setup Instructions

1. **Clone the repository**

```bash
git clone https://github.com/zara-shahid/little-lemon-django.git
cd little-lemon
Create a virtual environment


python -m venv env
source env/bin/activate   # Linux/Mac
env\Scripts\activate      # Windows
Install dependencies


pip install -r requirements.txt
Run migrations


python manage.py makemigrations
python manage.py migrate
Create a superuser


python manage.py createsuperuser
Run the development server


python manage.py runserver
Access the website

Frontend: http://127.0.0.1:8000/

Admin panel: http://127.0.0.1:8000/admin/

