---
title: v10.6 - a security and quality release, recommended for all users
url: https://docs.servicestack.net/releases/v10_06#upgrading
image: /img/posts/v10-6-security/bg.webp
order: 1
---

ServiceStack v10.6 is our final release of 2026, and its focus is quality. It fixes three security advisories reported by the community: **OAuth sign-ins** now require a single-use `state`, never link identities by username, match by email only when the provider verified it, and can't move an identity between accounts. **AI Chat** cached files can no longer run scripts in your App's origin, or be used to read other users' files.

`ServiceStack.Text` also no longer accepts `ISerializable` types from `__type` metadata without an explicit opt-in, and packages now require the **.NET 10.0.16** fixes from Microsoft's December security release. The release notes include an **upgrade checklist** for the changes that need action, including RabbitMQ 4.3+ output queues and Background Jobs enum storage.
