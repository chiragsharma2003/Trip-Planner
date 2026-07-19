# Trip Planner

A comprehensive, full-stack Django web application designed to help users discover, plan, and organize their travel itineraries. Users can browse various types of travel spots, explore detailed views with galleries, create customized trips, and manage their travel plans effectively.

## 🚀 Features

*   **Spot Discovery:** Browse through a variety of curated travel spots categorized by type, including Shelters, Shopping areas, Waterfalls, Lakes, Treks, and Temples.
*   **Detailed Spot Information:** View in-depth details about each spot, including a dedicated image gallery, description, location (city/state), and direct map URLs.
*   **Trip Management:** Create customized trips, add your favorite spots to your trip itineraries, and manage them all from a centralized "My Trip List".
*   **User Authentication:** Complete user registration, login, and logout functionalities to ensure that users' trip data is securely saved to their profiles.
*   **Search Functionality:** Easily search for specific spots to quickly find your desired destinations.
*   **Modern Aesthetics:** Features a beautiful, responsive UI with a natural, earthy aesthetic incorporating soothing green gradients and soft cream accents for a premium user experience.

## 🛠️ Technology Stack

*   **Backend:** Python, Django 4.2
*   **Database:** SQLite3 (Default, easily swappable for PostgreSQL/MySQL in production)
*   **Frontend:** HTML5, CSS3, JavaScript, Bootstrap (customized with a soothing green/earthy aesthetic)
*   **Media Management:** Pillow for image handling and gallery uploads

## 📂 Project Structure

*   `manage.py`: Django's command-line utility for administrative tasks.
*   `tripplanner/`: The main Django project configuration directory containing `settings.py` and root `urls.py`.
*   `city_spot/`: The core application handling spots, trips, galleries, and user profiles.
    *   `models.py`: Defines the database schema (`Gallery`, `Spot`, `Trip`, `Profile`).
    *   `urls.py`: Defines the routing for the application (Home, Spot details, Trip management, Authentication).
    *   `views.py`: Contains the logic for rendering templates and handling user requests.
    *   `templates/`: Contains all the HTML templates (e.g., `base.html`).
*   `static/`: Contains static assets like custom CSS stylesheets (e.g., `templatemo-topic-listing.css`), fonts, and JS.
*   `media/`: Directory where user-uploaded files and spot images are stored.
*   `requirements.txt`: List of Python dependencies required to run the project.

## 💻 How to Run Locally

1.  **Clone the Repository** (or navigate to the project folder):
    ```bash
    cd "Trip Planner"
    ```

2.  **Create a Virtual Environment** (Highly Recommended):
    ```bash
    python -m venv .venv
    # On Windows:
    .venv\Scripts\activate
    # On macOS/Linux:
    source .venv/bin/activate
    ```

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run Database Migrations:**
    ```bash
    python manage.py makemigrations
    python manage.py migrate
    ```

5.  **Create a Superuser (Optional, for admin panel access):**
    ```bash
    python manage.py createsuperuser
    ```

6.  **Start the Development Server:**
    ```bash
    python manage.py runserver
    ```

7.  **Access the Application:**
    Open your web browser and navigate to `http://127.0.0.1:8000/`.

## 👤 Author

Developed and maintained by **Chirag Sharma**. 


## 📄 License

Copyright © 2025 Chirag Sharma. All rights reserved.
