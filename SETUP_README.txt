SHOPSPHERE — INTEGRATED SYSTEM (ONE APP)

This package combines the Admin panel, Shopkeeper portal, public shop pages and QR generation in ONE web app.

Included:
- Admin login and shopkeeper signup/login
- Admin can view all registered profiles and all shops
- Admin can create a shop and assign it to a registered shopkeeper
- Shop active/pause status and publish/unpublish controls
- Shopkeeper can edit their assigned shop and products
- Public shop page by permanent slug URL
- Generate and download a unique QR PNG for each shop
- UPI ID is displayed on the public page with a UPI app link; ShopSphere does not collect/verify payments
- Responsive mobile layout

Not included yet:
- This is an integrated working starter, not a deployed public service.
- No automatic email invitations, image file upload, subscription billing, analytics, or custom domain setup.
- Product images currently use image URLs.
- QR points to the hosted app URL + ?shop=slug. Host first, then generate final QR codes.
- Test security and flows before using with real customers.

SETUP (PHONE OR COMPUTER)
1) Create a Supabase project at https://supabase.com.
2) In Supabase -> SQL Editor -> New query, paste all of schema.sql and Run.
3) Open index.html in a text editor. Find:
   PASTE_YOUR_SUPABASE_PROJECT_URL
   PASTE_YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
   Replace those two strings with Project URL and publishable/anon client key from Supabase Project Settings -> API.
   Never use or paste the service_role/secret key in index.html.
4) Save index.html.
5) Sign up your own account in the app. Confirm your email if Supabase asks.
6) In Supabase -> Authentication -> Users, copy your own User UID.
7) In SQL Editor run separately:
   update public.profiles set role='admin' where user_id='YOUR_AUTH_USER_UUID';
   Replace placeholder with your UID. Never promote an unknown user.
8) Host the folder as a static website (for example Cloudflare Pages direct upload). Upload index.html. The hosted URL becomes the base address for shop pages.
9) Log in as admin. Shopkeepers must first create accounts using Shopkeeper Signup. Then Admin can assign a shop to their account from Add shop.
10) Publish shop, keep status Active, generate QR from QR codes tab. Test by scanning with another phone before printing.

IMPORTANT
- Supabase Row Level Security is enabled by schema.sql. Do not disable it.
- The browser key is the publishable/anon key only. It is designed for frontend use when RLS is correctly enabled.
- Never expose database password, service_role key, or other secret keys.
- Free hosting/database plans have quotas and provider terms can change.
- If under 18, ask a parent/guardian to help with account ownership, business terms and receiving subscription payments.
