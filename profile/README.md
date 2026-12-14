# sweep-testing

Test apps for Counterswarm. Every repository here is **deliberately vulnerable**: a public open-source app built to
teach security, forked so Counterswarm's engine can be tested against bugs we already know about.

**Never deploy these apps on the internet.** Run them only on a laptop or a private staging host we own.

## What each repository tests

| Repository | Language | What it tests | Known bugs (where the answer key comes from) |
|---|---|---|---|
| [dvpwa](https://github.com/sweep-testing/dvpwa) | Python, aiohttp | Code scan on a small Python app (same size as our invoicer) | SQL injection, XSS, weak password storage, session flaws |
| [Vulnerable-Flask-App](https://github.com/sweep-testing/Vulnerable-Flask-App) | Python, Flask | Code scan on a tiny app: finds the bugs without filing noise | Injection, insecure deserialization, JWT flaws |
| [Tiredful-API](https://github.com/sweep-testing/Tiredful-API) | Python, Django REST | API and access-control bugs | Reading other users' records, missing throttling, SQL injection, JWT |
| [dvna](https://github.com/sweep-testing/dvna) | Node, Express | Code scan across the OWASP Top 10; live-testing target | OWASP Top 10, one guidebook chapter per bug |
| [NodeGoat](https://github.com/sweep-testing/NodeGoat) | Node, Express, MongoDB | Code scan, live testing, fix pull requests on a medium-size app | OWASP Top 10, one tutorial page per bug |
| [nodejs-goof](https://github.com/sweep-testing/nodejs-goof) | Node | Supply chain: package advisories, "can your code reach it?", base images | Known-vulnerable npm packages, listed in its README and `exploits/` |
| [railsgoat](https://github.com/sweep-testing/railsgoat) | Ruby on Rails | Code scan on Ruby | OWASP Top 10, listed in its wiki and failing specs |
| [govwa](https://github.com/sweep-testing/govwa) | Go | Code scan on Go | SQL injection, XSS, IDOR, weak sessions, hard-coded session key |
| [vulnerable-java-application](https://github.com/sweep-testing/vulnerable-java-application) | Java | Code scan and live testing on Java | Command injection, server-side request forgery |

## Rules

- **Answer keys never go in these repositories.** They live in the engine repo (`bench/keys/`). If the scan can read
  the answers, the score means nothing.
- Changes for a test (a moved function, a new planted bug, a fix to check "verified fixed") go on a branch. Keep the
  default branch as the original app, so every scan starts from the same known code.
- Every run is recorded in the engine's `docs/TEST-LOG.md`, with the run id, cost, time, the goal and pass or fail.
- Plan and pass goals: the launch test plan (Tier 1 to 3).
