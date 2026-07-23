# FAQ

Frequently asked questions about Maplat.

## Table of Contents

- [Can I use Maplat commercially?](#can-i-use-maplat-commercially)
- [Where can I get MaplatEditor?](#where-can-i-get-maplateditor)
- [What license were past versions under?](#what-license-were-past-versions-under)
- [Can I embed historical maps in my own app?](#can-i-embed-historical-maps-in-my-own-app)
- [The Hiroshima demo returns 404](#the-hiroshima-demo-returns-404)
- [See Also](#see-also)

---

## Can I use Maplat commercially?

Yes. Maplat is licensed under **Apache License 2.0**, which permits commercial
use, modification, and redistribution. The patent grant (Patent No. 6684776)
is included. See the [README](../blob/master/README.md) License section for
details.

## Where can I get MaplatEditor?

[MaplatEditor](https://github.com/code4history/MaplatEditor) is a desktop
application (data creation tool). It is not published to npm (`private: true`
in its `package.json`), but you can obtain binaries from the GitHub Releases
page.

## What license were past versions under?

Versions before 0.12.2 were published under the "Maplat Limited License 1.1"
(a restricted license). Starting from 0.12.2, Maplat has reverted to
Apache License 2.0. Note that npmjs.com still shows the restricted license
notation for past versions — this is an npm display limitation, not a current
licensing issue. See [known-discrepancies](../blob/master/FOSS4G_PREPARE/doc-architecture/known-discrepancies.md)
for details.

## Can I embed historical maps in my own app?

Yes. You can use Maplat via CDN or npm (`@maplat/ui`), and place map data
created with MaplatEditor into your application. See
[Tutorials](Tutorials) and the [README](../blob/master/README.md) Quick Start
section for details.

## The Hiroshima demo returns 404

The demo at `s.maplat.jp/r/hiroshimamap/` is a known issue
([known-discrepancies E.1](../blob/master/FOSS4G_PREPARE/doc-architecture/known-discrepancies.md)).
It is scheduled to be fixed before the FOSS4G 2026 conference period. During
the conference, the latest demo will be available at the Code for History
booth.

---

**[日本語版はこちら / Read this page in Japanese](FAQ.ja)**

## See Also

- [Home](Home)
- [README](../blob/master/README.md)
- [Gallery](Gallery) — working demos
