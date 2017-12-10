Some basic navigation to login using various roles:
* The landing page of the project is the anonymous user page.
* It contains a link to the home page.
* The home page has the links to register, login as comedian, login as critic and login as admin.

1.  User searches for domain object related to particular criteria.
Comedian and critics can search for portfolio's based on criteria=username:
* Login in as comedian/critic (alice/bob)
* Go to 'check out your favorite comics!'
* Enter username of portfolio you want to view. Search is case sensitive.
* Click on search and link which appears after search has completed.

Flickr api search based on any criteria:
* Login in as comedian/critic (alice/bob)
* Click on change profile picture link
* enter search critera
* a list of results will be displayed under the search button
* Click on any to make it profile pic

2. User views details of a particular search object listed in results.
Initially portfolio is only listed as a link, on clicking the link it directs you to the portfolio i.e. the details page of the domain object:
* Login in as comedian/critic (alice/bob)
* Go to 'check out your favorite comics!'
* Enter username of portfolio you want to view. Search is case sensitive.
* Click on search and link which appears after search has completed.
* Click on the link. It will direct you to the portfolio.

3. A user views all domain objects related to the user.
Comedian can view portfolio/images/videos created by the comedian:
* Login as comedian (alice) and click on the 'images'/'videos'/'portfolio' link

Critic can view all reviews created by the critic:
* Login as critic (bob) and click on the 'reviews' link

4. A user related to a domain object and user related to another user:
Comedian can perform crud operations on video/image:
* Login as comedian (alice)
* Go to images link
* click on + button on top right corner of screen
* enter url of image
* click on create
* you will be taken back to the images list page this time with the image displayed.
* Click on the image to edit/delete it
* Same can be done for videos by clicking on videos in the profile page instead of images.

Critic can perform crud operations on review:
* Follow above steps for critic (bob) but instead of doing it for 'images' click on the 'reviews' in the profile page of critic.

5. A domain object related to another domain object.
Portfolio contains bits (videos and images), to add, edit or remove an image/ from a portfolio:
* Login as comedian (alice)
* Go to images link
* click on + button on top right corner of screen
* enter url of image
* click on create
* you will be taken back to the images list page this time with the image displayed.
* Click on the image to edit/delete it
* Same can be done for videos by clicking on videos in the profile page instead of images.
* The changes you make can be observed in the portfolio page.

Review is associated with portfolio:
* Login as critic (bob).
* Go to reviews page in critic (bob).
* Below the review there is a link to the portfolio it is meant for.

6. The admin user:
* Login as admin
* There will be a list of all users
* To edit/delete click on the user and update the fields or click on the delete button to delete user.
* To create a user click on the plus icon on top right corner of user list page (landing page once logged in as admin).