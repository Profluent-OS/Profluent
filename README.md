# Profluent OS

> A private journal and a gentle community for people who feel unheard. Not therapy. Never diagnoses. Rules and people decide what is safe, not a model.

**Status:** Early front-end prototype. Most buttons and filters are demonstrations. There is no backend, no accounts, and no stored journal yet. See [What is built and what is not](#what-is-built-and-what-is-not).

- **Live demo:**[https://profluentos.vercel.a]
- **Feedback form:** Built into the demo (bottom of the page)
- **Wiki:** [https://github.com/Profluent-OS/Profluent/wiki]
- **Source code:** https://github.com/Profluent-OS/Profluent

> **Important:** Profluent OS is a reflection tool, not a healthcare or crisis service, and does not replace professional support. It does not diagnose or treat mental-health conditions. If you or someone near you is in danger, contact your local emergency services.

## Who it is for

- Teenagers, young adults, and adults who feel unheard, misunderstood, or isolated.
- People who cannot easily afford or reach professional mental-health support. In Nigeria, where this project is built, there are roughly 0.16 psychiatrists per 100,000 people.
- People who want somewhere private to write without having to explain themselves to anyone.
- People who find existing apps unsafe, noisy, or hard to use, including people with disabilities who are often overlooked in design.

Profluent OS is **not for anyone in crisis who needs immediate help**, and it does not replace a therapist, psychologist, or doctor. If you or someone near you is in danger, contact your local emergency services.

A typical user might be awake late at night with something on their mind, nobody nearby to tell, and no wish to be handed to a chatbot. They open the journal, write privately, and, if they want company, send or receive a kind letter or play a few notes with someone.

## Why it exists

More than 1 billion people live with a mental-health condition, and the world has about 13 mental-health workers per 100,000 people (WHO). Many apps that try to fill the gap have their own problems: open chat invites harassment, and some AI mental-health apps have been criticised for missing crisis signals. Profluent OS takes a quieter route: write privately, receive kindness, and never be handed to a chatbot in a crisis.

The project began with a simple question: **What happens when someone has something to say but feels nobody is listening?**

## What it does

| Feature | What it is |
| --- | --- |
| **Morning Confluence** | A private journal with a gentle reflection that reflects and asks, and never advises. |
| **Community** | Anonymous posts, virtual hugs instead of likes, and Reach Out and Timeline tabs. |
| **Letters of encouragement** | Kind words only, anonymous or named, screened before delivery. |
| **Play a note** | Turn-based call and response in music, with no free text. See [Play a note](#play-a-note). |
| **Safety by design** | Report button, rules against bullying and romantic contact, and planned separate spaces for teens and adults. |
| **A journey, not a score** | Stagnant, Turbulent, Profluent: a metaphor for movement, not a promise of a cure. |
| **Waitlist and feedback** | Working forms that email the author. |

## What makes it different

- **Rules and people decide what is safe, not a model.** Anything about self-harm goes to a person, never to an automatic reply.
- **A letter, not a chat.** No open chat means far less room for harassment.
- **Leaving because you are doing well is a success.** There are no streaks that punish a missed day.

## What is built and what is not

| Built in this prototype | Not built yet |
| --- | --- |
| Landing page, journal, community, letters, and reporting screens | Backend, sign-up, or real private-journal storage |
| Waitlist and feedback forms that send real emails | Real moderation queue and reviewer tools |
| Play a note demo with a simulated partner | Real people playing together, accounts, or safety enforcement |
| Scripted reflection (a demo, no AI) | Any AI-written reflection |
| Letters filter tested offline (results below) | The filter running in a live product |
| Music guide prototype (separate file, [ADD LINK or REMOVE]) | Music guide inside the main page |

Anything listed in the right-hand column is planned work. Nothing in that column should be assumed to work.

## Play a note

Instead of writing to a stranger, two people take turns playing short phrases of up to four notes. There is no free text, only notes and three set messages: “I liked that,” “Let’s keep going,” and “I need to stop.” Leave, Block, and Report are always visible.

In this prototype the partner is simulated: it answers your phrase in reverse, ending on C. A banner in the page says so. Nothing is saved, and no real person is on the other side.

Design rules for the real version (see the wiki):

- Turn-based, not live, so slow connections work and delay does not matter.
- Adults only at first, with teens in a separate, clinician-informed space later.
- Leaving or blocking takes one tap and needs no explanation.
- Corrections from the music guide stay private and are never shown to the other person.

## Music guide (prototype)

A small tool where you place notes on a grid and choose a key. A plain music-theory rule finds notes that fall outside the key and explains why in words, offers the two closest notes in the key, and lets you press **Keep mine** because a “wrong” note is sometimes on purpose. It never writes or changes your music unless you ask. No AI is used yet. If a language model is added later, it would only reword what the rule found.

## Letters filter: results and limits

The filter screens letters before delivery. It was tested once, blind, on 57 letters the author wrote and kept separate from the set used for tuning.

| Result | Outcome |
| --- | --- |
| Letters tested | 57 (39 harmful, 18 kind) |
| Correct overall | 51 of 57 (89.5%) |
| Harmful letters wrongly delivered | **4 of 39** (about 10%; with a sample this small the true rate could plausibly be about 4% to 24%) |
| Kind letters wrongly blocked | 2 of 18 |

The number that matters is the first one in bold, not the accuracy. A harmful letter that gets through costs someone; a kind letter that is blocked costs a little disappointment. Two of the misses were implicit self-harm letters, which is why a person will read letters from new accounts in any beta.

**Limits:** One author wrote both the tuning and test letters, the set is small, and nothing here shows how the filter behaves on other people's writing. See [Letters filter evaluation](ADD LINK). [ADD LINK to test data and results if you publish them.]

## Safety design

- Self-harm content goes to a person, not an automatic reply.
- Letters from new accounts are read by a person before delivery.
- No open chat. Play a note allows only notes and set messages.
- Report, block, and leave are always available.
- No streaks, guilt notifications, or endless loops.
- The page says clearly that it is not therapy and not medical advice.

The full table of what happens when something goes wrong is in the wiki: **Safety and failure handling**.

## Tech stack

HTML, CSS, and JavaScript in a single page; SVG for graphics; Web Audio API for sound; Figma for design; Vercel for hosting; and Web3Forms for the waitlist and feedback emails.

## Run it locally

No install is needed:

1. Download or clone this repository.
2. Open `index.html` in a browser.

The forms will say they are not connected until you add your own key (see below).

## Deploy and forms

1. Put `index.html` in a folder and import it on Vercel (or any static host).
2. Get a free access key from [Web3Forms](https://web3forms.com/) and replace `PASTE_YOUR_ACCESS_KEY_HERE` in `index.html`. The key is designed to be public.
3. Submit both forms once to test.

## Privacy

The forms collect an email address (waitlist) and optional written feedback. Submissions are sent to the author by email through Web3Forms. Nothing else is collected, and the journal does not store anything. To ask for your data to be deleted, contact [ADD YOUR CONTACT]. A full privacy page is [PLANNED / ADD LINK].

Please use the feedback form to discuss the design, not your personal health. Do not submit health details, journal entries, passwords, phone numbers, financial details, or other sensitive personal information.

## How AI was used

- **Building:** The author used Claude (Anthropic) as a coding assistant for the prototype, including the music guide, Play a note, and the forms. The author chose the design, rules, and features and directed every revision. A line-by-line human code review has not been done.
- **In the product:** None yet. The reflection is scripted, and the music guide uses plain rules.
- **Principle:** If AI is added, it gets a narrow job with a checker around it, and never makes safety decisions.

## Limitations

- Front-end only. Nothing is stored, and the buttons and filters are demonstrations.
- No testing with real users yet. Early feedback is being collected through the demo.
- The filter evaluation is small and written by one person.
- No accessibility audit yet.
- Not clinically reviewed. The self-harm response is based on published guidance and needs review by a clinician.

## Roadmap

- Collect and publish feedback from a small group of adults.
- Write the privacy page.
- Build a real backend with sign-up and a private journal.
- Run a wider letters-filter test with letters written by other people.
- Get clinician review of the self-harm response.
- Enable real Play a note sessions between adults, with moderation.
- Design a protected teen space with a clinician.
- Conduct an accessibility audit and publish an open first draft of the Fluents vocabulary.

## Research

The project draws on a 2025 study of why people stop using health apps (Lee and Park), a comparison with eight real products (Kooth, TalkLife, 7 Cups, Wysa, Slowly, Rosebud, Daylio, Day One), and published safety guidance. Fluents is the author's working vocabulary for emotional and engagement states, still a draft.

Sources: World Health Organization (*World mental health today*, 2025; *Mental health of adolescents*, 2025; COVID-19 brief, 2022), Common Sense Media, Orygen, and Stanford (#chatsafe).

## Feedback

Try the demo and use the feedback form at the bottom of the page. Please tell us about the design, not about your own health. [Open an issue](https://github.com/Profluent-OS/Profluent/issues/new) for bugs or ideas.

Profluent OS is a reflection tool, not medical advice.

## License

No license has been selected yet. Until one is added, the source is publicly visible but reuse is not granted under an open-source license.
