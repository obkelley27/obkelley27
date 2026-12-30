# O'Marion K

I build AI assistants that run on my own machines.

Two of them live in my apartment. **Jane** runs on a MacBook Air, **Brenda** on an 8 GB Mac mini. Between them they handle voice, messaging, files, video, home automation, and an offline library of 130 GB of Wikipedia, textbooks and reference material, so they answer with the internet switched off.

What I'm publishing here:

| Repo | What it is |
|---|---|
| **agent-desk** | Runs several AI models at once: one lock per model, jobs fail over instead of stalling |
| **selfcheck** | A nightly self-test harness that reports pass and fail counts |
| **shelf** | The builder behind the offline knowledge library |
| **pane-kit** | The pane convention both assistants' interfaces are built on |

No degree. I learned by building, breaking, and rebuilding, and everything above runs every day.

If you're wiring up more than one model, start with **agent-desk**. That's the part nobody has published well yet.
