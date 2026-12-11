ATONIA CARE WEBSITE — STATIC FILES
==================================

What this is
------------
38 ready-to-host HTML pages, one per page of the site, plus logo-mark.png,
sitemap.xml and robots.txt. Every page is complete HTML (no build step), with
its own title, search description, canonical link and social-sharing tags.
The home page carries Organisation details for Google (schema.org).

How to put it live
------------------
1. Upload every file in this folder to the root of www.atoniacare.com
   (any host works: cPanel/FTP, Netlify, Cloudflare Pages, Vercel, etc.).
2. Submit https://www.atoniacare.com/sitemap.xml in Google Search Console.
3. If moving from the current WordPress/Elementor site, ask your developer to
   redirect old URLs (e.g. /about-us/, /contact-us/) to the new pages.

Forms: referral and contact
---------------------------
Both forms email info@atoniacare.com through FormSubmit (formsubmit.co),
a form-to-email service that needs no account.
- ACTIVATE IT: the first time someone submits a form on the live site,
  FormSubmit sends an activation email to info@atoniacare.com. Click
  "Activate Form" in that email. Until then, nothing is delivered.
- If sending fails (for example before activation, or if the visitor is
  offline), the page offers to open the message in the visitor's own email
  app, addressed to info@atoniacare.com.
- To change the address or the service, edit FORM_TO / ENDPOINT in the
  <script id="site-js"> block (it is the same in every page).
- FormSubmit is a free third-party service. The referral form only asks for
  initials and area, which keeps risk low, but for health and social care
  data you may prefer a provider with a UK GDPR data processing agreement
  and UK/EU hosting (e.g. Formspree, Jotform EU or your own server).

Careers applications go to recruitment@atoniacare.com (email link on
careers.html).

Analytics
---------
The old site used Google Tag Manager. The new site has no tracking, and
cookies.html says so. If you add analytics, add a cookie consent banner first
and update cookies.html.

Confirm before launch
---------------------
- Ofsted wording: each children's home / supported accommodation setting must be
  registered before the site describes it as Ofsted-regulated.
- Leadership names and roles on about.html.
- Policy commitments: same-working-day referral acknowledgement, complaints
  timescales (3 working days / 28 days), 24-hour on-call, office hours.
- ICO registration ZB673465 is shown on privacy.html and in the footer: keep the
  registration renewed each year so it stays current.

Editing
-------
Edit pages in any HTML editor, or ask Claude to change the source and
re-export. Styles are inside each page, so a change to the look needs to be
made on every page; re-exporting from the source keeps them in step.
