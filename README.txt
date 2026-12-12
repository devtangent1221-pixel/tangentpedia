TANGENTPEDIA - NETLIFY + SUPABASE STARTER

Files:
- index.html: your existing TangentPedia site with a login/signup modal added.
- netlify/functions/username-login.js: username login handled server-side.
- netlify/functions/rawg-proxy.js: keeps the RAWG API key off the browser.
- netlify.toml: Netlify build and RAWG proxy routing.

IMPORTANT SETUP BEFORE DEPLOYING
1. In Netlify, import this project folder/repository.
2. In Site configuration > Environment variables, add:
   SUPABASE_URL = https://xzqipiaijfrcvfltecjk.supabase.co
   SUPABASE_ANON_KEY = your sb_publishable_... key
   SUPABASE_SERVICE_ROLE_KEY = your Supabase secret/service_role key
   RAWG_API_KEY = a newly rotated RAWG API key
3. Never put SUPABASE_SERVICE_ROLE_KEY or RAWG_API_KEY in index.html or share them in chat.
4. Set Supabase Authentication > URL Configuration > Site URL to your Netlify site URL.
5. Add your Netlify site URL to Supabase Redirect URLs (for example https://YOUR-SITE.netlify.app/**).
6. The profiles table must have RLS enabled. Its trigger should store the username from signup metadata.

NOTES
- Signup currently uses Supabase's confirmation email link (custom SMTP remains off).
- The login form uses one identifier field for either email or username.
- The username-login function needs the server-only service role key in Netlify.
- Add rate limiting/bot protection before a public launch.
