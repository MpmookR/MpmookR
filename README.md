# Hi, I'm Mook 👋

### Design × Engineer. I take products from user research to shipped code.

I'm a design engineer with a product design background and an **MSc in Software Engineering (Distinction)**, based in London. I work AI-natively: Claude speeds up the build, and my engineering training decides what gets built, how it's structured and whether it's good enough to ship.

**[Portfolio](https://mooksportfolio.netlify.app/)** · **[LinkedIn](https://www.linkedin.com/in/puangpaka-rattana-4608981b2/)** · **[Email](mailto:mpmookr@gmail.com)**

---

## AI-native, engineered on purpose

| What I do | Where you can see it |
|---|---|
| **Design the system, then the screens.** Data model, layered architecture and matching logic, documented with diagrams. | SoPup: [system design](https://github.com/MpmookR/So_Pup/blob/main/docs/system_design.md) |
| **Test the logic that matters.** 137 passing tests cover the whole journey: a price change blocks payment on the old quote, a declined card charges nothing, and card details are never saved. | Cover: [`purchase.test.tsx`](https://github.com/MpmookR/business-insurance/blob/main/src/features/quote/purchase.test.tsx) |
| **Write the rules before the code.** The product spec, architecture and design rules live in the repo, so AI builds to them. | Ondo: [`CLAUDE.md`](https://github.com/MpmookR/ondo/blob/main/CLAUDE.md) and [`agent.md`](https://github.com/MpmookR/ondo/blob/main/doc/agent.md) |
| **Check the model's work.** When the AI says an interview is done, the server checks for the timing and safety answers first. | CarePath: [`route.ts`](https://github.com/MpmookR/CarePath/blob/main/src/app/api/questionnaire/turn/route.ts) |

---

## Featured work

### 🐶 [SoPup: safer dog socialisation on iOS](https://github.com/MpmookR/So_Pup)

<a href="https://mooksportfolio.netlify.app/projects/sopup"><img src="https://raw.githubusercontent.com/MpmookR/So_Pup/main/docs/images/cover.png" alt="SoPup iOS app screens" width="100%"></a>

My MSc final project: research, design, iOS app and backend, all built solo. It matches dogs by temperament and distance, and keeps puppies in a safer mode until they're ready to socialise.

- **Design:** interviews with dog owners, a prototype survey with 18 owners, then testing with 10 TestFlight users that led to a review system and a simpler homepage
- **iOS:** SwiftUI with MVVM, async/await, real-time chat, maps and push notifications
- **Backend:** a TypeScript REST API on Cloud Functions, layered into controllers, services and repositories, with Firebase sign-in tokens verified in middleware
- **Domain logic:** matches are filtered, scored and ranked by compatibility, triggers and distance. A puppy can't switch to Social Mode through the API until both core vaccinations are recorded
- **Stack:** Swift, SwiftUI, TypeScript, Node.js, Express, Firebase, MapKit

**[iOS code](https://github.com/MpmookR/So_Pup)** · **[Backend code](https://github.com/MpmookR/SoPup_CloudFucntion)** · **[System design](https://github.com/MpmookR/So_Pup/blob/main/docs/system_design.md)** · **[TestFlight](https://testflight.apple.com/join/duM8Wv9Q)** · **[Case study](https://mooksportfolio.netlify.app/projects/sopup)**

---

### 🥐 [Cover: business insurance, from first question to policy](https://github.com/MpmookR/business-insurance)

<a href="https://cover-sigma-snowy.vercel.app"><img src="https://raw.githubusercontent.com/MpmookR/business-insurance/main/doc/images/choose-cover.jpg" alt="Cover's step for choosing what to protect, with cards for customers and equipment" width="100%"></a>

A take-home assignment, designed and built in about 24 hours: a small bakery gets a quote, corrects a mistake and pays, without needing to know insurance terms. The quote and payment are simulated.

- **Design:** each cover starts with what it protects, then explains the insurance term, the limit and what isn't covered
- **Engineering:** pricing and validation kept separate from the interface, recovery from failed quotes and payments, and automated accessibility checks
- **Stack:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Zod, Vitest

**[Live demo](https://cover-sigma-snowy.vercel.app)** · **[Code](https://github.com/MpmookR/business-insurance)**

---

### ☕ [Ondo: design system and subscription shop](https://github.com/MpmookR/ondo)

<a href="https://ondo-hazel.vercel.app/"><img src="ondo-dark.webp" alt="Ondo in dark mode on a phone: the shop, an item page and the subscription box" width="100%"></a>

A two-day interview take-home that I rebuilt under my own invented brand and kept developing. The goal is to grow a customer's first box without hurting conversion.

- **Design:** UX audit, goal-based suggestions that each give a reason, and an A/B test plan with conversion as the guard rail
- **Engineering:** one tokens file drives every colour, size and theme, with 30+ component stories in Storybook, in light and dark
- **Stack:** Next.js, React, TypeScript, Tailwind CSS, Storybook

**[Live demo](https://ondo-hazel.vercel.app/)** · **[Storybook](https://ondo-designsystem.vercel.app/)** · **[Case study](https://mooksportfolio.netlify.app/projects/ondo)**

---

### 🩺 In progress: [CarePath](https://github.com/MpmookR/CarePath)

A hackathon idea I'm still developing: an AI interview that helps people with chronic pain prepare for a GP appointment. The model asks the questions and returns structured answers. Plain, readable code handles the safety checks and the pain-pattern logic.

---

## Toolkit

| | |
|---|---|
| **Design** | Figma, user research, usability testing, design systems, WCAG accessibility |
| **Web** | TypeScript, React, Next.js, Tailwind CSS, Storybook, Vitest |
| **iOS** | Swift, SwiftUI, MapKit, HealthKit |
| **Backend** | Node.js, Express, Firebase, Cloud Functions, REST APIs, Sanity CMS, ASP.NET Core |
| **AI** | Claude Code, OpenAI API with structured outputs, agent rules and specs |

## Education

- **MSc Software Engineering (Distinction)**, University of Westminster
- **Google UX Design Certificate**, Coursera
- **BBA Marketing**, Prince of Songkla University

---

**Open to design engineer, product engineer and product design roles in London.** [Say hello](mailto:mpmookr@gmail.com)
