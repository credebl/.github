# CREDEBL Security Policy

CREDEBL, a Linux Foundation Decentralized Trust project, originally contributed and maintained by AYANWORKS, is a Digital Public Good. It is used to issue, hold and verify digital credentials, so we take security and privacy reports seriously.

This policy applies to all repositories in the [CREDEBL organisation](https://github.com/credebl), unless a repository has its own `SECURITY.md`.

## Reporting a vulnerability

**Please do not report security problems in public issues, pull requests or discussions.**

Use one of these private channels:

1. **GitHub private vulnerability reporting (preferred):** open the affected repository, go to the **Security** tab and choose **Report a vulnerability**.
2. **Email:** [credebl-support at ayanworks dot com](mailto:credebl-support@ayanworks.com), with "SECURITY" in the subject. Use this if you are not sure which repository is affected, or the button is not available.

Please include what you can:

- the repository, component and version or commit
- the steps to reproduce, or a proof of concept
- what an attacker could do, and what they need first
- any logs or configuration that help, with secrets and personal data removed
- whether the problem is already public, and how you would like to be credited

## What you can expect

| Step | Target |
| --- | --- |
| We acknowledge your report | within 5 working days |
| We tell you whether we can confirm it, and its severity | within 15 working days |
| We update you on progress | at least every 14 days |

We rate severity with CVSS and aim to fix critical and high severity problems first. Some fixes take longer than others; we will tell you the expected timeline.

## Coordinated disclosure

We ask you to keep the details private until a fix is released, and for up to 90 days from your report. If we need more time, we will discuss it with you. If a problem is already being exploited, we may publish guidance sooner.

When a fix is available we publish a GitHub Security Advisory, request a CVE where appropriate, describe the affected and fixed versions and any steps operators need to take, and credit you unless you prefer to stay anonymous.

We do not currently run a paid bug bounty programme.

## Supported versions

Security fixes are released for the latest stable release of each project. Please upgrade to it before reporting, if you can.

## Research in good faith

If you act in good faith and follow this policy, we will treat your research as authorised by us and will not take legal action against you for it. Good faith means that you:

- test only installations that you own or have written permission to test
- do not access, change, keep or share other people's data; if you come across any, stop and tell us
- do not disrupt services, for example with denial of service, spam or social engineering

We cannot authorise testing of CREDEBL installations run by other organisations. Please ask them.

## Problems in dependencies

If the problem is in a third-party component, please report it to that project. Tell us too if CREDEBL users are affected.

## If you run CREDEBL

You are responsible for the security of your own deployment and for the personal data it processes. We recommend that you:

- run the latest release, and watch the repository's releases and security advisories
- use TLS for all traffic, and encrypt databases, object storage and backups
- replace every sample secret and default password before going live
- give users only the roles they need
- collect only the personal data you need, keep it no longer than necessary, and follow the data protection laws that apply to you
- keep logs that let you investigate an incident, without recording secrets or personal data
