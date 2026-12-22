# Our design mindset

Written on 22 Dec 2026, after three rounds on the Android agent app's onboarding. These are the rules that came out of it.

## 1. Feeling first, features never
People don't remember features, they remember how a screen made them feel. Every screen starts with one sentence: *what should the person feel here?* For the agent app the answer was **relief: your time is given back.**

If a screen explains how the tech works (models, machines, cables, endpoints), it has already failed. That belongs in Settings, not in the first minute.

## 2. One human idea per screen
Every screen tells one small story, with a beginning, a middle and an end. OpenAI's Skydive page does this: a voice bar opens into a little world, work happens, and it all folds back. One story, on a loop.

## 3. Our own world, not a generic one
Use moments people actually live: morning chai, a kite on the rooftop next to the water tank, a Goa trip on Friday. Sarvam showed that a product can feel Indian and premium at the same time. Generic stock moments make generic products.

## 4. Give the product a face
A small character makes people care. skydive.com gives each agent a felt-puppet face and a name. Our agent is a small blue cut-paper shape with two eyes: it pops out when you ask, types while you live your day, and sleeps when the work is done.

## 5. Clean is not the same as plain
Lots of white space, few colours, big type: yes. Empty and forgettable: no. Clean means nothing extra, not nothing special. Creativity lives in the idea and the motion, so the layout can stay calm.

## 6. Type that speaks
- A serif with character for headlines (we use Instrument Serif), like Anthropic and Sarvam do.
- A clean, flexible sans for everything you read or type (Roboto Flex).
- One italic word in colour can carry the emotion of a whole headline.

## 7. Motion tells the story
- Things grow out of where the user acted (the input bar), then return to it.
- Springy, physical motion, never linear slides.
- Every animation has a still version for people who turn on Reduce motion.

## 8. Research like a designer, not a reviewer
Before designing, open the best products in the space and ask for each one: *what is the one idea, and what feeling does it give?* Don't copy the look. Steal the reason it works.

## 9. Don't add what wasn't asked
When the user explains how the product works, that is context, not a brief. Ask before turning an explanation into screens.

## 10. Build it for real
Every design has to be buildable natively. For Android: Jetpack Compose animations for the story (timelines, springs, Canvas), Rive for a living character with states, Lottie for recorded clips. If it can't be built, it isn't a design yet.

## Checklist before showing a design
- [ ] Can I say the feeling in one word?
- [ ] Does each screen tell one story?
- [ ] Is there anything a non-technical person won't understand?
- [ ] Would this look the same in any other app? If yes, start again.
- [ ] Does it still work, still and calm, with Reduce motion on?
