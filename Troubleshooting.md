# Troubleshooting Guide

Encountering an issue? Here are some common problems and their solutions.

### Problem: Docker command `docker run ...` fails.

*   **Solution 1:** Ensure Docker Desktop is running on your machine.
*   **Solution 2:** Double-check that you are in the root directory of the project (`shortmaker-project/`) when you run the command.
*   **Solution 3:** Make sure you have successfully built the image first with `docker build -t shortmaker-app .`.

### Problem: The dropdown menus on the web page are empty.

*   **Solution 1:** Verify that your image and audio files are placed **directly** inside the `/data` folder, not in a sub-folder.
*   **Solution 2:** Check for file permissions. Ensure that the files can be read by the system.
*   **Solution 3:** Make sure the file extensions are supported (e.g., `.png`, `.jpg`, `.mp3`, `.wav`).

### Problem: Video creation fails or the loading spinner runs forever.

*   **Solution 1 (High CPU/Memory Usage):** Video processing is very resource-intensive. Your machine may be struggling. Try generating a smaller number of clips (e.g., 1) with a shorter duration (e.g., 5 seconds) to see if it works.
*   **Solution 2 (Check Logs):** You can view the output from the application by checking the Docker container's logs. First, find your container ID with `docker ps`, then run `docker logs <container_id>`. This will often show a specific error message from Python or MoviePy.

### Problem: I get a `Permission Denied` error in the Docker logs.

*   This can happen on some Linux systems. It means the Docker container doesn't have permission to write to your local `/output` directory. You may need to adjust the folder permissions on your host machine with a command like `chmod 777 output`. Use this with caution.
