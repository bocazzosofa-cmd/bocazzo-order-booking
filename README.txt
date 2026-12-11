BOCAZZO EXHIBITION ORDER BOOKING WEBSITE

This is the website source folder. The app is designed for a Vercel static deployment and uses your existing Supabase project.

IMPORTANT BEFORE DEPLOYING
1. Open config.js in Notepad.
2. Replace PASTE_YOUR_SUPABASE_PROJECT_URL_HERE with your Supabase Project URL.
3. Replace PASTE_YOUR_SUPABASE_PUBLISHABLE_KEY_HERE with your Supabase Publishable Key (not a secret/service_role key).
4. Save config.js.

FILES
- index.html: website pages
- style.css: responsive black-and-gold design
- app.js: login, customers, orders, product management and Excel export
- config.js: Supabase connection settings

DEPLOYMENT
Upload these files to a GitHub repository, then import that repository into Vercel. Framework preset: Other. Build command: leave blank. Output directory: leave blank or use the project root as instructed by Vercel.

SECURITY
The browser uses only the Supabase Publishable key. Never put a Supabase secret/service_role key in this project. Supabase Row Level Security must remain enabled. The current database policies allow authenticated users to manage records, so keep the shared login credentials private.

NOTE
Product models already present in your Supabase products table will appear in the dropdown. They can be removed or replaced in the Products page when you confirm the exhibition-specific model list.
