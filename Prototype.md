User to User relations:

Comedian and Comedian: Comedian view comedian's portfolio.
Comedian and Critic: Critic can view comedian's portfolio.
Steps:
* Login as comedian/critic (alice/bob)
* Go to 'check out your favorite comics!'
* Enter username of comic you want to view. Search is case sensitive.
* Click on search and link which appears after search has completed.
* You will be directed to the portfolio of the comedian.


User to domain objects relations:

Comedian has portfolio.
Steps:
* Login as comedian (alice)
* Go to portfolio link

Comedian can do CRUD operations on bits (image and video).
Steps:
* Login as comedian (alice)
* Go to images link
* click on + button on top right corner of screen
* enter url of image
* click on create
* you will be taken back to the images list page this time with the image displayed.
* Click on the image to edit/delete it
* Same can be done for videos by clicking on videos in the profile page instead of images.

Critic can do CRUD operations on reviews.
Steps:
* Follow above steps for critic (bob) but instead of doing it for 'images' click on the 'reviews' in the profile page of critic.
