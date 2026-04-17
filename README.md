# RentEase

A rental listing platform for Sarawak, Malaysia.

## Structure

```
rentease/
├── index.html      ← Public listing page (share this URL)
├── admin.html      ← Admin dashboard (keep this URL private)
├── style.css       ← Shared styles
└── README.md
```

## Setup

1. **Change your WhatsApp number** in `index.html`:
   ```js
   const ADMIN_WA = '60123456789'; // Your number with country code, no +
   ```

2. **Change admin password** in `admin.html`:
   ```js
   const ADMIN_PASS = 'rentease2025'; // Pick a strong password
   ```

3. Deploy to Netlify by dragging the folder, or push to GitHub and connect.

## Admin Access

Visit `yoursite.netlify.app/admin.html` — keep this URL private.

## How It Works

- You add listings via admin dashboard (with broker details that only you see)
- Users browse `index.html`, click a listing to see 360° panoramic photos
- They tap "Book a Visit" or "Chat on WhatsApp" → auto-sends Property ID to your WhatsApp
- You look up the ID in admin dashboard to get broker contact, then coordinate the visit

## Image Hosting

For 360° panoramic images, host them free on:
- [Cloudinary](https://cloudinary.com) (recommended)
- [ImgBB](https://imgbb.com)
- [Imgur](https://imgur.com)

Then paste the direct image URL into the listing form.
