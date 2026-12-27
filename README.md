## Lance Massey

Secondary-school teacher who builds and ships software — full-stack web apps, local AI tools,
and classroom apps. I care most about the parts that are easy to skip:
tests on the maths, accessibility, and writing down why a decision was made.

**Portfolio, on one page:** [tokkathedj.github.io](https://tokkathedj.github.io/)

### Selected work

**Amigo** · code private · [write-up](writing/believe-the-photograph.md) · [the desk coquí](writing/count-the-printed-rows.md)
A local-only AI assistant for my house: nothing leaves the building. Language models run on
a desktop GPU (Ollama), speech goes in and out locally (faster-whisper, Piper), and one chat
page works hands-free from a phone. Around it are a microcontroller on the desk (button, buzzer,
LED strip, motion sensor), a Raspberry Pi front door that wakes the desktop when it's needed
and covers for it with a small model, a smartwatch face, smart lights, and games for my kids.
The server is plain Python with no framework. Amigo keeps a dated engineering log of what
broke and why, and a self-check that catches the server freezing and restarts it. A status
page on the Pi says what needs a person (a missed morning step, an overdue backup, a broken
new app) and nothing leaves the house. A "ship it" list runs each deploy step from my phone,
then checks the live result.

**[Canopy HR](https://github.com/TokkatheDj/canopy-hr)** · [live demo](https://canopy-hr.vercel.app)
A complete HR platform: people records, hiring pipeline, onboarding, time off, timesheets,
simulated payroll and benefits, performance reviews, anonymous eNPS surveys, reporting.
Next.js 16, TypeScript, Prisma + PostgreSQL, Auth.js. Effective-dated job history, a
ledger for time-off balances, one approval engine for every request type, role checks
enforced on the server. CI on every push; light and dark themes, with zero axe-core
violations on every page, for every role, in both.

**[Paper Edit](https://github.com/TokkatheDj/paper-edit)**
Edit long-form video and podcasts by editing the transcript. Runs entirely on your own
machine — no cloud, no subscription, no account. Python, FastAPI, Whisper, FFmpeg; pytest suite.
Exporting a real 97-cut edit went from about 30 minutes to 4 once each cut decoded only its
own span — checked frame by frame against the old output (same frame count, every frame ≥ 49 dB PSNR).
It finds the "um"s Whisper tidies away: scored by time against a hand-marked recording, a
verbatim model caught 53 of 76 where Whisper caught 0 — after a guard stopped it looping
([findings](https://github.com/TokkatheDj/paper-edit/blob/main/FINDINGS.md#5-a-verbatim-model-finds-fillers-whisper-hides-22-oct-2026)).

**[Games Arcade](https://github.com/TokkatheDj/party-command-games)** · [play](https://tokkathedj.github.io/party-command-games/)
201 party, carnival and kids' games in one searchable catalog, no install. Every new app is
played each night by a test that waits, presses Start and plays on a phone and a tablet
screen; one that passes, and that a person has played, goes live in one tap
([why](writing/tests-that-play-the-game.md)). Its Math Worksheets
grade by mathematical *value*, not exact text — `2(x+3)` is accepted for `2x+6` — using a
small polynomial-equivalence checker with no libraries.

**[Math Tools](https://github.com/TokkatheDj/MathTools)** · [live](https://tokkathedj.github.io/MathTools/)
Interactive manipulatives for students: algebra tiles, balance scale, fractions, number line,
place value, probability. React, Vite, TypeScript, Tailwind. The balance scale solves for x
on either side, with fractions and negatives — and has the tests to prove it.

**[VR Math Rooms](https://github.com/TokkatheDj/vr-apps)** · [open on a Quest](https://tokkathedj.github.io/vr-apps/)
Three WebXR rooms for teaching in a Meta Quest headset: plot points and read off slope and
the line's equation, stand on y = mx + b and feel the hill change as m does, and sort a
month's expenses into 50 / 30 / 20 — which balances at $3,200 and $4,500 but never at
$2,400, where even the cheapest needs take 66% of take-home pay: the rule assumes slack.
A-Frame, one HTML file per room, no build step; walking blinks instead of gliding, to spare
stomachs. Checked by script on a real GPU: clicking (3, −9) plots (3, −9), above the floor.

Also: a phone app for a roadside-assistance business that shows which call channel actually
pays per hour worked, including drive time and dead runs (client work, private).

### Writing

**[Count the printed rows](writing/count-the-printed-rows.md)** — building a talking frog
for my sons with an AI when I'm not the expert: six times its confident answer didn't match the
part on the desk, and why my job was to be the one who checks.

**[The check that deleted everything](writing/the-check-that-deleted-everything.md)** — a
pre-commit safety check that ran inside the repository it guarded and recorded 1,794 files
as deleted, how it was caught before merge, why the first fix lasted two days, and fixing
it where it enters.

**[Every page said 200 OK](writing/every-page-said-200.md)** — auditing my own kids' apps:
two copies that drifted, six apps installing with a blank icon, a quiz that taught a rule
backwards, three dead tiles, and a risk I overstated, each with the check that now catches it.

**[Shipping on a teacher's schedule](writing/shipping-on-a-teachers-schedule.md)** — how a
one-page list, a Y/N runner and a weekly health check got a backlog of fixes across nine
projects live in one evening, and the twelve things that broke on the way.

**[Believe the photograph](writing/believe-the-photograph.md)** — three bugs from Amigo that
passed every test I had, what finally caught each one, and the thing my sons found in
one round.

**[The client is a kid](writing/the-client-is-a-kid.md)** — redesigning Amigo's face in one
evening: five versions tuned to my own taste, then one sentence from my son that pointed at
the reference I'd ignored, and what that changes about designing for students.

**[Three ways a working system stops working](writing/three-ways-a-working-system-stops-working.md)**
— a week of keeping Amigo's server up: crashes that were deploys, two safety nets switching
each other off, and an answer lost to a connection that died two seconds after a wake.

**[Tests that play the game](writing/tests-that-play-the-game.md)** — three checks said a
game was fine; playing it for fifteen seconds said otherwise. A nightly test that plays every new
app, the one-in-ten it first missed, and a cat voice that never made a sound.

**[Giving a game its voice](writing/giving-a-game-its-voice.md)** — a maths game for my
five- and three-year-old where Amigo had to sound like Amigo: his real voice recorded into
one file, the trim that turned "Hi" into "Oh", why whole lines beat stitched-on numbers,
and a deploy step that quietly vanished.

**[The test browser has no address bar](writing/the-test-browser-has-no-address-bar.md)** — every
check passed while a game's bottom row sat under a real phone's toolbar: the check that imitates
the phone, the four false alarms it raised first, and why a tool can cause the fault it reports.

**[The generators nobody could see](writing/the-generators-nobody-could-see.md)** — an
accessibility rule that didn't move the number, fourteen app generators a listing never showed,
moving nine of them to one place, and why every app looked and sounded the same.

**[The car that corrected its simulator](writing/the-car-that-corrected-its-simulator.md)** — a
robot car whose software passed 33 simulated checks before the kit arrived, the floor failures
that took it to 85, and the two times the simulator was too kind to catch anything.

**[The light that said yes](writing/the-light-that-said-yes.md)** — a Halloween porch show
where a light's cloud reported every colour while the strip stayed white, a restart that would
have saved the show's own colours as normal, and 87 groups greeted without stopping the show.

**[Player Two](writing/player-two.md)** — adding multiplayer to a kids' space game in a day: a relay
crash that a stand-in test hid, a laptop session's work one rebuild from being erased, a second device that
must never save over a kid's own game, and the failing tests that were the test's fault.

**[The second pass](writing/the-second-pass.md)** — re-reading two of my own public-records investigations
the way the other side would: nineteen corrections, a 2024 appeals ruling the brief had missed since July,
and why the one-paragraph summary was the worst place for an overclaim.

**[The test that counts](writing/the-test-that-counts.md)** — the first real play-test of the multiplayer: two kids on one
tablet found in minutes what about 1,500 checks hadn't, the same-afternoon fix and what it pushed out of
place, and the test count I had to correct.

**[Thirty-two green checks](writing/thirty-two-green-checks.md)** — my son said a game's enemy hive was broken
while all 32 of its checks passed: a bug one of the checks was protecting, one that no test had ever flown
into, and why the report came first.

**[Four learning apps, one engine](writing/four-apps-one-engine.md)** — a case study of the practice apps I
designed for my own classes, a teacher-test candidate and a preschooler: one shared engine, 70,800 generated
problems checked, and an AI tutor graded on 48 live replies without giving away an answer.
