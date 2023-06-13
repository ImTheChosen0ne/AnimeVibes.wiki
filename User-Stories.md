# **User Stories**

### **Users**

`Sign Up`

    As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
        When I'm on the /signup page:
            I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
            I would like the website to log me in upon successful completion of the sign-up form.
                So that I can seamlessly access the site's functionality
        When I enter invalid data on the sign-up form:
            I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            So that I can try again without needing to refill forms I entered valid data into.

`Log in`

    As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
        When I'm on the /login page:
            I would like to be able to enter my email, username, or phone number and password on a clearly laid out form.
            I would like the website to log me in upon successful completion of the lob-up form.
                So that I can seamlessly access the site's functionality
        When I enter invalid data on the log-up form:
            I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
                So that I can try again without needing to refill forms I entered valid data into.

`Demo User`

    As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
        When I'm on either the /signup or /login pages:
            I can click on a Demo User button to log me in and allow me access as a normal user.
                So that I can test the site's features and functionality without needing to stop and enter credentials.

`Log Out`

    As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
        While on any page of the site:
            I can log out of my account and be redirected to a page displaying recent FauxTweets.
                So that I can easily log out to keep my information secure.

***

### **Posts**

`Create Posts`

    As a logged in user, I want to be able to post new videos.
        When I'm on the /new-post page:
            I can write and submit a new video and caption.
                So that I can share my thoughts and memes with my friends.

`Viewing Posts`

    As a logged in or logged out user, I want to be able to view a selection of the most recent Posts.
        When I'm on the / page:
            I can view the most recently posted videos.
                So that I can read and interact with the thoughts and memes of my friends.

    As a logged in or logged out user, I want to be able to view a specific posts and its associated comments and likes.
        When I'm on the /posts/:id page:
            I can view the content of the posts, as well as the associated comments and likes.
                So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

`Updating posts`

    As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post in the users profile.
        When I'm on the, /posts/:id, or /users/:id/posts pages:
            I can click "Edit" to make permanent changes to posts I have posted.
                So that I can fix any errors I make in my posts.

`Deleting posts`

    As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
        When I'm on the /post, /post/:id, or /users/:id/post pages:
            I can click "Delete" to permanently delete a post I have posted.
                So that when I realize I shouldn't have publicly said something, I can easily remove it.

***

### **Comments**

`Create Comments`

    As a logged in user, I want to be able to post new comments.
        When I'm on the /posts/:id/comments page:
            I can write and submit a new comment.
                So that I can share my thoughts with my friends.

`Viewing Comments`

    As a logged in or logged out user, I want to be able to view a selection of the most recent comment.
        When I'm on the /posts/:id/comments page:
            I can view the most recently posted Comments.
                So that I can read and interact with the thoughts of my friends.

    As a logged in or logged out user, I want to be able to view a specific comments and its associated comments.
        When I'm on the /posts/:id/comments page:
            I can view the content of the posts, as well as the associated comments.
                So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

`Updating Comments`

    As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment in the post.
        When I'm on the, /posts/:id/comments, or /users/:id/posts/:id/comments pages:
            I can click "Edit" to make permanent changes to comments I have made.
                So that I can fix any errors I make in my comments.

`Deleting Comments`

    As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the post anywhere that post appears.
        When I'm on the /post, /post/:id/comments, or /users/:id/post/:id/comments pages:
            I can click "Delete" to permanently delete a post I have posted.
                So that when I realize I shouldn't have publicly said something, I can easily remove it.
        The user creator of the post will also be able to delete comments on the post they create.
