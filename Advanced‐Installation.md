# Advanced Installation (Manual Setup)

While using **Docker is the recommended method** for running ShortMaker, you may want to run the application directly on your machine for development or debugging. This guide walks you through the manual setup process.

### Prerequisites

1.  **Python 3.8+**: Ensure you have Python installed. You can check with `python --version`.
2.  **pip**: Python's package installer, which usually comes with Python.
3.  **FFmpeg**: This is a critical dependency for `moviepy`. It must be installed and accessible in your system's PATH.
    *   [How to install FFmpeg on Windows, Mac, or Linux](https://ffmpeg.org/download.html)

### Setup Instructions

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/abhrapal/shortmaker.git
    cd shortmaker
    ```

2.  **Create `requirements.txt`**
    Create a new file named `requirements.txt` in the root of the project and add the following lines. This file lists the Python packages needed.
    ```
    Flask==2.3.2
    moviepy==1.0.3
    ```

3.  **Create and Activate a Virtual Environment**
    It is a best practice to use a virtual environment to keep project dependencies isolated.
    ```bash
    # Create the environment
    python -m venv venv

    # Activate on macOS/Linux
    source venv/bin/activate

    # Activate on Windows
    .\venv\Scripts\activate
    ```

4.  **Install Dependencies**
    With your virtual environment active, install the required packages using pip.
    ```bash
    pip install -r requirements.txt
    ```

5.  **Run the Application**
    You can now start the Flask development server.
    ```bash
    python app.py
    ```
    The application will be running and accessible at `http://localhost:5000`.

Remember to place your media files in the `/data` directory as usual. Generated videos will appear in `/output`.
