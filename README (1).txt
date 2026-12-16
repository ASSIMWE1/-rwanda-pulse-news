RWANDA PULSE NEWS — SUPABASE CONNECTED FRONT-END

This package keeps the uploaded RWANDA PULSE design, style.css and gorilla logo.
It replaces local browser storage with Supabase Database, Auth and Storage.

FOLDER CONTENTS
index.html
assets/style.css
assets/app.js
assets/images/gorilla-logo.jpg
admin/login.html
admin/dashboard.html
admin/add-news.html
admin/manage-news.html
admin/edit-news.html
admin/advertisements.html

IMPORTANT BEFORE TESTING
1. The Supabase project URL and publishable key are configured in assets/app.js.
2. Never put a Supabase service_role or secret key in website files.
3. Sign in at admin/login.html using the admin email and password created in Supabase.
4. The signed-in user must have app_metadata.role = admin. The role must be set in Supabase Auth app metadata, not user-editable user metadata.
5. Supabase tables and policies must exist:
   public.news: id, title, category, content, image_url, published, created_at
   public.advertisements: id, company_name, title, message, image_url, website_url, ticker_message, active, created_at
6. Storage bucket: news-images. It must be public for visitor image display, while upload/update/delete policies restrict writes to admin.
7. The app uses Supabase JS from jsDelivr CDN and needs internet access.

RUNNING
For a real online website, upload the folder to a static host such as Netlify or Cloudflare Pages.
Do not rely on Android local-file preview for Supabase Auth redirects or reliable shared public access.
The login page is admin/login.html.

SECURITY
The publishable key is intended for browser use. Database Row Level Security policies are the security boundary.
Do not expose secret/service_role keys.
The app checks the admin role in app_metadata and database/storage policies must also enforce it.

LIMITATIONS / VERIFICATION
This package has been syntax-checked and its ZIP archive verified. It has not been deployed or tested against your live Supabase project.
If your SQL schema or RLS policies differ from the list above, operations may return errors.
