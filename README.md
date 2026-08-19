# iOS UX Skills

Agent skills for designing and reviewing **SwiftUI iOS apps**. They encode senior mobile UX heuristics plus current Apple HIG (iOS 26, Liquid Glass on navigation — not content).

Install on Cursor, Codex, Claude Code, and other agents that read `SKILL.md`:

```bash
npx skills add <your-github-user>/ios-ux-skills
```

Or clone into a project:

```bash
git clone https://github.com/<your-github-user>/ios-ux-skills.git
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

## What this is not

These are original agent instructions for iOS product work. They are not a copy of any course, and they are not a substitute for [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).
