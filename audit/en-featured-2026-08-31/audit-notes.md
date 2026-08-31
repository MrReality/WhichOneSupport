# WhichOne English H5 — Featuring Readiness Audit

Date: 2026-08-31

## Audit scope

- Surface: `WhichOneSupport/en/index.html`
- Goal: assess whether the page accurately represents the current WhichOne product and works as supplemental material for an App Store featuring nomination.
- Captures: desktop hero plus mobile hero, options, accessibility, product notes, and footer.

## Overall verdict

The visual system is distinctive and polished enough to keep. The page should not be submitted as-is because its product story and several factual claims describe an older release. The highest-value current experience — the Agent turning conversational constraints into actionable choices and then handing them to playful decision games — is absent.

## Steps

### 1. Desktop hero — Good visual health, stale positioning

Evidence: `02-desktop-top.png`

Strengths:
- Strong black-cat identity, confident typography, clear warm palette.
- The hero explains the low-stakes decision problem quickly.

Risks:
- Highlights stop at solo decisions, built-in scenarios, party modes, iPhone/iPad, and multilingual support.
- No Agent, personalized memory, nearby recommendations, Apple Watch experience, or Plus-era product story.
- There is no App Store or TestFlight CTA for an editor to continue.

### 2. Mobile hero — Good responsive hierarchy

Evidence: `03-mobile-top.png`

Strengths:
- Hero reflows cleanly; headline, lead, pills, and artwork remain readable.
- Sticky brand navigation remains visually stable.

Risks:
- The language rail horizontally clips its last option and has no visible overflow cue.
- The selected language is conveyed visually but not with `aria-pressed` or equivalent state.

### 3. Built-in options — Healthy but over-weighted

Evidence: `04-mobile-options.png`

Strengths:
- The food/place/activity framing is concrete and easy to understand.
- Current screenshots are legible and match the brand colors.

Risks:
- This older option-generation flow receives more space than the newer smart decision flow.
- The page becomes very long on mobile, making the distinctive new feature easy to miss.

### 4. Care and accessibility — Strong direction, needs current facts

Evidence: `05-mobile-care.png`

Strengths:
- Accessibility is treated as a product quality rather than a footnote.
- High contrast, clear hierarchy, image alt text, landmarks, and reduced-motion CSS are present.

Risks:
- The page says five languages, while the current app supports eight: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, and Portuguese.
- Claims about larger text and device layouts should be backed by current screenshots or verification notes in the nomination.
- Interactive controls have hover styling but no explicit `:focus-visible` treatment.

### 5. Product notes — Factually stale

Evidence: `06-mobile-notes.png`

Risks:
- “An optional in-app purchase removes ads” is no longer an adequate purchase description.
- The page omits WhichOne Plus subscriptions, the separate permanent ad-free entitlement, Plus smart-decision benefits, premium animal heads, and Watch access.
- Privacy copy does not mention that Agent memory is kept on device.

### 6. Footer and legal links — Healthy

Evidence: `07-mobile-footer.png`

Strengths:
- Privacy Policy and Terms of Use are prominent and tappable.
- The page clearly distinguishes this introduction from formal App Store metadata and policies.

Opportunity:
- Add a direct App Store link and, for the nomination period, a public TestFlight link if available.

## Highest-impact updates before nomination

1. Add a concise “What’s new” section near the hero: conversational Agent, context-aware nearby/activity suggestions, on-device preference memory, and a direct handoff into WhichOne games.
2. Replace the hero artwork with current captures showing the Agent entry and one polished recommendation result. Add a Watch capture if the Watch experience is part of the submitted build.
3. Reframe the story as “understand the choice, narrow it down, then make the result playful,” rather than primarily “a collection of randomizers.”
4. Correct eight-language support and the purchase/privacy statement.
5. Add App Store/TestFlight and press-material CTAs. Apple accepts up to five supplemental URLs and specifically allows TestFlight, documents, files, and art assets.
6. Shorten the mobile page by combining older Options and Modes material; keep Mascot, Agent, Games, Party, Watch/accessibility, and boundaries as the main chapters.

## Suggested nomination angle

“WhichOne turns everyday indecision into a playful, personal flow. Its smart decision companion understands practical constraints, suggests an actionable direction, remembers preferences on device, and hands the final choice to tactile games built around a distinctive black-cat character. The update expands the experience across iPhone, iPad, and Apple Watch, with eight localizations, haptic feedback, large-text support, and group-friendly interactions.”

## Evidence limits

- This audit did not validate VoiceOver, keyboard traversal, Dynamic Type behavior inside the native app, or actual Watch hardware behavior.
- The H5 has no current Agent, Watch, Plus, or premium-animal screenshots, so those additions require fresh captures from the submitted build.
