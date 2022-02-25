## Organization for Frontend Components:
- Root
    - App
        - `NavSidebar` 
            - `NavLinks`
            - `CurrentUserBlurb`
        - [ Main Component ]
        - `RightBar`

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

