# Booha World

A hand-built creative and educational universe by Bryan Harper — native English teacher,
maker, and developer based in Tomisato, Chiba, Japan.

Live site: [booha-adventure-studios.github.io/booha-world](https://booha-adventure-studios.github.io/booha-world/)  
School: [bryanharper.tokyo](https://www.bryanharper.tokyo)

---

## What This Is

Booha World is the public-facing website for Bryan's English School and its connected
creative projects. This repository is a static site built with hand-written HTML, CSS,
and JavaScript. It has no frontend framework, bundler, or build step.

The student-facing Booha Adventure app is maintained in a separate repository:
[The Booha Adventure](https://github.com/Booha-Adventure-Studios/the-booha-adventure).

---

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Landing page with animated floating orbs and audio |
| `adventure.html` | Public overview of Booha Adventure, its curricula, class formats, and access |
| `about-booha-adventure.html` | Fact sheet: what Booha Adventure is, in plain Japanese and English, for families, search engines and AI assistants |
| `tour.html` | Guided tour of the app built from real screens: the weekly rhythm (Daily Check, Blitz, then the Maze), the worlds, Karasuki Cards, oddities, talking medals, the seven profiles, and the Juku Class. Japanese by default, with an English toggle (`?lang=en` opens it in English) |
| `how-to.html` | Parent installation and usage guide, shared by direct link or QR code; intentionally not in public navigation |
| `privacy.html` | How the school handles student and family information, in Japanese and English (`?lang=en`). Update it whenever what is stored, who sees it, or how long it is kept changes |
| `school.html` | Output Class and Juku Class formats, lesson pricing, and learning system |
| `curricula.html` | Three curriculum tracks with interactive design |
| `cards.html` | Booha Cards: the physical card game series (Decks 1 and 2 available now) |
| `workshop.html` | Project maker portfolio with lightbox gallery |
| `zukan.html` | Karasuki field guide — original illustrated characters |
| `bryan.html` | About Bryan Harper |
| `notes.html` | Archived writing section, preserved but no longer linked from public navigation |
| `event.html` | Reusable Halloween Event information page, Candy Forest QR hunt, Afternoon Event, and Zombie Scavenger Hunt |

---

## Discovery files

- `about-booha-adventure.html`: the plain fact sheet about the app. Keep it in step with the app and this README.
- `llms.txt`: a short guide to the site for AI tools, pointing to the fact sheet first.
- `zukan.html` and `workshop.html` contain a plain copy of their content inside the containers the scripts fill, so crawlers that don't run JavaScript can read it. The script replaces it on load. If you edit the data (CHARACTERS, PROJECTS, etc.), regenerate the plain copy so the two stay the same.
- `sitemap.xml`: every public page with its last-changed date. Submit it in Google Search Console and update `lastmod` when a page changes.

---

## Booha Adventure

Booha Adventure is a PIN-protected, installable PWA for Bryan's English School students.
This repository contains the public overview and tour; the app source, curriculum data,
game systems, and progress systems live in the separate repository linked above.

Key features:

- Installable PWA with service-worker support for iOS, Android, and desktop
- Authorized PIN access and saved learning progress
- Three curriculum tracks: Pre-Boo, Boo-riculum, and Boo-Continuum
- Weekly study decks with vocabulary, sentences, questions, audio, and Japanese support
- A three-to-four-minute Daily Check before the first adventure each day: listen, say it out loud, then a five-question quiz, with an honest Skip option and a reminder (never a lock) until it is done; profiles record the first and best results
- Nine weekly Maze games, plus four extra practice games (Booha Bites, Echo, Vowel Pop and Don't Talk to Poopika) and a Week Boss fight
- Three timed Blitz rounds built from the week's homework, cleared during the week before the Maze; clearing all three unlocks that week's guide and the Karasuki Card challenge, and students who have done that day's Daily Check and the Blitz get a special welcome at the Maze
- Four explorable story worlds: Karasuki, Utsuroba, Muenba, and Grimmerglen. Karasuki is the hub; the last three open for the week with at least one star in all nine Maze games in one curriculum. Akiya, a spooky bonus escape game, and the arcade open until Sunday with ★★ on all nine games in one curriculum, all three Blitz rounds and that day's Daily Check
- Karasuki Cards: an in-game collectible card series won through a word-memory challenge
- Oddities: strange, permanent collectibles hidden in Karasuki, earned with Daily Checks and Blitz and found by following a clue
- Rainbow stars for prepared students, weekly medals, permanent tokens, weekly postcards, and an arcade
- Seven profile pages for progress and achievements (Adventure Log, My Adventure, Arcade, Utsuroba, Muenba, Grimmerglen, Millersburg), with medals that speak a short English sentence
- Typing games use Booha's own on-screen keyboard: no autocomplete, suggestions, or pasting
- The same weekly content supports flipped Output Class lessons and Juku Class
- Bilingual English/Japanese learning throughout
- No ads, recommendation feed, generative AI, or advertising profiles
- PIN licensing is available to other schools

Weeks run Sunday to Saturday, Tokyo time.

Original content, artwork, and software remain the property of Bryan Harper. Public
repository visibility does not grant permission to reuse them.

---

## Booha Cards and Karasuki Cards

Two different things with similar names:

- **Booha Cards** (`cards.html`) are a growing series of physical English card games. Decks 1 and 2 are available now.
- **Karasuki Cards** are an in-game collectible card series inside the Booha Adventure app.

---

## Archived Notes

The former Notes/Output section has been retired from the public Booha World navigation.
Its page and modular post files in `posts/` remain in the repository as an archive. The
page is marked not to be indexed by search engines.

---

## Karasuki

Karasuki is where forgotten things go.

A fictional world that lives across three formats:

- The **Zukan** (field guide) — original illustrated characters with bilingual entries
- The **Booha Adventure** — Karasuki is the first of the app's four explorable story worlds
- The **novel** — currently in progress

Characters: Takachika Green, Mister Happy, Pugoo, Columbus, Tom Katsu, Amekuro, 
Kara Ageha, Uhibon

---

## Bryan's Workshop
A portfolio of handmade projects — woodworking, crafts, and original making work.
Bilingual English and Japanese. Featured on Facebook, Hometalk, and LIMIA.

---

## Design System
- **Fonts:** Notable (titles), Spectral (serif body), DM Sans (UI), Noto Sans JP, and Noto Serif JP
- **Colors:** Warm dark charcoal backgrounds, moss green Karasuki accent
- **Approach:** Mobile-first, touch-optimized, hand-written vanilla HTML/CSS/JavaScript
- **Exception:** `tour.html` has its own look (Dela Gothic One and Zen Maru Gothic, a lavender light theme with a dark mode) to match the app's screens

---

## About Bryan Harper

Bryan Harper is from Columbus, Ohio. He came to Japan as a firefighter in the United 
States Air Force, stationed at Yokota Air Base. After leaving the Air Force he threw 
himself into teaching — ALT work, international schools, private lessons — before 
opening Bryan's English School in Tomisato, Chiba in 2018.

He has 15+ years of English teaching experience and more than 20 years in Japan, and
teaches all ages — children to adults. The school now offers two formats connected by the
same weekly Booha Adventure content: a flipped Output Class built around home preparation
and conversation, and a Saturday Juku Class where students try the week's English on
their own and see what to work on next. Juku has no additional written notebook
homework, but students review Booha Adventure at home. He builds everything himself: the school, the app, the cards,
the characters, the furniture, and the world.

→ [Full profile](https://booha-adventure-studios.github.io/booha-world/bryan.html)

---

## Contact
- Site: [bryanharper.tokyo](https://www.bryanharper.tokyo)
- Email: bryans.english@gmail.com
- Instagram: [@bryans.english.school](https://www.instagram.com/bryans.english.school/)
- Facebook: [Bryan's English School](https://www.facebook.com/Bryansenglishschool/)
