# Blogging-platform
  Main Features:
1.  User Login System
2.  Create Blog Posts
3.  Comment on Posts
4.  Share Posts
5.  Delete Posts
6.  Persistent Storage


   Tech Stack:
1.  HTML5              - Page structure and layout
2.  CSS3               - Styling and responsive design
3.  JavaScript         - Logic, interactivity, and DOM manipulation
4.  LocalStorage API	 - Persistent data storage


 How It Works:
1.	Login:
User enters a name → saved in localStorage → redirected to main blog page.
2.	Create a Post:
The post content is stored as an object with:
3.	{
4.	  author: "username",
5.	  content: "Post text",
6.	  likes: 0,
7.	  comments: []
8.	}
9.	Like / Comment / Share / Delete:
Each function uses the post’s index to identify the correct post and update it.
10.	Render Posts:
The renderPosts() function dynamically regenerates all posts whenever data changes.

 How to Run Locally:
1.	Download or Clone the Repository
2.	git clone https://github.com/Pachaiyammalkrishnamoorthi/Blogging-platform.git
3.	Open the Project
      - Locate the index.html file.
      - Double-click to open in any modern web browser (Chrome, Edge, Firefox).
5.	Use the App
      - Enter a username and click Login.
      - Create, like, comment, share, and delete posts.
      - Refresh to see that data is saved in LocalStorage.

 Example User Flow
1.	Open the website → Enter username → Click Login
2.	Type in a post → Click Post → Appears below instantly
3.	Click  Like → Count increases
4.	Add a Comment under the post
5.	Click  Share → Copies content to clipboard
6.	Click  Delete → Confirms before removing post

 Future Improvements:
1.  Add User Authentication (real login/signup
2.  Enable Image Uploads in posts
3.  Use a Backend (Node.js / Firebase) for real database storage
4.  Add a Logout button
5.  Make it Mobile-first Responsive
