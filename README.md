# BreachPoint: Cyber Attack Response Simulator

BreachPoint is a browser-based incident response training game. You play the responder on shift: triage alerts, separate real threats from noise, and break the attack chain before the attacker reaches its objective, all while keeping business disruption low.

Every attack stage is mapped to a real **MITRE ATT&CK** technique, and every mission ends with a debrief you can export as CSV.

**[Play BreachPoint]([https://www.linkedin.com/safety/go?url=https%3A%2F%2Fgithub.com%2Fffolorunsho30%2Fbreachpoint&trk=flagship-messaging-web&messageThreadUrn=urn%3Ali%3AmessagingThread%3A2-MTMyZGI4N2QtOGU5Ni00MDE3LWE1YTEtMjI2Y2QxOTIyYzRiXzIwMA%3D%3D](https://ffolorunsho30.github.io/breachpoint/)**

![BreachPoint home screen](docs/screenshots/home.png)

## Features

- **Five scenarios** from foundational to expert: phishing to ransomware, business email compromise, insider data theft, supply chain compromise, and help desk social engineering.
- **Branching attack paths.** Attackers choose between routes and can switch when you block one. A live attack path map shows where they have been and where they could go next.
- **Guided tutorial.** A nine-step interactive walkthrough that waits for you to perform each action.
- **Difficulty settings.** Recruit, Analyst, and Expert presets, plus custom settings for action points, turn limit, false alerts, attacker behavior, map visibility, coach hints, masked severity, and attacker head start. Scores scale with difficulty.
- **Debrief and export.** Score and grade, attack timeline, stage-by-stage review, coaching notes, and a CSV export for tracking learner progress.
- **Accessibility.** Keyboard play with shortcuts, screen reader announcements, high contrast mode, three text sizes, reduced motion, light and dark themes, and Windows High Contrast support.
- **Zero dependencies.** One HTML file. No build step, no server, no tracking, and it works offline.

## Screenshots

| Mission console | Guided tutorial |
|---|---|
| ![Mission console with alert queue, response actions, and attack path map](docs/screenshots/game.png) | ![Tutorial coach panel](docs/screenshots/tutorial.png) |

| Difficulty settings | Debrief |
|---|---|
| ![Difficulty selection screen](docs/screenshots/difficulty.png) | ![Debrief with score, timeline, and coaching notes](docs/screenshots/debrief.png) |

## How to play

1. Each turn is one hour. You get a set number of action points (AP).
2. **Investigate** an alert (1 AP) to learn whether it is real. Severity can mislead.
3. Select an asset in **Environment**, then choose a **response action**. Org-wide controls need no target.
4. **Persistent controls** (isolate, patch, block, MFA, DLP) stay in place and can stop future attacker moves. **One-time fixes** (reset, reimage, purge) can be undone if the attacker still holds an earlier foothold.
5. Watch **Business impact**. Active threats and disruptive actions both raise it. At 100, the business goes offline.
6. Remove every active foothold to win. If the attacker reaches any objective, the breach succeeds.

New players should start with the guided tutorial on the home screen.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `E` | End turn |
| `A` | Go to alert queue |
| `R` | Go to response actions |
| `V` | Go to environment |
| `M` | Go to attack path map |
| `L` | Go to event log |
| `?` | Show shortcuts |
| `Esc` | Close a dialog |

Single-key shortcuts can be turned off in **Accessibility & settings**.

## Run it locally

Download or clone the repository and open `index.html` in any modern browser. Nothing to install.

```bash
git clone https://github.com/YOUR-USERNAME/breachpoint.git
cd breachpoint
# then open index.html in your browser
```

## Add your own scenario

Scenarios live in the `SCENARIOS` array inside `index.html`. Each scenario defines assets and a graph of attack stages (nodes). Copy an existing scenario and edit it.

| Node field | Purpose |
|---|---|
| `id` | Unique stage ID within the scenario |
| `start` | `true` if the attacker holds this stage when the shift begins |
| `final` | `true` if reaching this stage means the attacker wins |
| `next` | Array of stage IDs the attacker can move to from here. Two or more creates a branch |
| `asset` | ID of the asset where this stage happens |
| `tid`, `tech` | MITRE ATT&CK technique ID and name |
| `sev`, `impact` | Alert severity shown to the player and business impact added each turn while active |
| `alert`, `finding` | Alert title, and what the player learns after investigating |
| `counters` | Response actions that contain this stage, for example `["isolate","patch"]` |
| `route` | Optional label for a branch, shown in the debrief |
| `lesson` | Teaching point shown in the debrief |

Optional scenario fields: `noisePool` adds scenario-specific false alerts, and `level` (1 to 4) sets the badge color.

## Accessibility

BreachPoint was built toward WCAG 2.2 AA. Automated checks found no text below AA contrast in the dark, light, and high contrast themes, no unlabeled controls, no duplicate IDs, and no targets smaller than 24 px. It was also tested with keyboard-only play and at screen widths down to 320 px. Manual testing with a screen reader is still recommended. If you find a barrier, please open an issue.

## Disclaimer

Scenarios, organizations, people, and systems in BreachPoint are fictional and simplified for training. Response actions are abstractions, not operational guidance. Follow your organization's incident response plan in real incidents.

MITRE ATT&CK® is a registered trademark of The MITRE Corporation. This project is not affiliated with or endorsed by MITRE.

## License

Released under the [MIT License](LICENSE).
