# mediareaper
A completely portable GUI application for downloading YouTube videos and playlists using yt-dlp and ffmpeg. No installation required!

## Features

- **Completely Standalone**: No need to install Python, yt-dlp, or ffmpeg
- **Single & Batch Downloads**: Download individual videos or entire playlists
- **Multiple Formats**: Support for MP4, MP3, Opus, M4A, and more
- **Quality Options**: Choose from preset quality levels or customize bitrate and channels
- **Auto-Updates**: Built-in updater for yt-dlp and ffmpeg
- **Progress Tracking**: Real-time download progress and logging
- **Parallel Processing**: Download multiple videos simultaneously
- **File Organization**: Automatic organization into Downloads, Converted, and DONE folders

## Usage

1. **Single Download**:
   - Paste YouTube URL
   - Select Audio or Video
   - Choose quality options
   - Click Download

2. **Batch Download**:
   - Add multiple URLs (one per line)
   - Set parallel download limits
   - Start batch download

3. **Settings & Updates**:
   - Check dependency status
   - Update yt-dlp and ffmpeg
   - Access download folders

## Quality Options

### Audio Presets:
- **Best**: Opus 128k Stereo
- **Medium**: Opus 64k Mono  
- **Low**: Opus 15k Mono
- **Custom**: Set your own bitrate, channels, and format

### Video Presets:
- **Best**: 1080p (if available)
- **Medium**: 720p
- **Low**: 480p

## File Organization

- `downloads/`: Temporary download location
- `converted/`: Audio conversion staging area
- `DONE/`: Final organized files by playlist/channel

## Auto-Updates

The application can automatically update its bundled yt-dlp and ffmpeg executables:
- Go to Settings & Updates tab
- Click "Check for Updates" or update individually
- Updates are downloaded from official sources

## System Requirements

- Windows 7 or later
- No additional software required

## Troubleshooting

- Check the Log tab for detailed error messages
- Ensure you have a stable internet connection
- Some videos may be region-restricted or unavailable
- For playlist downloads, invalid URLs are skipped automatically

## Credits

- Built with Python and tkinter
- Uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) for downloading
- Uses [FFmpeg](https://ffmpeg.org/) for audio conversion
- FFmpeg builds from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)
