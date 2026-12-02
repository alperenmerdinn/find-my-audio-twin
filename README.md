# Find My Audio Twin 🎧

**Live:** https://findmyaudiotwin.fun

Spotify Wrapped 2026 introduced *Audio Twin*: it tells you the country, age and star sign of the listener whose taste is closest to yours, plus two artists you both love. It never lets you actually meet them.

**Find My Audio Twin** closes that gap, in two ways:

1. **Audio Twin:** both twins enter what their Wrapped showed them; when the two descriptions mirror each other, they are matched and can chat anonymously under random nicknames.
2. **Music twin, worldwide:** upload your Wrapped "Top artists & songs" screen. It is read on your phone (OCR, never uploaded), scored against everyone on the site, and you see your closest matches anywhere in the world with a % score. Tap "Message" on anyone you share music with and the chat opens right away, with what you share shown at the top.

<p>
  <img src="screenshots/0-home-v3.png" width="240" alt="Home">
  <img src="screenshots/4-music-twin-matches-v3.png" width="240" alt="Closest music twins with match scores">
  <img src="screenshots/5-chat-shared-v3.png" width="240" alt="Chat showing what you share">
</p>
<p>
  <img src="screenshots/1-form-en-v2.png" width="240" alt="Sign-up form">
  <img src="screenshots/2-waiting-v2.png" width="240" alt="Waiting for your twin">
  <img src="screenshots/3-chat-v2.png" width="240" alt="Anonymous chat">
</p>

## Highlights

- **Mutual matching:** A's "me" must equal B's "twin" and vice versa, and both must name the same two shared artists (order, case, spacing and accents ignored; works in any script).
- **Anonymous by design:** no sign-up, no email. Every visitor gets an anonymous session and a server-generated nickname. Nobody can read anyone else's entry; only matched pairs can see each other's messages.
- **Screenshot reading in the browser:** Tesseract.js reads the Wrapped screen on-device; only the extracted artists, songs, genre and minutes are stored.
- **Similarity score:** rank-weighted shared artists (60%), shared songs (20%), genre (10%) and minutes listened (10%), computed in Postgres.
- **Direct chat, block & report:** message anyone you share an artist or song with; blocking deletes the chat and hides both people from each other.
- **Unread notice:** a banner on return shows new messages and new chats; each chat shows its unread count.
- **Real-time chat** with spam rate-limiting and a one-tap "delete all my data".
- **10 languages for every feature** (EN, TR, DE, ES, FR, IT, PT, NL, PL, AR incl. right-to-left), picked automatically from the browser; country names localised via the browser's Intl API.
- **18+ only**, matching Spotify's own eligibility rule for Audio Twin.

## Tech

| Layer | Choice |
|---|---|
| Frontend | Single-file vanilla HTML/CSS/JS, mobile-first; Tesseract.js for on-device OCR |
| Backend | Supabase (Postgres, anonymous auth, Realtime) |
| Security | Row Level Security, `SECURITY DEFINER` RPCs for matching, no direct table access to entries |
| Hosting | Netlify, deployed on every push |

## About

Designed and built by [@alperenmerdinn](https://github.com/alperenmerdinn). The source code is private.

Not affiliated with Spotify. "Spotify" and "Wrapped" are trademarks of Spotify AB.

© 2026 alperenmerdinn. All rights reserved.
