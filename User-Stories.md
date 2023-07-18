# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the '/login':
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Albums

### Create Albums

* As a logged in user, I want to be able to create a Album.
  * When I'm on the `/` page:
    * I can create a new named albums.
      * So that I can publish songs that I made.

* As a logged in user, I want to be able to create a song.
  * When I'm on the `/album/:id` page:
    * I can create a new songs.
      * So that I can upload songs that I made.

### Viewing Albums

* As a logged in user, I want to be able to see albums that have been made.
  * When I'm on the `/` page:
    * I can view my albums on the main section.
      * So that I can listen to the music that i want.

### Updating Albums

* As a logged in user, I want to be able to edit my album by clicking an Edit button associated with the album in the album menu.
  * When I'm on the `/album/:id` page:
    * I can click "Edit" to make permanent changes to album I have created.
      * So that I can fix any errors I make in my album information.

### Deleting Albums

* As a logged in user, I want to be able to delete my album by clicking a Delete button associated with the album inside the album page.
  * When I'm on the `/album/:id` pages:
    * I can click "Delete" to permanently delete a album I have created.
      * So that when I realize I don't like what i published i can remove it.

## Songs

### Create Songs

* As a logged in user, I want to be able to create a song.
  * When I'm on the `/` page:
    * I can create a new Song in a single or a album.
      * So that I can store songs that I like.

### Viewing Songs

* As a logged in user, I want to be able to see songs/albums that have been made.
  * When I'm on the `/` page:
    * I can view my songs/albums on the main section of the page.
      * So that I can listen to the music that i want.

### Updating Songs

* As a logged in user, I want to be able to edit my Song by clicking an Edit button associated with the song in the single/album menu.
  * When I'm on the `/album/:id` page:
    * I can click "Edit" to make permanent changes to song I have created.
      * So that I can fix any errors I make in my song details.

### Deleting Song

* As a logged in user, I want to be able to delete my song by clicking a Delete button associated with the song inside the single/album page.
  * When I'm on the `/album/:id` pages:
    * I can click "Delete" to permanently delete a song I have created.
      * So that when I realize i dont like a song ive made anymore, i can delete it.


## Playlists

### Create Playlists

* As a logged in user, I want to be able to create a Playlist.
  * When I'm on the `/` page:
    * I can create a new named playlist.
      * So that I can store songs that I like.

### Viewing Playlist

* As a logged in user, I want to be able to see playlists I have made.
  * When I'm on the `/` page:
    * I can view my playlists on a sidebar.
      * So that I can listen to the music that i want.

### Updating Playlists

* As a logged in user, I want to be able to edit my playlist by clicking an Edit button associated with the playlist in the playlist menu.
  * When I'm on the `/playlist/:id` page:
    * I can click "Edit" to make permanent changes to playlist I have created.
      * So that I can fix any errors I make in my playlist.

### Deleting Playlists

* As a logged in user, I want to be able to delete my playlist by clicking a Delete button associated with the playlist inside the playlist page.
  * When I'm on the `/playlist/:id` pages:
    * I can click "Delete" to permanently delete a playlist I have created.
      * So that when I realize i don't listen to a playlist anymore, i can delete it.

