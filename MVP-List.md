# Tilda MVP List 

### 1. Hosting on Heroku
### 2. User auth
  * Demo account allows users to test app without signing up
  * Validates user credentials 
  * Restricts audio playback to logged in users 
  * Stores passwords safely using bcrypt and other safety practices 
### 3. Playlist CRUD
  * Users can create, view, edit, delete and share playlists
  * Users can follow artists and add songs and albums to their library through likes
### 4. Search
  * Retrieves artists, albums, songs or playlists that match search query
  * User may opt to only search for songs in their personal library
### 5. Continuous play while navigating site
  * Tilda API fetches User requests in the background as User interacts with site
  * Audio bar at bottom of window displays track info and playback controls at all times
### 6. Following playlists/Friending users
  * Social component of Tilda allows users to follow artists and playlists
  * Followed playlists appear in user's library (Playlist index)
  * Users can view their friends' followed artists and liked songs, albums and playlists
### 7. Production ReadMe