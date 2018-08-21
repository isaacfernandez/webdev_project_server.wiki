## Use Case 1
To test relations between two users, go to the Login page using the "Login" link on the navigation bar. Then, log in to any of the existing users or create a new user. For example, log in to bob/bob. Then, navigate to the Users page using the "Users" link on the navigation bar. The table here lists all users, with a search bar. If the user enters "char" into the Search input and presses enter, the user "charlie" should be displayed. The user can click on the "Follow" button to follow the user. Following a user means keeping track of their posts and having quick access to their profile. The user may also click on the username for charlie to see the user's profile. An anonymous user may complete all of these actions except following a user. This functionality is restricted by the server to logged in users. The roles to outline here are follower and followee.

## Use Case 2
A user is able to search for two categories of objects. First, as previously explained, users. This returns users with a link to follow and a link to their profiles. Second, accessible via the "Home" link on the navigation bar, is the feed search. The same process of entering search text for feed titles into the "Search For Feeds" prompt allows users to search feed titles. Anonymous users may complete all of this as well.

## Use Case 3
After searching for either users or feeds as previously described, a user may click on the titles / links to these objects to view their details. Details for a user include their basic info (username and name), their recent posts, and the users who follow them. Details for a feed include number of followers and recent posts within that feed.

## Use Case 4
User profile pages show their number of followers and their posts in all feeds. Users are able to see those they follow on the home page, listed under the "Followed Users" section.

## USE CASE 5:
 * the user can navigate to the Home page via the link at the top of the page, and observe the list of posts and the posting users to the right; these users are users that the currently logged in user has followed.
 * the user can navigate to the Profile page via the link at the top of the page, and observer the list of follow relationships between themselves and other users
 * the user has relationships built between a followed feed and themselves, but this has not been communicated anywhere within the front end.

## USE CASE 6:
 * the user can, for example, login, navigate to the Home page via the Home link at the top of the page, and follow a particular feed by selecting "Follow" on the same row as the desired feed's name is displayed.

## USE CASE 7: User related to a domain object
 * the user can, for example, login, navigate to the Home page via the Home link at the top of the page, and create a post by entering the title and URL and then clicking the Create button, linking creating a post and linking it to a feed.

## USE CASE 8: Admin creates a user
 * said admin can create users within the admin page, by entering at least the username and password fields in the top row of the table and clicking "Create User"

## USE CASE 9: Admin lists all users
 * said admin can navigate to the "Users" page by clicking the link of the same name at the top of the page, where the page will then display all users in a table.

## USE CASE 10: Admin updates a user
 * said admin can navigate to the admin page by clicking the button that only appears from admins, and "Admin" link at the top. From there, the admin can select a user role from the light blue dropdown to update a user's role, or use any of the other input fields to change that row's user's information.

## USE CASE 11: Admin removes a user
 * said admin can navigate to the admin page by clicking the button that only appears for admins, and "Admin" link at the top. From there, the admin can click the "Delete" button on the same row as the offending user.