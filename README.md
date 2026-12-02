# Dusk Town - how to put it online and use it (simple version)

Dusk Town is a 3D detective game. Rose Whitfield is missing. Students drive around the town of Bandar Senja,
talk to people, answer questions to earn clues, face the gang, and find Rose before midnight.

## The files you upload (3 files + the portraits, textures, audio and voices folders)
| File | What it is |
|---|---|
| `index.html` | The student game |
| `teacher.html` | Your control page |
| `peerjs.min.js` | The small helper that lets students connect to you (same one Midnight Files uses) |
| `audio/` (v4.2) | Music and background sounds (about 5 MB) |
| `voices/` (v4.2) | Real character voices (grows as you make more with the Sound Maker) |
| `sound-maker.html` (v4.2) | Your page for making more voices (your key is never stored in it) |

## Put it online (GitHub Pages, same as EduStrike)
1. On GitHub, create a new repository (for example `dusktown`). Set it Public.
2. Click **Add file > Upload files** and drag in the 3 files. Press **Commit changes**.
3. Go to **Settings > Pages**. Under "Branch" choose `main` and `/ (root)`. Press **Save**.
4. After a minute your game is at `https://YOUR-NAME.github.io/dusktown/` (teacher page: add `teacher.html`).

## Every lesson
1. Open `teacher.html` on your laptop. Keep this page open all lesson (if you close it, every student locks).
2. Choose your settings (see below), then press **Copy student link** and put it in Google Classroom, or tell students the room code.
3. Press **Open game**. Students type their first name and play. Use **Pause** or **Close** at any time.
4. When class ends, press **Download CSV** for the results.

## Settings (all on the teacher page)
| Setting | Choices |
|---|---|
| Play mode | Solo / Teams (v4.1: shared case, jobs, team race - see below) / Free play (students pick Quick or Episodes) |
| Version | Quick Case (one 25-minute session) / Episodes (4 parts, progress saved on that student's Chromebook) |
| Darkest ending | Gentle (Rose always safe: endings A, B, C) / Tense (can stay open: A, B, D) / Full (sad ending possible: A, B, E) |
| Clock | Relaxed (time moves only while driving) / Normal |
| Lesson language | English only / English + BM (BM shown only on Bahasa and Sejarah questions) |
| Graphics | Auto / Low / Medium / High |
| Sound | v4.2: real music (day / night / chase / endings), background sounds, real voices (more coming) and better effects. Teacher page: "Sound for the whole class" On / Low / Off. Each student still has a Sound button (they can only go quieter than the teacher). Use headphones in class. |
| Voices | Each student has a Voices button (On / Off). Characters and questions are read aloud. |
| Realism level | 0 Calm (no weapons), 1 Action (default: fists, bat, taser, smoke), 2 Real (+ pistol and shotgun, gangsters shoot back, car damage), 3 Full (+ blood, warning card) |
| Weapons (v4.0) | On / Off. Off = no weapons at all for the whole class (torch and first aid stay) |
| Per student level | Change one student's level in the table at any time |

The student's detective work decides the ending **inside** the limit you set: good evidence and catching the villain's lies give the best ending.

## Controls (v4.0)
| Key / mouse | What it does |
|---|---|
| Click the game | Mouse look: move the mouse to look around (Esc gives the mouse back) |
| W / S, A / D | Walk forward / back, step left / right (arrow keys turn) |
| Left click / Right click | Use weapon / aim |
| 1-5 or mouse wheel | Fists, bat, taser, pistol, shotgun (only the ones found and allowed) |
| R / G / L | Reload / smoke grenade / torch |
| Z / Shift / C / E | Sneak / run / car in-out / talk |
Weapons only work on gangsters. Aiming at other people shows "Hold fire" and nothing happens.

## What students learn
Every clue is a question: English reading and vocabulary, maths and logic, Bahasa Malaysia, Sejarah, geography, science.
A wrong answer is never a dead end: hint, then one wrong choice removed, then the answer is shown. There is an exit ticket (3 questions) and
a "Practise next" list at the end. The CSV shows clues, questions right first time, hints, minutes and exit ticket per student.

## Limits (please read)
- Needs internet. Strict school networks can block PeerJS (the connection helper). Test once at school.
- Teacher control is "soft": it locks the game page. A student who really tries can bypass it (same as Midnight Files).
- Saved progress lives in that browser. A different Chromebook or cleared browser = no save.
- Not yet tested on a real Chromebook: see HANDOVER.md.


## Team play (v4.1)
1. Set **Play mode = Teams** and press **Open game**. Students join and wait on a "waiting for a team" screen.
2. Choose Teams of 2, 3 or 4 and press **Make teams**. Teams are named after colours (Red, Blue...).
3. Each student picks a job: **Detective** (free hints, catches lies), **Scout** (sees clue places, hears gangsters), **Guard** (tougher, stronger, fast revive), **Driver** (faster car, more smoke, 3 passenger seats). Anyone can still do anything. Change a job in the table if needed.
4. Teammates share ONE notebook, ONE clock and ONE ending. They see each other in town (team colour + name tag), can ride in each other's cars (C) and revive each other (E). Other teams appear in their own colour.
5. Weapons never hurt other students ("Hold fire").
6. At the end, the team votes on who took Rose. Watch the **Team race** box: points for clues, pins, lies caught, right answers, the ending and solving first.
- Students who join late go into the smallest team. To move a student, type the team name in their row.
- **New team cases** starts the case again for every team (teams and jobs stay). Making new teams also starts new cases.
- Keep your teacher laptop awake, plugged in and on the WiFi: in team play every message goes through it.
