<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Library: 34 agent files shown as books on three shelves">

Sometimes you do not want a framework. You want one good job description that you can paste into Claude and start working. Here are 34 of them.

<sub>Built on Claude Agents Library by [AI Agents Kit](https://www.aiagentskit.com) · MIT · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

## Try one in a minute

1. Open a role below and copy the whole file.
2. Paste it into a Claude chat or project.
3. Give it real work: *"Design the database for a booking app with several branches."*

## The shelf

| Section | Roles |
|---|---|
| **Design** | [Brand Guardian](design/brand-guardian.md) · [UI Designer](design/ui-designer.md) · [UX Researcher](design/ux-researcher.md) · [Visual Storyteller](design/visual-storyteller.md) · [Whimsy Injector](design/whimsy-injector.md) |
| **Engineering** | [AI Engineer](engineering/ai-engineer.md) · [Backend Architect](engineering/backend-architect.md) · [DevOps Automator](engineering/devops-automator.md) · [Frontend Developer](engineering/frontend-developer.md) · [Mobile App Builder](engineering/mobile-app-builder.md) · [Rapid Prototyper](engineering/rapid-prototyper.md) |
| **Marketing** | [App store Optimizer](marketing/app-store-optimizer.md) · [Content Creator](marketing/content-creator.md) · [Growth Hacker](marketing/growth-hacker.md) · [Instagram Curator](marketing/instagram-curator.md) · [Reddit Community Builder](marketing/reddit-community-builder.md) · [TikTok Strategist](marketing/tiktok-strategist.md) · [X (Twitter) Strategist](marketing/x-twitter-strategist.md) |
| **Product** | [Feedback Synthesizer](product/feedback-synthesizer.md) · [Sprint Prioritizer](product/sprint-prioritizer.md) · [Trend Researcher](product/trend-researcher.md) |
| **Project management** | [Experiment Tracker](project-management/experiment-tracker.md) · [Project Shipper](project-management/project-shipper.md) · [Studio Producer](project-management/studio-producer.md) |
| **Operations** | [Analytics Reporter](studio-operations/analytics-reporter.md) · [Finance Tracker](studio-operations/finance-tracker.md) · [Infrastructure Maintainer](studio-operations/infrastructure-maintainer.md) · [Legal Compliance Checker](studio-operations/legal-compliance-checker.md) · [Support Responder](studio-operations/support-responder.md) |
| **Testing** | [API Tester](testing/api-tester.md) · [Performance Benchmarker](testing/performance-benchmarker.md) · [Test Results Analyzer](testing/test-results-analyzer.md) · [Tool Evaluator](testing/tool-evaluator.md) · [Workflow Optimizer](testing/workflow-optimizer.md) |

## Keep them in your project

With Claude Code, put the roles you use next to your code, so everyone on the project gets the same ones:

```bash
git clone https://github.com/Berkedrms/corevia-library.git
mkdir -p my-project/.claude/agents
cp corevia-library/engineering/backend-architect.md my-project/.claude/agents/
```

Before you use a file as a Claude Code agent, add a one-line `description` to its header. That is how Claude knows when to call it:

```yaml
---
name: backend-architect
description: Designs APIs and databases. Use before building a new service.
---
```

## Make it yours

The files describe a general professional. They get much better with three additions of your own: your tech stack, what a finished job looks like, and one thing the role must never do.

Need more choice? [Corevia Agents](https://github.com/Berkedrms/corevia-agents) has 147 roles and installs with one command.

## Credits

Corevia Library stands on Claude Agents Library by [AI Agents Kit](https://www.aiagentskit.com). The core work is theirs and their license applies: see [LICENSE](LICENSE). The original documentation is kept word for word in [UPSTREAM.md](UPSTREAM.md).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Claude'a yapıştırıp hemen kullanabileceğin 34 hazır meslek tanımı. Tasarım, yazılım, pazarlama, ürün, proje yönetimi, operasyon ve test bölümlerinden birini seç, dosyayı kopyala ve işe başla.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · [Agents](https://github.com/Berkedrms/corevia-agents) · [Skills](https://github.com/Berkedrms/corevia-skills) · **Library** · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · [Code Kit](https://github.com/Berkedrms/corevia-code-kit) · [Game Studio](https://github.com/Berkedrms/corevia-game-studio) · [Godot](https://github.com/Berkedrms/corevia-godot) · [Image Lab](https://github.com/Berkedrms/corevia-image-lab) · [Office 3D](https://github.com/Berkedrms/corevia-office-3d) · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
