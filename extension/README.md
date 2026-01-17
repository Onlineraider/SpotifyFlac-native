# SpotiFLAC Extension

A SpotiFLAC extension for downloading Spotify tracks in FLAC quality directly from Spotify servers.

## Features

- **Direct Spotify Integration**: Uses Librespot library to access Spotify's music streaming
- **FLAC Support**: Download tracks in lossless FLAC format (requires Spotify Premium)
- **Multiple Quality Options**: Support for FLAC, OGG Vorbis High (320 kbps), Normal (160 kbps), and Low (96 kbps)
- **Album Downloads**: Download entire albums with metadata
- **Search Functionality**: Search for tracks, albums, and artists
- **Progress Tracking**: Monitor download progress in real-time
- **Metadata Support**: Extract and preserve complete track/album metadata

## Installation

1. Place this extension in the SpotiFLAC extensions directory
2. Configure your Spotify credentials in the SpotiFLAC settings
3. The extension will automatically authenticate and load

## Configuration

The extension requires the following settings:

- **Spotify Username**: Your Spotify account username or email
- **Spotify Password**: Your Spotify account password (stored securely)
- **API Key** (Optional): Additional API key for enhanced access
- **Use Premium Account**: Enable if using a Spotify Premium account for FLAC access

## Usage

### Basic Track Download

```typescript
import { spotiFLACExtension } from './handler';

// Initialize extension
await spotiFLACExtension.initialize({
  username: 'your-username',
  password: 'your-password',
  use_premium: true
});

// Download a track
const buffer = await spotiFLACExtension.downloadTrack(
  'https://open.spotify.com/track/1jzIJcHCXneHw7ojC6LXiF',
  'FLAC'
);
```

### Album Download

```typescript
// Download entire album
const downloads = await spotiFLACExtension.downloadAlbum(
  'https://open.spotify.com/album/5zi7WsKlIiUXv09tbGLKsE',
  'FLAC',
  (progress) => {
    console.log(`Downloaded ${progress.loaded}/${progress.total} bytes`);
  }
);

// Access each track
downloads.forEach((buffer, trackId) => {
  console.log(`Track ${trackId}: ${buffer.length} bytes`);
});
```

### Search

```typescript
// Search for tracks
const results = await spotiFLACExtension.search('Imagine Dragons', 20);

console.log('Tracks found:');
results.tracks.forEach(track => {
  console.log(`- ${track.title} by ${track.artists[0].name}`);
});
```

### Get Metadata

```typescript
// Get track metadata
const track = await spotiFLACExtension.getTrackMetadata(trackUrl);
console.log(`Title: ${track.title}`);
console.log(`Artist: ${track.artists[0].name}`);
console.log(`Duration: ${track.durationMs}ms`);

// Get album metadata
const album = await spotiFLACExtension.getAlbumMetadata(albumUrl);
console.log(`Album: ${album.title}`);
console.log(`Tracks: ${album.trackCount}`);
```

## Supported Quality Levels

- **FLAC**: Lossless audio (requires Spotify Premium)
- **OGG_HIGH**: Ogg Vorbis 320 kbps
- **OGG_NORMAL**: Ogg Vorbis 160 kbps
- **OGG_LOW**: Ogg Vorbis 96 kbps

## API Reference

### `initialize(config: SpotiFLACConfig): Promise<void>`

Initialize the extension with configuration.

**Parameters:**
- `config`: Configuration object with username, password, api_key, and use_premium

### `authenticate(username: string, password: string): Promise<void>`

Authenticate with Spotify credentials.

### `search(query: string, limit?: number): Promise<SearchResults>`

Search for tracks, albums, and artists.

### `getByUrl(url: string): Promise<GetByUrlResponse>`

Get content (track, album, playlist, etc.) by Spotify URL.

### `downloadTrack(trackUrl: string, quality?: string, onProgress?: Function): Promise<Buffer>`

Download a track in specified quality.

### `downloadAlbum(albumUrl: string, quality?: string, onProgress?: Function): Promise<Map<string, Buffer>>`

Download an entire album.

### `getTrackMetadata(trackUrl: string): Promise<Track>`

Get metadata for a track.

### `getAlbumMetadata(albumUrl: string): Promise<Album>`

Get metadata for an album.

### `disconnect(): Promise<void>`

Disconnect and cleanup resources.

## Limitations

- FLAC downloads require a Spotify Premium account
- Download quality depends on Spotify's available streams
- Rate limiting may apply to prevent abuse
- Ogg Vorbis streams are the standard format available from Spotify

## Requirements

- Node.js 16+
- Spotify account (Premium recommended)
- Network access to Spotify servers

## License

MIT

## Troubleshooting

### Authentication Failed
- Verify your Spotify credentials are correct
- Ensure your account isn't locked or restricted
- Check network connectivity

### FLAC Not Available
- Confirm you have a Spotify Premium account
- Some regions may have restricted FLAC access
- Try downloading in OGG format instead

### Download Slow
- Check your internet connection
- Verify Spotify isn't rate limiting your account
- Try downloading smaller files first

## Based on

- [Lucida](https://codeberg.org/lucida/lucida) - Modular music downloader
- [Librespot](https://github.com/librespot-org/librespot.py) - Spotify client library
