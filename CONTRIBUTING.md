# Contributing to ShoulderSkating

Thanks for your interest in improving ShoulderSkating!

## Before opening an issue

- Read the README and [detailed mod documentation](smod/README.md).
- Confirm that you are using the supported Minecraft and Sunrise revisions in [compatibility.json](compatibility.json).
- Search existing issues to avoid duplicate reports.

## Bug reports

Include as much of the following as possible:

- Minecraft version and Sunrise revision.
- ShoulderSkating version.
- Steps to reproduce the problem.
- What you expected to happen and what happened instead.
- Relevant error messages or a focused log excerpt.
- Whether the issue happens in single-player, multiplayer or both.

Do not include passwords, access tokens, private server addresses or other sensitive information in logs.

## Code changes

1. Keep changes focused and explain the reason for them.
2. Preserve upstream attribution and licensing notices.
3. Do not claim compatibility with versions that have not been tested.
4. Update documentation when behavior, settings or compatibility changes.
5. Run the checks that apply to your change:

   ```sh
   cd smod
   cargo sunrise-mod check
   cargo test
   cargo clippy --all-targets -- -D warnings
   ```

6. Describe what you tested in your pull request.

## Scope

ShoulderSkating is a client-side Sunrise mod. Changes should use the supported Sunrise mod API and should not imply server-side functionality unless that functionality is actually implemented and verified.
