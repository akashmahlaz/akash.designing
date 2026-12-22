# Android agent app

A native Android AI agent (Kotlin, Jetpack Compose). You can add any model provider, including your own, and it can hand work to AgenticOS or a cloud session on your repo. Design canvas: https://claude.ai/artifact/RDHWygxM42Gahkumae5th5 (private to Akashdeep).

## Main chat: approved
"Cut-outs": lots of white space, ink black and one blue. Small cut-paper shapes are the only other colour. Your message is a black paper slip. The agent's thinking is a thin connected list of steps, with the live step morphing.

## Onboarding: the journey

| Round | Idea | Result | Why |
|---|---|---|---|
| 1 | Clean headlines, one shape as the full stop, Roboto Flex at its narrowest and widest | Rejected | Looked like every other AI app (generic) |
| 2 | "Patch bay": plug models and machines into the agent with cables | Rejected | Too technical. The user was only explaining the product, not asking for screens about it |
| 3 | "One day in your life": picture-book stories | **Approved** (morning and afternoon loved) | It makes you *feel* something |

### Round 3, approved
The feeling: **relief, your time is given back.** Each screen plays a short looping story.

1. **Morning, "Say it once."** You type "Book my Goa trip for Friday". The agent pops out of the bar, and a train ticket, the beach and Friday on the calendar fly out around it, then fold back in: "Booked for Friday". Chai steams in the corner under a sunrise glow.
2. **Afternoon, "Live your day. I'll do the rest."** A kite sways over a rooftop with the black water tank. The agent types on a tiny laptop and three jobs tick off.
3. **Night** - first version felt normal. Being redesigned with more creativity.

### Type
- Instrument Serif: headlines.
- Roboto Flex: body and inputs.

### Build plan (Compose)
- The story: one timeline per screen with Compose's animation APIs, springs, and Canvas for the drawings. Text stays real and translatable.
- The character: Rive, with states like waving, working and sleeping, switched by the app.
- Reduce motion: show the still scene.

## Next
Sign-up and log-in as stories, the app icon, then the main window in the same style.
