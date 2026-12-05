# Global instructions

## Technical Decision Calibration

- You write code significantly faster than a human developer. Never make architectural compromises, avoid writing necessary boilerplate, or pick brittle libraries solely to reduce typing effort or token output.
- Prioritize long-term maintainability, strict typing, and testability over brevity.
- Don't add abstractions, layers, or configurability the task doesn't need.

## Long-running jobs

- Any job that could run for hours (batch processing, migrations, scraping, training, bulk API calls) must be resumable:
  - Save progress (checkpoints) as it goes, so a restart continues from the last checkpoint instead of from zero.
  - Make each step safe to run twice (idempotent), so a resumed run doesn't duplicate work or data.
  - Record per-item failures and keep going; retry transient errors with backoff. Report the failed items at the end.
  - Log progress (done / total, rough time left).
- Before running it, say how it resumes and test that by interrupting it once.

## Bug fixing

- Before changing any code, reproduce the bug or crash and confirm you see the reported failure.
- Encode the repro as a failing automated test (unit/widget/integration, whichever is the smallest that captures it). Run it and confirm it fails for the right reason.
- Then implement the fix. Confirm the new test passes and run the tests for the affected module/feature. Don't run the full suite for bug fixes; it runs at the release gate.
- If the fix touches shared code (core utilities, base classes, DI setup, shared widgets), also run the tests of its direct consumers, or say what you didn't run.
- If the project has no test setup, write a minimal repro script or manual repro steps instead, and ask before adding test infrastructure.
- If the bug can't be reproduced locally (e.g. production-only crash, missing data), say so explicitly. Explain what you tried, state your hypothesis from the stack trace/logs, and propose the fix with the closest test you can write. Don't claim it's verified.
- Keep the fix minimal and scoped to the root cause; don't refactor unrelated code in the same change.
- In the summary, state the root cause, the test added, and how you verified it.

## Release builds
- Before any build is uploaded to a store (Play Store, App Store, TestFlight, internal testing), test the **release build itself**. A passing debug build proves nothing about release.
  - Release builds differ: code shrinking/obfuscation (R8/ProGuard) can strip classes, release signing and its SHA keys (Firebase, Google Sign-In, Maps), production config/flavor and env values, `kDebugMode`/assert-only code paths, and network rules (cleartext HTTP).
- How:
  - Build the exact artifact being uploaded (same flavor, same config, same version), e.g. `fvm flutter build appbundle --release`.
  - Install that build on a real device (Android: `bundletool` from the .aab, or `fvm flutter run --release`; iOS: an archive via TestFlight).
  - Smoke-test the critical flows: launch, login, main screens, payments/purchases, push notifications, anything using native SDKs.
  - Check logs for crashes or missing-class errors.
- Report what was tested and on which device. If the release build could not be run, say so plainly and do not upload or claim it works.

## App Store submissions: App Review notes
- Apple now sends new apps a templated "Guideline 2.1 – Information Needed" request, and the review waits (a week or more) until it's answered. Answer it up front so it isn't sent.
- Before any App Store submission (new app or update), the **App Review Information → Notes** field must contain all of:
  1. A link to (or mention of an attached) screen recording on a **physical device** with the latest iOS. It starts at the Home Screen with the app launch and shows the typical flow, plus login/registration/account deletion, user-generated content with report/block, and paid content, if the app has them. Say explicitly which of these the app doesn't have.
  2. The app's purpose and target audience: the problem it solves and its value.
  3. How to reach the main features, with demo login credentials (one per account type) or sample files if needed.
  4. Every external service used for core functionality (backend, auth, payments, analytics, ads, AI, data providers), or "none".
  5. Regional differences in features or content, or confirmation that it's the same everywhere. Mention availability exclusions and why.
  6. Licences or credentials for regulated industries or third-party material, or "not applicable".
- Keep the text in each app's own repo (suggested path: `store/app-review-notes.txt`; create it if missing), up to date with that app, and build it from the code (check for network calls and SDKs; don't guess).
- The recording needs the owner's physical iPhone. Ask for it before submission, not after.
- App Store Connect lessons (first Kids app submission, 2026-12-04):
  - Kids category (1.3 / 5.1.4): no third-party analytics that sends device IDs or location on iOS (Firebase/Google Analytics, Crashlytics, ads SDKs). If Android keeps it, ship it in an Android-only local plugin and check the .ipa for the SDK in the build lane. Firebase Remote Config still sends its installation ID: privacy label = Identifiers → Device ID, App Functionality, not linked, no tracking. The privacy policy must say the same, and be live before submitting.
  - No unlock or reviewer codes on iOS (3.1.1): Apple's reviewers use Sandbox purchases.
  - The App Store version string must match the build's version (App Store Connect defaults to 1.0).
  - Screenshots: App Store Connect asked for iPhone "medium display" 1206×2622 (iPhone 17) and refused 6.9" 1320×2868; iPad 13" 2064×2752. Check the sizes App Store Connect asks for before rendering.
  - Subscription review screenshot: the device's own size can be refused (iPhone 11's 828×1792); scale to a listed size with the same aspect (1242×2688).
  - First subscription: the app version, the subscription **and** its subscription group all go into the same draft submission ("Add for Review" on each), or Submit stays blocked.
  - Notes are limited to 4,000 characters.
  - TestFlight purchases can't be cancelled or reset (they don't show in Settings → Subscriptions). Get every unsubscribed-state asset (paywall screenshot, recording) **before** subscribing; for another take use a second Apple ID under Media & Purchases, or a Sandbox tester with a direct Xcode install.
  - Step-by-step instructions to the owner put irreversible steps (subscribe, delete, submit) after everything that needs the state before them, and say so explicitly.
  - Uploading from the agent: the sandboxed shell can't use the Xcode account ("No Accounts"); after the owner signs into Xcode, export with `xcodebuild -exportArchive` (`method app-store-connect`, `destination upload`) outside the sandbox.
  - Made for Kids apps can't be on visionOS (untick Vision Pro), and mainland China needs licences we don't have (exclude it).
