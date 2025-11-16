# Detailed Usage Guide

This guide provides a detailed look at the web interface and offers tips for preparing your media files for the best results.

### Preparing Your Input Files

The application reads from the `/data` directory. For the best experience, follow these guidelines:

*   **Images:**
    *   **Formats:** Standard formats like `.png`, `.jpg`, and `.jpeg` are fully supported.
    *   **Resolution:** A higher resolution image (e.g., 1080x1920 for vertical video) will result in better quality output videos.
*   **Audio:**
    *   **Formats:** `.mp3` and `.wav` are the most common and reliable formats to use.
    *   **Quality:** Higher bitrate audio will produce better-sounding videos.

### Web Interface Explained

The web interface is designed for simplicity. Here is a breakdown of each configuration option:

| Setting           | Description                                                                                                                                                                 | Example                                                                                              |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Image File**    | A dropdown menu to select the background image for all generated clips. The list is populated from the files in your `/data` folder.                                         | `background.png`                                                                                     |
| **Audio File**    | A dropdown menu to select the source audio. The application will slice this audio file into smaller segments.                                                               | `podcast_episode.mp3`                                                                                |
| **Number of Clips** | The total number of video clips you want to generate. This must be a positive integer.                                                                                        | `10`                                                                                                 |
| **Clip Duration**   | The length of each individual video clip, in seconds.                                                                                                                       | `60`                                                                                                 |
| **Start Offset**    | The point in the source audio (in seconds) where the first clip should begin. This is useful for skipping intros or unwanted sections at the beginning of your audio file. | `120` (starts creating clips from the 2-minute mark of the audio) |

### Understanding the Output

*   All generated videos are saved in the `/output` directory.
*   The files are named sequentially using the pattern: `clip_0.mp4`, `clip_1.mp4`, `clip_2.mp4`, and so on.
*   The processing time depends heavily on your computer's CPU, the number of clips, and their duration. Be patient, especially with large jobs.
