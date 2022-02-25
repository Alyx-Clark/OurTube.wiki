## Organization for Frontend Components:
- Root
    - App
        - `NavSideMenu` 
        - `SearchBar`
        - `HomeButton`
        - `UploadButton`
        - `LoginButton`

* `/login`
   - `SessionForm`
* `/signup`
   - `SessionForm`

# Either:
* `/`
   - `VideoIndex`
     - `VideoIndexItem`
* `/results/searchQuery`
* `/watch/videoId`
   - `VideoInfo`
   - `Comments`
   - `RecommendedVideos`

# If logged in:
* `/channel/userId`
   - `UserProfilePicture`
   - `Menu`
   - `Video`
* `/feed/subscriptions`
   - `userIndex`


# Modals:
* signup
* login
* settings
* comment

