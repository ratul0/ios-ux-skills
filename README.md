# iOS UX Skills

Agent skills for designing and reviewing **SwiftUI iOS apps**. They encode senior mobile UX heuristics plus current Apple HIG (iOS 26, Liquid Glass on navigation — not content).

Install on Cursor, Codex, Claude Code, and other agents that read `SKILL.md`:

```bash
npx skills add ratul0/ios-ux-skills
```

Or clone into a project:

```bash
git clone https://github.com/ratul0/ios-ux-skills.git
```

The `npx skills` CLI discovers every `skills/*/SKILL.md` in this repo.

## Wave 1 — screens you ship

| Skill | Use when |
|---|---|
| [ios-senior-ui-polish](skills/ios-senior-ui-polish/SKILL.md) | Any screen looks basic, flat, or “correct but unfinished” |
| [ios-home-screen](skills/ios-home-screen/SKILL.md) | Home, Today, dashboard, first tab |
| [ios-onboarding](skills/ios-onboarding/SKILL.md) | First session, welcome, quiz, activation |
| [ios-empty-error-success](skills/ios-empty-error-success/SKILL.md) | Empty, no-results, error, loading, success |
| [ios-input-and-forms](skills/ios-input-and-forms/SKILL.md) | Forms, signup, pickers, multi-step input |
| [ios-microcopy](skills/ios-microcopy/SKILL.md) | Buttons, alerts, permissions, Localizable.strings |
| [ios-paywall](skills/ios-paywall/SKILL.md) | StoreKit, Pro, trial, upgrade |
| [ios-ui-critique](skills/ios-ui-critique/SKILL.md) | Review a screen or screenshot |
| [ios-search-and-discovery](skills/ios-search-and-discovery/SKILL.md) | Search, browse, filters |
| [ios-detail-screens](skills/ios-detail-screens/SKILL.md) | Item, product, place, or profile detail |
| [ios-cards-and-results](skills/ios-cards-and-results/SKILL.md) | Cards, lists of cards, results, summaries |

## Wave 2 — product depth

| Skill | Use when |
|---|---|
| [ios-complexity-and-settings](skills/ios-complexity-and-settings/SKILL.md) | Settings, filters, logs, itineraries |
| [ios-subscription-lifecycle](skills/ios-subscription-lifecycle/SKILL.md) | After subscribe, retention, cancel |
| [ios-ux-psychology](skills/ios-ux-psychology/SKILL.md) | Framing, defaults, motivation, memory |
| [ios-motion](skills/ios-motion/SKILL.md) | Animation, transitions, haptics-adjacent motion |
| [ios-typography-and-dark-mode](skills/ios-typography-and-dark-mode/SKILL.md) | Type scale, dark surfaces, contrast |
| [ios-brand-voice](skills/ios-brand-voice/SKILL.md) | One product voice across strings |
| [ios-ai-design-workflow](skills/ios-ai-design-workflow/SKILL.md) | Prompting and iterating on iOS UI with an agent |
| [ios-app-store-pages](skills/ios-app-store-pages/SKILL.md) | App Store screenshots, marketing pages |

## How agents should use these

1. Apply **ios-senior-ui-polish** on any visual work.
2. Load the screen-type skill (home, detail, paywall, …).
3. Use **ios-ui-critique** to review before shipping.
4. Use **ios-ai-design-workflow** when generating or iterating UI from a brief or screenshot.

Skills auto-apply from their `description`. Invoke by name when you want one specifically.

## From a feature list to screens

Start here when the **idea and features already exist** and you are ready to design and build. Do not invent more features. Turn each feature into screens, then name the skill that owns that screen.

```mermaid
flowchart TD
  features[Feature list]
  activation[Name activation]
  ia[Map features to screens]
  voice[Set brand voice once]
  build[Build one screen at a time]
  critique[Critique then polish]
  store[App Store frames]
  features --> activation --> ia --> voice --> build --> critique --> store
```

### Step 1 — Name the one activation

