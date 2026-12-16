RWANDA PULSE NEWS — COMPLETE FRONT-END PROJECT

FOLDER CONTENTS
index.html                     Public newspaper homepage
assets/style.css               Shared design and styling
assets/app.js                  Shared local article storage/display
assets/images/gorilla-logo.jpg Baby gorilla mark taken from the homepage screenshot supplied in this chat
admin/dashboard.html           Newsroom dashboard
admin/add-news.html            Create an article
admin/manage-news.html         List, publish/unpublish, edit and delete articles
admin/edit-news.html           Edit an existing article

INSTALL
1. Keep a backup of your current project folder.
2. Extract this ZIP into a new folder named RWANDA_PULSE_NEWS_FULL_PROJECT.
3. In TrebEdit, open the extracted folder and preview index.html.
4. Open admin/dashboard.html to access the newsroom.
5. Add a test article using Add News, then check Manage News and the public homepage.

IMPORTANT LIMITATIONS — PLEASE READ
- This is a complete front-end/source-code starter project, not a deployed online newspaper.
- Article data is stored in localStorage on the same browser origin. A local-file preview may isolate storage between pages or browser apps. If so, the admin and homepage will not share articles until the site is served from one consistent local/web origin.
- No secure admin authentication is included. Do not put confidential or unpublished sensitive content in this demo.
- No shared online database, server, hosting, image upload storage, or live multi-user publishing is configured.
- The language selector is a design placeholder; full English/Kinyarwanda/French translation still needs to be implemented.
- The homepage hero photo is loaded from Unsplash and needs internet. The baby gorilla logo is included locally.
- To make this a real public newspaper, the next stage is to connect a backend/database and deploy the website. This requires creating/configuring an account with a hosting/database provider.

ADVERTISING FEATURE (NEW)
- admin/advertisements.html: Add and delete company adverts.
- Advertisements can include company/brand name, product headline, message, an image selected from the phone, optional company website, and a scrolling LED line.
- Active adverts appear in the Business Advertisements area on the homepage.
- LED messages scroll across the top and bottom strips.
- The first default LED greeting is: MERRY CHRISTMAS & HAPPY NEW YEAR! RWANDA PULSE NEWS WISHES YOU JOY, PEACE AND PROSPERITY.
- For an advert's LED line, enter a short message in the LED field. The top and bottom strips will show the saved company LED messages instead of the default greeting.

ADVERTISING DEMO LIMITATIONS
- Advertisements are stored in this browser's localStorage, including uploaded image data. They are not sent to a server and will not automatically appear for public visitors on other phones.
- Large photos may exceed browser storage limits; use small images.
- This advertising manager is a working local prototype, not a commercial ad server.
