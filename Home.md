# Welcome to the Stream-Splitter wiki!


# Project Planning
This project will download the YouTube stream from an FTC event and split it into individual matches.

## Tools Required
- youtube-dl: download the YouTube stream
- [MKVToolNix](https://gitlab.com/mbunkus/mkvtoolnix): Edit the downloaded file
- selenium: Upload videos to YouTube
- YouTube API: Get(/set) video info after upload
- TOA API: Get match info to add to YouTube and video cards

## Architecture
This system will be a web-based tool with a http front-end.  It will be built using the following tools:
- Node.JS
- VueJS
- Vuetify