Write: `A user is activated when they ____.`  
That sentence decides first-session design (**ios-onboarding**, **ios-ux-psychology**). Everything before it either pushes toward that action or shows value. Cut the rest.

### Step 2 — Map features to screens, not to more features

For each feature, name the **iOS surface** (home, list, detail, form, empty, paywall, settings). Then invoke **ios-senior-ui-polish** plus the matching screen skill. Always pair the happy path with **ios-empty-error-success**.

| If the feature is… | Screen | Skills |
|---|---|---|
| “See my day / score / balance” | Tab 1 | `ios-home-screen` |
| First launch, goals, quiz, permissions | First session | `ios-onboarding` |
| Create, log, signup, checkout | Form / picker | `ios-input-and-forms` |
| Find something | Search | `ios-search-and-discovery` |
| Open one item | Detail | `ios-detail-screens` |
| A row in a list, a recap, a receipt | Card / results | `ios-cards-and-results` |
| Preferences, filters, history | Settings / dense list | `ios-complexity-and-settings` |
| Pro, trial, quota gate | Paywall | `ios-paywall` |
| Stay subscribed, cancel | After pay | `ios-subscription-lifecycle` |
| Buttons, alerts, Info.plist | Copy | `ios-microcopy` + `ios-brand-voice` |

**ios-typography-and-dark-mode** and **ios-motion** come after the layout reads. Do not lead with animation.

### Step 3 — Build one screen, then critique

Prompt pattern:

> Using **ios-home-screen** and **ios-senior-ui-polish**, implement [screen]. Job: [one sentence]. Constraints: SwiftUI, system `TabView`, one `.borderedProminent`, 44pt targets. Then run **ios-ui-critique**.

Fix **Must**, then **Should**. Stop before decoration if the job is already clear.

### Step 4 — Ship the listing last

When the core loop works, **ios-app-store-pages**: one job per screenshot, crop the hero, first frames carry the aha.

---

### Example: Pocket Plate

**Idea:** Log meals and hit a daily protein goal.  
**Features already decided:** onboarding goals, today home, log a meal, food search, food detail, weekly recap, Pro barcode + AI suggest, settings.

**Activation:** *A user is activated when they log their first meal.*

| Order | What you build | Prompt the agent with |
|---|---|---|
| 0 | Voice for the whole app | **ios-brand-voice** — warm, short, never “onboarding” |
| 1 | First session: 4 goal questions, then the home with an empty today | **ios-onboarding** + **ios-input-and-forms** + **ios-empty-error-success**. Delay Sign in with Apple and notifications until after the first log. Endow progress (do not start at 0%). |
| 2 | Today tab: remaining protein is the hero, meals below, “Log meal” in the thumb zone | **ios-home-screen** + **ios-senior-ui-polish**. Content beats any Pro banner. |
| 3 | Log meal: cards for Breakfast/Lunch/Dinner, amount via slider not keyboard | **ios-input-and-forms**. Empty search of foods uses **ios-search-and-discovery** (recents before a blank list). |
| 4 | Food page: photo, protein number, one “Add to lunch” | **ios-detail-screens**. Want → trust → act. Price/CTA equivalent is the add button in reach. |
| 5 | Today’s meals as cards; Sunday summary as a result | **ios-cards-and-results**. First-day empty is a door (“Log breakfast — 20s”), not “No data.” |
| 6 | Barcode + AI gated after 3 free logs | **ios-paywall** (contextual). Five elements, one recommended plan, labeled “Maybe later.” |
| 7 | Settings: units, reminders, manage subscription | **ios-complexity-and-settings** + **ios-subscription-lifecycle** |
| 8 | Pass over the running app | **ios-ui-critique** on Today, Log, and Paywall. Then **ios-typography-and-dark-mode** if type is loud; **ios-motion** only for the log confirmation. |
| 9 | Store screenshots: remaining protein, one-tap log, weekly ring | **ios-app-store-pages** |

You never need every skill on every screen. Name the **job**, pick **one screen skill**, keep polish on, critique before you add motion.

## What this is not

These are original agent instructions for iOS product work. They are not a copy of any course, and they are not a substitute for [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).
