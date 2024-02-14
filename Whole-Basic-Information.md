# Welcome to the Automated Centralized Form Submission Wiki!

This project serves as a Proof of Concept for Automated Form Submission 🤖. By integrating Vue.js and Python technologies such as Flask and Selenium, alongside seamless submission log storage in Supabase, we've achieved efficient automation 💻.

## Frontend - Vue.js:

### Data Collection Form:
The Data Collection Form allows users to input their information. Upon submission, the form data is sent to a server-side endpoint built with Python Flask, using Axios. Additionally, the submitted data is stored in a Supabase Database named 'data-logs' for logging purposes. Users receive feedback via alerts and console logs regarding any errors encountered during the submission process.

### Form Submissions:
The Form Submissions component retrieves data from the 'data-logs' table in the Supabase Database upon mounting. It then displays this data in a table format, providing users with an easy-to-read overview of all submitted forms. This component offers a straightforward and effective method for retrieving and presenting data from the Supabase database for each submission made by users in a Vue.js application.

### TestForm01:
The TestForm01 component serves as a testing ground for automated form submission. It leverages Python Selenium to automatically fill and submit a form when users submit data through the Data Collection Form. The data sent from the Vue Frontend App to the Python backend is then used to automatically populate and submit the form in the TestForm01 component.

## Backend - Python, Flask, Selenium:

### execute_form_data.py:
This Python script sets up a Flask server that listens for POST requests on the '/execute' endpoint. Upon receiving a POST request, it extracts the JSON payload and passes it to the process_data function imported from the script_to_run module. The process_data function handles the processing of the received data, which may include filling out automated forms or performing other tasks.

### script_to_run.py:
The script_to_run.py file contains the process_data function, which utilizes Selenium to automatically fill out a form with the provided input data and submit it.

### POSTMAN - CURL:
A CURL command is provided for Automated Form Filling Execution using Python, Flask, and Selenium. Users can use this command to send a payload, triggering the automatic opening and submission of the test form. The resulting logs are displayed in a table format.
`
curl --location 'http://127.0.0.1:5000/execute' \
--header 'Content-Type: application/json' \
--data '{
    "firstName": "awais",
    "lastName": "hola",
    "street": "sample street",
    "housenr": "A-45",
    "zipcode": "78998",
    "city": "Hamburg"
}'
`

### Database - SUPABASE:
A Supabase Database named 'data-logs' is utilized for storing form submission data. This database serves as a central repository for all form submission logs, providing a reliable and accessible storage solution for the project.