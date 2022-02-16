# MVP List
ChirpApp is a clone of Twitter - a social media application allowing users to write short snippets of text ("chirps") that can be viewed, liked, shared, and responded to by other users.
### 1. Hosting on Heroku (0.5 days)
### 2. Splash/Authentication (2 days)
+ Landing page from navigating to the root route will differ between logged in and logged out users
+ Users can sign up for new accounts, sign in to existing accounts, and log out from the current user
+ Users can use a demo login with full access to the site rather than creating a new account
+ When signing up, users will be asked to provide information to populate their profile (avatar and bio) that can be edited at a later time
+ If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.
+ Users cannot use certain features without logging in (creating or deleting chirps, replies, likes, and follows, editing their own chirps and replies, feed of followed users)
+ Users can make searches and view an "explore" page, individual user profiles, and specific chirps without logging in.
### 3. Chirps (2 days)
+ Logged in users can create new chirps and edit or delete their own chirps
+ Logged in and logged out users can see recent chirps on the "explore" page
+ Users can view all chirps made by a specific user
### 4. Follows & Feed (2 days)
+ Logged in users can follow other users
+ Users can view who another user is following and who is following that user through links on the profile page
+ Logged in users have a feed under "home" of recent chirps by followed users
+ Logged out users do not have a home tab on the explore page
### 5. Likes & Replies (1 day)
+ Logged in users can reply to chirps
+ Replies display on a chirp's show page and on a separate tab of the user profile
+ Logged in users can like chirps or replies
+ Users can view who liked a chirp or reply through links on the chirp's page
### 6. Search (2 days)
+ Users can search for other users by their chirper handle or name
+ Users can search for chirps containing the search string
+ The current string and results for other users display in search suggestions
+ Clicking a user in search suggestions takes you to that user's profile
+ Clicking the search string or pressing enter takes you to a search landing page with sections for matching users and chirps including that string
### 7. Production README (0.5 days)
## Bonus
### Search by hashtags
+ Users search by hashtags rather than searching through entire chirp text
+ chirps will be associated with the included hashtags for faster search
### Rechirps & 'quote' chirps
+ Users can 'rechirp' (retweet) other user's chirps
+ Remixes display on the feed of users following the remixing user, and on the profile page as though it were a normal chirps
+ Remixes indicate that they are remixes and the user that originally posted the chirp
+ Cannot like or reply to specifically a remix
+ 'Quote' chirps are similar to rechirps but with additional text
+ 'Quote' chirps can be interacted with like other chirps (like/reply)