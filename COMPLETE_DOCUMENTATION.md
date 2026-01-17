# SpotiFLAC Native - Complete Documentation

This is a comprehensive SpotiFLAC extension project for downloading songs directly from Spotify servers using the Lucida API as the foundation.

## Project Structure

```
SpotifyFlac-native/
├── lucida-api/                    # Unmodified Lucida music downloader API
│   ├── src/                       # TypeScript source code
│   │   ├── streamers/             # Service-specific downloaders
│   │   │   ├── spotify/           # Spotify integration (Librespot)
│   │   │   ├── tidal/             # Tidal integration
│   │   │   ├── deezer/            # Deezer integration
│   │   │   ├── qobuz/             # Qobuz integration
│   │   │   └── soundcloud/        # SoundCloud integration
│   │   ├── types.ts               # Core data types
│   │   ├── index.ts               # Main API module
│   │   └── test.ts                # Test utilities
│   ├── build/                     # Compiled JavaScript
│   ├── package.json               # Lucida dependencies
│   └── tsconfig.json              # TypeScript configuration
│
└── extension/                     # SpotiFLAC Extension
    ├── manifest.json              # Extension manifest (SpotiFLAC format)
    ├── handler.ts                 # Main extension handler
    ├── example.ts                 # Usage examples
    ├── README.md                  # Extension documentation
    ├── package.json               # Extension dependencies
    ├── tsconfig.json              # TypeScript configuration
    ├── .gitignore                 # Git ignore rules
    └── build/                     # Compiled output
        ├── handler.js             # Compiled handler
        ├── handler.d.ts           # Type definitions
        └── example.js             # Compiled examples
```

## Installation & Setup

### Prerequisites

- Node.js 16+ (includes npm)
- Spotify account (Premium recommended for FLAC downloads)
- FFmpeg (optional, for format conversion)

### Initial Setup

The project has already been configured with:

1. **Lucida API** - Cloned into `lucida-api/` from https://codeberg.org/lucida/lucida
   - Contains modular streaming service integrations
   - Built with TypeScript for type safety
   - Supports Spotify, Tidal, Qobuz, Deezer, and SoundCloud

2. **SpotiFLAC Extension** - Built in `extension/`
   - Implements Spotify-specific download functionality
   - Provides FLAC and multiple Ogg Vorbis quality options
   - Includes metadata extraction and search capabilities

### Building the Project

```bash
# Install and build Lucida API
cd lucida-api
npm install
npm run build

# Install and build Extension
cd ../extension
npm install
npm run build
```

All dependencies are already installed and the project is pre-built.

## Extension Manifest

The `extension/manifest.json` defines the extension for SpotiFLAC:

```json
{
  "id": "spotify-flac",
  "name": "Spotify FLAC",
  "version": "1.0.0",
  "type": ["metadata_provider", "download_provider"],
  "permissions": {
    "network": ["api.spotify.com", "open.spotify.com", "*.spotify.com"],
    "storage": true
  }
}
```

### Key Features in Manifest

- **Type**: Provides both metadata (search/info) and download functionality
- **Permissions**: Declares network access to Spotify domains
- **Settings**: Username, password, and optional API key configuration
- **Quality Options**: FLAC, Ogg Vorbis (320/160/96 kbps)
- **URL Handler**: Recognizes Spotify URLs for track, album, artist, and playlist

## Core API Classes

### SpotiFLACExtension

The main extension class in `extension/handler.ts`:

```typescript
class SpotiFLACExtension {
  async initialize(config: SpotiFLACConfig): Promise<void>
  async authenticate(username: string, password: string): Promise<void>
  async search(query: string, limit?: number): Promise<SearchResults>
  async getByUrl(url: string): Promise<GetByUrlResponse>
  async downloadTrack(trackUrl: string, quality?: string, onProgress?: Function): Promise<Buffer>
  async downloadAlbum(albumUrl: string, quality?: string, onProgress?: Function): Promise<Map<string, Buffer>>
  async getTrackMetadata(trackUrl: string): Promise<Track>
  async getAlbumMetadata(albumUrl: string): Promise<Album>
  getQualityLevels(): string[]
  isAuthenticated(): boolean
  async disconnect(): Promise<void>
}
```

