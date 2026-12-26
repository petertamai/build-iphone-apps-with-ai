# Build iPhone apps with AI: 5 must-have skills and the full list

You can build a real iPhone app with an AI coding agent like Claude Code. Out of the box it makes the same mistakes again and again: old Apple code, screens it never looks at, and an app that Apple rejects. Skills fix that. A skill is a folder of instructions that the agent loads when it needs them.

This page has the **5 must-have skills to start with**, then **40 more**: skills, packs, lists and tools, sorted by the job they do.

- Stars, licences and dates were read on GitHub on **26 December 2026**. Stars show interest. They do not prove quality.
- The descriptions come from each project's own README and skill file. **We did not install and test them.**
- A skill is a set of instructions that your agent follows. Read a skill before you install it, and install only from authors you trust.
- Not sponsored. No affiliate links. Not connected to Apple, Anthropic or any author named here. All names and trademarks belong to their owners.

## What you need first

- **A Mac.** iPhone apps are built with Xcode, and Xcode runs only on macOS.
- **Xcode 26 or newer, if you want to publish.** Apple: since 28 April 2026, apps uploaded to App Store Connect must be built with Xcode 26 or later ([Apple, upcoming requirements](https://developer.apple.com/news/upcoming-requirements/)).
- **An Apple Developer account** to put the app on TestFlight or the App Store.
- **An AI coding agent.** The commands below are for Claude Code. Most of these skills use the open Agent Skills format, so they also work in Codex, Cursor and others.
- **Node.js 18 or newer** for the `npx skills add` installer.

## The 5 must-have skills

One for each step: write the screens, build the app, run and test it, check it before review, send it to Apple.

| # | Skill | Job | Stars | Licence |
|---|---|---|---|---|
| 1 | [SwiftUI Pro](https://github.com/twostraws/SwiftUI-Agent-Skill) | The agent writes modern screens and catches the typical AI mistakes | 6,825 | MIT |
| 2 | [MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) | The agent builds and runs the app by itself, on simulators and real devices | 6,691 | MIT |
| 3 | [iOS Simulator Skill](https://github.com/conorluddy/ios-simulator-skill) | The agent builds the app, opens it in the simulator, taps through it and reads the logs | 1,377 | MIT |
| 4 | [App Store Preflight](https://github.com/truongduy2611/app-store-preflight-skills) | Checks the project for the usual reasons Apple rejects an app, before you submit | 1,452 | MIT |
| 5 | [App Store Connect skills](https://github.com/rorkai/app-store-connect-cli-skills) | TestFlight, builds, app page texts and submission, from the terminal | 1,204 | MIT |

## 1. SwiftUI Pro

By Paul Hudson (Hacking with Swift).

**What it does:** reviews SwiftUI code for old Apple code that should no longer be used, views and animations, data flow, navigation, Apple's design rules, accessibility (Dynamic Type, VoiceOver, Reduce Motion), translations and performance. Its README says the rules target the mistakes AI models really make.

**Install (Claude Code):**

```
/plugin marketplace add twostraws/SwiftUI-Agent-Skill
/plugin install swiftui-pro@swiftui-agent-skill
```

**Install (any agent):**

```bash
npx skills add https://github.com/twostraws/swiftui-agent-skill --skill swiftui-pro
```

**How to use:** type `/swiftui-pro` for a full review, or add what you want, for example `/swiftui-pro Check for deprecated API`. Plain words work too: "Use the SwiftUI Pro skill to look for performance problems in this project."

**Good to know:** written for iOS 26 and newer and Swift 6.4 and newer. It tells the agent to check your project's own target version first.

Source: [README](https://github.com/twostraws/SwiftUI-Agent-Skill#readme)

## 2. MobileBuildMCP

By Sentry. The repository was called XcodeBuildMCP before.

**What it does:** the agent builds, runs and tests iOS and macOS projects on simulators and on real devices. Strictly it is a tool, not a skill: an MCP server and a command line program. It comes with two small skills that teach the agent how to use it.

**Install (Claude Code):**

```bash
claude mcp add MobileBuildMCP -- npx -y mobilebuildmcp@latest mcp
```

**Install its skills:**

```bash
npx -y mobilebuildmcp@latest init
```

**Needs:** macOS 14.5 or newer, Xcode 16 or newer and Node.js 18 or newer. Real devices need code signing set up in Xcode.

**Good to know:** it sends its own error reports to Sentry. Its README has a Privacy section that says how to turn that off.

Source: [README](https://github.com/getsentry/MobileBuildMCP#readme)

## 3. iOS Simulator Skill

By Conor Luddy.

**What it does:** 31 scripts. The agent builds and tests an Xcode project, launches the app on a simulator, then taps, types and swipes by the names of the buttons instead of guessing from screenshots. It also takes screenshots and compares them, checks accessibility and reads the logs. Its skill file says a screenshot costs 1,600 to 6,300 tokens and the list of elements 10 to 50.

**Install (Claude Code):**

```
/plugin marketplace add conorluddy/ios-simulator-skill
/plugin install ios-simulator-skill@conorluddy
```

**Install (any agent):**

```bash
npx skills add conorluddy/ios-simulator-skill
```

**Needs:** macOS 15 or newer, the full Xcode app in version 26 or newer, Python 3.12 or newer, and `idb` 1.5.1 or newer for tapping and typing. The README has the steps for `idb`.

**Example prompts:**

- "Build the app, launch it on the simulator and tap through the sign-up screen. Tell me what breaks."
- "Take a screenshot of every screen in light and dark mode."

Source: [README](https://github.com/conorluddy/ios-simulator-skill#readme)

## 4. App Store Preflight

By truongduy2611.

**What it does:** scans your Xcode project, code, app page texts and settings for the patterns that often get an app rejected. It carries an index of Apple's review guidelines (its README says: last synced with Apple's revision of 16 October 2026) and 10 checklists by type of app: subscriptions, kids, health, games, AI apps, finance, VPN and more.

**Install:**

```bash
npx skills add truongduy2611/app-store-preflight-skills
```

**Needs:** the `asc` tool (`brew install asc`) to read your App Store texts. `jq` is optional.

**Example prompts:**

- "Run the App Store preflight on this project. It is a subscription app."
- "Apple rejected the app under guideline 2.1. Find what caused it."

**Good to know:** it lowers the risk. It can not promise that Apple approves the app.

Source: [README](https://github.com/truongduy2611/app-store-preflight-skills#readme)

## 5. App Store Connect skills

By rorkai, the makers of the `asc` command line tool.

**What it does:** a pack of 26 skills for the last step: building, TestFlight, signing, screenshots, app page texts in several languages, sending the app to review and finding out why a submission is stuck.

**Install:** first the tool, then the skills.

```bash
brew install asc
asc install-skills
```

Or as a Claude Code plugin:

```bash
claude plugin marketplace add rorkai/app-store-connect-cli-skills
claude plugin install asc@rorkai
```

**Needs:** an App Store Connect API key. You create it at [appstoreconnect.apple.com/access/integrations/api](https://appstoreconnect.apple.com/access/integrations/api) and sign in with `asc auth login`.

**Good to know:** a community project, not connected to Apple. These skills can change real things in your Apple account: submit a build, change texts, change prices. Tell the agent to ask you before each such step.

Source: [README](https://github.com/rorkai/app-store-connect-cli-skills#readme), [asc README](https://github.com/rorkai/App-Store-Connect-CLI#readme)

## 2 more tools the skills work with

These are not skills. They are programs that give the agent hands.

| Tool | What it does | Stars | Licence |
|---|---|---|---|
| [App Store Connect CLI](https://github.com/rorkai/App-Store-Connect-CLI) (`asc`) | TestFlight, builds, submissions, signing and more from the terminal. The App Store Connect skills need it | 8,716 | MIT |
| [Xcode's own MCP server](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode) (Apple) | Lets an agent outside Xcode work on the project you have open in Xcode | | |

**Xcode's own MCP server in Claude Code** (from Apple's guide): in Xcode open Settings, then Intelligence, and allow external agents. Then:

```bash
claude mcp add --transport stdio xcode -- xcrun mcpbridge
```

Open your project in Xcode before you prompt the agent. Other guides say this arrived with Xcode 26.3. We did not check that on Apple's page.

## The full list, by job

### Screens (SwiftUI and UIKit)

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [SwiftUI Pro](https://github.com/twostraws/SwiftUI-Agent-Skill) | Paul Hudson | One of the 5 above. Modern screens, catches typical AI mistakes | 6,825 | MIT |
| [Dimillian Skills](https://github.com/Dimillian/Skills) | Thomas Ricouard | A set: SwiftUI patterns, cleaning up big views, a speed check, concurrency, App Store release notes. Last update March 2026 | 4,081 | MIT |
| [SwiftUI Expert](https://github.com/AvdLee/SwiftUI-Agent-Skill) | Antoine van der Lee | Best practices for SwiftUI, a second opinion next to SwiftUI Pro | 3,996 | MIT |
| [FWC SwiftUI Skills](https://github.com/FloWritesCode/fwc-swiftui-skills) | Florian Schweizer | Modern SwiftUI, with Liquid Glass and the folding iPhone | 476 | MIT |
| [SwiftUI Design Principles](https://github.com/arjitj2/swiftui-design-principles) | Arjit Jaiswal | Design rules for polished apps and widgets | 36 | MIT |
| [Figma to SwiftUI](https://github.com/daetojemax/figma-to-swiftui-skill) | Ermolaev Maxim | Turns a Figma design into SwiftUI screens | 27 | none stated |
| [UIKit Expert](https://github.com/ivan-magda/uikit-expert-skill) | Ivan Magda | For apps that still use UIKit, the older way to build screens | 11 | MIT |

### Saving data

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [SwiftData Pro](https://github.com/twostraws/SwiftData-Agent-Skill) | Paul Hudson | SwiftData, the modern way to save data in an app | 480 | MIT |
| [Core Data Expert](https://github.com/AvdLee/Core-Data-Agent-Skill) | Antoine van der Lee | Core Data, the older way: models, queries, speed | 324 | MIT |
| [SwiftData Expert](https://github.com/vanab/SwiftData-agent-skill) | Kudrin Dmitry | More SwiftData guidance | 13 | MIT |

### Doing several things at once (Swift concurrency)

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [Swift Concurrency Expert](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) | Antoine van der Lee | Safe concurrency, speed, moving to Swift 6 | 1,746 | MIT |
| [Swift Concurrency Pro](https://github.com/twostraws/Swift-Concurrency-Agent-Skill) | Paul Hudson | The same topic from the SwiftUI Pro author | 615 | MIT |

### Testing

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [iOS Simulator Skill](https://github.com/conorluddy/ios-simulator-skill) | Conor Luddy | One of the 5 above. Builds, runs and taps through the app | 1,377 | MIT |
| [Swift Testing Pro](https://github.com/twostraws/Swift-Testing-Agent-Skill) | Paul Hudson | Writing tests with Swift Testing | 491 | MIT |
| [Swift Testing Expert](https://github.com/AvdLee/Swift-Testing-Agent-Skill) | Antoine van der Lee | Better tests, moving from the older XCTest | 484 | MIT |
| [Swift Testing Agent Skill](https://github.com/bocato/swift-testing-agent-skill) | Eduardo Bocato | Test doubles, fixtures, async tests | 80 | MIT |

### Design rules and accessibility

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [Platform Design Skills](https://github.com/ehmo/platform-design-skills) | ehmo | More than 300 rules from Apple, Material Design and WCAG, for iPhone and other platforms | 715 | MIT |
| [iOS Accessibility](https://github.com/dadederk/iOS-Accessibility-Agent-Skill) | Daniel Devesa | Makes the app usable with VoiceOver, big text and more | 179 | MIT |
| [Swift Accessibility](https://github.com/PasqualeVittoriosi/swift-accessibility-skill) | Pasquale Vittoriosi | Accessibility for SwiftUI, UIKit and AppKit | 85 | MIT |
| [Apple Accessibility Skills](https://github.com/rgmez/apple-accessibility-skills) | Roberto Gomez Munoz | Accessibility audits | 34 | MIT |
| [Writing for Interfaces](https://github.com/andrewgleave/skills) | Andrew Gleave | The words in your app: buttons, labels, messages | 36 | MIT |

### Widgets, Siri and background work

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [App Intents](https://github.com/n0an/App-Intents-Agent-Skill) | Anton Novoselov | Siri, Shortcuts, Spotlight and Control Center | 40 | MIT |
| [Widgets](https://github.com/n0an/Widgets-Agent-Skill) | Anton Novoselov | Home screen widgets and Live Activities | 16 | MIT |
| [Background Execution](https://github.com/n0an/Background-Execution-Agent-Skill) | Anton Novoselov | Work the app does while it is closed | 13 | MIT |
| [Swift FocusEngine Pro](https://github.com/mhaviv/Swift-FocusEngine-Agent-Skill) | Michael Haviv | Focus handling, mostly for Apple TV and keyboards | 22 | MIT |

### Code quality, security and speed of builds

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [Xcode Build Optimization](https://github.com/AvdLee/Xcode-Build-Optimization-Agent-Skill) | Antoine van der Lee | Measures your build times and makes builds faster | 1,286 | MIT |
| [Swift Architecture](https://github.com/efremidze/swift-architecture-skill) | Lasha Efremidze | How to structure a bigger app | 90 | MIT |
| [iOS Code Audit](https://github.com/jazzychad/ios-code-audit) | Chad Etzel | A full check of an existing codebase | 41 | MIT |
| [Swift Security Expert](https://github.com/ivan-magda/swift-security-skill) | Ivan Magda | Keychain, Face ID, encryption | 40 | MIT |
| [Swift API Design Guidelines](https://github.com/Erikote04/Swift-API-Design-Guidelines-Agent-Skill) | Erik Sebastian de Erice | Naming things the way Swift expects | 34 | MIT |
| [Swift FormatStyle](https://github.com/n0an/Swift-FormatStyle-Agent-Skill) | Anton Novoselov | Showing dates, numbers and money correctly | 15 | MIT |
| [Observability](https://github.com/n0an/Observability-Agent-Skill) | Anton Novoselov | Logs, crash reports, measuring a live app | 10 | MIT |

### App Store

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [App Store Preflight](https://github.com/truongduy2611/app-store-preflight-skills) | truongduy2611 | One of the 5 above. Finds reasons Apple would reject the app | 1,452 | MIT |
| [App Store Connect skills](https://github.com/rorkai/app-store-connect-cli-skills) | rorkai | One of the 5 above. TestFlight, builds, metadata, submission | 1,204 | MIT |
| [App Store Review Skill](https://github.com/safaiyeh/app-store-review-skill) | safaiyeh | Checks your code against Apple's App Review rules | 563 | MIT |
| [App Store ASO](https://github.com/TimBroddin/app-store-aso-skill) | Tim Broddin | Title, keywords and description so people find the app | 104 | MIT |

### Big packs (many skills in one install)

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [Swift iOS Skills](https://github.com/dpearson2699/swift-ios-skills) | dpearson2699 | A large pack for iOS 26 and newer, Swift 6.3 and Apple frameworks | 1,383 | unclear, read it |
| [Axiom](https://github.com/CharlesWiltgen/Axiom) | Charles Wiltgen | A large pack: build errors, crashes, memory leaks, data races. Loads the right skill from your question | 1,290 | MIT |
| [Claude Code Apple Skills](https://github.com/rshankras/claude-code-apple-skills) | rshankras | A large pack: product checks, code generators, App Store work | 966 | MIT |

### Other lists and files

| Skill | By | What it is for | Stars | Licence |
|---|---|---|---|---|
| [Swift Agent Skills](https://github.com/twostraws/Swift-Agent-Skills) | Paul Hudson | A directory of skills by topic. We found many of the smaller ones there | 3,169 | MIT |
| [Awesome iOS AI](https://github.com/Techopolis/awesome-ios-ai) | Techopolis | Another list: skills, agent teams, MCP servers | 113 | CC0 |
| [SwiftAgents](https://github.com/twostraws/SwiftAgents) | Paul Hudson | Not a skill: one AGENTS.md file with Swift rules for your project | 1,495 | none stated |

## How to install any skill

1. **With the installer:** `npx skills add <owner>/<repository>`. Add `-g` to install it for all your projects.
2. **As a Claude Code plugin,** when the README of the skill gives a `/plugin marketplace add` line.
3. **By hand:** copy the folder with `SKILL.md` into `~/.claude/skills/<name>/` (all projects) or `.claude/skills/<name>/` (one project).

Restart your agent afterwards so it sees the new skill.

## Sources

- The GitHub page of every project above, read on 26 December 2026.
- [Swift Agent Skills](https://github.com/twostraws/Swift-Agent-Skills), the directory by Paul Hudson, where we found many of the smaller skills.
- Apple: [upcoming requirements](https://developer.apple.com/news/upcoming-requirements/), [giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode).
