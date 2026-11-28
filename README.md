# infinite scroll mediawall

A collaborative, infinite-canvas photo wall. Visitors can submit photos, videos, and text — you approve what goes live. Your own personal content is stored privately and only visible when you're signed in.

**Live site →** [m4h33n7.github.io/Infinite-scroll-mediawall](https://m4h33n7.github.io/Infinite-scroll-mediawall/)

---

## How it works

| Who | What they see | What they can do |
|---|---|---|
| Anyone | Approved public submissions | Submit a photo, video, or text |
| You (admin) | Everything + your private photos/videos | Approve or reject submissions |

The wall is an infinite canvas — drag to explore, scroll to pan.

---

## Tech

- Vanilla HTML/CSS/JS — no build step, no framework
- [Supabase](https://supabase.com) — database, file storage, and authentication
- GitHub Pages — hosting

---

## Admin access

Click the small `◎` button in the top-right corner of the live site, enter your email, and use the magic link sent to your inbox. Once signed in, your private content appears on the wall and a moderation queue shows pending public submissions.

---

## Adding your private content

Upload photos and videos directly to the **`private`** bucket in your Supabase project (Storage → private). They will only appear on the wall when you are signed in.

---

## Project structure

```
index.html   — the entire app (wall, upload form, admin auth, moderation queue)
```

Backend schema lives in Supabase (submissions table + media/private storage buckets).
