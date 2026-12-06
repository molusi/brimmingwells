# Brimming Wells website

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole website: all styles, drawings and scripts are inside this one file |
| `thanks.html` | The page visitors see after sending the booking form |
| `favicon.svg` | The small icon in the browser tab |
| `README.md` | These notes. Leave it in the folder or delete it, either is fine |

There is no image folder. The well, the desk scene and all the icons are drawn in code, so the site loads fast and stays sharp on every screen.

## Before going live

1. In `index.html`, search for `071 555 0123` and `hello@brimmingwells.co.za` and replace them with Beth's real WhatsApp number and email.
2. Delete the line that says "Sample contact details, to be replaced before going live."
3. Optional: add Beth's social media links next to the hashtags.

## Deploy on Netlify (same way as tharinurses.co.za)

1. Go to app.netlify.com and choose **Add new site → Deploy manually**.
2. Drag the whole `brimming-wells` folder onto the page.
3. Under **Domain management**, add the custom domain once it's registered (for example at Domains.co.za).

## Booking form

The form uses Netlify Forms, so it works with no extra code once the site is on Netlify.

- Submissions show up in Netlify under **Forms → booking**.
- To have each one emailed to Beth, go to **Site configuration → Notifications → Emails and webhooks → Form submission notifications** and add her email address.
- A hidden spam trap field is already included.
- If the site is hosted anywhere other than Netlify, the form won't send and needs a different form service.

## Scripture

The site's verses are from the World English Bible (WEB), which is in the public domain and free to use. Matthew 15:13 is in the NIV, as Beth chose it.
