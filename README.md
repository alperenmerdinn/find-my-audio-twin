# Find My Audio Twin 🎧

**Live:** https://findmyaudiotwin.fun

Spotify Wrapped 2026 introduced *Audio Twin*: it tells you the country, age and star sign of the listener whose taste is closest to yours, plus two artists you both love. It never lets you actually meet them.

**Find My Audio Twin** closes that gap. Both twins enter what their Wrapped showed them; when the two descriptions mirror each other, they are matched and can chat anonymously under random nicknames.

<p>
  <img src="screenshots/1-form-en.png" width="240" alt="Sign-up form">
  <img src="screenshots/2-waiting.png" width="240" alt="Waiting for your twin">
  <img src="screenshots/3-chat.png" width="240" alt="Anonymous chat">
</p>

## Highlights

- **Mutual matching:** A's "me" must equal B's "twin" and vice versa, and both must name the same two shared artists (order, case, spacing and accents ignored; works in any script).
- **Anonymous by design:** no sign-up, no email. Every visitor gets an anonymous session and a server-generated nickname. Nobody can read anyone else's entry; only matched pairs can see each other's messages.
- **Real-time chat** with spam rate-limiting and a one-tap "delete all my data".
- **10 languages** (EN, TR, DE, ES, FR, IT, PT, NL, PL, AR incl. right-to-left), picked automatically from the browser; country names localised via the browser's Intl API.
- **18+ only**, matching Spotify's own eligibility rule for Audio Twin.

## Tech

| Layer | Choice |
|---|---|
| Frontend | Single-file vanilla HTML/CSS/JS, mobile-first |
| Backend | Supabase (Postgres, anonymous auth, Realtime) |
| Security | Row Level Security, `SECURITY DEFINER` RPCs for matching, no direct table access to entries |
| Hosting | Netlify, deployed on every push |

## About

Designed and built by [@alperenmerdinn](https://github.com/alperenmerdinn). The source code is private.

Not affiliated with Spotify. "Spotify" and "Wrapped" are trademarks of Spotify AB.

© 2026 alperenmerdinn. All rights reserved.
