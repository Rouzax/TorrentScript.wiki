# Welcome to the TorrentScript Wiki!

**TorrentScript** is a **qBittorrent post-processing script** that handles **subtitle extraction, cleanup, and import of media into Radarr, Medusa, or Sonarr**.  
It ensures that all media files are properly processed before being imported, preventing incomplete or unprocessed files from being added to your library.

---

## 📌 Key Features
✅ **Automated Post-Processing**: Handles extraction, cleanup, and import after a torrent completes.  
✅ **Subtitle Management**: Extracts, cleans, renames, and downloads missing subtitles from **OpenSubtitles**.  
✅ **Flexible Import Handling**: Supports **Medusa**, **Radarr**, and **Sonarr** for importing TV shows and movies.  
✅ **RemotePath Support**: Ensures correct file paths are used when running the script from a different machine.  
✅ **Email Notifications**: Get alerts about processing results.  
✅ **Logging & Error Handling**: Keeps detailed logs for debugging.  

---

## 🚀 How It Works
1. **Torrent completes in qBittorrent**  
2. **Script is triggered automatically**  
   - Extracts files (if necessary)  
   - Processes subtitles  
   - Moves files to the correct folder  
   - Sends the correct import path to Medusa, Radarr, or Sonarr  
3. **Media is imported into your library** 🎉  

---

## 🔧 Setup Guide
1. **Install Required Tools**
   - [qBittorrent](https://www.qbittorrent.org/)
   - [WinRAR](https://www.rarlab.com/download.htm)
   - [MKVToolNix](https://mkvtoolnix.download/)
   - [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit)

2. **Configure `config.json`**
   - Define paths, API keys, and import settings
   - See **[Configuration file explained](https://github.com/Rouzax/TorrentScript/wiki/Configuration-file-explained)** for full details

3. **Set Up qBittorrent**
   - Add post-processing script  
   - Ensure torrents are stored in unique folders  
   - Set **Remote Path Mapping** if needed  

4. **Run the Script**
   - The script will automatically process new torrents when qBittorrent completes a download  

---

## 🔄 Supported Media Managers

TorrentScript supports importing files into the following applications:

| Application | Purpose | API Used |
|------------|---------|----------|
| **Medusa** | TV Show Management | `/api` |
| **Radarr** | Movie Management | `/api/v3` |
| **Sonarr** | TV Show Management | `/api/v3` |

💡 You can choose **Medusa or Sonarr** for TV show imports using the `"ImportPrograms"` setting in `config.json`.

---

## ❓ Frequently Asked Questions

**Q: Does this script work on Linux?**  
A: This script is written in **PowerShell** and is designed for **Windows Server**. However, you may be able to adapt it for Linux using **PowerShell Core**.

**Q: Can I use this script if my torrent client runs on another machine?**  
A: Yes! The `RemotePath` setting ensures that Medusa, Radarr, and Sonarr always receive the **correct file path**, even when running the script from a different computer.

**Q: What happens if the script encounters an error?**  
A: Errors are logged in the `LogArchivePath` directory, and an email notification (if configured) will be sent.

**Q: Can I use both Medusa and Sonarr at the same time?**  
A: No, you must **choose one** for TV shows using `"ImportPrograms": { "TV": "Sonarr" }` or `"Medusa"`.
