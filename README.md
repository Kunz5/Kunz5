## I build systems that reach into the physical world

A rover that hunts for buried metal and marks where it found it. An AI agent that
runs on my own GPU and is trusted with write access to my real calendar and
inbox. The planning algorithms that decide where the rover should look next.

Hardware, firmware, and the software that has to survive contact with both.

---

### What I'm building

**[MineRoverX](https://github.com/Kunz5/mine-rover-x)** — a four-wheeled ground
robot that sweeps for buried metal, stops when it finds something, and drops a
marker. Custom chassis and rack-and-pinion sweep mechanism designed in Fusion 360
and 3D printed; ESP32 firmware; 42 host-side tests.

The detector module had no data output at all — its only signal was an audible
alarm — so I soldered onto its buzzer terminal and fed that into a GPIO. What
arrives there is an audio-frequency waveform, not a logic level, so the firmware
does **edge-density envelope detection**: count transitions with an interrupt,
integrate over 100 ms windows, and commit a detection only after the alarm has
sounded continuously for two seconds. The hardware limitation forced a better
design than a clean digital pin would have.

**[JARVIS](https://github.com/Kunz5/jarvis)** — a local-first AI agent. 5,500
lines of Python: a language model running on my own GPU through Ollama, ChromaDB
vector memory that survives restarts, a tool registry, and live Google Calendar,
Gmail and Drive integration.

The part worth examining is the **autonomy gate**. It decides whether an action
runs immediately, shows a draft first, or needs explicit confirmation — and it
decides by the *name of the tool being called*, never by the model's own opinion
of how risky the request was. A prompt injection that convinces the model it is
in "trusted mode" still cannot get `gmail_send` past it. There is a test
asserting exactly that.

**[sweep-planner](https://kunz5.github.io/sweep-planner/)** — interactive
coverage path planning for the rover. Getting from A to B is solved; covering an
entire *area*, provably, is not — and a sweep that covers 99 % of a minefield has
not scored 99 %, it has failed. Boustrophedon cellular decomposition against a
raster baseline and an inward spiral, measured on coverage, distance, turns and
overlap. **The textbook algorithm loses**, and the repo says so.

**[Discipline Cipher](https://github.com/Kunz5/discipline-cipher)** — a shipped,
installable app for tracking study and training against a levelling system with
63 achievements, skill trees and weekly stakes you commit to in advance. 26,000
lines of TypeScript, React and Supabase, native on iOS and Android via Capacitor.

Twenty-three tables with Row Level Security on all twenty-three. The client talks
straight to Postgres with no server-side API layer, so every access rule lives in
the database as a policy keyed on `auth.uid()` — one missing policy and that
table is readable by anyone holding the anon key, which ships in every browser
bundle by design.

Before publishing it I found the whole app was shipping as a single 2.4 MB
JavaScript file. Route-level code splitting and fixing a vendor chunk that was
hoisting 396 kB of charting library into the entry graph took initial JavaScript
from **2,422 kB to 705 kB** — 64 % less, gzipped, before first paint.

**[calendar-assistant](https://github.com/Kunz5/calendar-assistant)** — the
300-line CLI that became JARVIS. Type `physics revision 6-8pm friday`, get a
calendar event; type `submit math project by the 20th`, get a Google Task. Kept
public because the progression is the point.

---

### How I work

I test things that are inconvenient to test. The rover's firmware compiles and
runs against a stubbed Arduino HAL on a laptop, so its control logic is verified
before a board is ever flashed — that suite caught a state-machine bug in my own
rewrite where reversing away from an obstacle made driving forward into it legal
again.

Writing tests for JARVIS surfaced seven real bugs, including a function
documented as *"never raises"* that raised `ValueError` whenever the model
returned `"confidence": "high"`, and a time parser that resolved `"midnight"` to
20:00 because `"night"` is a substring of `"midnight"`.

I report results that go against me. The coverage planner comparison was
supposed to show the sophisticated algorithm winning. It didn't, so the README
explains why instead.

---

### Areas

`Embedded` ESP32 · Arduino · L298N · ultrasonic and IR sensing · interrupt-driven signal processing
`Mechanical` Fusion 360 · 3D printing · rack-and-pinion mechanisms · design for print
`AI` local LLMs via Ollama · vector memory · tool-calling agents · agent safety
`Algorithms` coverage path planning · A\* · cellular decomposition · state machines
`Web` React · TypeScript · Vite · Tailwind · Supabase / Postgres · RLS · PWA · Capacitor
`Languages` Python · C++ · TypeScript · JavaScript · Java · SQL

---

### Currently

Adding wheel-encoder odometry to MineRoverX so a planned sweep can actually be
executed and the **achieved** coverage logged against the **planned** coverage.
That comparison is the number that would make the whole thing real.

---

*Kunaal Nirmal Khanwani*
