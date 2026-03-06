Drumroll Music is a music streaming application built with Next.js 16 and Supabase that provides core playback and management features. The system is architected around a persistent global audio player powered by Zustand, supporting queue operations, shuffle and repeat modes, and multiple viewing interfaces. Built with a focus on standard CRUD operations for songs, albums, artists, and playlists, the project implements a complete media lifecycle from initial upload via multi-step forms to user-specific playlist curation and favourites tracking.


# Features
## Authentication
- Sign up with email and password.
- Log in with email and password.
- OAuth sign-in via Google and GitHub.
- Password reset functionality.
- Protected routes for authenticated users.

## Music Discovery & Search
- Browse all available songs.
- Browse all available albums with tracklistings.
- Browse all available artists with complete discographies.
- View detailed album pages with full track information.
- View detailed artist pages with all their releases.
- Title-based search across all entity types.
- Filter search results by Songs, Albums, or Artists.
- Intuitive search interface with tabs for easy navigation.

## Playlists & Favourites
- Create custom playlists.
- Rename existing playlists.
- Delete playlists.
- Add songs to playlists.
- Remove songs from playlists.
- Drag-and-drop song reordering within playlists.
- Dedicated "Favourites" playlist for liked songs.
- One-click favourite interaction via heart icon.
- View favourite tracks in a dedicated page.

## Playback
- Persistent global media player that remains active during navigation.
- Play and pause controls.
- Skip to next track.
- Skip to previous track.
- Stop playback.
- Seek scrubbing through tracks.
- Volume control.
- Active queue management with reordering, "Play Next", and "Add to Queue" capabilities.
- Song details panel showing current track information.
- Multi-tab player (Player, Queue, Playlist, Details) for granular control.
- Dedicated Queue tab with a list view and standardized navigation.
- Shuffle and three repeat modes (off, all, one); repeat button hides when the player is minimised on mobile.
- Persistent playback state across route changes.

## Content Management
- Upload songs with album and artist metadata.
- Rename uploaded songs.
- Delete uploaded songs.
- Create new albums during song upload.
- Rename albums.
- Delete albums.
- Create new artists during song upload.
- Rename artists.
- Delete artists.
- Manage ownership of all created content.

## Responsive Design
- Optimised desktop layout with Sidebar navigation.
- Optimised mobile layout with Bottom navigation.
- Responsive design that adapts to all screen sizes.

