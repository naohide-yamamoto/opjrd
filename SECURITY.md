# Security Policy

## Supported Versions

Security fixes are considered for the latest public release of OPJRD.

| Version | Supported |
| --- | --- |
| 0.2.3 | Yes |
| 0.2.2 and earlier | No |

The latest public release's support scope is:

- macOS browser use in recent Chrome, Safari, and Firefox
- Windows browser use in recent Chrome, Edge, and Firefox
- Ubuntu browser use in Chrome and Firefox in the validated ARM64 VM environment
- the signed and notarised packaged macOS app
- JATOS deployment on the validated JATOS workflow

Windows and Linux packaged apps, unvalidated Linux browser environments, and
mobile workflows are outside the validated scope. See
[Platform Support](docs/platform-support.md) for details.

## Reporting a Vulnerability

Please report suspected security vulnerabilities through GitHub's private
vulnerability reporting feature on this repository's **Security** tab.

Do not open a public issue for suspected security vulnerabilities, and do not
include vulnerability details, exploit steps, secrets, participant data, or
private local paths in public discussions.

Useful reports include:

- affected OPJRD version
- affected runtime, such as browser mode or the Tauri macOS app
- affected operating system and browser version, when relevant
- concise reproduction steps
- whether participant data, config files, saved output, local filesystem access,
  or packaged-app distribution may be affected

The maintainer will triage security reports before ordinary public bug reports
when the issue could affect participant data, local files, release artefacts, or
the integrity of experiment output.
