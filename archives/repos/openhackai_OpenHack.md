# OpenHack

<p align="center">
 <a href="https://www.star-history.com/openhackai/openhack">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/badge?repo=openhackai/OpenHack&type=rank&theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/badge?repo=openhackai/OpenHack&type=rank" /><img alt="Star History Rank" src="https://api.star-history.com/badge?repo=openhackai/OpenHack&type=rank" /></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/badge?repo=openhackai/OpenHack&type=trending&theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/badge?repo=openhackai/OpenHack&type=trending" /><img alt="GitHub Trending Repository of the Day" src="https://api.star-history.com/badge?repo=openhackai/OpenHack&type=trending" /></picture>
 </a>
</p>

OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized to test. Pick a project or a target, connect your AI provider, and review findings in a browser dashboard or your terminal.

![OpenHack v2 demo showing onboarding, scanning, and reviewing findings](docs/assets/openhack-v2-demo.gif)

OpenHack does two things:

- **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge the evidence. A confirmed finding comes with a proof of concept to run yourself.
- **Pentests** test a running web app from the outside in a Docker sandbox, have each finding reproduced by a separate agent, and write and run a proof of concept. See [Pentests](#pentests) and the [benchmarks](https://openhack.com/benchmarks).

Scan history, findings, notes, and configuration stay in your local workspace. No account is needed. The selected AI provider processes the source excerpts or requests needed for each review.

## Install

On macOS or Linux:

```sh
curl -fsSL https://install.openh

... (truncated)