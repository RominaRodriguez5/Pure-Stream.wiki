## System Requirements

To ensure proper operation of PureStream, the following system requirements must be met. The application is designed to be lightweight and compatible with most systems.

### Operating System

PureStream is a cross-platform desktop application and can run on:

- Windows 10 or newer  
- Linux  
  - Ubuntu  
  - Debian-based distributions  
- macOS (with Java properly installed)

### Java Environment

- Java Development Kit (**JDK**) 17 or newer  
- Java must be properly installed and available in the system `PATH`

To verify installation:

````bash
java -version
````
## Required External Tools

To ensure proper operation of PureStream, the following tools and requirements must be available on your system.

---

### yt-dlp

Used for downloading video and audio content.

- Must be installed on your system  
- Must be accessible from the system `PATH`  

**Check installation:**

```bash
yt-dlp --version
````
### FFmpeg

Used for audio and video conversion and post-processing.

Required for:

- MP3 extraction  
- MP4 conversion  

**Check installation:**

```bash
ffmpeg -version
````
### Disk Space

- Minimum **200MB** of free disk space for the application  
- Additional free space required to download videos and audio files  

---

### Internet Connection

Required for:

- User authentication  
- Downloading media content  

---

### Dependencies

- `.jar` file from **MediaPollingClientComponent**