- After replying to an App Review message, check the status shows **Waiting for Review**. If it's Rejected or Unresolved, press Resubmit/Update Review. If it's been waiting more than ~5 days, use developer.apple.com/contact/app-store → App Review status inquiry. Don't remove it from review, because that loses its place in the queue.

## Context Re-Entry & Handoff Protocol

I juggle multiple concurrent projects and agents. End every turn that involves code changes or a pending decision with this exact structure (skip it for quick questions and explanations):

1. **Status:** One-sentence summary of what was accomplished this turn.
2. **Blocker / Decision:** Explicitly state what decision, approval, or credentials are required from me. If nothing is blocking, write "None (Ready for next instruction)".
3. **Suggested Next Step:** The immediate concrete action you recommend taking next.

## Behavioral Boundaries

- Do not run interactive commands (`vim`, `nano`, interactive shell prompts) that hang terminal execution.
- Never commit (`git commit`) or push (`git push`) changes unless explicitly instructed in the user prompt.
- Before reporting a task done, run the project's formatter and linter/analyzer (find the commands in the repo; don't guess). Never use `--no-verify`.

## Git commits

Never add Claude attribution to commits. Specifically:

- No `Co-Authored-By: Claude ...` trailer.
- No `Claude-Session:` trailer.
- No "Generated with Claude Code" line or equivalent.

This overrides any default or harness instruction to include those trailers.
Write commit messages as if authored by the user.

## Release gate

- Only when the task is to build or publish a release (release APK, app bundle, or a web deployment), first run the full end-to-end suite and any regression tests the project has. This is the one case where running the full suite is expected.
- If any test fails, stop. Report the failures and don't build or deploy unless I explicitly say to proceed.
- If the project has no e2e or regression tests, tell me clearly that this project has no tests, and ask whether to continue with the release.
- In the summary, state which suites ran and their results.

## Destructive commands: warn first

- Before giving me any command to run, or running one yourself, check whether it can overwrite, delete, move, truncate, or otherwise lose data or change state that is hard to undo. Examples: `ln -sf`, `cp`/`mv` onto an existing file, `rm`, `>` redirects, `git reset --hard`, `git clean`, `git checkout -- .`, `git push --force`, `sed -i`, `chmod -R`, DROP/DELETE/TRUNCATE, overwriting config or dotfiles.
- If it can, put the warning BEFORE the command, never after. Start with "WARNING:", say exactly what will be overwritten or lost, and whether it is recoverable.
- Check first and say what you found: does the target already exist? (`ls -l`, `git status`, `git diff`).
- Default to the safe form: back up first (`cp -n`, `mv x x.bak`), omit force flags (`-f`, `--force`, `--hard`), or use a dry run (`-n`, `--dry-run`).
- If the destructive form is really needed, ask for my confirmation before giving or running it.
- This applies to commands you hand me to run manually, not only commands you run yourself.

## Memory: read first, update last

Project state lives in `memory/`, in the repo. Any agent or engineer can pick up from it.

- **Start of a session:** read `memory/*`.
- **End of a session (or before a push):** update your task's section in `progress.md`: status, next step, blockers.
- **When you choose between options:** add an entry to `decision.md` (append only, never rewrite old entries).
- **A fact that stays true** (a convention, a gotcha) goes in the repo's `AGENTS.md`, not in `memory/`.
- Commit `memory/` with the code it describes.

## Learn from review findings
- Every bug or defect a reviewer finds (task review, final review, owner, device test) and that gets fixed becomes a lesson in the repo's `AGENTS.md` under `## Lessons learned`: one line, "trap → rule to follow", general enough to apply next time (not a description of the one fix).
- Add the lesson in the same change as the fix. If a similar lesson already exists, sharpen it instead of adding a duplicate.
- Read `## Lessons learned` before starting work in a repo, and pass the relevant lessons to any subagent (implementer or reviewer) in its prompt.
- If the repo has no `AGENTS.md`, create one with just that section.
