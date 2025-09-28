# Simple YouTube Bulk Downloader

**A simple CLI downloader for YouTube videos and audio. Supports single and bulk downloads.**

---

## Features

- Download **single videos** or multiple videos via a text file.
- Choose between **MP3 (Audio)** or **MP4 (Video + Audio, best quality)**.
- Progress bar displayed during downloads.
- Simple, **clear CLI menu**.

---

## Requirements

- [.NET 6 or newer](https://dotnet.microsoft.com/download) (required to run the app)  
- Internet connection for downloading YouTube videos

---

## Installation

1. Download the latest **release** from the GitHub Releases page.  
2. Extract the `.zip` if necessary.  
3. The folder contains `SimpleYoutubeBulkDownloader.exe` – no build required.  

---

## Usage

Run the program by double-clicking `SimpleYoutubeBulkDownloader.exe` or via command line.  

You will see the main menu:

```
========================================
  Simple YouTube Bulk Downloader
              by unkn0wn1337
========================================
```

### Select destination folder:

Enter the path or press Enter to use the default folder `downloads`.

### Choose download option:

1: Single URL/ID  
2: Multiple URLs/IDs from a file

### Enter URL or file:

- **Single URL:** Enter the link or video ID.  
- **File:** Provide a text file with one URL/ID per line.

### Select format:

1: MP3 (Audio)  
2: MP4 (Video + Audio)

### Start download:

The progress will be displayed in the console.  
When finished, a message "All downloads completed!" will appear.

---

## Notes

- Automatically detects **YouTube video URLs and IDs**.  
- Drag & Drop of paths is supported.

---

## Example text file (Bulk download)

```
dQw4w9WgXcQ
https://youtu.be/dQw4w9WgXcQ
https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

---

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute it.
