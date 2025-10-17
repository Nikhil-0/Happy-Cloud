# Errorgons - Happy Cloud Project

A web application built with Google App Engine that helps users track and improve their happiness through daily reflections and positive messages.

## Features

- User authentication using Google accounts
- Daily inspirational messages and goals
- Personal reflection input system
- User survey and data collection
- Interactive web interface
- Region and age-based user categorization

## Prerequisites

To run this project, you'll need:

1. Python 2.7 (as this uses Google App Engine's Python 2.7 runtime)
2. Google Cloud SDK (including App Engine components)
3. A Google Cloud Platform account
4. Web browser

## Setup Instructions

1. Install the Google Cloud SDK:
   - Download and install from: https://cloud.google.com/sdk/docs/install

2. Install Python 2.7:
   - Download from Python's official website
   - Ensure it's added to your system PATH

3. Install App Engine components:
   ```powershell
   gcloud components install app-engine-python
   gcloud components update
   ```

4. Clone or download this repository to your local machine

5. Navigate to the project directory:
   ```powershell
   cd path/to/Errorgons-master
   ```

6. Run the application locally:
   ```powershell
   dev_appserver.py app.yaml
   ```

7. Open your web browser and visit:
   ```
   http://localhost:8080
   ```

## Project Structure

- `main.py` - Main application logic and handlers
- `HappyCloud.py` - Data models and cloud storage functionality
- `app.yaml` - App Engine configuration file
- `templates/` - HTML templates for the web interface
  - `Interface.html` - Main interface template
  - `input_page.html` - User input page
  - `survey.html` - User survey form
  - And more...
- `style/` - CSS stylesheets for the application
- `images/` - Image assets used in the interface

## Features Description

1. **User Authentication**
   - Secure login using Google accounts
   - User session management

2. **Daily Messages**
   - Random inspirational messages
   - Daily goals and reflections
   - Positive reframing suggestions

3. **Personal Input**
   - User reflection logging
   - Mood tracking
   - Progress visualization

4. **User Survey**
   - Age group classification
   - Regional information collection
   - Personalization options

## License

This project is open source and available for educational and personal use.