## Supported Data Types

All data types are imported from Lucida's core types:

- **Track**: Song information (title, artists, duration, metadata)
- **Album**: Album information (title, tracks, cover art, release date)
- **Artist**: Artist information (name, bio, albums)
- **Playlist**: Playlist information (title, tracks, metadata)
- **Episode/Podcast**: Podcast episode and series information
- **SearchResults**: Aggregated search results across all categories
- **GetStreamResponse**: Audio stream with metadata (mime type, size)

## Implementation Details

### Spotify Integration

The extension leverages:

- **Librespot**: Open-source Spotify client library
- **Spotify Web API**: For metadata and search
- **Encrypted Streaming**: Direct decryption of Spotify audio streams

### Quality Levels

| Quality | Format | Bitrate | Notes |
|---------|--------|---------|-------|
| FLAC | FLAC | Lossless | Premium only, highest quality |
| OGG_HIGH | Ogg Vorbis | 320 kbps | High quality with good compression |
| OGG_NORMAL | Ogg Vorbis | 160 kbps | Balanced quality and file size |
| OGG_LOW | Ogg Vorbis | 96 kbps | Lowest quality, smallest files |

## Usage Examples

### Basic Download

```typescript
import { spotiFLACExtension } from './extension/handler';

await spotiFLACExtension.initialize({
  username: 'your-email@example.com',
  password: 'your-password',
  use_premium: true
});

const trackUrl = 'https://open.spotify.com/track/1jzIJcHCXneHw7ojC6LXiF';
const flacBuffer = await spotiFLACExtension.downloadTrack(trackUrl, 'FLAC');

// Save to file
fs.writeFileSync('song.flac', flacBuffer);
```

### Album Download with Progress

```typescript
const albumUrl = 'https://open.spotify.com/album/5zi7WsKlIiUXv09tbGLKsE';

const downloads = await spotiFLACExtension.downloadAlbum(
  albumUrl,
  'FLAC',
  (progress) => {
    console.log(`${progress.loaded}/${progress.total} bytes`);
  }
);

downloads.forEach((buffer, trackId) => {
  fs.writeFileSync(`track-${trackId}.flac`, buffer);
});
```

### Search Functionality

```typescript
const results = await spotiFLACExtension.search('Imagine Dragons', 10);

console.log('Tracks:', results.tracks);
console.log('Albums:', results.albums);
console.log('Artists:', results.artists);
```

### Metadata Extraction

```typescript
const track = await spotiFLACExtension.getTrackMetadata(trackUrl);

console.log(`Title: ${track.title}`);
console.log(`Artist: ${track.artists[0].name}`);
console.log(`Album: ${track.album?.title}`);
console.log(`Duration: ${track.durationMs}ms`);
console.log(`Release Date: ${track.album?.releaseDate}`);
```

## Technical Architecture

### Extension Flow

1. **Initialization**: Extension loads Spotify client with credentials
2. **Authentication**: User logs in with Spotify account
3. **Search/Browse**: Query Spotify API for music content
4. **Metadata Retrieval**: Extract detailed information about tracks/albums
5. **Download**: Stream audio content from Spotify servers
6. **Processing**: Convert format if necessary, add metadata tags
7. **Output**: Save processed audio file to disk

### Data Flow

```
User Request
    ↓
SpotiFLACExtension
    ↓
Spotify Client (Librespot)
    ↓
Spotify Servers
    ↓
Encrypted Audio Stream
    ↓
Stream Decryption
    ↓
Format Conversion (if needed)
    ↓
Metadata Injection
    ↓
File Output
```

## Configuration

### Environment Variables

```bash
export SPOTIFY_USERNAME="your-email@example.com"
export SPOTIFY_PASSWORD="your-password"
export SPOTIFY_API_KEY="optional-api-key"  # For enhanced features
```

### Runtime Configuration

```typescript
const config: SpotiFLACConfig = {
  username: 'your-email@example.com',
  password: 'your-password',
  api_key: 'optional-api-key',
  use_premium: true  // Enable FLAC downloads
};
```

## Error Handling

The extension provides detailed error messages:

