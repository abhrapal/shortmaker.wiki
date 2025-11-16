# Technical Architecture

This document provides a high-level overview of the technologies and design patterns used in the ShortMaker project.

### Core Technologies

| Technology  | Role                                                                    |
| ----------- | ----------------------------------------------------------------------- |
| **Python**    | The primary programming language for the backend logic.                 |
| **Flask**     | A lightweight web framework used to serve the UI and handle API requests. |
| **MoviePy**   | A Python library used for all video editing and processing tasks.       |
| **Docker**    | Used to containerize the application and its dependencies for easy setup. |
| **HTML/JS**   | The frontend is a simple, single-page application with no frameworks.   |

### Application Flow

The application follows a simple client-server model:

1.  **Startup:** The `Dockerfile` builds an image with all necessary dependencies. When the container runs, it executes `python app.py`, starting the Flask web server.

2.  **Page Load (`/`):** When a user navigates to the root URL, the Flask backend serves the `index.html` file.

3.  **Fetching Files (`/files`):** As soon as the page loads, the frontend JavaScript makes a GET request to the `/files` endpoint. The Flask backend scans the `/data` directory (which is mounted from the user's local machine) and returns a JSON object containing lists of available image and audio files. The JavaScript then uses this data to populate the dropdown menus.

4.  **Creating Videos (`/create`):**
    *   When the user clicks "Create Videos", the frontend sends a POST request to the `/create` endpoint with all the form data (filenames, counts, durations) in a JSON payload.
    *   The Flask backend receives this request and begins the core logic loop.
    *   For each clip to be created, it calculates the start and end times for the audio segment.
    *   It uses **MoviePy** to create an `ImageClip`, load the source `AudioFileClip`, extract the necessary `subclip`, and combine them.
    *   The final composite clip is written to a file in the `/output` directory.
    *   Once all clips are generated, it returns a success message to the frontend.
