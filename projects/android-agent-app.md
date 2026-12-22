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
3. **Night, "Wake up to it done."** The first version (phone on a pillow) felt normal. Take 2: the same rooftop at night. Each finished job floats up as a sky lantern with its name, then the sky turns to dawn while the agent sleeps.

### Type
- Instrument Serif: headlines.
- Roboto Flex: body and inputs.

### Build plan (Compose)
- The story: one timeline per screen with Compose's animation APIs, springs, and Canvas for the drawings. Text stays real and translatable.
- The character: Rive, with states like waving, working and sleeping, switched by the app.
- Reduce motion: show the still scene.

## Sign-up and log-in: the agent's front door
A blue door with a marigold toran, a brass nameplate, a red letterbox and a diya on the step.
- **Sign up, "Make yourself at home":** your name appears on the nameplate as you type, your email drops into the letterbox as a letter, your password is a key turning in the lock, and on Create account the door opens and your agent waves.
- **Log in, "Welcome home":** your name is already on the nameplate, the bell rings as you type your email, the key turns, the door opens, the agent jumps, and notes from while you were away fan out.

## Main window
The approved chat layout with the agent as a character above its steps, a picture card that asks before booking, and a sky that follows the time of day (morning, afternoon, night).

## App icon
The agent's face on a sunrise glow with a small amber cut-out, plus a themed (monochrome) version for Android 13+.

## One more round before building (22 Dec)
Feedback: sign-up and log-in shared one idea (the door), and the night was too blue. So each now gets its own story:
- **Night, fireflies:** a warm room lit by a jar on the bedside table. Each finished job flies in through the window as a firefly with its name, and the jar glows brighter. The agent falls asleep beside it, and dawn comes in through the window.
- **Sign up, "Bring your agent to life":** paper pieces fly together into your agent as you type your name. Its eyes open at your email. During your password it squeezes its eyes shut ("I'm not looking!"). On Create account it jumps and says hi.
- **Log in, "It waited for you":** the agent sleeps on a cushion under a hanging lamp. One eye opens at your email, both at your password. On Log in it jumps ("You're back!") and its notes fan out.

Lesson: every screen in a flow needs its own story. Two screens with the same idea feel like one.