- **Authentication Errors**: Invalid credentials or account issues
- **Network Errors**: Connection problems with Spotify
- **Format Errors**: Unsupported URLs or content types
- **Streaming Errors**: Issues during audio stream reception
- **File Errors**: Problems writing to disk

## Security Considerations

- **Credentials**: Passwords are marked as `secret` in manifest (not displayed in UI)
- **Network**: Only declared Spotify domains can be accessed
- **Storage**: Secure credential storage with encryption
- **Rate Limiting**: Respects Spotify's API rate limits

## Limitations

1. **Premium Required**: FLAC downloads require Spotify Premium account
2. **Regional**: Some content may not be available in all regions
3. **DRM**: Spotify audio includes content protection
4. **Legal**: Downloaded content is for personal use only
5. **Performance**: Large albums may take time to download

## Development

### Building from Source

```bash
# Build TypeScript
npm run build

# Watch for changes
npm run watch
```

### Type Checking

```bash
# Both projects use strict TypeScript
# Run tsc directly for detailed errors
cd extension
npx tsc --noEmit
```

### Testing

See `lucida-api/src/test.ts` for example test patterns:

```bash
cd lucida-api
npm run test
```

## Dependencies

### Lucida API
- `librespot`: ^0.2.21 - Spotify client library
- `undici`: ^6.19.4 - HTTP client
- `blowfish-cbc`: ^1.0.1 - Encryption
- `image-size`: ^1.1.1 - Image processing
- `xmldom-qsa`: ^1.1.3 - XML parsing

### SpotiFLAC Extension
- `librespot`: ^0.2.21 - For Spotify access
- `@types/node`: ^20.11.17 - Node.js types
- `typescript`: ^5.3.3 - TypeScript compiler

## File Structure Details

### Manifest.json Fields

```json
{
  "id": "unique-identifier",
  "name": "Display Name",
  "version": "1.0.0",
  "description": "Extension description",
  "author": "Author Name",
  "type": ["metadata_provider", "download_provider"],
  "permissions": {
    "network": ["allowed-domains"],
    "storage": true
  },
  "settings": [{
    "key": "config-key",
    "type": "string|number|boolean|select",
    "label": "Display Label",
    "required": true,
    "secret": false
  }],
  "qualityOptions": [{
    "id": "QUALITY_ID",
    "label": "Quality Label",
    "description": "Quality Description"
  }],
  "urlHandler": {
    "allowedDomains": ["spotify.com"],
    "patterns": ["/track/", "/album/"]
  }
}
```

## Troubleshooting

### Build Failures

```bash
# Clear build artifacts
rm -rf build node_modules

# Reinstall and rebuild
npm install
npm run build
```

### Type Errors

```bash
# Check TypeScript configuration
npx tsc --listFiles

# Verify imports are correct
# All types should come from lucida-api/build/types.js
```

### Runtime Errors

Check that:
1. Credentials are correct
2. Network access is available
3. Spotify account is valid
4. Premium features available if downloading FLAC

## References

- **SpotiFLAC Documentation**: https://www.zarz.moe/docs
- **Lucida Repository**: https://codeberg.org/lucida/lucida
- **Librespot Project**: https://github.com/librespot-org/librespot
- **Spotify Web API**: https://developer.spotify.com/documentation/web-api

## License

This project includes:
- **SpotiFLAC Extension**: MIT License
- **Lucida API**: OQL (Original Querent License)
- **Librespot**: Apache 2.0 License

## Future Enhancements

Potential improvements:
- [ ] Batch download with queue management
- [ ] Playlist synchronization
- [ ] Metadata tag writing (ID3, Vorbis)
- [ ] Format conversion (FLAC → MP3, WAV, etc.)
- [ ] Library management and duplicate detection
- [ ] Integration with music tagging services
- [ ] Parallel download optimization
- [ ] Caching of metadata and streams
- [ ] Support for collaborative playlists
- [ ] Integration with other music services

## Support

For issues or questions:
1. Check the extension README: `extension/README.md`
2. Review example usage: `extension/example.ts`
3. Check SpotiFLAC documentation: https://www.zarz.moe/docs
4. Review Lucida documentation: `lucida-api/README.md`
