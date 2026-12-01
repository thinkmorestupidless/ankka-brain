# ankka-bus

## One-liner
A bus service whose routes follow the trips people ask for: a passenger says where and when, a
planning round every fifteen minutes plans the whole day again around everyone who has asked, and
each answer is a promise (a pickup window and a latest arrival) that no later plan may break.

## Why it exists
It demonstrates ankka and satisfactory together on a problem anyone understands: rural buses. ankka
holds the trips, the promises and the durable planning rounds; satisfactory finds each plan. It is
satisfactory's second downstream consumer after the private construction product, and the reason
for its third model, `dial-a-ride`. It runs simulated days over a real area (Lanchester and the
villages around it) and sets them beside the published timetable, measure by measure, including
where the timetable wins.

## Status
- Stage: designing (spec 001 written, checker green, three questions left for clarify; nothing built)
- As of: 2026-12-01
- Current release: unreleased
- Visibility: private until it is made public; public by decision

## Where it lives
- Repo: github.com/thinkmorestupidless/ankka-bus
- Local: ~/Documents/projects/thinkmorestupidless/ankka-bus
- Publishes: nothing yet; the template's `deploy.yml` deploys on a `v*` tag once its secrets exist
- Runs: nowhere yet

## Depends on / depended on by
- ankka 0.18.0: `ankkaVersion` in `build.sbt` and `runtime` in `service.json`, moved together;
  Maven Central. The spec-kit extensions are copied from ankka at the same version.
- satisfactory: not yet pinned. Spec 001 waits on a `dial-a-ride` model in satisfactory's catalog and
  a satisfactory release on a current ankka (`notes/satisfactory-requests.md`).
- Nothing depends on it.

## Read first
- `specs/001-demand-shaped-bus/spec.md`: the seven stories and their requirements
- `features/` and `GLOSSARY.md`: the 45 scenarios and their words
- `CLAUDE.md`: the principles a plan checks against
- `notes/satisfactory-requests.md`: what it asks of satisfactory, in the order it blocks
- `notes/roadmap.md`: what comes after, including transport planned together with appointments
- `docs/limitations.md`: what it will not do

## Conventions specific to this repo
- `main` holds three commits (`ankka init bus`, spec-kit, the spec). The design continues on branch
  `001-demand-shaped-bus` with `/speckit-design --from clarify`.
- No docs site and no marketplace plugin.

## Open questions
- 2026-12-01: whether the comparison names the real operator whose timetable it uses.
- 2026-12-01: sign-in for every passenger, or an open passenger on a demonstration installation.
- 2026-12-01: whether the follow-on demonstration (patient transport planned with appointments)
  lives here or in its own repository.
- 2026-12-01: the `ankka` CLI on the laptop is 0.18.0 and the template pinned that; ankka is at 0.19.0.

## Recent moves
- 2026-12-01: created from `ankka init bus` at 0.18.0, with spec-kit and spec 001.
