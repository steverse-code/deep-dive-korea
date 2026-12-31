# Skipped days — ongoing media-rights blocker

The media-rights blocker below stops every **Reel** day (Mon/Tue/Thu/Fri/Sun). It
does **not** stop Wed/Sat, which are Carousels: PIPELINE.md §3 option 3 allows
licensed stock on a non-venue-specific editorial Carousel. Each entry below
records one skipped run. Stopped under PIPELINE.md §0 ("If rights ... cannot be
verified, stop without adding a queue item"). As of 2026-12-31 that is **seventy-three
consecutive *recorded* Reel-day skips** — "recorded" because 2026-12-25, 2026-12-27 and
2026-12-29 were Reel days on which the workflow did not run at all, so no skip was written
down (see the 2026-12-28 and 2026-12-31 entries) — and with the action block withdrawn it is
the main thing standing between the account and a daily *authoring* schedule — publishing is
separately dead on the token below. Re-measured again 2026-12-31: **no file in `content/`
has ever carried `asset_source: original` or `partner_licensed`** (15 of 55 files
are policy-v2 and all 15 are `licensed_stock`, all `format: carousel`), so the gate
has never once been cleared, and **all 15** photos added since the policy rewrite are
pipeline-fetched Carousel stock. New on 2026-11-19: the repo contains **no video or
audio file at all** — re-checked 2026-12-31, still zero. Corrected 2026-12-13: of the
**56** files in `assets/photos/`, **55** were added by `claude[bot]` and **1** by a
human — see criterion **(r)** below, which is why that one does not clear the gate
either.

**NEW 2026-12-31 — the private route's last untested shape: a *global* operator does run a first-party
press image library of its own hotels, and it is password-gated with no licence text of any kind.** Every
option-2 measurement to date has been taken on a *Korean* rights holder. Thursday's bar pillar sat inside a
Marriott-brand hotel, so the parent is **Marriott International** — a non-Korean operator large enough to
run global press infrastructure — and it fails in a shape this ledger has not recorded. Two findings:

1. **`marriott-international.pressarea.com/en/imagelibrary` is real, first-party and gated.** It is an
   image bank of Marriott's own properties (entries read today include *"The Ald Hotel The Hague
   anticipated to join Tribute Portfolio"*, *"Signing Ceremony between Blacksand and Marriott
   International 1"*, *"Moxy Budapest Dowtown Opening May 2026 002"*), filterable by brand
   (Ritz-Carlton, Sheraton, W) and by theme (Luxury, Family, **Foodie**). Downloading raises a
   **Password Protected** dialog: *"To download this content you require a password,"* pointing at
   `pressoffice@marriott.com`. **Nowhere on it is there an editorial-use, commercial-use, attribution or
   modification term — not a restrictive one, not any one.**
2. **The newsroom that would carry those terms cannot be read at all.** `news.marriott.com` returns
   **HTTP 200 and the identical 2,544-byte HTML shell on every path** — `/`, `/terms-of-use`,
   `/sitemap.xml` all serve `<title>Marriott News Center</title>` and nothing else; it is a
   client-rendered SPA, so `WebFetch` sees only the title and curl only the shell. Its `robots.txt` is two
   rules, and the first one is **`Disallow: /static-assets/*`** — the publisher's own crawl policy
   excludes the asset path.

Hence criterion **(af)**: *a global operator's press image library is a **distribution control, not a
licence**. A press-office password tells this pipeline nothing about what it may do with the file, and the
site states no terms to find out; the newsroom that would state them is a JS application serving one empty
shell on every route, with its asset directory robots-excluded.* Set beside the three shapes already
measured, the private/public routes now cover the whole grid, and **not one cell yields a usable grant**:

| route | asset | licence text |
|---|---|---|
| Korean operator 이용약관 (12-24, **(aa)**) | — | **express prohibition** of commercial reuse without 사전 승낙 |
| Korean parent newsroom (12-24, **(ab)**) | downloadable | **CC BY-NC-ND** — readable, two clauses unusable |
| Korean public photo bank (12-28, **(ac)**) | **login-walled** | 공공누리 **제1유형** — quotable, perfect, unfetchable |
| **Global operator press library (today, (af))** | **password-walled** | **none published at all** |

Read together with (ac) the pattern is sharp: **where the licence is good the asset is gated, and where the
asset is gated the licence is silent.** Two of the four cells are credential walls, which is why ask 5 —
one free registration — remains the cheapest thing on the list.

**NEW 2026-12-31 — a correction that matters to ask 5: the `data.go.kr` API gateway is alive. It is
KTO's *own* API host that has been swallowed by the login wall.** 12-28 reported 포토코리아's
`phoko.visitkorea.or.kr` → 301 → `conlab.visitkorea.or.kr/TAP/` → 404 and named the `data.go.kr` API as
"the sole access path". Re-measured today, the withdrawal has spread one host further and the access path
has survived:

| host | 12-28 | today |
|---|---|---|
| `phoko.visitkorea.or.kr` | **301** → CONLAB | **HTTP 000** — degraded further, no response at all |
| **`api.visitkorea.or.kr`** (TourAPI's own host) | not measured | **301 → `https://conlab.visitkorea.or.kr/TAP/`** — *new*, the KTO API host is now inside the same wall |
| **`apis.data.go.kr`** (the portal gateway) | not measured | **alive** — answers with a well-formed `<OpenAPI_ServiceResponse>` / `NO_OPENAPI_SERVICE_ERROR` ("해당 오픈API 서비스가 없거나 폐기됨"), i.e. a live gateway correctly rejecting a pathless request |
| `www.data.go.kr` | 200 | **200** — unchanged |

So the thing a service key buys is **still there**: the 제1유형 photographs are published through the
**공공데이터포털 gateway**, not through `api.visitkorea.or.kr`, and that gateway is answering. Anyone
reading the 12-28 entry alone might conclude KTO's API had gone the way of its web front end and that
ask 5 was now pointless. It is not — but the margin is thinning by the week, and it is now the *only*
route in the table above whose asset wall a human can clear for free.

**NEW 2026-12-31 — a cheap substitute for the (ad) Wayback-mirror grep, found by accident.** (ad) (12-28)
says to grep an operator page for `web-static.archive.org` / `bundle-playback` / `wombat` before reading it
as evidence of current operation. That grep could not be run today: `marriott.com` serves **HTTP 403
(`server: AkamaiGHost`)** to curl while `WebFetch` reads it normally, so there is no raw HTML to grep.
But the 403 *is* the evidence — it arrives with `canary_intv`, `akmCC`/`akmSC` edge cookies, a
`device-characteristics=brand_name=cURL` fingerprint and `retry-after: 28800`, which is a live
bot-management stack making a decision about this request. **A re-hosted crawl dump cannot do that.** So:
*where the (ad) grep is impossible because the host blocks raw fetches, a live bot-management 403 — edge
cookies, UA fingerprinting, per-request headers — is itself positive evidence of a live origin.* Recorded
with its own caveat: it proves the **origin** is live, not that the **page** is current, so it replaces
only the mirror half of (ad), never the content-freshness half. (Method note worth keeping: **do not
`curl -I` an Akamai-fronted host you need `WebFetch` to read.** The `retry-after: 28800` that came back
from `/about/terms-of-use.mi` immediately after the HEAD probe is consistent with the probe having cost
this egress IP its read access to that path for eight hours.)

**NEW 2026-12-28 — the best licence this ledger has ever found over *named-venue* photography exists,
in writing, from the rights holder — and the bank it licenses has been taken off the public web. The one
remaining way in is a free registration a human can do in five minutes.** Every acceptable licence found
here has come from a Korean public body (11-26, 11-29, 12-11, 12-17), and **포토코리아** — 한국관광공사's
~100,000-frame photo bank — is the only such surface that covers *specific venues* instead of generic
food. Its licence is stated by the rights holder on the government data portal,
`data.go.kr/data/15101914` (**한국관광공사_관광사진 정보**, 제공기관 **한국관광공사 디지털콘텐츠팀**,
이용허락범위 **제한 없음**, 비용 무료): *"포토코리아의 사진들은 **공공누리 1유형**의 콘텐츠들로서,
자유롭게 다운로드 및 활용이 가능합니다."* **제1유형 is 출처표시 only — commercial use permitted,
derivative works permitted** — and that pair is exactly what every other grant in this ledger fails:
공공누리 제4유형 (12-21), CC BY-NC-ND (12-24) and the 44-of-60 share-alike wall measured on Commons
today. It is also the only grant for which ask 4's ND problem never arises. But measured today
**`phoko.visitkorea.or.kr` → 301 → `conlab.visitkorea.or.kr/TAP/` → 404**, and that host's root is
**"CONLAB WORKSPACE (임시 로그인 화면)"**: the bank has been folded into an authenticated internal tool,
leaving the `data.go.kr` API as the sole access path and **a service key as the only thing between this
pipeline and a usable photograph of a named Korean venue**. Hence criterion **(ac)**: *the public route's
defect is no longer only that KOGL's terms page is unreadable (**(z)**) — the one bank that licensed
named-venue photography at **제1유형** is now login-walled, so its licence is quotable and its assets are
unobtainable. A grant you can quote and cannot fetch is not a grant.* **This promotes standing ask 5 from
a convenience to the cheapest intervention that could unblock the Reel format**, and unlike asks 1–4 it
needs no policy decision, no code change and no re-authorisation.

**NEW 2026-12-28 — asked of Wikimedia Commons for the first time, the 12-21 question gets the same
answer, and the single file that looked like the exception is a false licence claim.** 12-21 tested
whether an *operator* ever self-publishes open-licensed media and found, on YouTube, twenty CC videos
across five operators and not one operator-run channel. Commons is the other self-publishing surface and
had only ever been mined here for stock. Queried over **`Category:Restaurants in Seoul`** (60 files with
`extmetadata`): **44 of 60 share-alike**, 8 attribution-only CC BY, 7 CC0, 1 PD — the first denominator
this repo has for the share-alike wall standing since 10-10 — and **not one file uploaded by a venue
operator**; the uploaders are editors, travellers and Flickr mirrors. So **(y)** holds on Commons exactly
as on YouTube, and the two largest open surfaces agree: *Korean food-and-drink operators do not release
their own venue media under an open licence anywhere a machine can find it.* The apparent exception,
`File:Hanilkwan ad1.png` / `ad2.png` — a venue's name, `Credit: Own work`, **CC BY-SA 4.0**, categorised
*Self-published work* — has the description *"1957년 10월 5일자 동아일보 한일관 광고"*: a **1957 Dong-A
Ilbo newspaper advertisement**, which uploader 맛객 cannot own or license (and at 243 × 219 px was never
usable). Hence criterion **(ae)**: *a Commons licence field is a **claim by an uploader**, not a verified
grant, and it can be flatly wrong in a way that is invisible until the description is read. The 12-05
two-step upstream check is not optional.* Note the symmetry with (ac): the route with a **true** licence
has no reachable asset; this asset had no **true** licence.

**NEW 2026-12-28 — the first source in this ledger to fail on *authenticity* rather than reachability or
licence: an operator's "official site" that is a re-hosted Wayback snapshot.** `www.hadongkwan.com` is
today's operator's real domain, answers **HTTP 200** behind Cloudflare, and reads as exactly the
first-party page §2 wants — `<title>하동관</title>`, **사업자등록번호 202-08-67525**, **영업시간 : 오전
7:00 ~ 오후 4:00**, a 오시는 길 section, a photo gallery, and the footer *"Copyright © Hadongkwan &
webactually. All rights reserved."* It is a crawl dump: it loads
`web-static.archive.org/_static/js/bundle-playback-8f3d971ae9.js`, `wombat-f391c9af1a.js`,
`ruffle.js` and `iconochive-b84f785b1c.css`, serves every asset from
`/assets/www.hadongkwan.com/wp-content/…`, links `web.archive.org/web`, and carries **2014년 11월** as its
newest content date against an HTTP `last-modified` of **2026-08-08** — a recent mirror of a twelve-year-old
site. Hence criterion **(ad)**: *an operator domain can return 200 and look first-party while serving an
archived crawl of a dead site. **Grep for `web-static.archive.org`, `bundle-playback`, `wombat` and
`/assets/<own-domain>/` before reading an operator page as evidence of current operation — or as evidence
of the operator's current rights posture.*** Both readings would have been wrong today: those are 2014
hours, and that is a 2014 reservation by a web agency that may no longer act for the venue. (x) said a
promising path is not a grant until it is read; (ad) adds that **a page that has been read is not current
until its freshness is checked**.

**NEW 2026-12-28 — three days vanished, and for the first time two of them were Reel days, which means
the skip counter has been flattering the workflow.** `git log` tip on arrival was still **1feaa0a**, the
12-24 skip, so **12-25 (Fri, reel)**, **12-26 (Sat, carousel)** and **12-27 (Sun, reel)** each produced
no commit, no queue entry, no content file and no ledger line. With 12-09, 12-12, 12-16, 12-19 and 12-23
that is **six consecutive Carousel losses**. The new part: until now the blocked format was at least
*reliable* — Reel days ran, measured and logged a skip every single day — so the `daily-content.yml`
fault is **not** specific to the longer Carousel path, and "71 consecutive skips" was only ever counting
the days the workflow survived long enough to write one down. **Ask 1 is unchanged in priority and worse
in receipt for the sixth week running.** (Correction to the 12-24 entry, which set the watch date: it
named the next Carousel day as "Sat 2026-12-27" — 12-27 was a **Sunday**, the Saturday was **12-26**, and
it is one of the three lost days. Next Carousel day is **Wed 2026-12-30**.)

**NEW 2026-12-24 — the first operator-published Creative Commons licence this ledger has ever found.
Operator grants *do* exist; they are published at the one CC tier the renderer cannot use.** Every
option-2 failure to date has been an *absence*: no channel (12-07's (j)), only Instagram (12-10's (m)),
a press page pointing inward (12-13's (q)), a second rights holder (12-14's (s)), "All rights reserved"
with no terms page (12-18's (v)), an intermediary transmitting a text right (12-20's (w)), a brand-guide
spec sheet (12-20's (x)), or an uploader who is not the operator (12-21's (y)). Thursday's bar pillar
found the opposite shape — **an operator-side channel that states a licence over its own venue
photography, in plain Korean, on a published policy page** — and it is the wrong licence.
**신세계그룹 뉴스룸** (`shinsegaegroupnewsroom.com`) is the first-party corporate newsroom of the group
that owns **㈜조선호텔앤리조트**, today's operator. It is not a press-clipping board (12-13's (q)) and
not an intermediary (12-20's (w)): it carries a **MEDIA LIBRARY** section in its own top-level nav
(`/category/media-library/image/`) with a 그룹사 filter that includes **조선호텔앤리조트**, date
filters, a multi-select UI reading *"선택한 이미지 0 개 다운로드"*, and a bulk zip export whose endpoint
is the **only** path its `robots.txt` disallows (`Disallow: /*action=download_media_library_as_zip*`,
everything else `Allow: /`). That is an image bank built for the express purpose of handing the group's
photographs to third parties — 12-20's shape, but **first-party**, with no intermediary in the middle.
Its `/policy` page (*뉴스룸 운영 정책*), item **1) 저작권(Copyright)**, states:

> *"뉴스룸에서 제공하는 **모든 정보는 크리에이티브 커먼즈 라이선스(CCL) 정책에 따라** 복제와 배포,
> 전송, 전시 및 공연 등에 활용할 수 있습니다. 단, 정보 사용자는 뉴스룸에서 제공하는 정보를
> **상업적인 목적이 아닌 개인 용도로만** 사용할 수 있습니다."*
> · 저작자 표시 : 해당 콘텐츠의 원저작자를 표시해야 합니다.
> · 비영리 : 귀하는 이 저작물을 **영리 목적으로 이용할 수 없습니다.**
> · 변경금지 : 귀하는 이 저작물을 **개작, 변형 또는 가공할 수 없습니다.**

That is **CC BY-NC-ND**, granted by the operator's own parent over the operator's own venue imagery, and
it fails twice. **NC**: an @-handle account posting promotional travel content is commercial use — the
reading 12-20 already applied to Newswire's *"사전 동의 없이 상업적인 목적으로 사용할 수 없습니다"*, and
the same words appear here. **ND**: `scripts/cardnews.py` cover-crops, duotones and overlays type, which
is 개작·변형·가공 by definition, so ND bars this pipeline outright regardless of NC. Hence criterion
**(ab)**: *an operator grant is no longer hypothetical. A Korean operator large enough to run a corporate
newsroom will state a Creative Commons licence over its venue photography, and the tier it states is
**BY-NC-ND** — attribution this pipeline can meet, plus the two clauses it cannot.* Note the convergence,
which is the useful part: the 12-21 preamble records 서울 mediahub badging **공공누리 제4유형**, the public
route's NC + no-derivatives tier, and the own-work Commons photographs of 안동장 failing on
**share-alike**. **Every route that actually publishes a readable licence lands on a restriction the
renderer trips.** The share-alike cases fail on one letter; this one fails on two clauses — and **one of
them is a property of `cardnews.py`, not of the account**. A non-derivative render path (uncropped,
un-duotoned, no overlay) would leave only NC standing, which is the first time ask 4 has had a
*technical* lever rather than only a prose one.

**NEW 2026-12-24 — on the private route the published 이용약관 is not a step toward a grant; it is where
the refusal gets written down, and it is the same sentence at every operator.** 12-18's (v) measured an
operator with **no** terms page and read its bare "All rights reserved" as a reservation. Today's
operator has the terms page (v) was missing. `josunhotel.com/policy/agreement.do` — **㈜조선호텔앤리조트
이용약관, 2024년 11월 1일 개정안** — carries **제21조 (저작권의 귀속 및 이용제한)**:

> ① *"웹사이트가 작성한 저작물에 대한 저작권 및 기타 지식재산권은 웹사이트에 귀속합니다."*
> ② *"이용자는 웹사이트를 이용함으로써 얻은 정보 중 웹사이트에 지식재산권이 귀속된 정보를 **사전
> 승낙 없이 복제, 송신, 출판, 배포, 방송 등 기타 방법에 의하여 영리목적으로 이용하거나 제3자에게
> 이용하게 하여서는 안 됩니다.**"*

So the posture moves from *reservation* (12-18) to **express prohibition of exactly the use this pipeline
needs**. The reason this generalises is that the clause is **standard-form boilerplate**, measured
verbatim at three independent companies across two sectors, three of three tested:

| operator | article | wording |
|---|---|---|
| **㈜조선호텔앤리조트** (hospitality) | 제21조 | "…사전 승낙 없이 복제, 송신, 출판, 배포, 방송 등 기타 방법에 의하여 영리목적으로 이용하거나 제3자에게 이용하게 하여서는 안 됩니다." |
| **SK네트웍스㈜워커힐** (hospitality) | 제22조 | "…사전 승낙 없이 복제, 송신, 출판, 배포, 방송 기타 방법에 의하여 영리목적으로 이용하거나 제3자에게 이용하게 하여서는 안됩니다." |
| **오아시스마켓** (retail) | 제28조 | "…사전 승낙 없이 복제, 송신, 출판, 배포, 방송 기타 방법에 의하여 영리목적으로 이용하거나 제3자에게 이용하게 하여서는 안 됩니다." |

Hence criterion **(aa)**: *a Korean operator's 웹사이트 이용약관 carries a 저작권의 귀속 및 이용제한
article that expressly forbids commercial reproduction or redistribution without 사전 승낙. It is
boilerplate — the same sentence, article number aside, at every company large enough to publish terms —
so finding a terms page should **lower** a candidate's score, not raise it, and the private route needs
no further per-operator measurement on this point.* It pairs with (ab) into the full private-route
picture: **the terms page forbids, and the newsroom grants NC+ND. Neither is silence, and neither can be
read as permission.** (Caveat recorded honestly: the clause reads as 공정거래위원회 전자상거래 표준약관
language, but the standard form itself could **not** be retrieved from this runner to confirm the
numbering, so "standard-form boilerplate" rests on the three measured instances, not on the published
standard.)

**NEW 2026-12-24 — a smaller trap worth one line: a path literally named `media` was a CCTV policy.**
`josunhotel.com/policy/media.do` sits in the same footer group as the terms and privacy pages and reads,
from its URL, exactly like the media-usage page option 2 needs. It is **영상정보처리기기 운영·관리방침**
— the 개인정보보호법 제25조 CCTV notice, 2026년 10월 21일 개정안, listing 293 fixed cameras at 조선 팰리스
and the named 관리책임자 for each hotel. Nothing about press or image reuse anywhere on it. Same lesson as
(x): **a promising path or page title is not a grant, and should not raise a candidate's score before it
is read.**

**NEW 2026-12-24 — (z) re-measured and it has moved, not lifted: the ministry web is back, KOGL is still
dead, and 공유마당 has flipped into a curl-only block.** 12-22 recorded the Korean public-sector web as
silently dropped from this runner. Measured again today with the same method:

| host | 12-22 | today |
|---|---|---|
| `korea.kr`, `mafra.go.kr`, `mcst.go.kr`, `data.go.kr` | never completed TCP | **301 / 200** — reachable |
| `www.seoul.go.kr`, `visitkorea.or.kr`, `at.or.kr` | 200/30x | **200 / 302** — unchanged |
| `www.kogl.or.kr` (the terms page every 공공누리 badge links to) | TLS completes, no HTTP response | **unchanged** — HTTP 000 in 0.99 s, `curl: (52) Empty reply`, and `WebFetch` still `socket hang up` |
| `www.copyright.or.kr`, **`gongu.copyright.or.kr`** | read successfully on 12-05 and 12-11 | **HTTP 400, body `<H1>Request Blocked</H1>`** to curl |
| `thesool.com`, `localdata.go.kr`, `news.shinsegaegroup.com` | — | 400 WAF / 000 / 000 |

Two consequences, and the second matters more than the first. (1) **(z) narrows to KOGL itself**: the
ministry boards are readable again, so the public-operator route can be researched, but the licence text
its badges point at still cannot be read, so (z)'s core objection — a 공공누리 grant can be assumed but not
verified — survives on the one host that counts. (2) **The two-step licence check every Carousel in this
repo depends on is now half-blocked at the transport layer.** `gongu.copyright.or.kr` is the upstream the
12-05 run cross-checked against Commons, and the step whose *disagreement* caused the 12-04 skip. It
returns the WAF block to curl — **but `WebFetch` reaches it normally** (fetched today: the live 공유마당
front page, 한국저작권위원회 footer, notices dated 2026-11-19 / 2026-12-08). So this is a **route** failure,
not a reachability one, and the practical instruction for the next Wed/Sat run is concrete: **do the
공유마당 upstream check with `WebFetch`, not with `curl`, and do not read a curl 400 from
`*.copyright.or.kr` as evidence about a licence.**

**NEW 2026-12-24 — a fifth consecutive silent Carousel loss; the streak is now five weeks unbroken.** Wed
**2026-12-23** (§1 row 3, carousel/cafe) left **no commit, no queue entry, no content file and no line in
this ledger**; the `git log` tip on arrival today was still **6d434fd**, the 12-22 skip. With 12-09,
12-12, 12-16 and 12-19 that is **every Carousel day since 12-05** — the working format has now failed
five consecutive times while the blocked one has run and skipped every single day. `IG_ACCESS_TOKEN` is
therefore **untested since 2026-12-05 (19 days)** and the last successful publish is **2026-10-07 — 78
days**. **Ask 1 (`--max-turns`) is unchanged in priority and worse in receipt for the fifth week
running.** Next Carousel day is **Sat 2026-12-27**.

**NEW 2026-12-22 — the first blocker here that is *environmental* rather than editorial: from this
runner the Korean public-sector web is silently dropped, so a 공공누리 grant can no longer be
verified at all.** Every acceptable licence this ledger has ever found came from a Korean public
body (11-26, 11-29, 12-11, 12-17). Measured today by `curl` from the runner, with DNS resolving
correctly for all of them: **`www.kogl.or.kr` completes a TLS handshake, verifies its certificate,
then sends no HTTP response and shuts the connection** (HTTP 000 in 0.9 s — an application-layer
drop, not a timeout), and `korea.kr`, `mafra.go.kr`, `mss.go.kr`, `mcst.go.kr`, `heritage.go.kr`,
`nongsaro.go.kr`, `foodsafetykorea.go.kr`, `data.go.kr`, `localdata.go.kr` plus every smaller
municipal host tried (`utour.go.kr`, `tongyeong.go.kr`, `busan.go.kr`, `jeonju.go.kr`,
`gangneung.go.kr`) never complete TCP at all. `WebFetch` — a different network path — fails the
same two ways (`socket hang up` on `kogl.or.kr/info/licenseType1.do`, no answer from `mafra.go.kr`),
so it is not a curl artefact. It is **not** a Korea block: `seoul.go.kr`, `gyeongnam.go.kr`,
`at.or.kr`, `sbiz.or.kr`, `visitkorea.or.kr` and `visitseoul.net` all answer 200/30x, as do
`commons.wikimedia.org`, `images.unsplash.com` and `youtube.com`. Hence criterion **(z)**: *measure
the public-sector route for **reachability** before measuring it for licence. The terms page every
공공누리 badge links to is unreadable from here, so a KOGL grant can be assumed but not verified,
and §0 forbids assuming.* The sting is specific to today's pillar: **local food is regional by
construction**, and both authoritative municipal sources for today's subject were unreachable,
forcing §2 onto KTO — which per criterion **(o)** promotes rather than operates, and whose listing
for this venue carries **no photograph at all** under `Copyright© Korea Tourism Organization. All
Rights Reserved.` with no 공공누리 badge. Its Korean sibling's only rights language is a
**submitter-side** warranty (*"저작권 보증 및 제공에 동의합니다"*) — a promise **to** the portal, not
a grant **from** it.

**NEW 2026-12-21 — the first *readable* video licence in this ledger, and the first real CC BY grant
found on media of a named venue. It is the **uploader's** grant, and on this subject matter the
uploader is never the operator.** Every option-2 test so far has read a licence off a *page*: an
operator's site (12-06, 12-14, 12-18, 12-20), a press room (12-03), a government release (11-26,
11-29, 12-17), an intermediary's 이용약관 (12-20). Monday's restaurant pillar tested the shape that
needs no page at all — the **platform licence toggle**, where a creator flips their own upload to
Creative Commons and the platform states the licence on the work itself. On YouTube that toggle emits
**CC BY 3.0** (Attribution only — *not* share-alike), which would clear the one licence objection this
repo has raised on every Carousel photo since 10-10. **It is readable from this runner**: `curl` of a
watch page over a browser UA contains the exact string `Creative Commons Attribution license (reuse
allowed)` inside `metadataRowContainer`, and the row is **absent** on a standard-licence video — so
presence is a positive receipt, not an inference, and YouTube's CC search filter
(`&sp=EgIwAQ%3D%3D`) enumerates candidates. That matters beyond today: the repo contains **no video
at all** and `scripts/reel.py` has no video input path (12-07), so this is the first time a *moving
image* licence has been read, rather than assumed unavailable.

It dies on **who is holding the pen**. Measured across five operators spanning franchise, heritage and
fine dining — **투썸플레이스, 삼원가든, 교촌치킨, 스타벅스코리아, 태극당** — the CC filter returned
**twenty videos and not one operator-run channel**: travel vloggers (온리마이트래블, 랑카위 가이드 Che),
mukbang channels (윰댕, 제이제이, 맛소녀), a **wedding videographer** shooting inside 삼원가든
(고감독, Mingka Haruharu), a news outlet (**KST by The Korea Times**, on 12-20's own subject 태극당),
a think tank (자유기업원) and a **city hall** (시흥시청). Same result on today's venue: three CC BY
videos touch 안동장 (`3aTXd8DKGVw`, `bsfg3Fg0jrM`, `eAY7TVYnR_0` — each individually confirmed from its
own watch page), aged **5, 6 and 8 years**, all of them third-party vlogs. Hence criterion **(y)**:
*a platform's public-licence toggle is a genuine, readable CC BY grant — **by the uploader**. Where the
uploader is not the operator it is §3 **option 3** media, i.e. `licensed_stock`, i.e. Carousel; and it
is weaker than it looks even there, because a visitor filming inside someone else's dining room
asserts a licence over the interior, the other diners and the background music they do not clearly
hold — 12-04's criterion (g)/(h) problem with no Commons reviewer anywhere in the chain.* The route is
closed **generally**, like (w): it needs no further per-venue measurement, and it will reopen the day an
operator flips its own channel to CC — which is correspondence (12-18's (v)) wearing a different hat.

**NEW 2026-12-21 — the best venue-specific stills this ledger has ever located, on today's subject, and
they are share-alike.** Wikimedia Commons holds **three own-work photographs of 안동장** —
`File:Andongjang.jpg`, `Andongjang 01.jpg`, `Andongjang 02.jpg`, all `Credit: own work`, all
**4032 × 3024**, shot **2024-07-16**, HTTP **200** straight off `upload.wikimedia.org` with no
credentials. Against the ledger's own acceptance list they clear **(b)** resolution by a wide margin
(2.3× the 1600 px floor and larger than every photo this repo has shipped), **(c)** photograph not
logo, **(d)** current premises (2024, two years after the subject's last recorded renovation), **(e)**
venue independently verified — see §2 — **(f)/(i)** retrievable and permitted, and **(g)** is *not in
play at all*, because own-work uploads are the one case where there is no third-party source URL to
re-check. That is the cleanest licence chain any venue-specific candidate has had here. They are
**CC BY-SA 4.0**, and `scripts/cardnews.py` renders a cropped, duotoned, text-overlaid derivative, so
using one would oblige the account to relicense its own post under BY-SA — the obligation this repo has
declined on 10-10, 10-17, 10-21, 10-24, 10-31, 11-04, 11-07, 11-11, 11-18 and 12-05, and declines again.
**The useful part is the near-miss**: the gap between unusable and usable here is one letter of a licence
string, not a missing channel, a WAF, a resolution floor or a dead operator. A **CC BY** own-work
photograph of a verified operating venue would clear everything this ledger has ever measured — and
would *still* be `licensed_stock`, i.e. still barred from a Reel by §3's format×source prose alone.
That is the sharpest form of **ask 4** yet: the blocker is now demonstrably one sentence of prose
standing in front of media that is otherwise fully qualified.

**NEW 2026-12-21 — a public tourism body publishes venue photography with *no rights statement of any
kind*, which is a worse posture than "All rights reserved".** 서울관광재단's official listing for today's
subject (`korean.visitseoul.net/restaurants/안동장-K/KOP012838`, 수정일 **2026.06.26**) carries its own
venue photograph, captioned `안동장_상세01`. A grep over the served HTML for
`저작권|Copyright|공공누리|무단` returns **zero hits** — not a reservation, not a badge, not a policy
link: **nothing**. 12-18's (v) held that "All rights reserved" with no terms page is a reservation and
cannot be read favourably; this is the floor below that, an official body publishing third-party-subject
imagery with no stated posture at all, and it must be read the same way. The photograph is also
**unmeasurable**: its URL is JS-injected, so the alt text is in the HTML and the file is not — a new
**(f)** sub-case distinct from 12-20's TLS mismatch and 12-17's WAF, where the page answers **200**,
`robots.txt` disallows only `/member/ /admin/ /search*`, and the media still cannot be reached from the
source. Note the contrast one body over: the same city's **mediahub** does badge its pages, and badges
them **공공누리 제4유형** (NC + no-derivatives), which bars this pipeline twice over.

**NEW 2026-12-20 — the first channel built *for the express purpose* of moving an operator's media to
third parties, and the grant it transmits is a **text** licence. Freely fetchable, 1633 × 2112,
operator-supplied, intended for republication — and still not option 2.** Every option-2 test to date
has read a licence off a channel the operator built for its *own* audience: a corporate press room
(12-03), its own site (12-06, 12-14, 12-18), a government release (11-26, 11-29, 12-17). Sunday's
cafe/dessert pillar tested the shape nobody had: the **press-distribution intermediary**, whose entire
business is handing operator-supplied text *and photographs* to parties the operator will never meet.
In Korea that is **코리아뉴스와이어 / Korea Newswire** (`newswire.co.kr`), and the dessert pillar is
well represented on it — e.g. `newsRead.php?no=1044626`, a **투썸플레이스** release (2026-10-14) whose
press photo sits at `file.newswire.co.kr` and measures **1633 × 2112**, HTTP **200** off the origin
with no credentials, `robots.txt` disallowing only `/rss /login /member /company` on the site and
`/admin/` on the file host. Criteria **(f)**, **(i)** and **(u)** all pass at once — the first
candidate in this ledger for which that is true. It dies on scope. The live **8차 개정, 시행
2026년 3월 18일** 이용약관 제4조 grants *"합법적인 보도 목적을 위해 … **보도자료 전문**을 게재할 수
있는 **제한적인 재배포 권한**"* on two conditions — *"보도자료 전문 전체를 수정하지 않고 있는 그대로
게재"* and a link back to the original page — then adds *"**사전 동의 없이 상업적인 목적으로 사용할 수
없습니다**"* and a clause letting the company demand deletion or modification which the user must obey
*"24 시간 이내"*. Three separate kills: an @-handle posting to its own audience is commercial use; a
Reel card is not the 전문 reproduced 수정하지 않고; and a permission revocable on 24 hours' notice is
not a licence. The sharpest part is what is **absent**: 사진·동영상 appear in the live terms **exactly
once**, in 제2조's definition of the *submitter's* 자료, and **제4조 contains no image clause at all** —
the 6차 (2015) wording that reportedly let photos be reused with a `(서울=뉴스와이어)` credit is **not
in the current text**. Meanwhile 제3조 ⑨ gives the platform *"제3자에게 제공, 판매, 배포하거나 출판할
수 있는 권리"* over submitted 자료, so the operator's grant flows **into** the intermediary, which is
12-14's criterion (s) with a corporation in the middle. Hence criterion **(w)**: *an intermediary
cannot manufacture the grant option 2 needs. A distribution platform transmits a **text-republication**
right for **news** purposes, expressly non-commercial without consent and revocable on demand; the
photographs ride along as attachments to that right and inherit none of it.* The route is now closed
with the widest reach of any single finding here — it covers **every** Korean operator that distributes
through Newswire, on every pillar and both formats, without further measurement.

**NEW 2026-12-20 — an operator's brand-identity *규정* page is the nearest thing to a published usage
grant that a Korean F&B operator has ever been found to publish, and it regulates **form**, not
permission.** Sunday's subject, **태극당 / Taegeukdang** (1946, 장충동), is the first option-2 candidate
whose own site carries a page literally titled **B.I 규정** (`/p/regulation.php`) — SIMBOL, LOGOTYPE,
LOGOSYMBOL, FONT. Read, it is a **design spec sheet** rendered as three JPEGs (341 × 244, 323 × 243,
309 × 603) with **no licence text, no downloadable asset pack, no 다운로드 link, and not one instance of
무단 / 금지 / 허락 / licen[cs]e anywhere on the page**. Hence criterion **(x)**: *a "B.I 규정" / brand-guide
page tells you how the mark must **look** when someone already entitled to use it does; it is not a
grant, and finding one should not raise a candidate's score.* Its companion page is the receipt for why:
`/p/collaboration.php` lists **~40 collaborations across 2016–2026** — 하티스트, D&Department Seoul,
SUPERGA, LINE FRIENDS, 오뚜기, 피코크, 롯데제과, 아디다스, 아모레퍼시픽, 넥슨, 몽블랑, 삼성전자 비스포크,
헤지스, BEAKER, 키아프 서울, 투썸플레이스, GS25, and 한국문화예술위원회's **2026 베니스비엔날레 제61회
한국관** opening. This operator grants rights to its marks and imagery *routinely* — and does it
**exclusively by negotiated agreement**, which is 12-18's criterion (v) confirmed from the other side:
not an operator that cannot grant, an operator that demonstrably **does**, forty times, every one of
them through correspondence a human had to conduct.

**NEW 2026-12-20 — (u) generalises from the public route to the private one: on both, the licence and
the pixels move in opposite directions.** 12-17 observed that a ministry publishes venue photographs as
document illustrations at document resolution, so the better the licence the smaller the file, and
called two measured points a pattern rather than a law. The private route now shows the same inversion.
12-18's Dinehill had **2048 × 1365** commissioned photography and a bare "All rights reserved"; today's
태극당 has an actively maintained site (product catalogue renewed **2026-06-29**), a published rules page,
a single rights holder and `robots.txt` **`Allow: /`** — and its own venue photography is served at
**346 × 781**, the smallest candidate imagery this ledger has recorded. Against a 1080 × 1920 Reel that
is a **3.1×** upscale; the smallest photo this repo has ever shipped is 1600 × 1065. Only its square
**1080 × 1080** product shots clear anything, and they are packshots, not the venue. **Expect the
operator with the friendliest posture to have the smallest files, on either route.**

**NEW 2026-12-20 — a fourth silent Carousel loss, and the streak is now unbroken for a month.** Sat
**2026-12-19** (§1 row 6, carousel/local) left **no commit, no queue entry, no content file and no line
in this ledger**; the `git log` tip on arrival today was still **a857540**, the 12-18 skip. That makes
**12-09, 12-12, 12-16 and 12-19** — *every* Carousel day since 12-05 — silent misses, i.e. **the working
format has now failed four consecutive times while the blocked one has run every day.** `IG_ACCESS_TOKEN` is therefore **untested since 2026-12-05 (15 days)** and the last
successful publish is **2026-10-07 — 74 days**. **Ask 1 (`--max-turns`) is unchanged in priority and
worse in receipt again**: §3 costs days that are lost on rights anyway, this costs the only two days a
week that can still ship. Next Carousel day is **Wed 2026-12-23**.

**NEW 2026-12-18 — the private-operator route measured with every confound stripped away: a maintained
first-party site, the operator's own commissioned venue photography at **2048 × 1365**, freely
fetchable, a **single** rights holder — and it fails anyway, on the grant alone.** Friday's restaurant
pillar tested the one option-2 shape the ledger had never isolated: a heritage Korean restaurant whose
operator is a **corporate group with a real PR function**, not a family shop (12-07, 12-14) and not a
foreign hotel chain (12-03). **삼원가든 / Samwon Garden** (1976; Apgujeong main branch 1981) is run by
**㈜다인힐 / Dinehill Co., Ltd**, which operates 14 restaurants across 5 brands and runs
`dinehill.co.kr` — a live, maintained WordPress site (contact-form locale revision **2025-12-01**,
December 2026 promotions on the front page). Every criterion this ledger has built to date **passes**:

| criterion | measured today |
|---|---|
| (j) does a channel exist | **yes** — first-party corporate site, plus `samwongarden.com` 302ing into it |
| (m) is the only channel Instagram | **no** — a website the operator controls |
| (q) which way does "press" point | **n/a** — there is no press page at all (see below) |
| (s) joint copyright | **no** — the footer names **one** holder: `Copyright © DINEHILL. All rights reserved.` |
| (f)/(i) retrievable, and permitted | **yes** — images HTTP **200** off the origin with no credentials, and `robots.txt` disallows only `/wp-admin/` |
| (u) resolution | **passes** — `0722_sgdinehill_0158-fin_2mb_수정-1-2048x1365.jpg` measures **2048 × 1365** and `samwon-hero-1.jpg` **1920 × 1158**, both above the 1600 px floor and the first option-2 candidate ever to clear it |
| §0 venue existence / current operation | **passes** — see the entry below; the official Gangnam listing was updated **today** |

It dies on the one thing left: **there is no grant, and no mechanism that could carry one.** The
site's `sitemap_index.xml` enumerates **19 pages** and contains **no 이용약관, no 저작권 page, no terms
of use, no press or media page and no 보도자료 board**; a grep for
`이용약관|저작권|copyright|terms of use|licen[cs]e|무단|press|보도자료|media kit` over five separate
pages returns **exactly one hit each**, and it is the same footer line every time. The `/notice` board
— the only board on the site — is ~40 statutory **수입 쇠고기 이력번호 표시** disclosures plus
reservation and branch-closure notices, i.e. food-labelling compliance, not press material. Hence
criterion **(v)**: *on the private-operator route the binding constraint is the **grant**, and nothing
else. Remove every other confound — maintained channel, own commissioned photography, usable
resolution, permitted retrieval, a single rights holder, a published corporate email — and §3 option 2
still fails, because "All rights reserved" with no terms page is a **reservation**, not a silence that
can be read favourably. No improvement in venue selection can clear option 2; only correspondence can,
and correspondence needs a human.* This is the practical end of the search for a better-positioned
operator: five private operators have now been measured across three pillars (hotel 12-03, cafe 12-06,
cafe 12-13, restaurant 12-14, restaurant 12-18) and the failure has moved steadily *later* in the
chain without ever changing its nature. **Future Reel days should stop spending themselves on operator
selection.**

**NEW 2026-12-17 — the first *in-document receipt* that a 공공누리 badge covers work the badging
body did not create. 12-11 inferred this from a scope line; today it is provable from the file, on a
badge that carries no scope line at all.** Thursday's bar pillar re-opened the one route that has
ever produced an acceptable licence — the public body that **operates** the venue (criterion (o)) —
on MAFRA's own release for **전통주갤러리 두타몰점**, board `792`, article **578421**, *"동대문 핫플
속으로 들어간 전통주...MZ세대 만나다."* (보도자료 7.10. 조간). The page carries a **typed KOGL Type 1
badge** linking `licenseType1.do`: *"농림축산식품부이(가) 창작한 … 저작물은 「공공누리」 출처표시 조건에
따라 이용할 수 있습니다"* — attribution only, commercial use and derivatives permitted, **no
"텍스트에 한하여", no third-party-copyright exclusion, no scope line of any kind.** The release ships
**no image attachment**; its media sits inside the .pdf/.hwpx/.hwp documents. Extracting the **12 MB
HWPX** (a zip; 13 embedded images) finds, next to the venue photographs, **a 2000 × 2000
white-background studio product shot of a commercial brand's bottle** — 가무치 / *jari*, a
retail soju — and **a 2481 × 3508 CMYK designed opening poster**. Neither is ministry work.
Hence criterion **(t)**: *a 공공누리 badge on a press release is a **posting-level** label on a
compilation; it cannot be relied on for any individual embedded image whose authorship the page does
not separately state.* The sting is the inversion: **a badge with no exclusions is weaker evidence
than a badge with one**, because the one with a scope line at least tells you where the boundary
runs. Every policy-v2 photo in this repo was licence-checked at the *file* level, so nothing here is
compromised — but it closes the route 11-26 called the narrowest remaining unblocking option.

**NEW 2026-12-17 — 11-26's work-scope failure is *fixed* and the candidate dies one step later, on
resolution. On the public-operator route the licence and the pixels move in opposite directions.**
11-26 found a 공공누리 제1유형, **7360 × 4912** interior photograph of 전통주갤러리 that was unusable
only because it showed the 2015 Insa-dong premises the gallery had left. The **2호점** release fixes
exactly that: it carries photographs of the **current** premises — a Doota Mall exterior, and an
interior frame in which the **"The Sool Gallery" signage, the liquor shelving and the tasting
fridges are plainly legible**. Both are **640 × 480**, and the **HWPX original** — the 12 MB source
document, not the 1.3 MB PDF rendering of it — carries them at the **same 640 × 480**, so that is
the ministry's publication resolution and not a downsampling artefact. Against a 1080 × 1350 slide
and a 1080 × 1920 Reel that is a 2.25×–4× upscale; the smallest photo this repo has ever shipped is
**1600 × 1065**, and 11-29 rejected a government photo set at **996 × 747** on this same ground.
Hence criterion **(u)**: *on the public-operator route, expect resolution to fail before authorship
does — a ministry publishes venue photographs as **document illustrations at document resolution**,
so the better the licence, the smaller the file.* Two measured points (996 × 747, 640 × 480) is a
pattern, not yet a law, but it should set expectations before a run spends itself here again.

**NEW 2026-12-17 — the operator's own consumer portal is WAF-blocked to this runner, so the one
channel that might carry aT's gallery photography at web resolution cannot be read at all.**
`thesool.com` — the 우리술 portal **aT itself runs**, and the operator of record for both Sool
Gallery branches — returns **HTTP 400, body `<H1>Request Blocked</H1>`** on the root, on
`/front/main/M000000001/index.do`, on the gallery content page `/front/contents/M000000074/view.do`
and on the `www` host, to WebFetch **and** to curl with a browser UA and `Accept-Language: ko-KR`.
This is the first time **criterion (f)** (retrievability) fails on the *operator's own* site:
12-01's (f) was a state CDN and 12-06's (i) was a private site that answered **200** while its terms
forbade the fetch. Here there is nothing to read in either direction — neither licence nor media.

**NEW 2026-12-17 — a second silent Reel-day miss, and the third consecutive Carousel day to vanish.
The token test 12-13 scheduled for 12-16 did not happen.** Tue **2026-12-15** (§1 row 2, reel/local)
and Wed **2026-12-16** (§1 row 3, carousel/cafe) each left **no commit, no queue entry, no content
file and no line in this ledger**; the `git log` tip on arrival was still **41c7ffb**, the 12-14
skip. 12-16 is precisely the day the 12-13 entry nominated as the next `IG_ACCESS_TOKEN` test, so
**three consecutive Carousel days — 12-09, 12-12, 12-16 — have now been lost silently**, the token
is **untested since 2026-12-05 (12 days)** and the last successful publish is **2026-10-07 — 71
days**. Cause is **not diagnosable from inside the repo**: a silent miss leaves no trace an agent
can read, and this agent cannot read the Actions log. **Ask 1 (`--max-turns`) is unchanged in
priority and worse in receipt** — §3 costs days that are lost on rights anyway; this costs the two
days a week that can still ship.

**NEW 2026-12-14 — the old family-run operator *can* have a website with its own venue photos, and it
still cannot grant anything: the copyright line names the web agency as co-holder.** 12-07's criterion
(j), measured on 우래옥, told later runs to assume the restaurant pillar's operators publish nothing at
all. Monday's run found the counter-example and it fails one step further in. **하동관** (1939, Myeongdong,
third generation) runs `hadongkwan.com` with **nine of its own photographs** — the gomtang, the
second-floor room, Seoul-style kkakdugi, the signboard, archival shots of the Susu-dong premises — and
publishes **no terms of use, no 이용약관, no 저작권 page, no press kit, no credit requirement and no
licence**. Its only rights wording is the footer: **"Copyright © Hadongkwan & webactually. All rights
reserved."** That names **two** holders, the operator and the agency that built the site, so even a
hypothetical operator "yes" would be a partial grant. Hence criterion **(s)**: *a jointly credited
copyright line puts a second rights holder between the venue and permission; §3 option 2 then needs
both signatures, not one.* The site's **언론보도** section is 2009–2010 inbound clippings with nothing
newer than **2018** anywhere on it, which extends 12-13's **(q)** to the restaurant pillar. The
private-operator range is now four points, none of them written permission: silence (12-03, hotel),
prohibition (12-06, cafe), a press label with no photos (12-13, cafe), first-party photos +
all-rights-reserved + joint copyright (today, restaurant). **Channel presence was never the binding
constraint — the missing thing is a grant, not a page.**

**NEW 2026-12-14 — (k) generalises from Commons to the commercial free-licence platforms.** The inverse
of the Commons question had never been asked: instead of auditing a stock file's licence, ask whether
any Korean F&B **operator** publishes its own photography where the licence is already machine-readable
and already permits commercial use plus modification — an operator-run **Unsplash / Pexels / Flickr**
account, the one shape where option 2's grant needs no correspondence. An extended search finds **no
Korean restaurant, cafe or bar brand account on any of the three**; `unsplash.com/s/photos/korean-restaurant`
is individual photographers and the Korean-venue hits are travellers' photographs. So those platforms are
third-party to Korean venues exactly as Commons is, and **Reel days should stop hunting there as well**.

**NEW 2026-12-13 — the second Carousel day in a row has vanished silently, so the *working* format
is now failing worse than the blocked one.** Sat **2026-12-12** (§1 row 6, Carousel) left **no
commit, no queue entry, no content file and no entry in this ledger** — the identical signature
12-10 recorded for Wed **2026-12-09**. The `git log` tip is still **6115f67**, the 12-11 skip. The
last queued item of any kind is **2026-12-05**, and `IG_ACCESS_TOKEN` has gone **untested since
12-05** because the 12-12 test the 12-11 entry scheduled never ran (last successful publish
**2026-10-07**, **67 days**). **Ask 1 (`--max-turns`) is the only standing ask with a worsening
receipt**, and it costs the two days a week that can still ship, while §3 costs days that are lost
on rights anyway. Next Carousel day — and next token test — **Wed 2026-12-16**.

**NEW 2026-12-13 — a national rights-*donation* archive cannot yield `partner_licensed` even in the
hypothetical, because donation vests the rights in the state.** Every Commons finding here — (h),
(k) — is an empirical sweep: the `Artist` field has never been an operator. Today's run asked the
same question of a materially different institution, **공유마당** (한국저작권위원회, **1,394,736**
works, the upstream this repo licence-checks against), and it fails *structurally*.
`contents.do?menuNo=200092` defines 기증 as *"자신이 창작한 저작물을 … 국가에 저작권을 기증하는 것"*
— donor must be the **creator** — and states the outcome: *"기증 저작(인접)물의 저작재산권은
**국가에 귀속**되며…"*. So even if a cafe operator donated its own photographs, the licensor on the
file becomes **the state**. The CCL tier is just (h) again: on the real endpoint
(`listWrtImage.do`, `searchWrd=카페`, `wrtTy=10006`) **총 2,470건**, and of the first 24 the 저작자
are **23 natural persons and 1 public agency, 0 operators** — with generic titles ("강원 인제 카페
소품촬영", "따뜻한 카페") that name no venue at all. Hence criterion **(p)**: *a rights-donation
archive converts an operator grant into a third-party grant by construction.* With (o), **every**
Korean public-sector route — the body that *designates* a venue and the body that merely *receives*
a donated work — is third-party to it, so all of them land on `licensed_stock` → Carousel-only.

**NEW 2026-12-13 — correction: a human *has* dropped a photo into this repo, and it is unusable
anyway. That reverses the standing ask.** 12-11 reported "every one of the 56" files in
`assets/photos/` as `claude[bot]`; re-measured by author it is **55 bot and 1 human**. On
**2026-08-25**, commit **392aefd** — *"content: English + photo-required pivot; first English test
post"* — **Steve** added `assets/photos/cheongildip-en.jpg`, in the very commit that wrote the
photo-required policy. So standing ask 3 has already been performed once, **110 days ago**, and it
still leaves a compliant run stuck: `content/2026-08-25-cheongildip-en.json` is policy-v1 with keys
`slug, pillar, handle, publish_at, photo, slides, caption, hashtags` — **no `asset_source`, no
`rights_confirmed`, no `rights_note`** — and a sweep of the whole file finds **no credit, licence or
source line anywhere**, yet the post is **`published`** (media_id 17966641104247745). Hence criterion
**(r)**: *an in-repo photo with no rights record is unusable even though it is already in the repo
and already published; a later run cannot assert `original` on a file whose provenance only a human
knows.* **Ask 3 is reworded accordingly: stills plus the three rights fields, or the drop does not
unblock anything.**

**NEW 2026-12-13 — "보도자료" on a Korean operator's site usually points *inward*.** The cafe
pillar's last untried option-2 shape was the independent operator advertising a press menu — 12-03's
test, on a hotel group. `momos.co.kr/press` carries ~**30 items dated 2024–2026 with view counts**,
and they are press the brand has **received** (articles, interviews), **not** material it offers:
**no press kit, no downloadable photo, no credit requirement, no licence**, and a footer reading
**"Copyright© 모모스커피. All rights reserved."** Hence criterion **(q)**: *establish which direction
a 보도자료 page points before counting it as an option-2 channel.* The private-sector option-2 range
is now three points and none is written permission — photos + **silence** (12-03, hotel), photos +
**explicit prohibition** (12-06, cafe), **no photos at all** behind a press label (today, cafe).

**NEW 2026-12-11 — the state runs a government-verified register of 721 restaurants of exactly the
kind this account exists for, and it ships *zero* photographs. A public body that **designates** a
venue is a third party to it.** Friday's restaurant pillar tested the last untried shape of the one
route that has ever produced an acceptable licence. 11-26 (전통주갤러리, MAFRA + aT) and 11-29
(한국의집, 국가유산진흥원) got as far as they did because the public body **ran** the venue — that is
what made its 공공누리 제1유형 grant an *option-2* grant — and both then died on work-scope (the
premises had moved) and resolution (996 × 747). The shape left untried is the public body that does
not run the venue but **certifies** it, and Korea has one aimed precisely at this account's subject
matter: **백년가게**, run by 중소벤처기업부 with 소상공인시장진흥공단, which designates businesses
trading **30+ years** without changing their main line and **explicitly excludes franchises**. The
2026 intake designated **300** 백년소상공인 (150 백년가게 + 150 백년소공인) out of 747 applicants,
cumulative **2,598** (백년가게 **1,545**), and a published list of 1,139 is **721 restaurants**. That
is a state-maintained directory of old, independent, family-run Korean restaurants — §2 verification
handed over for free. Measured this run, the programme publishes **no usable photograph at all**:

| channel | what it carries | rights posture |
|---|---|---|
| `mss.go.kr` 보도자료 board (`cbIdx=86`, **10,084** entries) | the designation releases | **"COPYRIGHT ⓒ 중소벤처기업부. ALL RIGHTS RESERVED."**, **no 공공누리 badge anywhere**; `저작권 정책` exists as a link *label* only and `foot04.do` is **404** |
| the programme's own portal, `sbiz.or.kr/hdst/main/mainPage.do` | — | **302 → `sbiz24.kr/#/hdst`**, a logged-in support platform that **never mentions 백년가게**, shows **no venue imagery**, and carries **no copyright line and no 공공누리 badge of any kind** |
| `korea.kr` 정책브리핑 republication (`newsId=148929214`, names 신촌기사식당) | the text **plus shop photos** | 제1유형 **"텍스트에 한하여"**, and in terms: *"텍스트를 제외한 사진·이미지·일러스트·동영상 등 자료의 대부분은 정책브리핑이 저작권을 보유하고 있지 않으므로, 이용 전 해당 저작권자의 허락을 반드시 받으셔야 합니다"* |

Hence criterion **(o)**: *the public-sector route is an option-2 route only where the public body
**operates** the venue; where it merely designates, certifies, promotes or regulates it, the body is
a third party and its grant — however permissive — can at best yield `licensed_stock`, i.e. §3
option 3, i.e. Carousel.* The sting is the same shape as (j)'s: the state programmes built around
30-year-old independent restaurants are **designation** programmes by construction, so the better a
register fits this account editorially, the more certainly it is third-party to every venue in it.
This also promotes 11-29's korea.kr observation from one agency's release to the portal's **standing
terms** — the central press portal licenses *text only* and disclaims photo ownership outright — so
**no release republished on `korea.kr` can ever supply media, on any pillar or format.**

**NEW 2026-12-11 — a 공공누리 badge does not warrant that the body owns the whole work, by KOGL's
own definition.** `copyright.or.kr/gov/nuri/rule_info` defines 공공저작물 as material in which a
public body holds *"저작재산권의 **전부 또는 일부**"* — part-ownership is sufficient for the badge —
and that page carries **no clause at all** on third-party copyright, 초상권 or trademark inside a
badged work, routing such questions to a named 공공저작물 책임관 instead. So a badge grants whatever
the body happens to hold; it is not a warranty that it holds everything. That is the general form of
a failure this ledger has now hit three times in three disguises — 11-30's 지자체 제4유형, 12-04's
Commons-tag-vs-source conflict, and today's "텍스트에 한하여". **Read the scope line, not the badge.**

**NEW 2026-12-10 — the bar pillar closes option 2 from the other side, and going over the
operator's head to the awards body does not help.** Two probes this run. (1) **Zest**, No. 2 on
Asia's 50 Best Bars 2026 and Korea's highest-ranked bar, has **no website**; the only channel any
source cites as its own is **Instagram `@zest.seoul`** — the single source §3 names in order to
forbid it. Hence criterion **(m)**: *a venue whose only publishing channel is Instagram is not an
option-2 candidate; the richer its feed, the more precisely §3 forbids it.* This is 12-07's (j)
inverted — not "no channel" but "only the forbidden channel" — and between them the two criteria
cover both ends of the venue spectrum this account exists for. (2) The pillar's canonical
third-party rights-holder, **The 50** (`theworlds50best.com` → `the50.com`), keeps its imagery in a
Media Centre that returns an **empty JS shell with no licence, usage, copyright or login text**, and
its public press area offers only a mailing-list form and **per-category PR-agency email
addresses**; `terms-and-conditions.html` is **404**. Hence criterion **(n)**: *going up the chain
from the operator to the body that commissioned the photography does not shorten the path —
industry media centres are accreditation-gated by construction, converting §3 option 2 into the
same human-in-the-loop problem one step further from the venue.*

**NEW 2026-12-10 — a Carousel day has now been lost *silently*, which reorders the human asks.**
Wed **2026-12-09** — the day 12-06 nominated as the next test of `IG_ACCESS_TOKEN` — left **no
commit, no queue entry, no content file and no entry in this ledger**. Six earlier Carousel losses
were at least diagnosable; this one is not. Wed/Sat are the only days that can currently ship, so
**`--max-turns` now outranks every §3 question**: §3 costs days that are already lost on rights,
while this costs the two days a week that work. Token untested for **64 days** as a result.

**NEW 2026-12-08 — the Commons authorship question is now closed by a full category sweep rather than a
sample: across every Korean F&B file on Commons, the author is *never* an operator.** 12-06 measured
VRT/OTRS tickets and concluded the licensor is always the photographer. Today's run asked the same
question of the `Artist` field of **every** file in the three relevant categories, in one API call
instead of opening files one at a time. `Restaurants in South Korea` **43**, `Cafés in South Korea`
**30**, `Bakeries in South Korea` **18** — 91 memberships, **90 unique files** (`Dessert39 Daegu
store.jpg` is in two), and **0** whose author is a business, a venue or an operator. Every one is a
natural person or a pseudonymous individual account, and a single contributor — 최광모 / `Choikwangmo9`
— is **42 of the 90**. The one business-suggestive username, **`CafeUploader`**, resolves to a
**two-edit account with no user page**, and its single file (`File:DogCafe.jpg`, CC BY-SA 4.0,
2592 × 1936, `Credit: Own work`, shot 2019-12-14) describes "a working dog cafe" and **names no
venue at all**, so on even the most generous reading of who uploaded it it cannot carry a
venue-specific post. Note too that `Category:Street food in South Korea` holds **0 files** — that is
the local-food pillar's own category. Hence criterion **(k)**: *the `Artist` field is the licensor,
and it sweeps category-wide in one request; for Korean F&B it has never once been an operator, so
this ledger should stop re-asking.* This generalises 12-06's "stop running the Commons hunt on Reel
days" from VRT-ticketed files to **all** Commons files.

**NEW 2026-12-08 — on the local-food pillar the Collab branch is void at *authoring* time, one field
before the media question.** Every earlier entry closed the Collab path at the far end: a Collab item
must keep `collab_status: requested` and cannot reach `accepted` without a human, because Instagram
Login cannot invite collaborators. Tuesday's run found it fails earlier than that. §4's required-field
list includes **`partner_handle`**, and both of today's candidate venues — **춘천명물닭갈비**, carried
by the Korea Tourism Organization's *own* English listing, and **원조숯불닭불고기집**, a 1961 Chuncheon
institution — have **no Instagram account at all**; neither has a website or a press page either, only
a phone number on third-party listings. There is no handle to write into the field. This is 12-07's
criterion (j) arriving one step earlier and on a different pillar, and the shape of it is the same:
the venues this account exists for are old and family-run, so the one channel the Collab apparatus
requires is the one they are least likely to have — while Instagram, where such a venue *would* turn
up, is the single source §3 names explicitly in order to forbid it ("Do not scrape venue social
photos"). Hence criterion **(l)**: *on a Collab-candidate day resolve `partner_handle` **first**; if
the venue has no Instagram presence the day is closed before rights are reached, and no amount of
licence research changes it.*

**NEW 2026-12-08 — 12-01's "read a public body's licence from `kogl.or.kr`, never from its
consumer-facing site" re-confirmed, now on a venue listing rather than a photo bank.**
`english.visitkorea.or.kr/svc/whereToGo/locIntrdn/rgnContentsView.do?vcontsId=190285` — KTO's own
English page for 춘천명물닭갈비 — carries "Copyright© Korea Tourism Organization. All Rights Reserved."
and no 공공누리 badge, while the same body's 포토코리아 holdings are KOGL Type 1 on `data.go.kr`.
12-01 observed that split on a photo *gallery*; it holds on individual **venue listings** too. The
reading is unchanged: KTO listing imagery is unusable as presented, and the usable tier is still
behind the service key 12-01 asked a human for.

**NEW 2026-12-08 — ffmpeg is still missing from the runner 85 days after the fix was written down,
and the Reel render still works the moment it is installed.** Re-measured: `scripts/reel.py` dies at
`FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'`; `sudo apt-get install -y ffmpeg`
then succeeds (**ffmpeg 8.0.1-3ubuntu2**) and the full §4 chain runs clean — `cardnews.py` → **7
slides**, `reel.py` → **1080 × 1920, 22.20 s** MP4, audio synthesised because `assets/music/*.mp3` is
gitignored. So on the day a compliant Reel finally exists the render will work, but **only via an
ad-hoc install inside the run**; the 09-15 recommendation (grant `workflows: write`, or hand-commit
an ffmpeg step into `daily-content.yml` — an agent still cannot push to `.github/workflows/`) remains
unapplied. Pair it with the standing reminder that **`IG_ACCESS_TOKEN` is still dead**: nine
consecutive code-190 holds and a last successful publish of **2026-10-07**, now **62 days** ago.

**NEW 2026-12-07 — the §3 Reel media rule is enforced *nowhere in code*. The publisher would
publish a `reel` + `licensed_stock` item without complaint.** Every entry in this ledger argues
about what §3 *permits*; none has asked what the pipeline actually *checks*. It checks less than
PIPELINE.md implies. `scripts/publish.py:76-89` `validate_rights()` tests three things — policy
version, that `asset_source` is one of the three allowed strings, and that `rights_confirmed is
True` — then enforces the **Collab** gate and stops. It never reads `format`. Measured this run by
calling the real function on three synthetic specs:

| spec | result |
|---|---|
| `format: reel`, `asset_source: licensed_stock`, `collab_required: false` | **PASSES** |
| `format: reel`, `asset_source: licensed_stock`, `collab_required: true`, `collab_status: requested` | rejected — *"Collab 게시물은 파트너 수락 확인 후에만…"* |
| `format: carousel`, `asset_source: licensed_stock` | passes (correct) |

So PIPELINE.md §3's "the publisher enforces this" is true of the **Collab** clause and false of the
**media** clause. The rule that has produced sixty consecutive skips lives only in prose, re-read by
one agent once a day; a single run that reads §3 loosely ships a stock photo on a named venue's Reel
and nothing downstream objects. That is the 12-03 receipt — one byte-identical stock frame shipped as
the cover of two different named bars — waiting to happen again, with the difference that the old
allowance was *policy* and this would be *drift*. **Recommended human fix (an agent should not
rewrite the gate on its own judgment): add the format×source check to `validate_rights()`** — if
`format == "reel"` and `asset_source == "licensed_stock"`, raise — **and mirror it as an
authoring-time preflight**, so it fails the run that can still fix it rather than the publish run
that cannot (the same shape as the 10-25 caption-cap recommendation, still unimplemented). Note the
corollary: this also means that if a human chooses unblocking option 3 below (allow stock on Reels),
**no code change is needed to permit it** — the only change needed is to the prose. The code is
already permissive; it is the ledger that has been strict.

**NEW 2026-12-07 — `scripts/reel.py` cannot use supplied footage at all, so half of §3 option 1 is
not implementable and unblocking option 2 must say *photos*.** PIPELINE.md §3 option 1 reads
"original footage/photo supplied by the account owner", and the standing human ask below says "drop
original photos into `assets/photos/`". Read against the renderer, only the *photo* half of either
sentence is real. `reel.py` touches exactly three fields of the spec — `slides`, `slug`, `pillar`
(`scripts/reel.py:236,241,259,266,282`) — and there is no key, no CLI flag and no code path for a
video input. Every segment is built by `ffmpeg -loop 1 -i <slug>_NN.jpg` with a `zoompan` Ken Burns
move (`scripts/reel.py:60-70`); the MP4 is a concat of those stills plus audio synthesized at run
time. A Reel here is a slideshow of `cardnews.py` output, always. **Consequence for the human ask:**
an owner who drops a `.mov` or `.mp4` into the repo will find it silently unused — it needs new code
in `reel.py` *and* a new spec field. An owner who drops **stills** into `assets/photos/` and names
them in `bg_image` unblocks a Reel the same day, with no code change. The ask below is reworded
accordingly. (Also worth saying plainly, because the ledger has never said it: §3's preference order
puts *footage* first, and this pipeline has never been able to use footage at all.)

**NEW 2026-12-07 — the option-2 range is now complete, and its third point is the restaurant
pillar's normal case: the operator publishes *nothing*.** Three runs have now probed §3 option 2 on
a private operator and the results line up on one axis. 12-03, Four Seasons: a real press room,
seven downloadable photos, **and no grant** — silence. 12-06, NUDAKE: its own photography on its own
site, **and an explicit prohibition** — Art. 22 ¶2 / Art. 20 ③ / Art. 20 ⑫. Today, 우래옥: **no
channel of any kind.** A 1946 Euljiro institution carried by the Michelin Guide, Visit Seoul and
the city's own media hub has no official website, no official Instagram, no press page and no media
contact page; two searches found none, and every photo of it on the open web belongs to a diner, a
blogger or a publisher. There is no document to read, so there is no licence to find, so option 2
cannot fail *better* — it has nothing to act on. Hence criterion **(j)**: *before spending a run on
option 2, establish that the operator has any publishing channel at all; if it has none, option 2 is
unreachable no matter how good a licence would have been.* The sting is which pillar this lands on.
The venues this account exists for — old, family-run, pre-1970, the ones with the English search
demand — are precisely the ones with no corporate communications function. So on the **restaurant
pillar specifically, option 2 should be assumed unavailable** unless the venue is a hotel, a chain,
or a public body, and those three were tested on 12-03, 11-30 and 11-26/11-29 and failed on other
grounds. The remaining honest route for a restaurant Reel is option 1, and option 1 needs a human
with a camera.

**NEW 2026-12-06 — the Commons hunt that every Reel-day run re-runs *cannot succeed*, and it is
now measured: Commons' permission apparatus is photographer-facing, so it can never produce
`partner_licensed`.** Sunday's cafe/dessert pillar stopped asking whether a *particular* Commons
file is well licensed — 12-04's criterion (g) — and asked who the **licensor** is. A
`{{PermissionTicket}}` records that the *photographer* confirmed their own licence to VRT; it
never records that the *venue* authorised anything. Measured against the Commons search API:
`Cafés in South Korea` **30 files, 0** with a VRT/OTRS ticket; `Bakeries in South Korea` **18, 0**;
`Restaurants in South Korea` **43, 2** — and both hits, opened, are Flickr photographs by
unaffiliated individuals (`File:Korea-Tongyeong-Lighthouse Hoe Restaurant-01.jpg`, ticket
2009092210040338, "by Junho Jung at Flickr"; and a Sokcho sibling), uploaded by `Caspian blue`.
`Coffeehouses`, `Bars` and `Tea houses in South Korea` hold **0** files at all. Broadening past
the categories, `insource:"PermissionTicket" Seoul cafe` returns **exactly one** file in all of
Commons — a **2007**, **1024 × 768** bingsu photo "at a cafe in Insadong, Seoul" with the cafe
unnamed, the ticket again the photographer's. Hence criterion **(h)**: *audit the licensor's
identity, not only the licence.* The best a Commons file can ever be for a Korean F&B venue is
`licensed_stock` → §3 option 3 → **Carousel-only**. All 15 of this repo's policy-v2 photos came
from Commons, which is exactly why the gate has never been cleared. **Practical consequence: stop
running the Commons hunt on Reel days** — it is not that it keeps failing, it is that it cannot
succeed. Commons stays fine for Wed/Sat Carousel stock.

**NEW 2026-12-06 — the first channel whose terms bar the *fetch itself*, not just the use.**
Option 2 was then tested on the cleanest possible target: **NUDAKE**, which is its own operator
and publishes its own photography on its own site — no agency, no intermediary. It has **no press
room** (unlike 12-03's Four Seasons) and **no licence badge** (unlike 11-26/11-29's government
pages); what it has is an explicit prohibition. `www.nudake.com/kr/en/legal/terms-and-conditions`
**Art. 22 ¶2** bars 복제·송신·출판·배포 of company IP 영리목적으로 without prior consent;
**Art. 20 ③** bars "몰에 게시된 정보의 **변경**", which is what `cardnews.py`'s crop + duotone +
text overlay does; and **Art. 20 ⑫** bars bots, crawlers and scrapers from accessing the site at
all. That last clause is new here and it generalises: the file would return **HTTP 200** to the
runner, so 12-01's criterion (f) is *satisfied* while the fetch is contractually forbidden. Hence
criterion **(i)**: *retrievability must be permitted, not merely possible* — (f) is a capability
test, (i) is a permission test, and this is the first candidate where they disagree. The three
private-sector option-2 tests now span the full range and neither end is written permission:
photos + **silence** (12-03) and photos + **explicit prohibition** (12-06).

**NEW 2026-12-06 — the credential was finally re-tested after 17 days, and it is still dead.**
Correction to the 12-04 entry, which named Sat 12-05 as "the next possible test": the test
**happened**. 12-05 queued `2026-12-05-korea-street-food-carts-en`, the publisher attempted it at
**2026-12-06T03:42:58 KST**, and it was held on **code 190** — session invalidated. That is the
**ninth** consecutive code-190 hold (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11, 11-18,
12-05) and the last successful publish is still **2026-10-07**, **59 days** ago. This reorders the
human fix list: **re-authorising `IG_ACCESS_TOKEN` is now worth more than any §3 unblock**, because
even a perfect Reel would be `held` on arrival.

**NEW 2026-12-06 — §2 passed cleanly, so the stop is purely §3.** NUDAKE's trading details were
verified from the **operator's own** store listing: **NUDAKE TEAHOUSE**, 5F 433 Ttukseom-ro,
Seongdong-gu (Tea Lounge 12:00–21:00, Gift Shop 11:00–21:00, Mon–Sun) and **HAUS NOWHERE DOSAN**,
50 Apgujeong-ro 46-gil, Gangnam-gu (11:00–21:00, Mon–Sun), neither marked closed. Two notes for the
run that finally writes this: the Apgujeong venue's **own operator calls it HAUS NOWHERE DOSAN**
while every English listing from 2021–2024 still says "Haus Dosan" / "House Dosan"; and no price
could have gone into copy — the PEAK cake is quoted at ₩23,000 and ₩25,000 by undated, mutually
inconsistent English guides.

**NEW 2026-12-04 — the first channel whose *Commons* licence tag is more permissive than the
rights holder's own live terms: `korea.net` files are tagged CC BY-SA 2.0 on Commons and are
**CC BY-NC-SA 2.0, "news organizations" only, "may not be manipulated"** at the source.**
Friday's restaurant pillar tested the one media shape no earlier entry touched: a
**central-government photo service whose output is already on Wikimedia Commons under a blanket,
VRT-confirmed free licence** — KOCIS (under MCST), publishing as `korea.net`.
`File:Dongmu Bapsang 02.jpg` is a photograph of a **named restaurant's** signature dish
(Pyeongyang naengmyeon at 동무밥상), **6512 × 4341**, 17.78 MB, and it is the **first candidate in
this ledger to pass 12-01's criterion (f)** — HTTP 200 straight off `upload.wikimedia.org`, no
credentials, no SPA, no application form. The Commons API reports `CC BY-SA 2.0`, `AttributionRequired
true`, **no `Restrictions` field**. The Flickr page that Commons itself cites as the `Credit` field
reports **CC BY-NC-SA 2.0** plus three sentences, any one of which is fatal: *"only for publication
by news organizations"*, *"The photograph may not be manipulated in any way."*, *"it may not be used
in any type of commercial, advertisement, product or promotion"*. The BY-SA claim rests on a
**source-wide template** (`{{Korea.net}}`, which auto-populates its category) and a VRT ticket dated
**2014-07-01** — four years *before* this 2018 photograph — and the file carries **no `FlickreviewR`
and no `LicenseReview` record** at all. Every earlier rights conflict in this ledger was between a
rights holder's own channels; this one is between **Commons and the rights holder**, with Commons the
more permissive party, which inverts the assumption behind all 14 of this repo's policy-v2 photos
(every one licence-checked against the Commons API). Hence new criterion **(g)**: for a Commons file
transferred from a third-party site, confirm the licence at the **live source URL** — a *per-file*
`{{FlickreviewR 2}}` / `{{LicenseReview}}` record with reviewer and date is acceptable evidence, a
source-wide template plus an older VRT ticket is not. **Audited against (g), this repo is clean**:
of the 14 policy-v2 photos, the 4 Flickr transfers all carry a per-file review record (10-17, 10-31
FlickreviewR 2; 11-07 LicenseReview, INeverCry, 2016-12-19) and the other 10 are self-published
own-work uploads where the uploader is the licensor. So unlike 12-03's `md5sum` receipt, (g) finds no
past post compromised — it closes a door a *future* run could have walked through, and this run
nearly did. **korea.net is now retired for every format**, not just Reels (NC bars the account, and
the no-manipulation clause bars `cardnews.py` output even on an editorial Carousel) — the **second**
such channel after 11-30's 지자체 공공누리 제4유형 finding. It would have been a skip twice over
anyway: KOCIS is not the operator, so `asset_source` is `licensed_stock` → §3 option 3 → Carousel;
and **§0 fails on its own** — 동무밥상 has moved Hapjeong → Goyang → Paju and no official listing,
booking service or operator channel confirms where it trades now.

**NEW 2026-12-03 — the first test of a *private* venue operator's own press room, and
the first finding that is provable from inside this repo: the old stock allowance put
**one byte-identical photo on two different named bars**, one of which went live.**
Thursday's bar pillar probed §3 **option 2** on a channel no earlier entry touched. Every
previous option-2 test used a *public-sector* operator (11-26 전통주갤러리, 11-29 한국의집) and
read the licence off a government press release. A luxury hotel group runs the private-sector
equivalent: a corporate press room with per-release downloadable photo sets. `press.fourseasons.com`
(a **different host** from the main site, and reachable at HTTP 200 while `www.fourseasons.com`
is behind an edge WAF that returns `Access Denied` to WebFetch *and* to curl) carries
`/seoul/hotel-news/2025/new-cocktail-menu-at-charles-h`, a 2025-01-31 release about **Charles H.**,
the hotel's basement speakeasy, offering **seven** press images with "Download this image /
Download all images". It fails on a count that is new for option 2: **the operator publishes the
photos and publishes no grant with them.** The release page carries *no* licence, no copyright
line, no credit and no "editorial use" wording — the only applicable written terms are Four
Seasons' site-wide Website Terms of Use, which grant a licence "solely for your personal and for
non-commercial purposes." An @-handle posting to its own audience is commercial use, and a
card-news render crops and overlays text, which those terms separately bar. So a press room is
**not** "written permission" in the §3 sense: a download button is an invitation to use, not a
licence. Contrast 11-26/11-29, where the public operator at least *typed* a 공공누리 badge. New
practical rule: **a "press"/"media" download button with no stated licence is weaker evidence than
a government page's licence badge, not stronger** — and the 12-01 criterion (f) fails here too,
on a private CDN rather than a state one (all seven image URLs 403).

**NEW 2026-12-03 — in-repo proof of the harm §3 was written to stop, on this very pillar.**
`md5sum assets/photos/*.jpg` over all **55** photos finds exactly one duplicate pair, and it is a
bar pair: `bar-cham-en.jpg` and `le-chamber-en.jpg` are the **same file**
(`f3fcbf5ce461f60e82063450a8b86a58`, 221,273 bytes). The same stock frame was shipped as the cover
for **two different named bars** — `2026-08-29-bar-cham-en` (Bar Cham) and `2026-09-10-le-chamber-en`
(Le Chamber) — and the two posts even *describe* it differently: Bar Cham's sources slide says
"a licensed stock image of a cocktail bar, not a photo of this bar", while Le Chamber's credits
"Unsplash License (Adam Jaime) — a representative classic cocktail, not Le Chamber itself", naming a
photographer the other post omits. **Bar Cham is `published`** (media_id 18003042212997540), so the
duplicate reached the audience; Le Chamber is `held`. Every prior entry argued the pre-rewrite stock
allowance was *risky in principle*; this is the receipt, it needed no network access, and any run can
re-measure it in one command. It is also the strongest single argument against the "restore a stock
allowance for Reels" unblocking option: that allowance already produced interchangeable venue covers.

**NEW 2026-12-01 — the Korea Tourism Organization's own photo bank is KOGL Type 1,
100,000+ photos, high resolution — and the runner cannot reach the files.** Tuesday's
local-food pillar tested the one media channel no earlier entry touched: the state body whose
job is photographing Korean venues and food. `data.go.kr` dataset **15101914** states the
포토코리아 holdings are *"공공누리 1유형의 콘텐츠들로서, 자유롭게 다운로드 및 활용이 가능합니다"*
(이용허락범위 **제한 없음**, 무료, **100,000+** photos, indexed by photographer and keyword,
수정일 2026-02-25); dataset **15149473** is an XLSX of depot URLs to the **high-resolution**
originals; and `kogl.or.kr` carries KTO sets under a typed **제1유형:출처표시** badge with
full-res files **20–30 MB each**. On paper that clears every criterion 11-20 → 11-30 built.
It fails on **access**, which is new: `phoko.visitkorea.or.kr` 301s to a JS-only SPA, both
data.go.kr downloads need a login or service key, KOGL originals need an application form, and
the one freely-fetchable tier — `tong.visitkorea.or.kr`, reachable at HTTP 200 — serves
**940 × 627** display derivatives, the same failure mode as 11-29's 996 × 747. It would have
been a skip anyway: KTO is not the venues' operator, so `asset_source` is `licensed_stock` →
§3 option 3 → Carousel. The 12-01 entry proposes **criterion (f)** (media must be retrievable
at full resolution without credentials an agent lacks) and — importantly — the **first §3 ask
that is clerical rather than editorial**: a data.go.kr service key in repo secrets, or a
one-off commit of the depot-URL index, would hand the Wed/Sat Carousels a properly licensed
state photo pool and retire the per-run Commons hunt that has supplied all 14 policy-v2
photos. Also recorded: a **fourth** rights-posture conflict on one photo set — VisitKorea's
public pages say "All Rights Reserved" with no KOGL badge while the same body's photos are
Type 1 on the data portal, so **read a Korean public body's licence from `kogl.or.kr` or
`data.go.kr`, never from its consumer-facing site**.

**NEW 2026-11-30 — the best-licensed candidate this ledger will ever see (CC0, 4032 × 3024,
a named venue's exterior/hall/kitchen) and it fails on a criterion none of the four
acceptance tests so far contains: nobody can confirm the restaurant exists.** Monday's
restaurant pillar produced `File:행복한집밥 외부 전경 Happy Home Meal exterior view IMG 0237.jpg`
and three siblings on Commons — **CC0 / "Creative Commons Zero, Public Domain Dedication"**,
so commercial use and derivatives are permitted with *no attribution at all*, at
**4032 × 3024**, the largest photograph this ledger has recorded and 2.5× the smallest file
this repo has ever used. It beats 11-26's KOGL Type 1 find on licence and 11-24's CC BY 3.0
find on both licence and resolution, and unlike 11-26 it is not of abandoned premises. It is
still unusable twice over: the uploader is an unaffiliated prolific Commons contributor, not
the operator (so the only honest `asset_source` is `licensed_stock` → §3 option 3 → Carousel),
and **§0 venue verification fails outright** — two searches, one extended, find no listing
anywhere for a 행복한집밥 in Wonju, and the photo is dated 2020-01-30. So this does **not**
unblock the Wed 12-02 Carousel either. See the 2026-11-30 entry: the four criteria 11-23,
11-24 and 11-29 built (licence permits commercial + derivative, ≥1600 px, a photograph not a
logo, current premises) are now demonstrably **insufficient**, and it proposes a fifth.

**NEW 2026-11-30 — the 지자체 route is worse than the central-government route, and now
measured: Seoul publishes its press photos under 공공누리 제4유형.** 11-26 and 11-29 tested
venues whose operator is a *central*-government body and found **Type 1** both times. The
restaurant-pillar analogue is a **city-owned** venue, 삼청각 (Seoul bought it in 2001). Two
findings kill it. First, since the 2022 remodel 삼청각 is on **민간위탁 to ㈜파라다이스**, so its
한식당 일화당 has a *private* operator and the public-operator argument does not apply at all.
Second, and generalisable: Seoul's own press channel `mediahub.seoul.go.kr` carries
**공공누리 제4유형 — 출처표시 + 상업적 이용금지 + 변경금지**. Type 4 forbids commercial use *and*
modification, and a card-news render crops the photo and overlays text, which is a 변경. So a
지자체 press photo fails for **every** format this pipeline makes, not only Reels — the first
licence type measured on a local-government channel, and it is the one type that is useless
here. Do not spend another run on 지자체 press releases.

**NEW 2026-11-30 — the whole §4 render path, ffmpeg included, verified end to end on a stock
runner in a single session. Nothing on the render side blocks the first Reel.** ffmpeg was
absent at start (confirming the 11-15 correction: `daily-content.yml` line 50 is still only
`pillow 설치`); `sudo apt-get update && sudo apt-get install -y ffmpeg` installed **8.0.1-3ubuntu2**
with no interaction; `cardnews.py` rendered **7** slides; `reel.py` then produced
**1080 × 1920 / h264 / 30 fps / 666 frames / 22.20 s**, 8.07 MB, with synthesized audio
(`cafe.mp3` missing as documented). The §3 media gate is now the *sole* remaining obstacle to a
Reel, and the ffmpeg fix is a committed one-liner away.

**NEW 2026-11-29 — the public-sector route re-run on a venue whose premises *are*
current: it clears the 11-26 failure mode and dies on a new one — no channel will say
in writing that the photo is covered.** Sunday's cafe/dessert pillar allows the same
test 11-26 ran on a bar: 한국의집 (Korea House), Seoul, whose operator 국가유산진흥원 is a
public institution under 국가유산청. It reopened **2026-03-11** after the first full
remodel in 45 years, so the agency's 2026-03-04 reopening release carries photographs
of the *present* building — exactly what 전통주갤러리 could not supply. The release page
carries a **typed** 공공누리 제1유형 badge (it links `licenseType1.do`, and is a different
element from the site's generic footer badge, which sits next to "© 2026 Korea Heritage
Service. All rights reserved."). It still fails, on two counts that are new to this
ledger: the **same photo set is published by three government channels under three
different rights postures**, and the largest copy anywhere is **996 × 747** — smaller
than all 26 photos this repo has ever used (the smallest is 1600 × 1065). See the
2026-11-29 entry; it proposes tightening the 11-26 "sixth option" with a work-scope
test, and adds **resolution** to the acceptance criteria 11-23 started.

**NEW 2026-11-29 — Fri 11-27 and Sat 11-28 both died at `--max-turns 60`, and 11-28
was the token test two entries were waiting on.** Both runs are `conclusion: failure`,
both at step `콘텐츠 작성` with `error_max_turns` / "Reached maximum number of turns (60)".
So **four of the last five Carousel days — 11-14, 11-21, 11-25, 11-28 — have now been
killed by the turn cap**, and the one that survived (11-18) was held on the dead token.
The token count is therefore **still eight** code-190 holds, still last tested
**2026-11-18** (11 days), and the next possible test is Wed **2026-12-02**. Correction
to the 11-22 and 11-26 entries: 11-21 and 11-25 were called "silent misses ... no
commit, no queue item, no skip note". The no-trace-in-repo part is right, but they are
**not** silent in the sense 11-16 was — both show `conclusion: failure` in the Actions
log, like 11-14, 11-27 and 11-28. Only 11-16 went green while committing nothing.
Raising `--max-turns` is now, by a wide margin, the highest-value human fix: it is
killing the format that can still ship four times out of five.

**NEW 2026-11-26 — the first test of a *public-sector* venue, and it produces the best
media candidate this ledger has ever recorded — but of the wrong building.** Previous
runs tested unaffiliated photographers (11-20, 11-23) and a non-venue-specific dish
photo (11-24). Thursday's bar pillar allows a different test: a venue whose **own
operator** is a government body that publishes under a public licence. 전통주갤러리
(The Sool Gallery) is run by **MAFRA + aT**, and the ministries' own joint press
release carries **공공누리 제1유형 (KOGL Type 1, attribution only — commercial use and
derivatives permitted)** with no third-party-copyright exclusion, and embeds a
**7360 × 4912** interior photograph. That is a venue-operator-published, free-licence,
full-resolution real photograph — it clears every acceptance criterion 11-20, 11-23
and 11-24 derived, by a wider margin than anything before it. It is still unusable,
for a reason none of the earlier tests hit: **the photo is of the 2015 Insa-dong
premises the gallery has since left.** See the 2026-11-26 entry, which also proposes
a **sixth** and much narrower unblocking option than any on the list.

**NEW 2026-11-26 — Wed 2026-11-25 ran no content at all: the third silent miss, and
the third cancelled token test.** The 11-24 entry named Wed 11-25 as "the next
possible test" of the credential. Like 11-16 and 11-21 it left no commit, no queue
item and no skip note. So the token count is **still eight** code-190 holds, still
last tested **2026-11-18**, and the next possible test is Sat **2026-11-28**. Measured
this run: of the **14** Carousel days since 2026-10-08, **5 produced nothing**
(10-14, 10-28, 11-14, 11-21, 11-25) — and **three of the last four**. The format that
can still ship is now failing to author more often than it ships, which makes raising
`--max-turns` and the §0 skip-note requirement more urgent than the Reel blocker.

**NEW 2026-11-24 — for the first time the media itself is compliant and only the
*format clause* blocks it.** The three pillar tests below all failed on the media
(wrong licence, no file, a trademark). Tuesday's local-food pillar does not:
`File:Korea-Tongyeong_food-Chungmu_gimbap-01.jpg` is **CC BY 3.0**, **2489×1659**,
and a real photograph — it clears every acceptance criterion 11-20 and 11-23
derived. It is honestly *non-venue-specific*, which makes it textbook §3 **option 3**
material; it is barred only because option 3 ends in the word "Carousel". So the
cheapest fix is narrower than the 11-20 amendment: extend option 3 to
non-venue-specific editorial **Reels**. See the 2026-11-24 entry, which also records
a fourth failure mode for the 11-20 amendment (the file's *description* names only
the city — the dish appears only in the filename and categories) and the first
video file this ledger has found (640×360, unusable).

**NEW 2026-11-23 — the free-licence pool is now measured, not guessed, and it is
about twenty files.** `incategory:"Restaurants in Seoul"` returns **8** files under
`haslicense:unrestricted` and **12** under `haslicense:attribution` — twenty in
total for the whole category, of which the identifiable ones are chains
(McDonald's ×2, Bored & Hungry) and most of the rest are unnamed storefronts the
11-20 amendment would not reach anyway. Three pillars have now been tested against
that amendment and all three fail differently: 11-20 found a venue-named photo under
the excluded CC BY-SA, 11-22 found no file at all, and 11-23 found the right licence
on a **142×72 trademark**. If it is adopted it needs two more acceptance criteria —
minimum resolution and "a photograph, not a logo." See the 2026-11-23 entry, which
also records a WebFetch gotcha: `guide.michelin.com` returns an **empty body**
rather than an error.

**NEW 2026-11-22 — Sat 2026-11-21 ran no content at all, the second silent miss in
seven days, and it cancelled the token test two entries were waiting on.** No
commit, no content JSON, no queue item, no skip note — invisible from this repo and
checkable only in the Actions log. So the token count stays at **eight** code-190
holds, last tested **2026-11-18**, and the next possible test is Wed **2026-11-25**.
See the 2026-11-22 entry; it also narrows the 11-20 recommendation below, which
would **not** have unblocked a cafe Reel: Commons has zero freely-licensed photos of
the researched venue, and the venue-named Korean cafe files that do exist are all
CC BY-SA.

**NEW 2026-11-20 — the blocker is the *format rule*, not a shortage of usable
photos.** Earlier entries say "no compliant media exists"; that holds only inside
this repo. This run verified a concrete counter-example in one WebFetch — a
CC BY-SA 4.0 Commons photo whose own description names 안동장, a 1948 Euljiro
restaurant that fits Friday's pillar exactly. It was still skipped, because the only
honest `asset_source` for an unaffiliated photographer's file is `licensed_stock`,
which §3 confines to Carousels. That reframes the fix: see the **fourth option** in
the 2026-11-20 entry, which needs no new photography and no blanket stock
allowance.

**NEW 2026-11-17 — one Reel day is missing from the ledger below, and the run that
lost it reported `success`.** Mon **2026-11-16** ran for 6m50s, went green on every
step, and committed nothing at all: no queue item (correct), but also **no skip
note** (not correct). It is recorded retroactively inside the 2026-11-17 entry, which
is why the count jumps 45 → 47. PIPELINE.md §0 never actually requires a skip note,
so a literal reading permits this; the recommended one-line fix to §0 is in that
entry. Until it is made, **a missing day is only detectable from the Actions log,
not from this repo** — the turn-cap misses at least show `conclusion: failure`,
whereas this one does not. The three possible fixes are
editorial and reserved for a human — see the 2026-09-15 entry.

**The Reel render path is no longer unproven — it was exercised end to end on
2026-11-13 and it works.** Every entry from 2026-11-06 to 2026-11-12 recorded only
that `scripts/reel.py` dies on missing ffmpeg and left "it worked on 2026-09-22" as
the newest positive evidence. This run installed ffmpeg and ran the real §4
two-step, producing a valid **1080×1920 / h264 / 30fps / 666-frame / 22.2s** MP4
with AAC audio. So the *only* thing standing between this pipeline and a Reel is
§3 media — not the renderer. Two mechanical gotchas for whoever
ships the first Reel are recorded in that entry: `reel.py` does **not** render
its own slides, and the MP4 must be probed *after* the process exits.
**Correction added 2026-11-15:** that run installed ffmpeg *ad hoc* in its own
session and the install step was never committed — `daily-content.yml` line 50 is
still only `pillow 설치`, so ffmpeg is **absent on a stock runner** and `reel.py`
would fail today. The renderer is proven; the runner is not provisioned for it.

**Token blocker still live — EIGHT straight code-190 holds, last tested 2026-11-18.**
The 2026-11-17 entry named Wed 11-18 as the next real test of the token. It ran, and
it failed identically: `2026-11-18-korea-coffee-price-en` was authored, rendered and
queued, then **held** at **2026-11-19T03:45:36 KST** on OAuthException **code 190**,
"session has been invalidated" (`fbtrace_id AZnGr_CckiGBGmxpU5BmWy1`, commit
155b9f4). Every Carousel authored since 10-10 has died the same way — 10-10, 10-17,
10-21, 10-31, 11-04, 11-07, 11-11, 11-18 — and `--max-turns 60` did not bite on
11-18, so the authoring side is working and the credential is the whole fault. Last
successful publish is **2026-10-07, 43 days** ago (re-measured 2026-11-19).
**Eight** finished posts have now been thrown away by this one expired credential,
and nine in total since 10-10 counting the 10-24 caption-cap loss.
Re-authorizing `IG_ACCESS_TOKEN` (CONNECT-GUIDE.md) is the top-priority human
action. The next item that could test it is the Sat **2026-11-21** Carousel.

**NEW as of 2026-10-29 — the turn cap, not the caption cap, took Wed 2026-10-28.**
The 2026-10-27 entry warned that the next run was the 10-28 Carousel and told it to
budget the caption under 2200 characters. That advice was never reached: run
**40623623652** failed at **11m42s** with `"subtype": "error_max_turns"` and
`Reached maximum number of turns (60)`, failing step `콘텐츠 작성`. No content JSON,
no queue entry, no skip note — a silent miss, confirmed this run from the Actions
log rather than inferred from the empty tree. **Carousel days lost to `--max-turns 60`
are now 09-30, 10-03, 10-14 and 10-28 — four of the last nine.** So the caption cap
measured on 10-24 is still untested, and the two publish-side faults are now
*queued behind each other*: the turn cap stops the item being authored, the caption
cap would stop a long one being published, and the dead token would stop whatever
survived. Raising `--max-turns` remains the single highest-value human fix, because
it is the only one of the three that blocks the format that can still ship.

**NEW as of 2026-10-25 — a second, self-inflicted publish fault: the caption cap.**
`2026-10-24-korea-address-system-en` (Carousel, the one format that can ship) was
authored and rendered correctly, then **held** at 2026-10-24T22:55:29 KST with
`hold_reason: publish_failed_manual_review` and the error `캡션 2328자 — 상한
2200자를 넘습니다.` Measured this run: the `caption` field alone is **2205**
characters and the 8 hashtags add 123 more, for **2328**. `publish.py:build_caption()`
(`MAX_CAPTION = 2200`, scripts/publish.py:36,65-75) concatenates caption + hashtags
and raises *at publish time*, so the item is lost ~8 hours after it is written.

This matters more than one lost day, because it is the **first hold since 10-10 that
is not the dead token** — the 10-24 item never reached the Graph API at all, so it
produced no new token evidence either (the token blocker below is still last-tested
10-17 and should still be assumed to stand). Two things follow:

- **For the next Carousel run (Wed 2026-10-28): keep `caption` + hashtags under 2200
  characters.** Budget ~2000 for the caption and verify before committing, e.g.
  `python3 -c "import json;d=json.load(open(F));print(len(d['caption'].rstrip())+2+sum(len(t)+1 for t in d['hashtags'])-1)"`.
  This is a drift, not a typo: caption+hashtags across the nine policy-v2 Carousels
  has climbed almost monotonically — 929, 1229, 1374, 1689, 1526, 1572, 1964, 2104,
  2328. The 10-21 post already sat 96 characters under the cap, so the next one over
  the line was predictable and the one after this will be too unless the budget is
  made explicit.
- **Recommended human fix (an agent should not edit the source of truth on its own
  judgment):** state the 2200-character cap in PIPELINE.md §4 and CONTENT.md
  "Editorial rules" — neither currently mentions it — and/or move the
  `build_caption()` length check into an authoring-time preflight so an over-length
  caption fails the content run that can still fix it, not the publish run that
  cannot.

**NEW AND URGENT as of 2026-10-11: the Instagram access token is invalid, and the
monthly refresh cron cannot fix it.** `2026-10-10-seoul-alley-spending-en` — a
Carousel, the one format that can ship — was queued and rendered correctly and then
**held** at 2026-10-11T00:49:06 KST with `hold_reason:
publish_failed_manual_review`:

```
POST .../v24.0/17841435733524806/media → HTTP 400
OAuthException code 190: "Error validating access token: The session has been
invalidated because the user changed their password or Facebook has changed the
session for security reasons."
```

This is **not** the 60-day expiry that `refresh-token.yml` handles. That workflow
calls `graph.instagram.com/refresh_access_token` (`scripts/refresh_token.py:28`),
which extends a token that is still valid; it cannot resurrect a session the
platform has invalidated, so the 1st-of-month cron will simply fail too. **A human
must re-authorize through Instagram Login and reset the `IG_ACCESS_TOKEN` secret**
(see CONNECT-GUIDE.md); an agent cannot, as it has no access to repository secrets.
Until that happens the 19:00 KST publisher will hold every item it picks up,
including anything queued on the next Carousel day (Wed 2026-10-14). Note this is a
*publish*-side blocker: it does not affect today's decision, which is made on §3
media grounds and would be a skip regardless. **Still unresolved as of 2026-10-15**
and not checkable by an agent (the token lives in a repository secret), so assume it
stands.

**CONFIRMED 2026-10-18 — the token is dead, now proven rather than presumed.** The
two entries below said the token blocker was *untested* since 10-10 and should be
assumed to stand. It has now been tested and it stands. Sat 2026-10-17 (Carousel,
local) ran, queued and rendered `2026-10-17-bukchon-visiting-hours-en` (commit
7957fb1), the 19:00 KST publisher picked it up, and it was **held** at
2026-10-17T22:34:30 KST with the identical fault — `hold_reason:
publish_failed_manual_review`, OAuthException **code 190**, "session has been
invalidated" (commit a707112, `fbtrace_id AFD2WVXAyVLXu8xXLJrReZO`). Two readings
follow, and they point opposite ways:

- **The token fix is now the top-priority human action.** It is no longer a
  prediction. Two consecutive Carousels — 10-10 and 10-17, the only two that
  reached the publisher — were authored correctly and lost at the final step. Every
  future Wed/Sat will be lost the same way until `IG_ACCESS_TOKEN` is re-authorized
  through Instagram Login (CONNECT-GUIDE.md). An agent cannot do this; the token is
  a repository secret.
- **`--max-turns 60` is *not* currently blocking.** The 10-17 run produced a
  complete item, so it cleared 60 turns. That is the second data point after 10-07
  on the "lean run clears it" side. The turn cap remains worth raising, but the
  stacked-faults framing below now resolves to a single live publish-side fault.

**Update 2026-10-15 — the Wed 2026-10-14 test of this never happened.** The entry
above predicted that the 2026-10-14 Carousel would be queued, rendered, picked up by
the 19:00 KST publisher and held on the dead token. It was not, because the run never
produced an item: run `38501553280` **failed after 11m52s with `Reached maximum
number of turns (60)`**. So the token blocker is still *untested* since 10-10 — no new
evidence either way, and it should still be assumed to stand. The practical point is
that **two independent faults are now stacked on the only format that can ship**: the
turn cap stops the item being created, and the dead token would stop it being
published if it were. Fixing either one alone still ships nothing.

**`--max-turns` is still unraised, but the 2026-10-07 Carousel shipped anyway.**
The 2026-10-06 entry warned that Wednesday 2026-10-07 would fail the same way as
09-30 and 10-03 unless the one-line workflow fix landed. It did not land —
`.github/workflows/daily-content.yml` still reads `--max-turns 60` — and the
Carousel shipped regardless: `2026-10-07-seoul-cafe-churn-en` is `published`
(media_id 17885158536504317, commit 59fa888, marked posted in c5adce1). So 60
turns is a **marginal** budget for a Carousel, not a hard wall: a lean run clears
it, a thorough one does not. That weakens the diagnosis from "will fail" to "will
fail some of the time," and it does not change the recommendation — raising it is
still the cheapest fix for the only format that can currently ship.

**2026-10-14 (Wed) is the fourth Carousel day lost this way, confirmed 2026-10-15.**
`.github/workflows/daily-content.yml:80` still reads `--max-turns 60`. Run
`38501553280` failed at 11m52s with `Reached maximum number of turns (60)`
(`"subtype": "error_max_turns"` in the action log). No content JSON, no queue entry
and — until this entry — no skip note, exactly like 09-30 and 10-03. The tally is now
09-26 (finished at 74 turns, shipped, step still went red), 09-30, 10-03 and 10-14:
of the last six Carousel days, **three produced nothing at all** because of a
one-line workflow setting. That settles the "marginal, not a wall" reading above in
the pessimistic direction — a thorough run is the common case, not the rare one.
Raising it remains a human-only fix (`workflows: write` is not granted to this
agent).

**The silent Carousel gaps are diagnosed as of 2026-10-05: the runs fired, and they
died on `--max-turns 60`.** Previous entries recorded 2026-09-30 (Wed) and
2026-10-03 (Sat) as unexplained — Carousel days, the one format the media blocker
does **not** stop, each with no content commit, no queue entry and no skip entry —
and asked a human to check the run history. This run checked it. `gh run list
--workflow=daily-content.yml` shows both days **ran and failed**, and
`--log-failed` gives the same cause for each:

| Run | Day | Duration | Error |
|---|---|---|---|
| 36211557490 | 2026-09-26 Wed | 12m25s | `Claude reported a successful result after 74 turns, exceeding the configured maximum of 60` |
| 36661618514 | 2026-09-30 Wed | 13m07s | `Reached maximum number of turns (60)` |
| 37090827232 | 2026-10-03 Sat | 18m33s | `Reached maximum number of turns (60)` |

`.github/workflows/daily-content.yml:79-82` sets `claude_args: --max-turns 60`.
Authoring a Carousel — read the four long policy/notes files, research and verify a
venue, fetch a photo, write the JSON, render and inspect 7 slides, queue, commit,
push — does not fit in 60 turns. A Reel day fits easily because it stops at the §3
media gate after ~5-6 min, which is exactly why **every** successful run in the
history is a skip and **every** failure is a Carousel day. 2026-09-26 is the tell:
it finished the work at 74 turns, so the content committed and published, and the
step still went red. 09-30 and 10-03 hit the wall earlier and wrote nothing.

So the two problems have one shape: **the only format that can ship is the only
format that cannot finish.** The fix is a one-line workflow change — raise
`--max-turns` (120 is a safe starting point; `timeout-minutes: 30` is the real
backstop and no run has come close to it). **A human must apply it**: pushing to
`.github/workflows/` is rejected for an agent because `daily-content.yml` grants
only `contents: write` / `id-token: write`, not `workflows: write` — the same
blocker logged for the ffmpeg step on 2026-09-15. Not caught up here: §0 forbids
catching up missed days.

**The Instagram action-block blocker is withdrawn as of 2026-09-27.** From
2026-09-17 this file carried a second, separate blocker on all seven days: the
account was action-blocked, so Wed/Sat items queued but failed at publish time.
That is no longer true. `2026-09-26-korea-market-price-rules-en` **published
successfully** at 2026-09-26 23:18:57 KST (media_id 18144186298582897, commit
d3b80bf) — the first success since 2026-08-30 and the first after four
consecutive code 4 / subcode 2207051 holds (09-13, 09-16, 09-19, 09-23). The
publish path works end to end again. **Only the media blocker remains, and it
stops Reel days only.** Two consequences for a human, in §1/§0 order:

- PIPELINE.md §1's **ramp flag now actually matters**. While every publish failed
  it constrained nothing. With publishing live, CONTENT.md's recovery ramp (three
  posts in week 1, four in week 2, then daily) is the binding limit — and no ramp
  flag is set in `queue.json` or any repo note. 2026-09-26 is post 1 of week 1.
- The 32 `held` items are **not** revived by this: §0 forbids reviving `held`
  items and forbids catching up missed days. Clearing them is a human decision.

**The ffmpeg blocker is withdrawn as of 2026-09-22.** The 2026-09-20 entry called
missing ffmpeg a third independent blocker on Reel days. That overstates it: ffmpeg
is absent from the runner image but installable at runtime, and on 2026-09-22
`sudo apt-get install -y ffmpeg` succeeded and `scripts/reel.py` then produced a
valid 1080×1920 / 22.2s MP4. A run that needs the Reel path can install it itself,
so it is a per-run setup step, not a blocker. Adding it to `daily-content.yml`
would still save the install on every run — see the 2026-09-15 entry for why an
agent cannot push that change. **Only the media blocker stops Reel days.**

---

## 2026-12-31 (Thu), reel / bar — SKIPPED

Seventy-third recorded Reel-day skip, and the last run of 2026. No content JSON, no rendered output, no
change to `queue.json`. Stopped under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item") — §3 on media rights, as on every Reel day since
2026-10-08. **§2 did *not* fail today**: for the first time since 12-24 the subject verified cleanly on
identity *and* current operation, from the operator's own listing in two language editions. One new
criterion — **(af)**, a global operator's press image library is a password wall with no licence text at
all — plus a correction to 12-28 that keeps standing ask 5 alive, and a cheap substitute for the (ad)
grep. The §4 chain was verified end to end **including the MP4**.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Thu 2026-12-31 13:12 KST**, `+%u` → **4** → §1 row 4: **reel / bar / Collab
  optional**. The task prompt independently specified `reel`; the two agree. (Runner clock is UTC:
  2026-12-31 04:12.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-31`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** anywhere in `queue.json` or any `.yml`; `grep -rn ramp` outside this ledger still
  hits only the prose of PIPELINE.md §1 and CONTENT.md.
- Thursday's Collab is **optional**, so 12-08's criterion **(l)** did not bind.
- The DRY-RUN field in the task prompt was **empty**, so this was a live run; it is the §0 gate, not a
  dry-run flag, that produced the skip.

### Two more days vanished, and the Carousel streak reaches seven

`git log` tip on arrival was **01d6b75**, the 12-28 skip, timestamped `2026-12-28 13:02:04 +0900`. So
**2026-12-29 (Tue, reel/local)** and **2026-12-30 (Wed, carousel/cafe)** each produced **no commit, no
queue entry, no content file and no line in this ledger**.

1. With 12-09, 12-12, 12-16, 12-19, 12-23 and 12-26 the Wednesday loss makes **seven consecutive Carousel
   days** lost silently. **Every Carousel day since 12-05 has produced nothing** — that is the format that
   can actually ship, and it has now been dark for four weeks.
2. 12-29 is the **third** Reel day to vanish outright (after 12-25 and 12-27), which is why the counter
   in the preamble says *recorded*. The 12-28 reading holds: the `daily-content.yml` fault is not specific
   to the longer Carousel path.
3. **Ask 1 is unchanged in priority and worse in receipt for the seventh week running.**

### §2 — researched and verified, on identity *and* current operation

**The Griffin / 더 그리핀**, the 11th-floor rooftop bar of **JW Marriott Dongdaemun Square Seoul (JW
메리어트 동대문 스퀘어 서울)** — new for this pillar. Prior bar subjects are Zest, Ahn Makgeolli, Bar Cham,
MMS, Charles H., Alice Cheongdam, Soko Hannam, Le Chamber, Gong Gan, 전통주갤러리 (11-26 인사동, 12-17
두타몰점) and 1914 Lounge & Bar (12-24). No dedup conflict. It is the second Marriott-family hotel bar in a
row after 1914 — deliberate, because 12-24 established that `marriott.com` is one of the few operator hosts
readable from this runner, and §2 is where two of the last three runs died. As-of date **2026-12-31**.

**Note on subject selection, because it closes a route rather than just picking a venue.** The obvious
shortlist for this pillar is Asia's 50 Best Bars, and it is now **exhausted**: all eight Seoul bars in the
2026 top 100 — Zest (2), Alice (13), Bar Cham (33), M+MS (42), Gonggan (74), Charles H (87), Le Chambre
(88), Soko (89) — have already been used as subjects here. Future bar days need a different sampling
frame (hotel bars, brewpubs, 전통주 venues, 노포 호프), and this is the first.

**Verified, operator's own listing, both language editions, fetched today and agreeing line for line**
(`marriott.com/en-us/hotels/seldp-jw-marriott-dongdaemun-square-seoul/dining/` and
`marriott.com/ko/hotels/…/dining/`):

| field | en-US | ko-KR |
|---|---|---|
| name | **The Griffin** (*not* "The Griffin Bar") | **더 그리핀** |
| type | "A stylish rooftop bar offering signature cocktails and premium spirits" | "호텔 최상층에 위치한 루프탑 바" |
| hours | **Everyday 6:00 PM–1:00 AM** | **매일 오후6:00 ~ 오전1:00** |
| phone | **+82 2-2276 3344** | **+82 2-2276 3344** |
| view | "views of Heunginjimun Gate and the city skyline" | "흥인지문과 청계천 전망" |
| dress code | Casual | 캐주얼 |
| hotel address | **279, Cheonggyecheon-ro, Jongno-gu, Seoul, 03198** | **서울특별시 종로구 청계천로 279** |

The ko edition adds two facts the en edition omits: a **전용 시가 라운지** (private cigar lounge) and
**라이브 재즈 공연** on certain evenings. Independent listings place it on the **11th floor**, **19+**, with
the jazz sets **Wed–Sat** — consistent with, and more specific than, the operator page; the floor and age
limit are *not* on the operator page, so they are recorded as corroborated-but-secondary and would not
have gone into copy as operator-stated fact.

**Current operation — confirmed, and this is the part that failed on 12-28.** §2 accepts "an official
listing", and the operator's own live dining page carries **current, outlet-specific hours and a direct
outlet phone line** in both editions, under a `© 1996 – 2026` line. The (ad) Wayback-mirror check was run
in the only form available on this host and passed — see the third preamble block: `marriott.com` returns a
live Akamai bot-management 403 to curl (edge cookies, cURL UA fingerprint, `retry-after`), which a
re-hosted crawl dump cannot do. What is **not** confirmed, and so would not have been written: the most
recent dated promotion traceable to the venue is the Pantone collaboration that ran **6 Dec 2025 → 31 Mar
2026**, and no 2026 year-end programme could be found, so no festive menu, price or event would have
appeared in copy. Hours would have been attributed to the operator listing with the as-of date.

What the post would have been, for the record: a 15–30 s Reel on *the rooftop bar that looks down on a
600-year-old city gate* — Heunginjimun and the Seoul Fortress Wall from the 11th floor, daily 18:00–01:00,
19+, jazz on weekend evenings, English search phrase **"rooftop bar Dongdaemun Seoul"**. It was not
written, because §3 stops the run before §4 and **writing copy for a post that cannot be made is how a
skip turns into a draft that later looks publishable.**

### §3 — where the run stops, measured on the one rights-holder shape never tested here

Repo state re-measured this run, unchanged: **55** content files, **15** policy-v2, and all 15 are
`('licensed_stock', 'carousel')` — **no file has ever carried `original` or `partner_licensed`**. **Zero**
video or audio files in `assets/`. **56** photos, **55** added by `claude[bot]` and **1** by a human
(criterion **(r)**).

1. **original** — nothing to use. No footage, no stills, no audio; `reel.py` has no video input path
   anyway (12-07), so even owner-supplied footage would need stills.
2. **partner_licensed** — today's measurement, and the new part. Every prior option-2 test in this ledger
   was run against a **Korean** rights holder. This subject's parent is **Marriott International**, so the
   question became: does a *global* operator, with real press infrastructure, do better than
   신세계's BY-NC-ND (12-24, **(ab)**)? It does not — it does something new. Its press image library at
   `marriott-international.pressarea.com/en/imagelibrary` is genuinely first-party, genuinely an image bank
   of its own properties, filterable by brand and by **Foodie** theme — and **password-gated**
   (*"To download this content you require a password"*, `pressoffice@marriott.com`) with **no usage terms
   published anywhere on it**. Meanwhile `news.marriott.com`, which is where such terms would live, serves
   the **same 2,544-byte empty SPA shell on every path** (`/`, `/terms-of-use`, `/sitemap.xml` — all
   `<title>Marriott News Center</title>` and nothing else), and its `robots.txt` leads with
   **`Disallow: /static-assets/*`**. Hence criterion **(af)**, stated in full in the preamble: *a press
   password is a distribution control, not a licence.* Even a human who emailed for the password would
   hold a file and no statement of rights — which is **worse** than 12-24's BY-NC-ND, where at least the
   refusal was legible. (`marriott.com/about/terms-of-use.mi`, which might have governed it, returned
   **403 + `retry-after: 28800`** after the curl HEAD probe; see the method note in the third preamble
   block. Not pursued further — the terms of a *website* would not in any case license a *press-area
   download*, and the pressarea states its own.)
3. **licensed_stock** — barred for a venue-specific Reel by §3 and by CONTENT.md ("Generic stock must never
   be presented as the actual venue"). A duotoned mood shot of any rooftop is exactly the substitution that
   rule exists to forbid, and this venue's whole point is a *specific* view of a *specific* gate.

**On the public route, one correction and it runs the other way for once.** Re-measuring 12-28's (ac):
`phoko.visitkorea.or.kr` has degraded from 301 to **HTTP 000**, and **`api.visitkorea.or.kr` — TourAPI's
own host, not measured on 12-28 — now 301s into the same `conlab.visitkorea.or.kr/TAP/` login workspace**.
But **`apis.data.go.kr` is alive**, answering a pathless request with a well-formed
`NO_OPENAPI_SERVICE_ERROR`, which is what a working gateway does. The 제1유형 photographs are served
through the 공공데이터포털 gateway, **not** through the KTO host now behind the wall, so **ask 5 still
works** — see the second preamble block. This is the one piece of good news in four weeks and it is
fragile: it is a correction to an entry three days old.

### §4 — render chain re-measured this run, MP4 included

Verified rather than assumed, against an existing content file into a scratch directory. **No post was
fabricated to exercise the renderer**, and nothing was written to `out/`:

- `python3 -c "import PIL"` → **pillow 13.0.0**.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck` →
  **7 slides, exit 0, no warnings**, each measured **1080 × 1350**.
- **`ffmpeg` absent again** (`which ffmpeg` → nothing); `sudo apt-get install -y ffmpeg` succeeded
  (**8.0.1-3ubuntu2**) and `python3 scripts/reel.py … /tmp/rendercheck` then produced
  `…_reel.mp4`, `ffprobe`-confirmed **1080 × 1920, 30 fps, 666 frames, 22.20 s, 7,172,594 bytes** —
  9:16, and inside CONTENT.md's 15–30 s window. Audio was synthesised because `assets/music/*.mp3` is
  gitignored (`! local: tracks.json 에 등록됐지만 파일이 없습니다`).
- So **the full Reel path works today, cards and video both.** Six runs have now confirmed this; the
  renderer has never been the blocker. The only missing input is a licensed photograph.
- `.github/workflows/daily-content.yml:51` is still only `pip install --quiet pillow` with no ffmpeg
  step, and `--max-turns 60` at line 80 is **still unraised** (standing **ask 1**).
- **WebSearch and WebFetch both work** from this runner, standard and extended modes. New transport
  notes today: `WebFetch` reads `marriott.com` normally while **curl gets 403 from AkamaiGHost** — the
  reverse of 12-24's `gongu.copyright.or.kr`, where curl was blocked and `WebFetch` was not, so the rule
  generalises to **try both, in both directions, before calling a host unreachable**. Dead to both tools
  today: `thesool.com`, `photo.seoul.go.kr`, `www.kogl.or.kr`, `www.koreahouse.or.kr`,
  `gongu.copyright.or.kr` (**regressed** — curl 000 *and* WebFetch timeout, where 12-24 had WebFetch
  working), and every small-operator Korean host probed (`neurinmaeul`, `soojj`, `jejubeer`, `thebooth`,
  `wolhyang`, `sool-gallery.or.kr`) — all **HTTP 000**. `hyatt.com` 403s to `WebFetch`, which is what
  removed Park Hyatt's The Timber House as today's subject before The Griffin was chosen.

### Standing human asks — unchanged in substance; ask 5 survived a scare

1. **Raise `--max-turns` in `daily-content.yml:80`** (an agent cannot push to `.github/workflows/`).
   **Seven** consecutive Carousel days lost — every one since 12-05 — and three Reel days (12-25, 12-27,
   12-29) that never ran. Still the only ask whose receipt worsens weekly.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds; last successful publish
   **2026-10-07** (**85 days**). Until this is done even a perfect Reel is `held` on arrival.
3. **Drop original stills into `assets/photos/` *plus* the three §4 rights fields**
   (`asset_source: original`, `rights_confirmed: true`, `rights_note`). Stills, not footage —
   `reel.py` has no video input path (12-07). Without the rights fields the drop unblocks nothing —
   criterion **(r)**.
4. **Decide §3 option 2.** Today's **(af)** closes the last untested rights-holder shape — a *global*
   operator — and the four-cell table in the first preamble block is now complete: **Korean terms page
   forbids, Korean newsroom grants NC+ND, public bank is login-walled, global press library is
   password-walled with no terms at all.** Eight directions agree. The two sub-questions from 12-24 stand
   (whether an @-handle editorial post is 영리 목적; whether to build a **non-derivative render path** to
   satisfy 변경금지). Also unchanged: **the format×source gate exists only in prose.**
   `validate_rights()` in `scripts/publish.py:78` checks `asset_source` membership and
   `rights_confirmed is True` and **does not check format against source**, so nothing in code stops a
   `licensed_stock` Reel. Re-verified this run. Mirroring it in code is the cheap half of ask 4.
5. **A `data.go.kr` service key — still the cheapest available unblock, and today it nearly wasn't.**
   `api.visitkorea.or.kr` joined `phoko` behind the CONLAB login wall this week, but **`apis.data.go.kr`
   answers**, so dataset **15101914** (한국관광공사_관광사진 정보, 공공누리 **제1유형**: 출처표시 only,
   commercial **and** derivative use permitted — the only tier `cardnews.py` can use without an ND or SA
   problem, ~100,000 frames **of named Korean venues**) is still reachable with a free key. Per the table
   in the first preamble block, **two of the four known routes are credential walls and this is the only
   one a human can clear for free, today, with no policy decision, no code change and no
   re-authorisation.** **If one thing gets done this week, make it this.**

### Publishing state

Unchanged and not touched by this run. `IG_ACCESS_TOKEN` is **untested since 2026-12-05 (26 days)**. Last
successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`), **85 days** ago, and the
standing fault on every held item since is OAuthException **code 190**, which only a human
re-authorisation can clear. There is nothing `pending`, so tonight's 19:00 KST publisher run has nothing
to select. The next scheduled Carousel day, and therefore the next possible token test, is
**Sat 2027-01-02** — and on the last seven attempts that format produced nothing at all. (The
intervening 2027-01-01 is a Friday, §1 row 5: reel/restaurant, and so blocked by §3 like today.)

---

## 2026-12-28 (Mon), reel / restaurant — SKIPPED

Seventy-second recorded Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped under §0 ("If rights, venue existence, or current operation cannot be verified,
stop without adding a queue item") — and today it fires **twice, independently**: §3 on media rights as
always, and §2 on current operation, which is new for this pillar. Three new criteria — **(ac)** the
public-sector venue photo bank has been withdrawn from the public web, **(ad)** an operator's "official
site" that is a re-hosted Wayback snapshot, **(ae)** a false "Own work" claim on Commons in this very
pillar's category — plus the first Commons-side answer to the question 12-21 asked of YouTube. The §4
chain was verified end to end **including the MP4**.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Mon 2026-12-28 12:47 KST**, `+%u` → **1** → §1 row 1: **reel / restaurant /
  Collab optional**. The task prompt independently specified `reel`; the two agree. (Runner clock is
  UTC: 2026-12-28 03:47.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-28`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** anywhere in `queue.json` or any `.yml`; `grep -rn ramp` outside this ledger still
  hits only the prose of PIPELINE.md §1 and CONTENT.md.
- Monday's Collab is **optional**, so 12-08's criterion **(l)** did not bind.

### Three days vanished, and for the first time two of them were Reel days

`git log` tip on arrival was **1feaa0a**, the 12-24 skip. So **2026-12-25 (Fri, reel/restaurant)**,
**2026-12-26 (Sat, carousel/local)** and **2026-12-27 (Sun, reel/cafe)** each produced **no commit, no
queue entry, no content file and no line in this ledger**. Two things follow, and the second is new.

1. With 12-09, 12-12, 12-16, 12-19 and 12-23 the Saturday loss makes **six consecutive Carousel days**
   lost silently — every day that can currently ship has failed since 12-05.
2. **Until now the blocked format was at least reliable**: the Reel days ran, measured, and logged a
   skip, every single day. 12-25 and 12-27 did not run at all. So the failure in
   `daily-content.yml` is **not** specific to the longer Carousel path — it now eats Reel days too, and
   the "71 consecutive skips" counter was only ever counting the days the workflow survived long enough
   to write one down. That is why today's heading says *recorded*.

Correction to the 12-24 entry, which matters only because it set the watch date: it closed by naming
the next Carousel day as "**Sat 2026-12-27**". 12-27 was a **Sunday**; the Saturday was **12-26**, and
it is one of the three days lost above. Next Carousel day is **Wed 2026-12-30**.

### §2 — the subject verified for identity and then failed on current operation

**하동관 명동본점 / Hadongkwan, Myeong-dong main branch**, the 곰탕 house trading since **1939** — new
for this pillar. Prior restaurant subjects are Zest, Onjium (×2), Yonggeumok, Mingles, 구일 따로국밥,
고궁 전주, 기와강, 삼대 광양, 이문설농탕, 한국집 and 동래할매파전; 안동장 was 12-21's local-food
subject. No dedup conflict — and 이문설농탕 (09-08) is the nearest neighbour, which is why a second
설농탕·곰탕 노포 was worth care rather than avoidance. As-of date **2026-12-28**.

**Identity — consistent across sources, and good enough:** official name 하동관, Myeong-dong main
branch; address **서울 중구 명동9길 12 (04538)** / **12 Myeongdong 9-gil, Jung-gu, Seoul**; listed in the
**MICHELIN Guide** Seoul selection; hours reported as **Mon–Sat 07:00–16:00, Sunday closed**, with the
standing caveat that the kitchen boils a fixed quantity of broth and shuts when it is gone, so the real
closing time is earlier. That is a clean, non-contradictory picture.

**Current operation — not verifiable from any primary source readable from this runner.** §2 does not
ask for "a plausible picture", it asks for confirmation "from an official listing, booking service, or
recent source", and every candidate failed at the transport or authenticity layer:

| source | result |
|---|---|
| `guide.michelin.com/.../restaurant/hadongkwan` (ko and en) | **HTTP 202, 0 bytes** to `curl` with a browser UA; `WebFetch` returns an empty document. A bot challenge, not a page. The natural authority is unreadable. |
| `www.hadongkwan.com` — the operator's own domain | HTTP 200, and **a re-hosted Wayback snapshot** — see **(ad)**. Newest content on it is **2014년 11월**. Worthless as evidence of 2026 operation. |
| `www.siksinhot.com` | **HTTP 403** |
| `localdata.go.kr`, `foodsafetykorea.go.kr` — the 영업신고 registries that would settle it outright | unreachable, per **(z)** |
| `data.seoul.go.kr` — 서울시 일반음식점 인허가 | host answers **200**, but the 영업상태 field is behind the open-API service key of standing **ask 5** |
| `map.naver.com`, `place.map.kakao.com` | 301/302 to JS applications; no readable listing |
| `english.visitkorea.or.kr` search | **HTTP 404**; and per **(o)** KTO promotes rather than operates in any case |

What is left is a web-search layer summarising pages it can open and this runner cannot. **A search
engine's summary of a page I could not read is not a source**, and treating it as one is exactly the
substitution §0 exists to forbid — so the honest record is that the venue's **current operation was not
confirmed**, and §0 stops the run on that ground alone. Worth being plain about the asymmetry: this is
very probably a restaurant that opened this morning at seven and sold out by three. "Very probably" is
not what §2 asks for.

### §3 — where the run stops regardless, measured on two routes never tested before

§3 is still the binding constraint, and it would have stopped today even if §2 had cleared. The state of
the repo re-measured this run: **55** content files, **15** policy-v2, and all 15 are
`('licensed_stock', 'carousel')` — **no file has ever carried `original` or `partner_licensed`**.
**Zero** video or audio files in `assets/`. 56 photos, all but one pipeline-fetched Carousel stock.

**Route 1 — the public-sector photo bank, and the best licence tier this ledger has ever found over
*named-venue* photography. It has been taken off the public web.** Every acceptable licence here has come
from a Korean public body, and 포토코리아 (한국관광공사's ~100,000-frame bank) is the one such surface that
covers *specific venues* rather than generic food. Its licence, from the rights holder, on the government
data portal — `data.go.kr/data/15101914` (**한국관광공사_관광사진 정보**, 제공기관 **한국관광공사
디지털콘텐츠팀**, 비용 무료) — reads **이용허락범위 제한 없음** and, verbatim:

> *"포토코리아의 사진들은 **공공누리 1유형**의 콘텐츠들로서, 자유롭게 다운로드 및 활용이 가능합니다."*

**제1유형 is the tier nothing else has reached**: 출처표시 only — commercial use permitted, derivative
works permitted, which is precisely the pair that 공공누리 제4유형 (12-21's 서울 mediahub), CC BY-NC-ND
(12-24's 신세계 뉴스룸) and every share-alike photo since 10-10 each fail on. It is also the one grant
whose **ND problem does not exist**, so ask 4's new technical lever would not even be needed.

And it is gone. Measured today: **`phoko.visitkorea.or.kr` → 301 → `https://conlab.visitkorea.or.kr/TAP/`
→ 404**, and that host's root is **"CONLAB WORKSPACE (임시 로그인 화면)"** — a temporary login page whose
own notes say deployment and registration happen *inside* the workspace and that the shared space shows
only what has been deployed. The public bank has been folded into an authenticated internal tool. The
only remaining access is the `data.go.kr` API above, which is **service-key gated**. Hence criterion
**(ac)**: *the public route's objection is no longer only that KOGL's terms page is unreadable
(**(z)**); the one public asset bank that licensed **named-venue** photography at **제1유형** has been
withdrawn behind a login wall, leaving its licence readable and its assets unreachable. A grant you can
quote and cannot obtain is not a grant.* This moves **ask 5** from a convenience — it was framed on
12-01 as retiring the per-run Commons hunt — to **the single cheapest intervention that could unblock
the Reel format**, because a service key turns a quotable 제1유형 licence into a fetchable photograph.
(Honest caveat: whether `cpyrhtDivCd`-style **per-photo** type codes qualify each frame individually, and
whether the bank in fact holds frames of named restaurants, cannot be checked without the key. The
portal's blanket sentence is the strongest statement available and it is a blanket one.)

**Route 2 — does any Korean restaurant *operator* publish own-work CC media of its own venue? Asked of
Wikimedia Commons for the first time; same answer YouTube gave on 12-21.** 12-21 tested the platform
licence toggle and found twenty CC videos across five operators and not one operator-run channel. Commons
is the other place an operator could self-publish, and it has never been queried that way — only mined
for stock. Queried today via the Commons API over **`Category:Restaurants in Seoul`**, 60 files with
`extmetadata`:

| licence | files |
|---|---|
| CC BY-SA 4.0 / 3.0 / 2.0 / 2.0 fr | **44 of 60** |
| CC0 | 7 |
| CC BY 2.0 / 3.0 (attribution-only) | **8 of 60** |
| Public domain | 1 |

Two findings. First, **share-alike is 44 of 60** — the structural reason this category cannot feed
`cardnews.py`, which renders a duotoned, cropped, type-overlaid derivative that CC BY-SA would oblige us
to relicense; the objection standing since 10-10, now with a denominator. Second, and the point of the
query: **not one of the 60 was uploaded by a venue operator.** Uploaders are editors, travellers and
Flickr mirrors (`Kwangmo`, `Syced`, `Smiley.toerist`, `Daderot`, `Kallerna`, `LERK`, KOCIS/korea.net).
So **(y)** — "an uploader who is not the operator" — holds on Commons exactly as it held on YouTube, and
the two biggest self-publishing surfaces on the open web now agree: *Korean food-and-drink operators do
not release their own venue media under an open licence anywhere a machine can find it.* That is the
sixth independent direction, after (v), (w), (x), (y), (aa) and (ab).

**And the one file that looked like the exception was a false licence claim.** `File:Hanilkwan ad1.png`
and `ad2.png` sit in that category with a venue's name on them and `Credit: Own work`. Pulled in full:
uploader and `Artist` **맛객** (a food blogger), `LicenseShortName` **CC BY-SA 4.0**,
`LicenseUrl` creativecommons.org/licenses/by-sa/4.0, `Restrictions` empty, `Categories`
**Self-published work | Restaurants in Seoul**, and `ImageDescription`:

> *"1957년 10월 5일자 동아일보 한일관 광고"*

— a **1957 Dong-A Ilbo newspaper advertisement**, which the uploader cannot possibly own and cannot
license. (It is also 243 × 219 px, so it was never usable.) Hence criterion **(ae)**: *a Commons file can
carry a licence tag that is simply **wrong** — "Own work, CC BY-SA 4.0" over a 1957 newspaper scan — and
the tag will not look wrong until the description is read. This is the hazard the 12-05 two-step check
exists for, caught in the concrete and inside this pillar's own category. A Commons licence field is a
**claim by an uploader**, never a verified grant, and the upstream step is not optional.* Note the
pleasing symmetry with (ac): the route with a **true** licence has no reachable asset; this asset had no
**true** licence.

**Route 3 — the operator itself, which failed the way (v) predicts, a decade out of date.** The footer of
`www.hadongkwan.com` reads **"Copyright © Hadongkwan & webactually. All rights reserved."** There is no
press page, no media page, no 이용약관, and no image-use terms of any kind — shape **(v)**, a bare
reservation. Today adds that the reservation is also **stale**, which is its own trap: see (ad).
Noted for completeness that **(aa)**'s 이용약관 prohibition did not even arise here, because a
1939 family 노포 is far below the size that publishes terms at all. The private route therefore fails at
both ends of the operator-size range — boilerplate prohibition at the top (aa), silence plus a
reservation at the bottom (v) — which is the full span.

### (ad) — a 200, a business-registration number, and opening hours, served by a Wayback mirror

`www.hadongkwan.com` is the operator's real domain (`hadongkwan.com` 301s to it), answers **HTTP 200**
behind Cloudflare, and renders as a competent restaurant site: `<title>하동관</title>`,
**사업자등록번호 202-08-67525**, **영업시간 : 오전 7:00 ~ 오후 4:00**, a second branch block at
**오전 9:00 ~ 오후 8:00**, a 오시는 길 section and a photo gallery. Every instinct reads it as the
first-party source §2 wants. It is a **re-hosted Wayback Machine snapshot**:

- it loads `web-static.archive.org/_static/js/bundle-playback-8f3d971ae9.js`,
  `.../js/wombat-f391c9af1a.js`, `.../js/ruffle/ruffle.js`, `.../css/iconochive-b84f785b1c.css` and
  `.../css/banner-styles.css` — the Wayback **playback** bundle, not anything a live WordPress site
  loads;
- every asset resolves under `/assets/www.hadongkwan.com/wp-content/themes/atlantica/…` and
  `/assets/web-static.archive.org/_static/…`, i.e. a crawl dump served from disk;
- it links `web.archive.org/web`;
- the newest date anywhere in the content is **2014년 11월** (then 2013년 11월, 2012-04-26, 2010년 2월),
  while the HTTP `last-modified` is **Sat, 08 Aug 2026** — the *mirror* is recent, the *site* is twelve
  years old.

Hence criterion **(ad)**: *an operator domain can return 200 and look first-party while serving an
archived crawl of a long-dead site. **Grep the HTML for `web-static.archive.org`, `bundle-playback`,
`wombat` and `/assets/<own-domain>/` before reading an operator page as evidence of current operation —
or as evidence of the operator's current rights posture.*** Both readings would have been wrong today:
the hours are 2014 hours, and "All rights reserved" is a 2014 reservation by a web agency
(`webactually`) that may no longer act for the venue. This is **(x)**'s lesson — a promising path is not
a grant until it is read — extended one step: *a page that has been read is not current until its
freshness is checked.* It is also the first time in this ledger that a source failed on **authenticity**
rather than on reachability or licence.

### §4 — render chain re-measured this run, MP4 included

Verified rather than assumed, against an existing content file into a scratch directory. **No post was
fabricated to exercise the renderer**, and nothing was written to `out/`:

- `python3 -c "import PIL"` → **pillow 13.0.0**.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck` →
  **7 slides, exit 0, no warnings**, each measured **1080 × 1350**.
- **`ffmpeg` absent again** (`which ffmpeg` → nothing); `sudo apt-get install -y ffmpeg` succeeded
  (**8.0.1-3ubuntu2**) and `python3 scripts/reel.py … /tmp/rendercheck` then produced
  `…_reel.mp4`, `ffprobe`-confirmed **1080 × 1920, 30 fps, 666 frames, 22.20 s, 7,170,431 bytes** —
  9:16, and inside CONTENT.md's 15–30 s window. Audio was synthesised because `assets/music/*.mp3` is
  gitignored (`! local: tracks.json 에 등록됐지만 파일이 없습니다`).
- So **the full Reel path works today, cards and video both.** The only missing input is a licensed
  photograph. Five runs have now confirmed this; the renderer has never been the blocker.
- `.github/workflows/daily-content.yml:51` is still only `pip install --quiet pillow` with no ffmpeg
  step, and `--max-turns 60` at line 80 is **still unraised** (standing **ask 1**).
- **WebSearch and WebFetch both work** from this runner, standard and extended modes. New today: on
  `www.kh.or.kr` (국가유산진흥원) the two tools **agree and both fail** — `HEAD` returns 302→200 but
  every `GET` returns `HTTP 000` to curl across default/TLS1.2/HTTP1.1, and `ECONNRESET` to `WebFetch`.
  That killed a fourth route worth naming: **a restaurant whose operator *is* a public body**
  (한국의집, run by 국가유산진흥원) would collapse **(o)**'s "promotes rather than operates" and
  **(aa)**'s private-terms objections at a stroke, and it is the most promising untested shape left.
  `koreahouse.or.kr` itself never completes TCP from here. **Worth retrying on a future Monday** — the
  idea is sound and only the transport failed.

### Standing human asks — ask 5 has been promoted; it is now the cheapest unblock

1. **Raise `--max-turns` in `daily-content.yml:80`** (an agent cannot push to `.github/workflows/`).
   **Six** consecutive Carousel days lost, and as of 12-25/12-27 the fault now eats **Reel** days too,
   which it never did before. Still the only ask whose receipt worsens weekly.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds; last successful publish
   **2026-10-07** (**82 days**). Until this is done even a perfect Reel is `held` on arrival.
3. **Drop original stills into `assets/photos/` *plus* the three §4 rights fields**
   (`asset_source: original`, `rights_confirmed: true`, `rights_note`). Stills, not footage —
   `reel.py` has no video input path (12-07), and §4 was re-confirmed today to need nothing more.
   Without the rights fields the drop unblocks nothing — 12-13's criterion **(r)**.
4. **Decide §3 option 2.** Unchanged from 12-24, and today's (ac)/(ae)/(y)-on-Commons findings all push
   the same way: **no amount of venue, channel or platform selection produces a usable operator grant.**
   Seven directions now agree. The two sub-questions from 12-24 stand — whether an @-handle account's
   editorial post is 영리 목적 (NC), and whether a **non-derivative render path** should be built to
   satisfy 변경금지 (ND). Also unchanged: **the format×source gate exists only in prose.**
   `validate_rights()` in `scripts/publish.py:78` checks that `asset_source` is one of three values and
   that `rights_confirmed` is true — it does **not** check format against source, so nothing in code
   stops a `licensed_stock` Reel. Re-verified this run. It should be mirrored in code before drift does
   it accidentally, and that is the cheap half of ask 4.
5. **A `data.go.kr` service key — promoted from convenience to the cheapest available unblock.** Per
   **(ac)**, 한국관광공사's 포토코리아 bank is licensed **공공누리 제1유형** (출처표시 only; commercial
   **and** derivative use permitted — the only tier this ledger has found that `cardnews.py` can use
   without an ND or SA problem), it holds roughly 100,000 frames **of named Korean venues**, and since
   the `phoko` host was folded into a login-walled workspace the API is now the **only** way in. One free
   registration on `data.go.kr` for dataset **15101914** plausibly converts the Reel format from blocked
   to shippable, and it needs no policy decision, no code change and no re-authorisation — which none of
   asks 1–4 can say. **If one thing gets done this week, make it this.**

### Publishing state

Unchanged and not touched by this run. `IG_ACCESS_TOKEN` is **untested since 2026-12-05 (23 days)**. Last
successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`), **82 days** ago, and the
standing fault on every held item since is OAuthException **code 190**, which only a human
re-authorisation can clear. Next scheduled Carousel day, and therefore the next possible token test, is
**Wed 2026-12-30** — and on the last six attempts that day produced nothing at all.

---

## 2026-12-24 (Thu), reel / bar — SKIPPED

Seventy-first consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item"). §2 passed on an unusually strong pair of sources and the
§4 chain was verified **end to end including the MP4**, so the stop is purely §3. Two new criteria —
**(ab)** on the first operator-published Creative Commons licence in this ledger and **(aa)** on
standard-form 이용약관 boilerplate — plus a re-measurement of **(z)** that moves it rather than lifting
it; all in the preamble.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Thu 2026-12-24 13:01 KST**, `+%u` → **4** → §1 row 4: **reel / bar / Collab
  optional**. The task prompt independently specified `reel`; the two agree. (Runner clock is UTC:
  2026-12-24 04:01.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-24`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** in `queue.json` or any repo note; `grep -rn ramp` outside this ledger still hits only
  the prose of PIPELINE.md §1 and CONTENT.md.
- Thursday's Collab is **optional**, so 12-08's criterion **(l)** did not bind. Unlike 12-10's Zest,
  today's operator is not Instagram-only — it runs a maintained first-party corporate site — so
  criterion **(m)** did not bind either. The §3 stop is upstream of both.

### Wed 2026-12-23 vanished too — the silent-Carousel streak is now five

`git log` tip on arrival was **6d434fd**, the 12-22 skip, so **2026-12-23 (Wed, §1 row 3, carousel/cafe)
produced nothing at all**. With 12-09, 12-12, 12-16 and 12-19 that is **five consecutive Carousel
losses** — every day that can currently ship has failed since 12-05. Not diagnosable from inside the
repo. See the preamble block and **ask 1**.

### §2 — subject researched and verified; research was not the blocker

**1914 Lounge & Bar / 1914 라운지 & 바**, inside **Josun Palace, a Luxury Collection Hotel, Seoul
Gangnam (조선 팰리스 서울 강남, 럭셔리 컬렉션 호텔)** — new for this pillar. Prior bar subjects are Zest
(12-10, researched then skipped), Ahn Makgeolli, Bar Cham, Le Chamber, Charles H, MMS Bar and
전통주갤러리 (11-26 Insa-dong, 12-17 두타몰점). No dedup conflict; it is the first hotel bar on this
pillar since Charles H. As-of date **2026-12-24**.

**Verified, two independent sources agreeing on the identifying facts:**

- **The brand operator's own listing**, read in **both** language editions and agreeing line for line:
  `marriott.com/ko/hotels/sellc-josun-palace-…/dining/` and
  `marriott.com/en-us/hotels/sellc-josun-palace-…/dining/`. Name **1914 라운지 & 바** / **1914 Lounge &
  Bar**; hotel address **강남구 테헤란로 231** / **231 Teheran-ro, Gangnam-gu, Seoul**; hotel phone
  **+82 2-727-7200**; cuisine listed as **기타 / "Other"**; hours **월-수·일 10:00–자정, 목-토
  10:00–익일 01:00** / **"Mon-Wed,Sun 10:00 AM-12:00 AM"**, **"Thu-Sat 10:00 AM-1:00 AM"**. The same
  page lists the hotel's four other outlets with their own hours (콘스탄스, 더 그레이트 홍연, 이타닉
  가든 — 월·화 휴업, 조선델리 더 부티크), i.e. a maintained per-outlet schedule rather than a stale
  block. **No closure notice anywhere.**
- **A first-party press release dated two days ago.** 신세계그룹 뉴스룸, **2026.12.22**, 조선호텔앤리조트,
  *"올해의 마지막 날은 호텔에서 보낼까? 호텔가에서 준비한 연말 프로모션"* names the venue and its
  programme for 12월 31일: countdown party **'더 파이널 하모니(The Final Harmony)'**, 산토리 브랜드
  앰배서더 **박성민**'s guest bartending **19:30–22:00**, live band **리얼플레이어즈(REALPLAYERS)** and a
  DJ set **21:00–23:00**, then **DJ 퐁퐁** and the new-year countdown. That is the operator's parent
  publishing a dated, forward-looking schedule for this specific bar, which is as direct a confirmation
  of **current operation** as §2 asks for. The same newsroom carries the venue's **October 2026** autumn
  afternoon tea *'An Afternoon to Discover'* (**150,000원 for two**, by 총괄 페이스트리 셰프 이지명).
- **Operator and lineage, from the operator's own site.** `josunhotel.com/hotel/JosunPalace.do` (HTTP
  200) describes 조선 팰리스 as Marriott's **first Luxury Collection** property in Korea and carries
  `"foundingDate": "1914"` with `"parentOrganization": "신세계그룹"` in its own structured data —
  which is where the bar's name comes from. Operator of record: **㈜조선호텔앤리조트**.

**What would have been written carefully, had §3 cleared:**

- **The floor.** Third-party guides place the bar on the **24th floor**; **no official source consulted
  states a floor at all**, so copy would have omitted it or attributed it. Worth flagging because the
  city-view framing in every guide depends on it.
- **Hours.** The two official editions agree exactly, but third-party listings disagree with them and
  with each other (9:00–1:00 daily; a 공휴일 휴무 note; "영업 종료 · 09:00에 영업 시작"). Copy would have
  used the operator's hours and told the reader to confirm on the day — and would **not** have carried
  the lounge's direct number (02-727-7640), which appears only in press copy, as an operating fact.
- **"Korea's oldest hotel-bar lineage."** The 1914 date is 조선호텔's founding, not this bar's; the hotel
  opened in **2021**. Copy would have said the bar is *named for* the 1914 founding, never that it has
  operated since.
- **The 12/31 programme.** Dated, named and first-party, but it is a one-night event. Copy would have
  carried the standing hours as the useful fact and the countdown as a timely aside, with the publication
  date attached.
- **Verified and usable:** official Korean and English names, hotel road address, hotel phone, both
  official hour blocks, the sibling-outlet list, operator and parent company, the Luxury Collection
  brand relationship, the 1914 naming lineage, and the dated December programme.
- Useful English search phrase for travelers: **"1914 Lounge Bar Josun Palace Gangnam cocktails"**.

### §3 — where the run stopped, measured three ways on one operator

1. **Option 1 (owner original) — still absent, re-measured from the tree.** `assets/photos/` holds
   **56** files; a repo-wide sweep for `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns **0**, as on
   11-19 and every run since. By author: **55 `claude[bot]`, 1 `Steve`** — criterion **(r)**, the one
   human photo has no rights record. The last **human** commit of any kind is **2026-09-14**
   (`steverse-code`) — **101 days** ago. Re-measured across `content/`: **15 of 55** files are policy-v2
   and **all 15** are `asset_source: licensed_stock`, **all 15** `format: carousel`; `original` and
   `partner_licensed` have **still never been written once**.

2. **Option 2 (venue/creator written permission) — the best-positioned operator this ledger has
   measured, and it fails three independent ways.** Today's operator clears every structural test (v)
   was built to isolate: a maintained first-party site (`robots.txt` *Maintained by D.intelligence —
   2026-11-27*), a **single** rights holder (`© 2020 JOSUN HOTELS & RESORTS Co. All rights reserved.` —
   no agency co-credit, so 12-14's **(s)** does not bind), a real corporate newsroom, and a parent group
   with a press function. It still dies:

   | kill | measured today |
   |---|---|
   | **the grant — (aa)** | `policy/agreement.do` 제21조 ② forbids 영리목적 복제·송신·출판·배포 without 사전 승낙. Boilerplate: verbatim at 워커힐 제22조 and 오아시스마켓 제28조. See preamble |
   | **the grant, second channel — (ab)** | 신세계그룹 뉴스룸 `/policy` grants its whole MEDIA LIBRARY under **CC BY-NC-ND** (저작자 표시 + 비영리 + 변경금지). NC bars an @-handle post; ND bars `cardnews.py` outright. See preamble |
   | **retrieval — (i)** | the venue photography on `/hotel/JosunPalace.do` is served from `/revolution/content/fileImage.do?fileId=426021&cntntsSn=426020`, and the operator's own `robots.txt` disallows that path **three separate ways** — `Disallow: /revolution/content/`, `Disallow: /*fileImage.do`, `Disallow: /*?fileId=`. **Not fetched.** First time (i) has failed by *name* rather than by WAF (12-17) or TLS (12-20) |
   | **resolution — (u)** | the only freely-fetchable first-party imagery is reservation-system art on `s3.ap-northeast-2.amazonaws.com/files.crs.josunhotel.com` at **680 × 470**, and the newsroom's press photos, whose `srcset` tops out at **900w** (900 × 672 and 900 × 600 measured). Repo floor is **1600 px**; against 1080 × 1920 that is a **2.9×–4.1×** upscale on the short axis |

   **(u)'s inversion holds a third time.** 12-17 saw it on the public route, 12-20 on the private one;
   here the channel with the friendliest posture — the newsroom that actually grants a licence — again
   serves the smallest files, while the all-rights-reserved operator site holds the large ones behind
   its own robots rule.

   Also measured and recorded in the preamble: **`policy/media.do` is a CCTV policy**, not a media-usage
   page — the (x) trap in a new disguise.

3. **Option 3 (licensed stock) — available for the media, barred for the format.** Unchanged and
   decisive: §3 limits licensed stock to "a non-venue-specific editorial **Carousel**", and CONTENT.md
   adds that "Venue-specific Reels and Collabs must use original or written partner-authorized media."
   A venue-specific Reel therefore has exactly two legal sources and today neither exists. 12-07's
   corollary still stands: `validate_rights()` in `scripts/publish.py` checks only that `asset_source`
   is one of the three allowed values and that `rights_confirmed is True` — it **does not enforce the
   format × source rule at all**, so the gate that has now produced **71** skips lives only in prose.

4. **Collab.** Optional today and not reached. The operator does publish venue-linked social channels, so
   a `partner_handle` existed in principle for the first time on this pillar since Charles H; the §3 stop
   is upstream of it.

### §4 — render chain re-measured this run, MP4 included

Verified rather than assumed, against an existing content file into a scratch directory (no post was
fabricated to test the renderer):

- `python3 -c "import PIL"` → **pillow 13.0.0**.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck` →
  **7 slides, exit 0, no warnings**, each measured **1080 × 1350**.
- **`ffmpeg` absent again** (`which ffmpeg` → nothing); `sudo apt-get install -y ffmpeg` succeeded
  (**8.0.1-3ubuntu2**) and `python3 scripts/reel.py … /tmp/rendercheck` then produced `…_reel.mp4`,
  `ffprobe`-confirmed **1080 × 1920, 30 fps, 666 frames, 22.20 s, 7,171,088 bytes** — 9:16, and inside
  CONTENT.md's 15–30 s window. Audio was synthesised because `assets/music/*.mp3` is gitignored
  (`! local: tracks.json 에 등록됐지만 파일이 없습니다`). So **the full Reel path works today**; the only
  missing input is a licensed photo.
- `.github/workflows/daily-content.yml:51` is still only `pip install --quiet pillow` with no ffmpeg
  step, and `--max-turns 60` at line 80 is **still unraised** (standing **ask 1**).
- **WebSearch and WebFetch both work** from this runner, standard and extended modes. New today and
  operationally important: on `*.copyright.or.kr` the two tools **disagree** — curl gets the WAF block,
  `WebFetch` reads the page. See the (z) block in the preamble.

### Standing human asks — ask 4 now has a technical lever, not only a prose one

1. **Raise `--max-turns` in `daily-content.yml:80`** (an agent cannot push to `.github/workflows/`).
   **Five** consecutive Carousel days have now been lost silently; this is the only ask whose receipt
   worsens weekly, and it costs the two days a week that can still ship.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds; last successful publish
   **2026-10-07** (**78 days**). Until this is done even a perfect Reel is `held` on arrival.
3. **Drop original stills into `assets/photos/` *plus* the three §4 rights fields**
   (`asset_source: original`, `rights_confirmed: true`, `rights_note`). Stills, not footage —
   `reel.py` has no video input path (12-07). Without the rights fields the drop unblocks nothing, which
   12-13's criterion **(r)** measured on the one photo a human has in fact contributed.
4. **Decide §3 option 2 — and today splits the decision in two, because the first real operator grant has
   now been found.** (ab) replaces "no operator grant exists" with "an operator grant exists and is
   **BY-NC-ND**", which needs two different answers:
   - **NC** is a judgement call only a human can make — whether an @-handle account's editorial post is
     "영리 목적". This ledger has read it as commercial since 12-20 and will keep doing so absent an
     instruction.
   - **ND is a property of `scripts/cardnews.py`, not of the licence.** The renderer cover-crops,
     duotones and overlays type. A **non-derivative render path** — an unmodified photo placed whole,
     with text on separate slides — would satisfy 변경금지 and leave only NC standing. That is the first
     time this blocker has had a code-shaped fix.
   - The prose question is unchanged and still live: (v), (w), (x), (y), (aa) and (ab) now agree from
     six directions that no amount of venue, channel or platform selection produces a usable operator
     grant, while the 12-21 preamble records own-work, 4032 × 3024, licence-clean Commons photographs of
     a §2-verified operating restaurant barred from a Reel by one sentence of format×source prose. **And
     that gate exists only in prose — `validate_rights()` does not implement it.** It should be mirrored
     in code before drift does it accidentally.
5. **A `data.go.kr` service key** (12-01) would retire the per-run Commons hunt for Wed/Sat Carousels.
   Newly relevant: `data.go.kr` answers **200** from this runner again today, after being unreachable on
   12-22.

### Publishing state

Unchanged and not touched by this run. `IG_ACCESS_TOKEN` is **untested since 2026-12-05 (19 days)**. Last
successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`), **78 days** ago, and the
standing fault on every held item since is OAuthException **code 190**, which only a human
re-authorisation can clear. Next scheduled Carousel day, and therefore the next possible token test, is
**Sat 2026-12-27**.

---

## 2026-12-22 (Tue), reel / local — SKIPPED

Seventieth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item"). §2 passed on the official KTO listing plus a
2026-08 article, so the stop is purely §3. One new criterion — **(z)** on network reachability —
which is the first blocker in this ledger that is **environmental rather than editorial**, and it
retires the one route that had ever produced an acceptable licence.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Tue 2026-12-22 13:44 KST**, `+%u` → **2** → §1 row 2: **reel / local /
  Collab candidate**. The task prompt independently specified `reel`; the two agree. (Runner clock
  is UTC: 2026-12-22 04:44.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-22`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** in `queue.json` or any repo note; `grep -rn ramp` over `queue.json` and
  `.github/` returns **nothing**.
- Tuesday's Collab is a **candidate**, not required, so 12-08's criterion **(l)** was resolved
  first and resolved to nothing: the subject has **no verifiable handle of any kind** (see §3), so
  `partner_handle: null` / `collab_required: false` was the only available setting.
- **No new silent miss.** The `git log` tip on arrival was **26c3303**, the 12-21 skip, which is
  the immediately preceding scheduled day. The four-deep silent-Carousel streak (12-09, 12-12,
  12-16, 12-19) is unchanged and its next test is **Wed 2026-12-23** — tomorrow.

### §2 — subject researched and verified; research was not the blocker

**뚱보할매김밥 / Ttungbo Halmae Gimbap** (Tongyeong, 충무김밥 / chungmu gimbap) — new for this
pillar. Prior `local` subjects are Cheongildip, Yonggeumok, Naeho Naengmyeon, Gugil Ttarogukbap,
Geuyetnal Chodang, Samdae Gwangyang, Imun Seolnongtang, Hankook Jib and Dongnae Halmae Pajeon,
plus the editorial Carousels (Chuseok guide, market price rules, alley spending, Bukchon hours,
address system, tourist zones, old-shop plaques, street-food carts). No dedup conflict, and no
prior Tongyeong or Gyeongsangnam-do subject at all. As-of date **2026-12-22**.

| §2 requirement | verified | source |
|---|---|---|
| official venue name | **뚱보할매김밥** / *Ttungbo Halmae Gimbap* | KTO official listing `english.visitkorea.or.kr/svc/contents/contentsView.do?vcontsId=85867` |
| address | **325 Tongyeonghaean-ro, Tongyeong-si, Gyeongsangnam-do** / 경상남도 통영시 통영해안로 325 | same listing; matches `utour.go.kr` list text quoted in search and every aggregator |
| current operation | **open, no closing day, 06:00–22:00**, prepaid | KTO listing (hours, open all year) + `telltrip.com` article dated **2026-08** ("휴무일 없이 매일 06시부터 22시까지 선불제") + a **2026-05** `2TV 생생정보` broadcast credit on diningcode |
| menu / price | 충무김밥 — rice, squid salad and radish kimchi served **separately** | **price not usable**: 5,000 (KTO Korean article), 7,000 and 7,500 (diningcode/aggregators) — three values, so copy would have carried none |
| English search phrase | "Chungmu gimbap Tongyeong" / "Ttungbo Halmae Gimbap" | KTO's own English transliteration |

Two honest caveats that would have shaped the copy had it been written: the **"원조" claim is a
claim**, repeated by the shop and by secondary coverage (the founder's daughter-in-law running the
second generation), not an adjudicated fact, and several Tongyeong shops assert it — so it would
have been attributed, not asserted. And **hours conflict between KTO's own two pages** (English
listing 06:00–22:00, Korean travel article 06:00–24:00), with parking stated as unavailable in one
and a paid lot in the other.

### §3 — the stop, and it is now environmental as well as editorial

Option by option, measured today:

1. **original** — none. No human commit since **2026-09-14** (`git log --format='%an'` → the only
   non-bot authors are `Steve` / `steverse-code`, all on or before that date). `assets/photos/`
   still holds **56** files, **55** by `claude[bot]` and **1** by a human, and that one is
   criterion **(r)**. The repo still contains **no video or audio file at all** — re-checked today,
   a find over `*.mp4 *.mov *.mp3 *.m4a *.wav` returns **zero**.
2. **partner_licensed** — no channel exists to carry a grant. This is criterion **(j)** at its
   purest: a market gimbap counter with **no website, no verifiable official Instagram**, and
   nothing a search can resolve to a first-party account. There is no page on which a licence
   could be written, so option 2 does not fail late here — it has nothing to act on.
3. **licensed_stock** — available and legal, and **barred by §3 for a Reel**. Unchanged, and the
   reason 70 consecutive Reel days have stopped here.

**NEW criterion (z) — the public-sector route is no longer merely narrow, it is unreachable from
this environment.** Every finding in this ledger that produced an *acceptable licence* came from a
Korean public body (11-26 MAFRA/aT, 11-29 국가유산진흥원, 12-11 and 12-17 KOGL-badged releases).
Measured today with `curl` from the runner — DNS resolves for all of them, so this is not a name
problem:

| host | result |
|---|---|
| `www.kogl.or.kr` | **TLS handshake succeeds, certificate verifies, then the server sends no HTTP response and shuts the connection** — HTTP 000 in 0.9 s. Application-layer silent drop, not a timeout. |
| `www.korea.kr`, `www.mafra.go.kr`, `www.mss.go.kr`, `www.mcst.go.kr`, `www.heritage.go.kr`, `www.nongsaro.go.kr`, `www.foodsafetykorea.go.kr`, `www.data.go.kr`, `knowhow.data.go.kr`, `www.localdata.go.kr` | **HTTP 000, TCP never completes** (packet-level drop) |
| `www.utour.go.kr`, `www.tongyeong.go.kr`, `www.busan.go.kr`, `www.jeonju.go.kr`, `www.gangneung.go.kr` | **HTTP 000, TCP never completes** |
| `www.seoul.go.kr`, `www.gyeongnam.go.kr`, `www.at.or.kr`, `www.sbiz.or.kr`, `korean.visitkorea.or.kr`, `english.visitkorea.or.kr`, `www.visitseoul.net` | **200 / 301 / 302** |

And it is **not** a curl-only artefact: `WebFetch` — a different network path entirely — returns
`socket hang up` on `kogl.or.kr/info/licenseType1.do` and "the site or this network isn't
answering" on `mafra.go.kr`, i.e. the same two failure modes from the proxy side. Global media
hosts are fine (`commons.wikimedia.org` 200, `images.unsplash.com` 200, `youtube.com` 200), so
this is per-host filtering, almost certainly of this runner's egress range, and **not** a Korea
block.

Hence criterion **(z)**: *the public-sector route must be re-measured for **reachability** before
it is measured for licence. From this environment `kogl.or.kr` and most central-government hosts
are silently dropped, which means a 공공누리 badge's own terms page cannot be read at all — so a
KOGL grant can no longer be **verified**, only assumed, and §0 forbids assuming. Municipal hosts
are mixed: 서울 and 경남 answer, every smaller city tried does not.* Two consequences worth a
human's attention:

- **The local-food pillar is hit hardest, by construction.** It is regional by definition, and
  today both authoritative municipal sources for the subject — `utour.go.kr` (Tongyeong's official
  tourism portal, which search results show *does* carry a 충무김밥 directory) and
  `tongyeong.go.kr` — were unreachable. §2 had to fall back to KTO, and per criterion **(o)** KTO
  *promotes* rather than *operates*, so that fallback can never yield option-2 media.
- **The fallback carries no pixels anyway.** KTO's English listing for this venue has **zero
  photographs of it** — only interface icons — under a footer reading `Copyright© Korea Tourism
  Organization. All Rights Reserved.` with **no 공공누리 badge**. Its Korean sibling
  (대한민국 구석구석) shows the other side of the same coin: the only rights language on the page is
  a **submitter-side warranty**, *"저작권 보증 및 제공에 동의합니다"* — the contributor warrants to
  KTO that it owns what it uploads. That is a promise **to** the portal, not a grant **from** it,
  and it should not be mistaken for one.

### §4 chain — re-verified, and the Reel half is still broken

- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck`
  → **7 slides, 1080×1350, exit 0**, rendered and inspected. Pillow **13.0.0**. The Carousel path
  is healthy.
- `scripts/reel.py` → **`FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'`**.
  `which ffmpeg` → **absent**, as on every run since 2026-09-14. Installable per 2026-09-22, but
  `.github/workflows/daily-content.yml` still has no install step, so a Reel day pays for it or
  crashes. **So today a Reel was impossible twice over** — no compliant media *and* no encoder.
- `daily-content.yml` re-checked today: `permissions:` is still `contents: write` + `id-token:
  write` (no `workflows: write`, so an agent still cannot push either fix), and `claude_args` is
  still **`--max-turns 60`**. **Ask 1 is unchanged**, and tomorrow is a Carousel day — the format
  that has now missed silently four consecutive times.

### Asks for a human, unchanged in substance and re-ordered by what tomorrow needs

1. **Raise `--max-turns`** in `.github/workflows/daily-content.yml` (120 is a safe start). This is
   the only ask that affects **tomorrow**, 12-23, the next Carousel day, and Carousels are the only
   format that can ship.
2. **Add the ffmpeg install step** to the same file, so a Reel day that ever clears §3 can encode.
3. **Drop original stills *and* the three §4 Reel inputs into `assets/`** — this is the only thing
   that satisfies §3 option 1.
4. **Decide §3's format×source prose.** Seventy Reel days have now stopped on one sentence. As of
   today the ledger can also show that the *public* escape hatch behind it is unreachable from this
   runner, so the prose is no longer the only thing to fix — but it is still the first.

---
## 2026-12-21 (Mon), reel / restaurant — SKIPPED

Sixty-ninth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item"). §2 passed on an official listing **updated this year**
and the §4 chain was verified end to end **including the MP4**, so the stop is purely §3. One new
criterion — **(y)** on platform licence toggles — plus two preamble findings: the first readable video
licence in this ledger, and the first venue-specific own-work Commons stills.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Mon 2026-12-21 11:59 KST**, `+%u` → **1** → §1 row 1: **reel / restaurant /
  Collab optional**. The task prompt independently specified `reel`; the two agree. (Runner clock is
  UTC: 2026-12-21 02:59.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-21`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** in `queue.json` or any repo note; a repo-wide `grep -rn ramp --include='*.json'`
  returns **nothing**, and outside this ledger the word hits only the prose of PIPELINE.md §1 and
  CONTENT.md.
- Monday's Collab is **optional**, so 12-08's criterion **(l)** did not bind: `collab_required: false`
  was available — and would have been forced anyway, because today's operator has **no handle to
  name** (see §3).
- **No new silent miss.** The `git log` tip on arrival was **4d9607f**, the 12-20 skip, which is the
  immediately preceding scheduled day; nothing was due between. The four-deep silent-Carousel streak
  (12-09, 12-12, 12-16, 12-19) is unchanged and its next test is **Wed 2026-12-23**.

### §2 — subject researched and verified; research was not the blocker

**안동장 / Andongjang (을지로 본점)** — new for this pillar. Prior restaurant subjects are Onjium (×2),
Mingles, Naeho Naengmyeon, Gugil Ttarogukbap, Gogung Jeonju, Geuyetnal Chodang, Samdae Gwangyang,
Gosari Express, Imun Seolnongtang, Sosuheon, Hankook Jib, Dongnae Halmae Pajeon, Giwakang, Yong Fu
Jeju, Balwoo Gongyang, Cheongildip, Yonggeumok and Le Dorer (×2), plus the researched-then-skipped
우래옥 (12-07), 하동관 (12-14), 삼원가든 (12-18), 행복한집밥 (11-30), 동무밥상 (12-04), 삼청각 (11-30)
and 신촌기사식당 (12-11). No dedup conflict, and no prior Korean-Chinese subject at all. As-of date
**2026-12-21**.

**Verified, two independent official sources agreeing on the identifying facts:**

- **서울관광재단 (Seoul Tourism Organization), the city's official tourism listing** —
  `korean.visitseoul.net/restaurants/안동장-K/KOP012838`, **제작일 2015.12.17 / 수정일 2026.06.26**, i.e.
  an official listing **revised this year**, which is the §2 "current operation from an official
  listing" test met on its own terms. It gives: **04550 서울특별시 중구 을지로 124 (을지로3가)**; phone
  **02-2266-3814**; **이용시간 평일 11:30–21:00, 주말 11:30–20:00**; **휴무일 명절 휴무**, **운영 요일
  매일**; **대표메뉴 굴짬뽕, 삼선짬뽕, 기스면**; **가격대 1만원대**; transit **지하철 2·3호선
  을지로3가역 10번 출구, 70m**; and the description *"현존하는 가장 오래된 중식당으로, 1948년부터
  내려오는 옛 맛입니다. 굴짬뽕이 맛있는 곳으로 유명한데, 시원한 굴짬뽕과 매운 굴짬뽕으로 나누어져
  있어 입맛에 따라 선택할 수 있습니다."* No closure notice.
- **서울특별시's own media hub** (`mediahub.seoul.go.kr/archives/2002958`, published 2021-11-11),
  table 표2 *서울미래유산 노포 현황*: row **36 / 안동장 / 중구 / 중식 / 1964** — the city's own
  confirmation that the restaurant is a designated **서울미래유산** 노포. English reference sources give
  the designation number **2013-175** and record the move to the present Eulji-ro site in **1956** and
  business registration in **1964**.
- Phone, address and the 굴짬뽕 billing are corroborated a third time by **NOL World**
  (`world.nol.com`, +82-2-2266-3814, "124 Eulji-ro, Jung-gu", oyster jjamppong **11,000 won**).

**Per §2, what would *not* have gone into copy:**

- **The founding year, stated flatly.** 서울관광재단 and most press say **1948**; the city's own
  미래유산 table says **1964**, which is the *business-registration* year, and at least one listing says
  1963. Copy would have said "trading on Eulji-ro since 1956 and registered in 1964, with 1948 as the
  founding year given by the city's tourism body" — both numbers, attributed.
- **"Seoul's oldest Chinese restaurant."** This is 서울관광재단's own wording (*현존하는 가장 오래된
  중식당*) and is defensible **as that body's claim**, but CONTENT.md rule 6 bars unsupported
  superlatives, so it would have been attributed, not asserted.
- **Who invented 굴짬뽕, and when.** Sources split between a 1970s hotel-trained chef and a **1985**
  menu debut. Copy would have said the dish is "widely credited to this kitchen" without a year.
- **Hours as a single figure.** 서울관광재단 publishes 11:30–21:00 / 11:30–20:00 with **no break**;
  a major listing platform shows a **15:30–17:00 브레이크타임** and one aggregator showed "휴무" on a
  day the official listing calls 매일. Copy would have used the official hours and told the reader to
  confirm on the day.
- **Prices.** Only the 11,000-won oyster jjamppong figure is carried by a listing rather than the
  operator, and 가격대 **1만원대** is the official band. The band would have been used; the exact
  figure attributed.
- **Verified and usable:** official name, road address and postcode, phone, official hours and closing
  rule, the three 대표메뉴, the price band, the 70 m walk from Euljiro 3-ga exit 10, 서울미래유산
  designation, the 1956 relocation, third-generation family operation, and that no on-site parking is
  listed.
- Useful English search phrase for travelers: **"Andongjang Euljiro oyster jjamppong Seoul"**. Winter
  is the dish's season, which is why the subject was chosen for a December Monday. Nothing above was
  written as if the account visited.

### §3 — the stop. All three options re-measured this run

1. **Option 1 (owner original) — still absent, re-measured from the tree.** `assets/photos/` holds
   **56** files; a repo-wide sweep for `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns **0**, as on
   11-19 and every run since. By author: **55 `claude[bot]`, 1 `Steve`** — criterion **(r)**, the one
   human photo has no rights record. The last **human** commit of any kind is **2026-09-14**
   (`steverse-code`) — **98 days** ago. Re-measured across `content/`: **15 of 55** files are policy-v2
   and **all 15** are `asset_source: licensed_stock`, **all 15** `format: carousel`; `original` and
   `partner_licensed` have **still never been written once**.

2. **Option 2 (venue/creator written permission) — nothing to read on the operator side, and the new
   platform-toggle route is closed generally.**
   - **The operator has no channel of any kind.** No website, no Instagram, no press material: a
     standard search for 공식 홈페이지 / 인스타그램 returns only blogs, press and aggregators. This is
     12-07's criterion **(j)** at its purest — a 78-year-old family restaurant that publishes nothing,
     so option 2 "cannot fail better; it has nothing to act on." Note what that costs today: with no
     operator channel there is **no `partner_handle` to resolve**, so even a Collab-optional day could
     not have been converted into a Collab-candidate one.
   - **The platform licence toggle — the day's main finding, closed generally as criterion (y).** Full
     measurement in the preamble. In one line: YouTube's CC toggle is a real, readable **CC BY 3.0**
     grant, but across five operators it returned **twenty videos and zero operator channels**, and the
     three CC BY videos touching 안동장 are 5-to-8-year-old third-party vlogs.
   - **The official tourism body's listing** — the one channel that *does* publish venue photography
     here — carries **no rights statement at all** and serves the image only via JS. See the preamble;
     and per criterion **(o)** 서울관광재단 promotes rather than operates, so even a permissive posture
     could at best yield `licensed_stock`.
   - **The city's media hub**, the other public channel on this subject, badges **공공누리 제4유형**
     (출처표시 + 상업적 이용금지 + 변경금지), which bars commercial use *and* the duotone derivative —
     the same two clauses that killed 11-30.

3. **Option 3 (licensed stock) — available on licence, barred by format, and never closer.** §3 option 3
   is limited to a *non-venue-specific editorial Carousel*. Today is a **Reel** about a **named venue**,
   so stock is barred twice: by format and by the "do not use a mood photo as if it depicts the named
   place" rule. What is new is that the media this rule excludes today is **not** a mood photo — it is
   three own-work **4032 × 3024** Commons photographs **of this exact restaurant**, which fail only on
   share-alike. See the preamble. 12-03's in-repo receipt — `bar-cham-en.jpg` and `le-chamber-en.jpg`
   byte-identical (`f3fcbf5ce461f60e82063450a8b86a58`), one of them **published** — remains the standing
   argument against relaxing the mood-photo half of this rule for Reels; today is the clearest argument
   yet that the *venue-specific* half is a different question and should be decided separately.

### §4 — render chain re-measured this run, MP4 included

Verified rather than assumed, against an existing content file into a scratch directory (no post was
fabricated to test the renderer):

- `python3 -c "import PIL"` → **pillow 13.0.0**.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck` →
  **7 slides, exit 0, no warnings**, each measured **1080 × 1350**.
- **`ffmpeg` absent again** (`which ffmpeg` → nothing); `sudo apt-get install -y ffmpeg` succeeded in
  this run (**8.0.1-3ubuntu2**) and `python3 scripts/reel.py … /tmp/rendercheck` then produced
  `…_reel.mp4`, `ffprobe`-confirmed **1080 × 1920, 30 fps, 666 frames, 22.20 s, 7,171,526 bytes** —
  9:16, and inside CONTENT.md's 15–30 s window. Audio was synthesised because `assets/music/*.mp3` is
  gitignored (`! local: tracks.json 에 등록됐지만 파일이 없습니다`). So **the full Reel path works
  today**; the only missing input is a licensed photo.
- `.github/workflows/daily-content.yml:51` is still only `pip install --quiet pillow` with no ffmpeg
  step, and `--max-turns 60` at line 80 is **still unraised** (standing **ask 1**).
- **WebSearch and WebFetch both work** from this runner (standard and extended modes); one internal
  map-platform API call was refused by the environment's own policy and was **not** retried by another
  route — it was replaced by the official 서울관광재단 listing, which is a better source anyway.

### Standing human asks — unchanged, with ask 4 now the sharpest it has been

1. **Raise `--max-turns` in `daily-content.yml:80`** (an agent cannot push to `.github/workflows/`).
   Four consecutive Carousel days have been lost silently; this is the only ask whose receipt worsens
   weekly, and it costs the two days a week that can still ship.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds; last successful publish
   **2026-10-07**. Until this is done even a perfect Reel is `held` on arrival.
3. **Drop original stills into `assets/photos/` *plus* the three §4 rights fields**
   (`asset_source: original`, `rights_confirmed: true`, `rights_note`). Stills, not footage —
   `reel.py` has no video input path (12-07). Without the rights fields the drop unblocks nothing,
   which 12-13's criterion (r) measured on the one photo a human has in fact contributed.
4. **Decide §3 option 2 by correspondence, or decide to relax §3's prose — and today shows exactly
   which sentence.** (v), (w), (x) and now **(y)** agree from four directions that no amount of venue,
   channel or platform selection produces an operator grant. Meanwhile the preamble records
   own-work, 4032 × 3024, licence-clean Commons photographs **of a §2-verified operating restaurant**
   whose only defects are share-alike and the format×source rule. If a **CC BY** equivalent were found
   tomorrow it would clear every criterion (a)–(y) and still be barred by one sentence of prose.
   Note 12-07's corollary: `validate_rights()` does not enforce the format×source rule at all, so
   relaxing the prose needs no code change — and conversely, **the gate that has produced 69 skips
   lives only in prose and should be mirrored in code** before drift does it accidentally.
5. **A `data.go.kr` service key** (12-01) would retire the per-run Commons hunt for Wed/Sat Carousels.

### Publishing state

Unchanged and not touched by this run. `IG_ACCESS_TOKEN` is **untested since 2026-12-05 (16 days)**.
Last successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`), **75 days** ago, and
the standing fault on every held item since is OAuthException **code 190**, which only a human
re-authorisation can clear. Next scheduled Carousel day, and therefore the next possible token test, is
**Wed 2026-12-23**.

---

## 2026-12-20 (Sun), reel / cafe — SKIPPED

Sixty-eighth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item"). §2 passed and the §4 chain was verified **end to end
including the MP4** this run, so the stop is purely §3. Two new criteria — **(w)** on
press-distribution intermediaries and **(x)** on brand-identity pages — plus the generalisation of
**(u)** to the private route; all three are in the preamble.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Sun 2026-12-20 11:43 KST**, `+%u` → **7** → §1 row 7: **reel / cafe /
  Collab optional**. The task prompt independently specified `reel`; the two agree. (Runner clock is
  UTC: 2026-12-20 02:43.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-20`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** in `queue.json` or any repo note; `grep -rn ramp` outside this ledger still hits
  only the prose of PIPELINE.md §1 and CONTENT.md.
- Sunday's Collab is **optional**, so 12-08's criterion **(l)** did not bind: `collab_required: false`
  was available. Noted anyway because it is unusual — today's subject **does** have an Instagram
  account (`instagram.com/taegeukdang/`, linked from its own site), so for once a `partner_handle`
  existed. The §3 stop is upstream of that.

### Sat 2026-12-19 vanished too — the silent-Carousel streak is now four

The `git log` tip on arrival was **a857540**, the 12-18 skip, so **2026-12-19 (Sat, §1 row 6,
carousel/local) produced nothing at all** — no commit, no queue entry, no content file, no ledger line.
With 12-09, 12-12 and 12-16 that is **four consecutive Carousel losses**, i.e. every day that can
currently ship has failed since 12-05 while every Reel day has run and skipped. Not diagnosable from
inside the repo. See the preamble block and **ask 1**.

### §2 — subject researched and verified; research was not the blocker

**태극당 / Taegeukdang (장충본점, main branch)** — new for this pillar. Prior cafe/dessert subjects are
Anthracite (×2), Terarosa (×2), Momos Coffee, Onion Anguk, Hakrim Dabang, Suyeonsanbang, Sungsimdang,
Mido Dabang, Gong Gan, Hanyakbang and Le Dorer (×2), plus the researched-then-skipped NUDAKE (12-06)
and Momos again (12-13). No dedup conflict; the only prior bakery subject is Sungsimdang. As-of date
**2026-12-20**.

**Verified, two independent sources agreeing on the identifying facts:**

- **The operator's own site** (`taegeukdang.com`, `/p/location_store.php`): **태극당 장충본점**, address
  **서울특별시 중구 동호로 24길 7**, hours **08:00–21:00**, *"별도 주차장이 없으므로, 인근 공영·사설
  주차장을 이용해 주세요"*, and the page's own framing — *"태극당 80년 역사와 문화를 느낄 수 있는 장충동
  본점"* — consistent with a 1946 founding. The same page lists **six** further branches with their own
  hours: 서울역점 (용산구 청파로 378 3층 215호, 07:00–21:00), 서울역광장점 (중구 한강대로 405 1층,
  07:00–21:00), 신세계강남점 (서초구 신반포로 176 B1 스위트파크, 월–목 10:30–20:00 / 금–토 10:30–20:30),
  인사동점 (종로구 인사동길 30-1 2–3층, 11:00–21:00), 청량리역점 (동대문구 왕산로 214 청량리
  커넥트플레이스 3층, 09:00–22:00), 롯데월드몰점 (송파구 올림픽로 300 B1, 10:30–22:00). **No closure
  notice anywhere.** The site is **actively maintained**: the product catalogue images are named
  `renewal_20260629_*.png`, and `/p/collaboration.php` carries **2026** entries (GS25 ice cream, 동해
  스카이레이스, 한국문화예술위원회's 2026 베니스비엔날레 한국관 opening).
- **A Korea Tourism Organization-sourced listing** carrying KTO's venue record with an explicit
  information-as-of date of **2026-08-29**: address **서울 중구 동호로24길 7 (장충동2가)**, postcode
  **04617**, phone **02-2279-3152**, **08:00–21:00**, **연중무휴**. Address and hours match the
  operator's own page exactly.
- Background, from **서울특별시's own media hub** (`mediahub.seoul.go.kr/archives/848673`,
  `/archives/1289300`): oldest bakery in Seoul, founded **1946** by 신창근, the **모나카 아이스크림**
  launched **1947** as the signature item, bread and ice cream still produced at the Jangchung-dong
  main branch and distributed to the directly-operated branches, and designated **백년가게** (중기부) —
  the city calls it the programme's "1호점". Seoul also lists it as an **오래가게**.

**Per §2, what would *not* have gone into copy:**

- **The year it moved to Jangchung-dong.** 서울시's media hub says **1974**; English reference sources
  say **1973**. Copy would have said "moved to Jangchung-dong in the mid-1970s".
- **Any superlative.** "Seoul's oldest bakery" is a 서울시 claim and is defensible *as a city claim*,
  but the nationally-oldest title belongs to 이성당 (Gunsan) and at least one English column qualifies
  the Seoul claim further. CONTENT.md rule 6 bars unsupported superlatives, so copy would have said
  "trading since 1946, and the oldest bakery still operating in Seoul by the city's own account".
- **Prices.** Not published by the operator or by any official listing; no figure would have been used.
- **Phone number.** Carried by the KTO-sourced listing, but **not** by the operator's own site, which
  publishes only `hello@taegeukdang.com`. It would have been attributed, not stated as first-party.
- **Verified and usable:** official name, main-branch address, 08:00–21:00, no on-site parking, the
  six branches and their hours, the 1946 founding, 모나카 아이스크림 as the signature item, 백년가게 and
  오래가게 designation, and the fact that production is still at the main branch.
- Useful English search phrase for travelers: **"Taegeukdang Jangchung-dong monaka ice cream Seoul"**.
  Nothing above was written as if the account visited.

### §3 — the stop. All three options re-measured this run

1. **Option 1 (owner original) — still absent, re-measured from the tree.** `assets/photos/` holds
   **56** files; a repo-wide sweep for `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns **0**, as on
   11-19 and every run since. By author: **55 `claude[bot]`, 1 `Steve`** — criterion **(r)**, the one
   human photo has no rights record. The last **human** commit of any kind is **2026-09-14**
   (`steverse-code`) — **97 days** ago. Re-measured across `content/`: **15 of 55** files are policy-v2
   and **all 15** are `asset_source: licensed_stock`, **all 15** `format: carousel`; `original` and
   `partner_licensed` have **still never been written once**.

2. **Option 2 (venue/creator written permission) — probed on two channels, and the intermediary is the
   new one.** Full measurement in the preamble under criteria **(w)** and **(x)**.
   - **The operator's own site** passes more criteria than almost any candidate here — it exists (j), it
     is not Instagram-only (m), `robots.txt` is **`User-agent: * / Allow: /`** so retrieval is permitted
     (i), the footer names **one** holder so (s) does not bind, and it even publishes a usage-rules page.
     It fails three ways regardless: the only rights statement anywhere on it is
     **"Copyright 2014 Taegeukdang. All right reserved."** (a reservation, and stale by twelve years);
     the **B.I 규정** page is a form spec, not a grant — criterion **(x)**; and both of its boards,
     **PRESS** (`bo_table=press`) and **태극당데일리** (`bo_table=daily`), render **completely empty**,
     which is a new low for 12-13's criterion (q) — not a press page pointing inward, a press page with
     nothing in it at all. Its own venue photography is **346 × 781** — criterion **(u)**, see preamble.
   - **A new (f) sub-case worth recording:** `taegeukdang.com` serves **HTTP 200 on port 80** but its
     **TLS certificate does not match the host** (`TLSv1.3 (IN), TLS alert, unrecognized name (368)`),
     so HTTPS fails outright. **WebFetch upgrades `http://` to `https://`, so it cannot read this site
     at all**; every measurement above was taken with `curl` over plain HTTP. Earlier (f) failures were
     WAFs (12-17), SPAs and credential walls (12-01); this is the first where the operator's channel is
     readable but **not by the agent's own primary fetch tool**. Any future run that concludes "no site"
     from a WebFetch failure should re-check with curl over HTTP before believing it.
   - **The press-distribution intermediary** — Korea Newswire — is the day's main finding and is closed
     generally, not per-venue: criterion **(w)**.

3. **Option 3 (licensed stock) — unavailable by format, not by licence.** §3 option 3 is limited to a
   *non-venue-specific editorial Carousel*. Today is a **Reel** about a **named venue**, so stock is
   barred twice: by format and by the "do not use a mood photo as if it depicts the named place" rule.
   12-03's in-repo receipt — `bar-cham-en.jpg` and `le-chamber-en.jpg` byte-identical
   (`f3fcbf5ce461f60e82063450a8b86a58`), one of them **published** — remains the standing argument
   against relaxing this for Reels.

### §4 — render chain re-measured this run, MP4 included

Verified rather than assumed, against an existing content file into a scratch directory (no post was
fabricated to test the renderer):

- `python3 -c "import PIL"` → **pillow 13.0.0**.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck` →
  **7 slides, exit 0, no warnings**, each measured **1080 × 1350**.
- **`ffmpeg` absent again** (`which ffmpeg` → nothing); `sudo apt-get install -y ffmpeg` succeeded in
  this run (**8.0.1-3ubuntu2**) and `python3 scripts/reel.py … /tmp/rendercheck` then produced
  `…_reel.mp4` at **1080 × 1920, 30 fps, 22.20 s, 7.18 MB** — `ffprobe`-confirmed 9:16. Audio was
  synthesised because `assets/music/*.mp3` is gitignored (`! local: tracks.json 에 등록됐지만 파일이
  없습니다`). So **the full Reel path works today**; the only missing input is a licensed photo.
- `.github/workflows/daily-content.yml:50` is still only `pip install --quiet pillow` with no ffmpeg
  step, and `--max-turns 60` at line 80 is **still unraised** (standing **ask 1**).

### Standing human asks, unchanged in content and reordered by the 12-19 loss

1. **Raise `--max-turns` in `daily-content.yml:80`** (an agent cannot push to `.github/workflows/`).
   Four consecutive Carousel days have now been lost silently; this is the only ask whose receipt
   worsens weekly, and it costs the two days a week that can still ship.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds; last successful publish
   **2026-10-07**. Until this is done even a perfect Reel is `held` on arrival.
3. **Drop original stills into `assets/photos/` *plus* the three §4 rights fields**
   (`asset_source: original`, `rights_confirmed: true`, `rights_note`). Stills, not footage —
   `reel.py` has no video input path (12-07). Without the rights fields the drop unblocks nothing,
   which 12-13's criterion (r) measured on the one photo a human has in fact contributed.
4. **Decide §3 option 2 by correspondence, or decide to relax §3's prose.** 12-18's criterion (v) and
   today's (w)/(x) agree from three directions that no amount of venue, channel or platform selection
   produces a grant. Note 12-07's corollary: `validate_rights()` does not enforce the format×source
   rule at all, so relaxing the prose needs no code change — and conversely, **the gate that has
   produced 68 skips lives only in prose and should be mirrored in code** before drift does it
   accidentally.
5. **A `data.go.kr` service key** (12-01) would retire the per-run Commons hunt for Wed/Sat Carousels.

### Publishing state

Unchanged and not touched by this run. `IG_ACCESS_TOKEN` is **untested since 2026-12-05 (15 days)**;
the 12-19 test implied by the schedule never happened because 12-19 was the fourth silent Carousel
miss. Last successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`), **74 days**
ago, and the standing fault on every held item since is OAuthException **code 190**, which only a human
re-authorisation can clear. Next scheduled Carousel day, and therefore the next possible token test, is
**Wed 2026-12-23**.

---
## 2026-12-18 (Fri), reel / restaurant — SKIPPED

Sixty-seventh consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item"). Unlike most entries here, **§2 passed cleanly and so did
every media criterion except the grant** — see criterion **(v)** in the preamble.

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Fri 2026-12-18 12:02 KST**, `+%u` → **5** → §1 row 5: **reel / restaurant /
  Collab candidate**. The task prompt independently specified `reel`; the two agree. (Runner clock is
  UTC: 2026-12-18 03:02.)
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-18`, and **0 pending** anywhere (**42 held, 13 published**) — unchanged since 12-05.
- **No ramp flag** in `queue.json` or any repo note; `grep -rn ramp` outside this ledger still hits
  only the prose of PIPELINE.md §1 and CONTENT.md.
- Friday's Collab is a **candidate**, not required, so 12-08's criterion **(l)** was resolved the way
  it permits: `collab_required: false` was available and no `partner_handle` had to be resolved first.
  The stop is purely §3.
- **12-17 did run** (tip on arrival was `5d0c739`, the 12-17 skip), so today is not following a silent
  miss. The last **three** silent misses remain 12-09, 12-12 and 12-16, all Carousel days.

### §2 — subject researched and verified; research was not the blocker

**삼원가든 / Samwon Garden (본점, main branch)** — new for this pillar. Prior restaurant subjects are
Onjium (×2), Mingles, Naeho Naengmyeon, Gugil Ttarogukbap, Gogung Jeonju, Geuyetnal Chodang, Samdae
Gwangyang, Gosari Express, Imun Seolnongtang, Sosuheon, Hankook Jib, Dongnae Halmae Pajeon, Giwakang,
Yong Fu Jeju, Balwoo Gongyang, Cheongildip, Yonggeumok and Le Dorer (×2), plus the researched-then-
skipped 우래옥 (12-07), 하동관 (12-14), 행복한집밥 (11-30), 동무밥상 (12-04), 삼청각 (11-30) and
신촌기사식당 (12-11). No dedup conflict. As-of date **2026-12-18**.

**Verified, two independent sources agreeing on the identifying facts:**

- **Official Gangnam district tourism listing** (official, `visitgangnam.net/en/places/samwon-garden`):
  name *Samwon Garden*, address **"835 Eonju-ro, Gangnam-gu, Seoul"**, phone **02-548-3030**, nearest
  stations **Apgujeong (Line 3)** and **Apgujeong Rodeo (Suin-Bundang Line)**, signature **marinated
  galbi**, opened **1976**, renovated and reopened **June 2022**, reservations recommended, **no
  closure notice of any kind**. The page carries **"Last updated: 2026.12.18"** — i.e. an official
  listing refreshed *today*, which is the strongest current-operation evidence this ledger has
  recorded for any subject.
- **The operator's own site** (`dinehill.co.kr/samwon-garden/overview/`): the same address
  **서울 강남구 언주로 835** and the same phone, plus first-party detail no third party carries —
  capacity (1F **158** seats with 7 private rooms, 2F **120** seats with 12 private rooms, 3F banquet
  hall to **~230**, room charge ₩30,000), parking (valet ₩4,000 / 2 hours free in-building), the
  reservation line's own hours (**10:00–20:00 Mon–Sun**), and a dated history: 삼원정 **1976**,
  삼원회관 **1979**, 압구정 본점 **1981**, incorporation **1987**, 대치동 branch **1994**,
  삼호물산 acquired **2002**, ㈜다인힐 founded **2007**, main-branch renewal **2022**. Corporate
  footer: 서울특별시 강남구 언주로 165길 7-20, 대표이사 **박영식**, `info@dinehill.co.kr`.

**Per §2, what would *not* have gone into copy:**

- **Hours.** They conflict three ways: the operator says weekday lunch **11:30–14:30** (LO 14:00) and
  dinner **17:30–21:30** (LO 20:45), weekend/holiday lunch **11:00–14:30** and dinner **17:00–21:00**;
  the official Gangnam listing says **Mon–Sat 11:30–22:00 / Sun and holidays 11:30–21:00 with a
  15:00–17:00 break** — and its own FAQ block disagrees with its hours line; aggregators give a fourth
  version. The honest copy is "two services, lunch and dinner, with an afternoon break — check before
  you go".
- **Prices.** No official or first-party source gives one. The only figure found is ₩70,000/100g 생갈비
  on an undated blog.
- **The Michelin claim.** The operator's page states *"삼원가든(SAMWON GARDEN)은 미쉐린 가이드 서울
  2026이 선정/추천한 레스토랑입니다"*, but `guide.michelin.com` returns **HTTP 202 with a zero-byte
  body** to curl with a browser UA and an **empty document** to WebFetch on all of `/kr/ko/`, `/kr/en/`
  and `/ie/en/`, so the claim is **operator self-report only** and was not independently confirmed.
  (Recorded for the next run: Michelin was readable on 12-14 and is not readable today.)
- **The founding year is ambiguous in the operator's own two languages.** The Korean history page
  dates 삼원정 to 1976 and the 압구정 삼원가든 main branch to **1981**; the English global page says
  *"Established in 1976"* and dates Dinehill to **2004**, while the Korean page dates it to **2007**.
  Copy would have said "trading in Apgujeong since 1981, from a 1976 predecessor".
- **Verified and usable:** address, phone, stations, the 2022 renewal, marinated galbi as the
  signature, the banquet-hall capacity, and the overseas expansion the operator states itself
  (Jakarta 2013, Hanoi 2023, New York **2027 TBA**).
- Useful English search phrase for travelers: **"Samwon Garden Apgujeong galbi Seoul"**. Nothing above
  was written as if the account visited.

One by-product worth keeping for a future **Carousel**: the operator's `/notice` board is ~40
statutory **수입 쇠고기 이력번호 표시** postings, one per branch per period. Korea's beef traceability
disclosure regime is exactly the kind of verifiable, non-venue-specific editorial subject §3 option 3
permits on a Wed/Sat Carousel, and the raw material is first-party and dated.

### §3 — the stop. All three options re-measured this run

1. **Option 1 (owner original) — still absent, re-measured from the tree, not inherited.**
   `assets/photos/` holds **56** files; the newest is `2026-12-05-korea-street-food-carts-en.jpg`,
   added by `claude[bot]`. A repo-wide sweep for `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns
   **0**, as on 11-19 and every run since. The last **human** commit of any kind is **2026-09-14**
   (`steverse-code`, `42a72aa`) — **95 days** ago — and it added no image. Re-measured across
   `content/`: **15 of 55** files are policy-v2 and **all 15** are `asset_source: licensed_stock`,
   **all 15** `format: carousel`; `original` and `partner_licensed` have **still never been written
   once**. 12-13's criterion **(r)** stands, and its reworded **ask 3** — stills **plus** the three §4
   rights fields — is still unperformed.

2. **Option 2 (venue/creator written permission) — the whole of today's work, and the finding is that
   this route cannot be fixed by choosing a better venue.** Full measurement is in the preamble under
   criterion **(v)**. In short: Dinehill publishes its own professional photography of Samwon Garden at
   **2048 × 1365** and **1920 × 1158**, reachable at HTTP **200** from the origin with no credentials
   and permitted by `robots.txt`; the footer names **one** rights holder, so 12-14's criterion (s) does
   not bind; and the 19-page sitemap contains **no terms page, no 저작권 page, no press kit and no
   보도자료 board**, so the only rights statement anywhere on the site is
   **"Copyright © DINEHILL. All rights reserved."** That is a reservation. Using those files would be
   scraping an operator's site, which is the same wrong §3 forbids for social photos, one host over.

3. **Option 3 (licensed stock) — unavailable by format, not by licence.** §3 option 3 is limited to a
   *non-venue-specific editorial Carousel*. Today is a **Reel** about a **named venue**, so stock is
   barred twice: by format and by the "do not use a mood photo as if it depicts the named place" rule.
   12-03's in-repo receipt — `bar-cham-en.jpg` and `le-chamber-en.jpg` are byte-identical
   (`f3fcbf5ce461f60e82063450a8b86a58`) and one of them is **published** — remains the standing
   argument against relaxing this for Reels.

### §4 — render chain re-measured this run

Verified rather than assumed, against an existing content file into a scratch directory (no post was
fabricated to test the renderer):

- `python3 -c "import PIL"` → **pillow 13.0.0**.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendercheck` →
  **7 slides, exit 0, no warnings**, each measured **1080 × 1350**. The Carousel render path is sound.
- **`ffmpeg` is ABSENT from the runner** (`which ffmpeg` → nothing), so `scripts/reel.py` could not
  have produced the 1080 × 1920 MP4 without an install first. This is unchanged since 11-15:
  `.github/workflows/daily-content.yml:50` is still only `pillow 설치` / `pip install --quiet pillow`,
  with no ffmpeg step. 11-30 verified that `apt-get install -y ffmpeg` succeeds at runtime and that
  `reel.py` then yields a valid 1080 × 1920 / 30 fps / 22.2 s file, so this is a per-run setup cost,
  not a blocker — but it is still a committed one-liner away.
- `--max-turns 60` at `daily-content.yml:80` is **still unraised** (standing **ask 1**).

### Publishing state

Unchanged and not touched by this run. `IG_ACCESS_TOKEN` is **untested since 2026-12-05 (13 days)** —
the 12-16 test that the 12-13 entry nominated never happened, because 12-16 was the third silent
Carousel miss. The last successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`),
**72 days** ago, and the standing fault on every held item since is OAuthException **code 190** ("the
session has been invalidated because the user changed their password"), which only a human
re-authorisation can clear. Next scheduled Carousel day, and therefore the next possible token test, is
**Sat 2026-12-19**.

---
## 2026-12-17 (Thu), reel / bar — SKIPPED

Sixty-sixth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item").

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Thu 2026-12-17 12:48 KST**, `+%u` → **4** → §1 row 4: **reel / bar /
  Collab optional**.
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** dated
  `2026-12-17`, and **0 pending** anywhere (**42 held, 13 published**).
- **No ramp flag** in `queue.json` or any repo note — `grep -rn ramp` outside this ledger still
  hits only the prose of PIPELINE.md §1 and CONTENT.md.
- Thursday's Collab is *optional*, so `collab_required: false` was available and 12-08's criterion
  **(l)** did not bind. The stop is purely §3.

### §2 — subject researched; verified on identity and founding, **not** on current operation

**전통주갤러리 두타몰점 / The Sool Gallery, Doota Mall** — new for this pillar. Prior bar subjects are
Zest, Ahn Makgeolli, Bar Cham, MMS, Charles H., Alice Cheongdam, Soko Hannam, Le Chamber, Gong Gan
and 전통주갤러리 1호점 (11-26), so there is no dedup conflict. As-of date **2026-12-17**.

**Verified from the operator's own release (MAFRA board `792`, article `578421`, 보도자료 7.10. 조간):**

- Operated by **농림축산식품부 + 한국농수산식품유통공사 (aT)** — the same public operator that makes
  this an option-2 candidate under criterion **(o)** at all.
- **2호점**, **B2 of Doota Mall, Dongdaemun, Seoul**, opposite the DDP; **1호점** remains on the 1st
  floor of 한식문화공간 이음, **18 Bukchon-ro, Jongno-gu**.
- Opening ceremony **2026-07-10, 14:00** — stated in the release text and printed on the release's
  own opening poster (*"두타몰점 정식 오픈 / 2026. 7. 10.(금) 14시"*).
- Programme: free tasting of traditional liquors, a **traditional-liquor cocktail** programme aimed
  at younger drinkers, and pop-ups rotating breweries from around the country. The ministry puts
  Doota Mall at ~**14,000 visitors a day** with a high share of foreign visitors.
- Corroborated independently by Newsis (2026-07-09) and The Korea Times (2026-07-09).

**Not verified, and this matters for a future run:** §2 requires **current** operation from an
official listing, booking service or recent source, and that could **not** be established today. The
newest first-party evidence is the **July 2026** opening; the operator's own portal `thesool.com` is
unreachable from this runner (see the preamble). **Hours, prices and the reservation route are
likewise unconfirmed and must not appear in copy.** So even had the media cleared, §0's
operation test would have needed one more source. Useful English search phrase for travellers:
*"Sool Gallery Doota Mall Dongdaemun traditional Korean liquor tasting"*.

### §3 — the stop. All three options closed, each measured this run

1. **Original from the account owner — nothing new has arrived.** The newest file in
   `assets/photos/` is still `2026-12-05-korea-street-food-carts-en.jpg` (`aab52d5`, `claude[bot]`);
   the directory holds **56** photos, **55** by `claude[bot]` and **1** by a human (12-13's
   criterion **(r)** file, still carrying no rights record). Repo-wide sweep for
   `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns **0** again — still no video or audio file
   of any kind in this repo. 12-13's reworded **ask 3** — stills **plus** the three §4 rights
   fields — is still unperformed.

2. **Venue/creator written permission — the best-licensed candidate this ledger has seen since
   11-26, and it fails twice over.** The public body **operates** the venue, so criterion (o) is
   satisfied and this is a genuine option-2 shape, not a third-party one. The release even fixes
   11-26's work-scope failure: its photographs are of the **current** premises, not a building the
   gallery has left. It still fails, on two counts measured from the files themselves and written
   up as criteria **(t)** and **(u)** in the preamble:

   - **Authorship inside the badge cannot be established.** The Type 1 badge carries no scope line
     and no third-party exclusion, yet the same badged document embeds a commercial brand's
     2000 × 2000 studio bottle shot and a designed opening poster. The badge therefore demonstrably
     over-claims **within this very document**, and nothing on the page attributes the interior
     photograph specifically. Under §0 that is "rights cannot be verified" — `rights_confirmed:
     true` would be an assertion this run cannot support.
   - **Resolution.** The usable venue frame is **640 × 480** in the HWPX original, against a
     1080 × 1350 slide and a 1080 × 1920 Reel.

   Either one alone closes the day; together they close the route.

3. **Licensed stock — forbidden here by format.** §3 option 3 permits stock only on a
   *non-venue-specific editorial Carousel*; today is row 4, a **Reel**, so option 3 is closed by
   format before any licence is read. Per 12-06's (h) and 12-08's (k) no Commons or free-licence
   stock hunt was run: for Korean F&B the licensor is never the operator, so it cannot produce
   `partner_licensed` and could at best land on `licensed_stock` → Carousel-only. Census unchanged:
   of **55** files in `content/`, **15** are `policy_version: 2`, **all 15** are
   `("carousel", "licensed_stock")`, and **zero** have ever carried `original` or
   `partner_licensed`. The §3 gate has still never been cleared.

### §4 chain re-measured

Not required for a skip, but the prompt asks for it: Pillow **13.0.0**, and
`python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/rendertest`
renders **7/7 slides clean**, every one **1080 × 1350**, 175–285 KB, exit 0, into a temp directory
outside the repo (nothing committed). Per the 2026-09-14 warning that renders must be *looked at*
and not merely exit-code checked, slide 01 was opened and inspected: photo-backed cover, English
copy, headline and subline inside their boxes, no overflow and no collision. `reel.py` on the same
spec still dies at **`FileNotFoundError: … 'ffmpeg'`** — ffmpeg is absent from the runner **93 days**
after the 09-15 fix was written down (grant `workflows: write`, or hand-commit an ffmpeg step into
`daily-content.yml`; an agent cannot push to `.github/workflows/`). Per 12-08 the full chain
completes the moment ffmpeg is installed.

### Publishing state

The last queued item of any kind is still **2026-12-05** (`aab52d5`), so `IG_ACCESS_TOKEN` has been
**untested for 12 days** and the last successful publish is **2026-10-07** — **71 days**. Tue
**12-15** and Wed **12-16** both vanished without a commit, a queue entry or a ledger line, making
**three consecutive Carousel days** lost silently (12-09, 12-12, 12-16) and cancelling the token
test the 12-13 entry had scheduled for 12-16. The next Carousel day, and the next possible token
test, is **Sat 2026-12-19**.

## 2026-12-14 (Mon), reel / restaurant — SKIPPED

Sixty-fifth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item").

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Mon 2026-12-14 20:25 KST**, `+%u` → **1** → §1 row 1: **reel /
  restaurant / Collab optional**.
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** for
  `2026-12-14`, and **0 pending** anywhere (**42 held, 13 published**).
- **No ramp flag** in `queue.json` or any repo note — `grep -ril ramp` outside this ledger still
  hits only the prose of PIPELINE.md §1 and CONTENT.md.
- Monday's Collab is *optional*, so `collab_required: false` was available and 12-08's criterion
  **(l)** did not bind. The stop is purely §3.

### §2 — the subject verified cleanly; research was not the blocker

**하동관 / Hadongkwan**, Myeongdong — a 1939 gomtang house, third generation, with real English
search demand (*"Hadongkwan gomtang Myeongdong"*).

- Michelin Guide listing: **12 Myeongdong 9-gil, Jung-gu, Seoul 04538**, +82 2-776-5656,
  **07:00–16:00 Mon–Sat, closed Sunday**, ₩ band, established **1939**, books managed by the
  restaurant itself, and **not** marked temporarily or permanently closed. (No distinction label
  is shown on the page, so none would have been claimed in copy.)
- The operator's own site, `hadongkwan.com`, carries the same Myeongdong address, a business
  registration number and branch phone numbers — first-party corroboration of the address.
- Current trading: a **July 2026** article describes the restaurant as third-generation since 1939
  and tells readers to arrive before 16:00.
- Per §2, **no hour and no price would have gone into copy**: hours conflict across sources
  (Michelin 07:00–16:00 / closed Sun versus an undated blog's 07:30–19:30 with a 14:00–16:00 break
  and a Monday closure) and every price found is undated and inconsistent (₩18,000 in an old
  article, ₩15,000 소머리곰탕 on an undated blog). The address, the 1939 founding and the
  third-generation fact would have carried the post.

### §3 — the stop. All three options closed, each measured this run

1. **Original from the account owner — nothing new has arrived.** The newest file in
   `assets/photos/` is still `2026-12-05-korea-street-food-carts-en.jpg`, added by `claude[bot]`;
   the directory holds **56** photos, and the last **human** commit of any kind to this repo is
   **2026-09-14** — none of that day's commits added an image. Repo-wide sweep for
   `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns **0** again, as on 11-19 and every run
   since. 12-13's criterion **(r)** therefore stands unchanged, and its reworded **ask 3** —
   stills **plus** the three §4 rights fields — is still unperformed.

2. **Venue/creator written permission — today supplies the shape (j) assumed does not exist, and it
   fails anyway, for a different reason.** 12-07's criterion (j), measured on 우래옥, said that on
   the restaurant pillar the old family-run operator should be assumed to have **no publishing
   channel at all**. 하동관 is the counter-example: a 1939 institution with **its own website**
   carrying **its own venue photography** — nine photographs of the gomtang, the second-floor
   dining room, Seoul-style kkakdugi, the barley tea and the signboard, plus archival images of the
   old Susu-dong premises. The channel exists and it publishes exactly the right pictures. What it
   does not publish is a **grant**: no terms of use, no 이용약관, no 저작권 policy page, no press
   kit, no credit requirement, no licence of any kind. The only rights wording anywhere on the site
   is the footer — **"Copyright © Hadongkwan & webactually. All rights reserved."**

   Two findings come off that one line. First, the site's **언론보도** section is inbound clippings
   dated **2009–2010** (a brand-marketing magazine feature, an EBS cooking segment, a JoongAng Ilbo
   piece), and the newest post anywhere on the site is dated **2018** — so 12-13's criterion **(q)**
   ("establish which direction a 보도자료 page points") now holds on the **restaurant** pillar too,
   and on a site that is first-party but stale. Second, and new: the copyright line names **two**
   holders — the operator **and the web agency that built the site** (`webactually`). Hence
   criterion **(s)**: *where an operator's site credits copyright jointly with its web agency or
   photographer, an operator-side "yes" is not by itself a complete grant — a second rights holder
   sits between the venue and permission, and §3 option 2 requires written permission from both.*

   Taken with (j), the corrected reading of the private-operator route is that **channel presence
   was never the binding constraint**. The option-2 range now holds four measured points and not
   one of them is written permission: photos + **silence** (12-03, hotel), photos + **explicit
   prohibition** (12-06, cafe), a **press label with no photos** (12-13, cafe), and **first-party
   venue photos + all-rights-reserved + joint copyright** (today, restaurant).

3. **Licensed stock — forbidden here by format, and the one route where an operator grant would
   arrive pre-written has no Korean operator in it.** §3 option 3 permits stock only on a
   *non-venue-specific editorial Carousel*; today is row 1, a **Reel**, so option 3 is closed by
   format before any licence is read. One sweep was still worth running, because it inverts (h)/(k)
   and no entry had tested it: not *"is this stock file well licensed"* but **"does any Korean F&B
   operator publish its own photography on a platform whose licence is machine-readable and permits
   commercial use plus modification?"** — an operator-run Unsplash, Pexels or Flickr account, the
   one shape in which option 2's grant would need no correspondence at all. An extended search
   finds **no Korean restaurant, cafe or bar brand account on any of them**:
   `unsplash.com/s/photos/korean-restaurant` is individual photographers, and the Korean-venue
   results are travellers' and hobbyists' photographs. So the commercial free-licence platforms are
   third-party to Korean F&B venues in exactly the way Commons is — **(k) generalises from Commons
   to the free-licence stock platforms**, and Reel days should stop hunting there too.

### §4 chain re-measured, so the first compliant Reel is not also the renderer's first test

Not required for a skip, but cheap: python **3.12.16** + **Pillow 13.0.0**, and
`python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json /tmp/renderchk`
renders **7/7 slides clean** (175–285 KB each) into a temp directory outside the repo. `reel.py` on
the same spec still dies at **`FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'`** —
ffmpeg is absent from the runner **90 days** after the 09-15 fix was written down (grant
`workflows: write`, or hand-commit an ffmpeg step into `daily-content.yml`; an agent cannot push to
`.github/workflows/`). Per 12-08 the full chain completes the moment ffmpeg is installed.

### Publishing state

The last queued item of any kind is still **2026-12-05** (`aab52d5`), nine days ago, so
`IG_ACCESS_TOKEN` has now been **untested for 9 days** and the last successful publish is
**2026-10-07** — **68 days**. The next Carousel day, and the next possible token test, is
**Wed 2026-12-16**; the two Carousel days before it (12-09 and 12-12) both vanished without a
commit, a queue entry or a ledger line, so **ask 1 (`--max-turns`) keeps the priority 12-10 gave
it**.

## 2026-12-13 (Sun), reel / cafe — SKIPPED

Sixty-fourth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item").

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Sun 2026-12-13 19:40 KST**, `+%u` → **7** → §1 row 7: **reel /
  cafe / Collab optional**.
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** for
  `2026-12-13`, and **0 pending** anywhere (**42 held, 13 published**).
- **No ramp flag** in `queue.json` or any repo note — `grep -ril ramp` outside this ledger hits
  only the prose of PIPELINE.md §1 and CONTENT.md, as on every prior run.
- Sunday's Collab is *optional*, so `collab_required: false` was available and **12-08's criterion
  (l) did not bind** — `partner_handle` never became the first failure. The stop is purely §3.

### Sat 2026-12-12 vanished too — the silent-Carousel-loss failure is now a *streak*, not an incident

`git log` tip is still **6115f67**, the 12-11 skip. Sat **2026-12-12** was a §1 row-6 Carousel day
and it left **no commit, no queue entry, no content file and no line in this ledger** — the same
signature 12-10 recorded for Wed **2026-12-09**. So the last **two** Carousel days, which are the
only days this pipeline can currently ship at all, were both lost without a diagnosis. Measured
consequences:

- The last queued item of any kind is **2026-12-05** (`aab52d5`), eight days ago; `content/` still
  holds **55** files and `queue.json` **55** entries.
- `IG_ACCESS_TOKEN` has therefore gone **untested since 12-05** — the 12-11 entry named Sat 12-12
  as the next test and that test never ran. Last successful publish is still **2026-10-07**,
  now **67 days** ago.
- 12-10's reordering is reinforced rather than merely repeated: **ask 1 (`--max-turns`) now has two
  consecutive receipts**, and no §3 unblock can be observed to work while the two shippable days a
  week are disappearing silently. A Reel unblock would still be worth having, but it would land in a
  pipeline whose *working* format is failing undiagnosed.

### §2 — a subject was available; the research is not the blocker

Sunday's cafe/dessert pillar. **모모스커피 / Momos Coffee** (Busan) is a workable subject with real
English search demand — a specialty roaster whose barista won the **2019 World Barista
Championship**. Operator-sourced trading detail, from the company's own site footer:
**"49003 부산광역시 영도구 봉래나루로 160 (봉래동2가) 모모스커피, 1층"**, 051-512-7036, with CS hours
10:00–17:00 (lunch 12:00–13:00, closed weekends and holidays) — *customer-service* hours, explicitly
not store hours. The operator's own `/press` index carries items dated **2024 through 2026**, which
is first-party evidence of current trading. What could **not** be operator-confirmed is anything a
caption would actually need: `momos.co.kr/store` returns a navigation shell with no branch list, and
third-party aggregators disagree among themselves — 08:00–18:00 for the Geumjeong-gu main branch
(20 오시게로, 부곡동) versus 09:00–18:00 (last order 17:30) for Yeongdo, all undated. Per §2, **no
hour and no price would have gone into copy**; the Yeongdo address and the WBC fact would. Also
recorded for a future run: `https://momos.kr` **refuses the connection outright**
(`ECONNREFUSED 222.239.248.239:443`) — the live host is `momos.co.kr`.

### §3 — the stop. All three options closed, each measured this run

1. **Original from the account owner — and a correction to the 12-11 entry, which overstated this.**
   12-11 reported that `git log --diff-filter=A` attributes "**every one of the 56** files in
   `assets/photos/`" to `claude[bot]`. Re-measured today by author rather than by count: it is
   **55 bot and 1 human**. On **2026-08-25**, commit **392aefd**, *"content: English +
   photo-required pivot; first English test post"*, **Steve** <steve.seil.oh@gmail.com> added
   `assets/photos/cheongildip-en.jpg` (405,149 bytes) — in the very commit that wrote the
   photo-required policy into PIPELINE.md and CONTENT.md. So option 1 is **not** hypothetical: the
   owner has done exactly what standing ask 3 requests, once, **110 days ago**.

   It does not help, and the reason is the useful part. `content/2026-08-25-cheongildip-en.json` is
   policy-v1 and its top-level keys are exactly `slug, pillar, handle, publish_at, photo, slides,
   caption, hashtags` — **no `asset_source`, no `rights_confirmed`, no `rights_note`, no
   `policy_version`, no `format`** — and a regex sweep of the whole file finds **no photo credit,
   licence or source line anywhere**, in the slides or the caption. The post is
   nevertheless **`published`** (media_id 17966641104247745). Hence criterion **(r)**: *an in-repo
   photo with no rights record is unusable even though it is already in the repo and already
   published — a later run cannot assert `original` on a file whose provenance only a human knows.*
   The practical consequence is a **rewording of standing ask 3**: stills alone are not enough.
   An owner drop must arrive with the three §4 rights fields — who shot it, when, and that the
   account holds the rights — or the compliant run that finds it still has to stop. (It is also the
   wrong pillar: Cheongildip is a 빈대떡 shop, i.e. local food, not cafe/dessert.)

   Unchanged: repo-wide `find` for `*.mp4 *.mov *.webm *.m4v *.mp3 *.wav *.m4a` returns **0**, as on
   11-19, 12-10 and 12-11 — and per 12-07 `reel.py` could not consume footage even if it arrived.

2. **Venue/creator written permission — closed on this pillar, and today's probe adds the shape
   that *looks* like a grant channel and is pointing the other way.** 12-06 closed the clean
   private-operator case on this very pillar (NUDAKE: its own photography, its own site, and an
   explicit prohibition — Art. 22 ¶2 / Art. 20 ③ / Art. 20 ⑫). The shape left untried was the
   independent Korean operator that advertises a **보도자료** menu, i.e. the thing 12-03 tested on a
   hotel group. Tested today on Momos: `momos.co.kr/press` lists roughly **30 items dated 2024–2026
   with dates and view counts, and they are press the brand has *received*** — articles and
   interviews about its champions and its garden space — **not press material it offers**. There is
   **no press kit, no downloadable photograph, no credit requirement and no licence**; the only
   rights wording on the page is the footer, **"Copyright© 모모스커피. All rights reserved."**
   Hence criterion **(q)**: *a Korean operator's "보도자료" is usually inbound clippings, not an
   outbound press kit; establish which direction the page points before counting it as an option-2
   channel.* This completes the private-sector option-2 range as three points, none of them written
   permission: photos + **silence** (12-03, hotel), photos + **explicit prohibition** (12-06,
   cafe), and **no photos at all** behind a press label + all-rights-reserved (today, cafe).

3. **Licensed stock — forbidden here by format, and a second national archive is now closed at the
   root rather than file by file.** §3 option 3 permits stock only on a *non-venue-specific
   editorial Carousel*; Sunday is a Reel, so the hatch is shut on **format** regardless of framing.
   The probe worth recording is why the *other* half can never be reached. Every Commons finding in
   this ledger — (h), (k) — is an *empirical* sweep: the `Artist` field has never been an operator
   (0 of 90 Korean F&B files). Today's run asked the same question of **공유마당**, the Korea
   Copyright Commission's archive, which is a materially different institution: it is where this
   repo's 12-05 photo was licence-checked upstream, it holds **1,394,736** works, and unlike Commons
   it has a **기증** (rights-donation) tier alongside its CCL tier. It fails *structurally*, which
   Commons does not:

   - The **기증** tier cannot produce `partner_licensed` even in principle.
     `gongu.copyright.or.kr/gongu/main/contents.do?menuNo=200092` defines donation as
     *"자신이 창작한 저작물을 … 국가에 저작권을 기증하는 것"* — the donor must be the **creator** —
     and states the outcome outright: *"기증 저작(인접)물의 저작재산권은 **국가에 귀속**되며,
     일반국민들이 자유로이 이용할 수 있습니다."* So even in the hypothetical where a cafe operator
     donated its own photographs, the licensor on the resulting file is **the state**, not the venue.
     The apparatus *converts* an operator grant into a third-party grant by design.
   - The **CCL** tier keeps the photographer as licensor, which is 12-06's (h) again. Measured on
     the real search endpoint (`listWrtImage.do`, params `searchWrd`, `wrtTy=10006` 사진,
     `licenseCd`): `searchWrd=카페` returns **총 2,470건**, and of the first 24 the 저작자 are
     **23 individual natural persons** (유주영 ×8 CC BY, 채지형 ×4 CC BY, plus 기증 uploads from
     배성철, 전은혜, 김지영, 하나영, 하석진, 안선근 ×3, 전진우, 추연만 ×2) and **1 public agency**
     (한국저작권위원회). **Zero operators.** Worth noting separately that the titles are generic —
     "강원 인제 카페 소품촬영", "강 앞 카페", "따뜻한 카페" — so most of this pool names **no venue
     at all** and would fail CONTENT.md's "never presented as the actual venue" test on top of
     everything else.

   Hence criterion **(p)**: *a national rights-donation archive can never yield `partner_licensed`,
   because donation vests the economic rights in the state — the licensor is a third party by
   construction, whoever created the work.* This is strictly stronger than (h)/(k): Commons *could*
   in principle have had an operator-licensor and simply never has, whereas 공유마당's 기증 tier
   forbids the outcome. Combined with (o), the picture is now that **every** Korean public-sector
   media route — a body that designates a venue, and a body that merely *receives* a donated work —
   is third-party to the venue, so all of them land on `licensed_stock` → §3 option 3 →
   **Carousel-only**. Both tiers of 공유마당 stay perfectly good for Wed/Sat Carousel stock, which
   is what the 12-05 post used one for.

### §4 — render path re-verified end to end, so the gate is still the *only* obstacle

Run against `content/2026-12-05-korea-street-food-carts-en.json` into `/tmp` (nothing committed):

- `python3 scripts/cardnews.py` → **7 slides**, exit **0**, every one **1080 × 1350**, no overflow.
- `python3 scripts/reel.py` → `FileNotFoundError: [Errno 2] ... 'ffmpeg'` **before** install;
  `sudo apt-get install -y ffmpeg` then succeeds (**8.0.1-3ubuntu2**) and the same command yields
  `…_reel.mp4`, **1080 × 1920** (9:16), **h264 + aac**, **666 frames**, **22.20 s**, 7,164,861 bytes.
  Audio **synthesised** because `assets/music/*.mp3` is gitignored
  (`! local: tracks.json 에 등록됐지만 파일이 없습니다`).
- pillow **13.0.0** present; `ffmpeg` **absent at start**, as on every run since 09-14. The 09-15
  fix is **89 days** unapplied; an agent still cannot push to `.github/workflows/`.

So on the day a compliant Reel exists, §4 will produce it. §3 is the whole of the problem.

### Standing human asks, reordered by the 12-12 loss and reworded by (r)

1. **Raise `--max-turns`** on `daily-content.yml`. Two consecutive Carousel days — Wed **12-09**
   and Sat **12-12** — are now gone with no commit, no queue entry and no ledger line. This is the
   only ask with a *worsening* receipt, and it costs the two days a week that can still ship.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds (10-10 → 12-05); last
   successful publish **2026-10-07**, now **67 days** ago, and **untested since 12-05** because
   12-12 never ran. Next Carousel day: **Wed 2026-12-16**.
3. **Unblock §3 for Reels** — reworded per criterion (r): drop original stills into
   `assets/photos/`, name them in `bg_image`, **and supply `asset_source: original`,
   `rights_confirmed: true` and a `rights_note` saying who shot it and when** (the 2026-08-25 drop
   shows that stills without those three fields leave a compliant run no better off); or restore a
   stock allowance for Reels in §3 prose (per 12-07 this needs **no** code change —
   `validate_rights()` already passes `reel` + `licensed_stock`); or move the venue-specific days to
   Carousel and keep Reels for editorial topics. An unattended run will not make this call.
4. **Close the gap 12-07 found**: add the format × source check to `scripts/publish.py`
   `validate_rights()` *and* mirror it as an authoring-time preflight.
5. **Commit the ffmpeg install step** (see §4 above).

### Verified working this run

- WebSearch **works** (3 queries, Korean and English).
- WebFetch **works** on `gongu.copyright.or.kr` (4 pages, including a live keyword search with
  constructed parameters) and on `momos.co.kr` (`/`, `/press`, `/store`). It returned an
  **에러안내** page for a guessed 공유마당 search path (`wrtCl/list.do?...searchWord=`) — the real
  endpoint is `listWrtImage.do` with `searchWrd` — and `https://momos.kr` **refused the connection**.
- `scripts/cardnews.py` and `scripts/reel.py` both render cleanly (§4 above).
- Repo re-measure: **55** files in `content/`, **15** policy-v2, **all 15** `licensed_stock` and
  **all 15** `format: carousel`; `asset_source: original` and `partner_licensed`: **0 ever**.
  `assets/photos/`: **56** files, **55** added by `claude[bot]` and **1** by a human (see §3.1).

---
## 2026-12-11 (Fri), reel / restaurant — SKIPPED

Sixty-third consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped at §3 under §0 ("If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item").

### §0 and §1 — gates clear, so the slot was genuinely available

- `TZ=Asia/Seoul date` → **Fri 2026-12-11 21:41 KST**, `+%u` → **5** → §1 row 5: **reel /
  restaurant / Collab candidate**.
- No same-day `pending` or `published` item: `queue.json` holds **55** entries, **0** for
  `2026-12-11`, and **0 pending** anywhere (42 `held`, 13 `published`).
- **No ramp flag** is set in `queue.json` or any repo note — the word "ramp" appears only in the
  prose of PIPELINE.md §1 and CONTENT.md, so §1's ramp imposed no constraint, as on every prior run.
- No silent miss to report since the 12-10 entry: `git log` shows **ed2c59f** (the 12-10 skip) as
  the tip and nothing after it. The next Carousel day — and the next possible `IG_ACCESS_TOKEN`
  test — is **Sat 2026-12-12**, tomorrow.
- Friday is a Collab *candidate*, not a required Collab, so `collab_required: false` was available
  and **12-08's criterion (l) did not bind today** — `partner_handle` never became the first
  failure. The stop is purely §3.

### §2 — a topic was available; the research is not the blocker

Today's probe channel doubles as a topic source, which is the part that makes the §3 result
annoying. **백년가게** is a 중소벤처기업부 / 소상공인시장진흥공단 designation for businesses trading
**30 years or more** without changing their main line, franchises excluded; **721 of the 1,139**
shops on a published list are restaurants. Within it, **신촌기사식당** (Gangseo-gu, Seoul) surfaced
as a workable Friday subject: **408 Banghwa-daero, Gangseo-gu, Seoul 07518**, 02-3664-4221,
**07:00–21:00 daily (last order 20:30), 연중무휴**, signature 불꽃백반 / 돼지불백 with
양념게장 — a 기사식당 (driver's canteen), designated the second 백년가게 in Gangseo-gu in **2021**.
Trading details trace to Korea Tourism Organization public data via `ktriptips.com` /
`koreatriptips.com`; the "since 1979" claim in `korea.kr`'s piece could **not** be corroborated
anywhere else and would not have gone into copy. This was not carried to full §2 standard (no
second independent operation check, no official listing opened) because the run stopped at §3 —
recording it so a future Reel-capable run has a verified starting point rather than a blank page.

### §3 — the stop. All three options closed, each measured this run

1. **Original from the account owner — still nothing, measured not assumed.**
   `git log --diff-filter=A --name-only -- assets/photos` attributes **every one of the 56** files
   in `assets/photos/` to **`claude[bot]`**; the newest is `2026-12-05-korea-street-food-carts-en.jpg`
   (aab52d5). **No human has added an asset since the 2026-09-14 policy rewrite.** Repo-wide,
   `find` for `*.mp4 *.mov *.webm *.m4v` returns **zero** — still no video or audio file of any
   kind, as on 11-19 and 12-10. Note 12-07's finding stands: `reel.py` could not use footage even
   if it were supplied, so the only version of option 1 that is implementable here is **stills**.
2. **Venue/creator written permission — closed for this pillar, and today closed its last open
   shape.** 12-07's criterion (j) says assume option 2 unavailable on the restaurant pillar unless
   the venue is a hotel, a chain, or a public body; those were tested 12-03 (Four Seasons —
   press room, seven photos, no grant), 11-30 (지자체 — 공공누리 제4유형, NC + no-derivatives) and
   11-26 / 11-29 (public *operators* — best licence in the ledger, killed by work-scope and
   resolution). The remaining shape was the public body that **certifies** rather than operates.
   Tested today on 백년가게 and closed — see criterion **(o)** in the preamble. In one line: the
   designating ministry's own board is "ALL RIGHTS RESERVED" with no badge, the programme portal
   now 302s into a logged-in platform with no imagery and no licence text at all, and the central
   press portal that republishes the releases licenses **text only** while stating it does not own
   the photographs.
3. **Licensed stock — legal and available, and forbidden here by format.** §3 option 3 permits
   stock only on a *non-venue-specific editorial Carousel*. Friday is a Reel, so the escape hatch
   is shut regardless of how the topic is framed — the constraint binds on **format**, not only on
   venue-specificity (09-15). Per 12-06's criterion (h) and 12-08's (k), every third-party channel
   — Commons included — can only ever reach `licensed_stock`, so this is where today's probe would
   have landed even if MSS had typed a Type 1 badge on a photograph.

### §4 — render path re-verified end to end, so the gate is still the *only* obstacle

Run against `content/2026-12-05-korea-street-food-carts-en.json` into `/tmp` (nothing committed):

- `python3 scripts/cardnews.py` → **7 slides**, all **1080 × 1350**, exit **0**, no overflow.
- `python3 scripts/reel.py` → `FileNotFoundError: [Errno 2] ... 'ffmpeg'` **before** install;
  `sudo apt-get install -y ffmpeg` then succeeds (**8.0.1-3ubuntu2**) and the same command yields
  **1080 × 1920 / h264 / 30 fps / 666 frames / 22.20 s**, 7.17 MB, AAC audio **synthesised**
  because `assets/music/*.mp3` is gitignored (`! local: tracks.json 에 등록됐지만 파일이 없습니다`).
- pillow **13.0.0** present; `ffmpeg` **absent at start**, as on every run since 09-14. The
  09-15 fix (grant `workflows: write`, or hand-commit an ffmpeg step into `daily-content.yml`) is
  **87 days** unapplied; an agent still cannot push to `.github/workflows/`.

So on the day a compliant Reel exists, §4 will produce it. §3 is the whole of the problem.

### Standing human asks, unchanged and in order

1. **Raise `--max-turns`** on `daily-content.yml`. It is killing the one format that can still
   ship — and 12-10 recorded Wed **12-09** vanishing with no commit, no queue entry and no ledger
   line at all.
2. **Re-authorise `IG_ACCESS_TOKEN`.** Nine consecutive code-190 holds (10-10, 10-17, 10-21,
   10-31, 11-04, 11-07, 11-11, 11-18, 12-05); last successful publish **2026-10-07**, now
   **65 days** ago. Even a perfect Reel would be `held` on arrival. Next test: **Sat 12-12**.
3. **Unblock §3 for Reels** — one of: drop original **stills** into `assets/photos/` and name them
   in `bg_image` (no code change needed, works same-day); or restore a stock allowance for Reels in
   §3 prose (per 12-07, **no code change is needed to permit this** — `validate_rights()` already
   passes `reel` + `licensed_stock`); or move the venue-specific days to Carousel and keep Reels
   for editorial topics. This is an editorial/policy decision and an unattended run will not make it.
4. **Close the gap 12-07 found**: add the format × source check to `scripts/publish.py`
   `validate_rights()` *and* mirror it as an authoring-time preflight, so §3's media clause is
   enforced in code rather than in prose re-read once a day.
5. **Commit the ffmpeg install step** (see §4 above).

### Verified working this run

- WebSearch **works** (5 queries, Korean and English).
- WebFetch **works** on `mss.go.kr`, `sbiz24.kr`, `korea.kr`, `copyright.or.kr`. It returned a
  **302** for `sbiz.or.kr/hdst/main/mainPage.do` (cross-host redirect, refetched by hand) and a
  **404** page for `mss.go.kr/site/smba/foot/foot04.do`.
- `scripts/cardnews.py` and `scripts/reel.py` both render cleanly (§4 above).
- Repo re-measure: **55** files in `content/`, **15** policy-v2, **all 15** `licensed_stock` and
  **all 15** `format: carousel`. `asset_source: original` and `partner_licensed`: **0 ever**.

---
## 2026-12-10 (Thu), reel / bar — SKIPPED

Sixty-second consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`.

### Slot and gates (§0–§1)

- `TZ=Asia/Seoul date` → **Thu 2026-12-10 20:56 KST**, `%u` = **4** → §1 row 4 →
  **reel / bar**, Collab **optional**. The task prompt independently specified `reel`;
  the two agree. (Runner clock is UTC: 2026-12-10 11:56.)
- `queue.json` holds **55** items — **42 held, 13 published**, none `pending` — and has
  **no entry for 2026-12-10**, so §0's same-day gate is clear.
- No ramp flag exists in `queue.json` or any repo note; `grep -rn ramp` outside this file
  still hits only `PIPELINE.md:29` and `CONTENT.md:20`, i.e. the rules themselves.

### NEW — the Wed 2026-12-09 Carousel day left *no trace at all*, so the seventh lost Carousel is now a silent one

Every previous Carousel loss was recorded. 12-09 was not. There is **no commit** dated
2026-12-09, **no `queue.json` entry**, **no `content/` file**, and **no entry in this
ledger** — the run either never started or died before it could write anything. This is
the day the 12-06 entry (line 850) had nominated as "the next item that could test"
`IG_ACCESS_TOKEN`, so the token is now **64 days** untested rather than 62: last
successful publish is still **2026-10-07** (`2026-10-07-seoul-cafe-churn-en`).

The consequence for the standing asks is a reordering, not a new ask. Wednesdays and
Saturdays are the only days that can currently ship, and one has now failed without
leaving a diagnosis. **Raising `--max-turns` is worth more than any §3 unblock**, because
§3 only costs Reel days — which are already lost on rights — whereas this costs the two
days a week that still work. A run that dies silently also cannot report that it died.

### NEW — on the bar pillar, option 2 fails for the *opposite* reason to the restaurant pillar: not "no channel", but "only the forbidden channel"

12-07's criterion (j) said to establish first whether the operator has any publishing
channel at all, and found 우래옥 had none. The bar pillar inverts this and lands in the
same place. **Zest** (B1, 55 Dosan-daero 55-gil, Gangnam-gu; +82 10 3177 8801) is
Korea's highest-ranked bar — **No. 2 on Asia's 50 Best Bars 2026**, per The Korea Times,
29 July 2026, and the Ketel One Sustainable Bar Award winner at The World's 50 Best Bars
2024 — and it has **no website**. Two searches return listings, magazine features and
airline guides; the single channel every one of them cites as the bar's own is
**Instagram, `@zest.seoul`**, which is the one source §3 names explicitly in order to
forbid it ("Do not scrape venue social photos").

So on the bar pillar option 2 has a document to read, and the document is unusable by
rule rather than by licence. Hence criterion **(m)**: *a venue whose only publishing
channel is Instagram is **not** an option-2 candidate — the richer its feed, the more
precisely §3 forbids it. Modern, internationally-ranked bars sit in this bucket for the
same structural reason that pre-1970 restaurants sit in (j)'s: neither keeps a press
function, and the ones that keep anything keep a social account.*

### NEW — the pillar's canonical rights-holder is The 50, and its assets are behind PR-agency accreditation: no readable licence exists

Every option-2 probe so far has asked an *operator*. The bar pillar has an obvious
third party worth asking instead, and it was tested this run: the awards body whose
photography of these exact Seoul bars is the canonical imagery, **The 50** (formerly
50 Best; `theworlds50best.com` now 301s to `the50.com`). Result:

- `mediacentre.theworlds50best.com` **301 → `mediacentre.the50.com`**, which returns
  HTTP **200** and an **empty JavaScript shell** to the runner — no licence, usage,
  copyright, login or accreditation text in the served HTML at all. A grep for
  `licen[cs]e|copyright|usage|register|accredited|login` over the response body matches
  **nothing**.
- The public press area exposes exactly **two** links — `/press/media-sign-up` and
  `/press/press-contacts`. The sign-up is a mailing-list form that warns contact details
  "may be shared with external PR agencies"; the contacts page lists **lead PR agencies
  and email addresses per category** (restaurants, bars, hotels, vineyards, Discovery)
  and points to the Media Centre "for the latest press releases, assets and brand
  resources". It carries **no licence, copyright or usage term whatsoever**.
- `the50.com/terms-and-conditions.html` is **404**; the bars homepage footer serves no
  copyright line.

So the asset tier exists, is gated, and publishes no terms — which makes it *weaker*
than 12-03's Four Seasons press room (downloadable photos, no grant) rather than
stronger: there, silence followed a readable page; here there is no page to read.
Obtaining permission means a human emailing a PR agency and getting a written grant
back. Hence criterion **(n)**: *going up the chain from the operator to the body that
commissioned the photography does not shorten the path — industry media centres are
accreditation-gated by construction, so they convert the §3 option-2 problem into the
same human-in-the-loop problem, one step further away from the venue.*

### §3 — all three options, re-tested this run

- **Option 1 (owner original) — absent, re-measured from the tree, not inherited.**
  A field sweep over all **55** `content/*.json` returns `asset_source` ∈ {`licensed_stock`}
  only: **15** files are policy-v2 and all 15 are `licensed_stock` + `format: carousel`;
  the other **40** predate the policy and carry no rights fields. `grep -l` for
  `original`/`partner_licensed` across `content/` returns **nothing** — the gate has still
  never been cleared once. A `find` over the whole tree returns **zero** `.mp4`, `.mov`,
  `.mp3`, `.m4a` or `.wav` files, unchanged since 11-19. `git status` is clean: no human
  dropped media before this run.
- **Option 2 (venue/creator written permission) — unreachable, on criteria (m) and (n)
  above.** Tested this run on the pillar's strongest candidate and on the pillar's
  canonical third-party rights-holder. Neither yields a readable grant.
- **Option 3 (licensed stock) — legal, available, and Carousel-only.** §3 limits it to
  "a non-venue-specific editorial Carousel" and CONTENT.md to "an occasional editorial
  Carousel". Today is a Reel, so the hatch is shut on **format**, independently of how
  the subject is framed. Note what this would have licensed before the 09-14 rewrite:
  the two bar Reels still in `content/` (`2026-08-29-bar-cham-en`,
  `2026-09-10-le-chamber-en`) both carry a stock cover with a disclaimer in the source
  slide ("not a photo of this bar", "a representative classic cocktail, not Le Chamber
  itself"). That is precisely the practice §3 now forbids, and it is why the format gate
  is not worth arguing around.

Stopped under §0: "If rights, venue existence, or current operation cannot be verified,
stop without adding a queue item."

### Verified working this run

- **WebSearch works** (standard mode, 3 queries). **WebFetch works** on
  `mediacentre.the50.com` and `the50.com/press/press-contacts`; it reports cross-host
  301s rather than following them, so both `theworlds50best.com` redirects had to be
  re-fetched by hand at the `the50.com` target.
- **The full §4 render chain was run directly this run, and it works.**
  `python3 scripts/cardnews.py content/2026-08-29-bar-cham-en.json /tmp/rendercheck` →
  **7 slides**, no errors, 144–320 KB each. `ffmpeg` was **absent** again
  (85→87 days after the fix was first written down); `sudo apt-get install -y ffmpeg`
  succeeded (**8.0.1-3ubuntu2**) and `scripts/reel.py` then produced
  **1080 × 1920, 22.20 s**, 6.9 MB, confirmed by `ffprobe`. Audio is synthesised at run
  time because `assets/music/bar.mp3` is registered in `tracks.json` but gitignored —
  `reel.py` warns and continues.
- So the render half of the pipeline is **sound on the bar pillar specifically**: the
  only thing missing on the day a compliant Reel exists is the photo.

### Standing human asks, reordered by what each one costs per week

1. **Raise `--max-turns`** (`daily-content.yml:80`, still 60). 12-09 is the seventh
   Carousel loss and the first with no diagnosis; this is now the only ask that costs
   shippable days.
2. **Re-authorise `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md). Nine code-190 holds, last
   successful publish 2026-10-07 — **64 days**. Nothing reaches Instagram until this is
   done, including anything a §3 unblock would produce.
3. **Decide §3 for Reels.** Drop original **photos** into `assets/photos/` (not footage —
   `reel.py` cannot ingest video, 12-07), or move the venue-specific days to Carousel, or
   restore a stock allowance in the prose. The code needs no change to permit the last of
   these; it is already permissive (12-07).
4. **Add the format × source check** to `validate_rights()` plus an authoring-time
   preflight, so the rule that has now produced sixty-two skips exists somewhere other
   than prose.
5. **Install ffmpeg in `daily-content.yml`** (needs `workflows: write`, or a human commit).

---
## 2026-12-08 (Tue), reel / local — SKIPPED

Sixty-first consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`.

### Slot and gates (§0–§1)

- `TZ=Asia/Seoul date` → **Tue 2026-12-08 17:55 KST**, `%u` = **2** → §1 row 2 →
  **reel / local food**, Collab **candidate**. The task prompt independently specified
  `reel`; the two agree. (Runner clock is UTC: 2026-12-08 08:55.)
- `queue.json` holds **55** items — **42 held, 13 published**, none `pending` — and has
  **no entry for 2026-12-08**, so §0's same-day gate is clear.
- No ramp flag exists in `queue.json` or any repo note, as on every run since 09-15.

### §2 passed — the stop is purely §3

Chuncheon's dakgalbi, the obvious Tuesday local-food subject, verified as of **2026-12-08**:

- **춘천명물닭갈비 / Chuncheon Myeongmul Dakgalbi**, 813 Yetgyeongchun-ro, Chuncheon-si,
  Gangwon State — **11:00–21:40, open year round** — from the **Korea Tourism Organization's**
  own English listing
  (`english.visitkorea.or.kr/svc/whereToGo/locIntrdn/rgnContentsView.do?vcontsId=190285`),
  which is an official listing in §2's sense.
- Context, from named publications rather than user-maintained listings: MAFRA and the Korean
  Food Promotion Institute named **Chuncheon one of four K-미식벨트 chicken-dish hubs** (with
  Suwon, Gumi and Jeju); KORAIL Tourism Development and the city launched **"2026 춘천
  K-치킨벨트"** travel products; the **2026 춘천막국수닭갈비축제** (Oct 2026) ran with **19
  participating businesses** (11 dakgalbi, 8 makguksu); Korea JoongAng Daily puts roughly
  **225 dakgalbi restaurants** in the city.
- English search phrase for travellers: **"Chuncheon dakgalbi"**.
- No price went near draft copy: every per-portion figure found sat on a user-maintained
  listing or a blog, never on the operator's own channel.

Nothing here was blocking. The run stopped at §3.

### §3 — all three options re-tested this run, not inherited

- **Option 1 (owner original) — absent, re-verified from git rather than from this ledger.**
  `git log -- assets/` shows exactly **three** non-bot commits, all by Steve on
  **2026-08-24/25**, every one of them predating the 2026-09-14 policy rewrite (8128750).
  No human has added anything since. `assets/photos/` holds **56** files, all pipeline-fetched;
  a `find` across the whole tree returns **zero** `.mp4`, `.mov`, `.mp3`, `.m4a`, `.wav` or
  `.webm` files, unchanged since 11-19.
- **Option 2 (venue/creator written permission) — unreachable on criterion (j).** Neither
  candidate has a publishing channel of any kind: 춘천명물닭갈비 has no site, no Instagram and
  no press page (two searches; only a phone number, 033-255-2069, on third-party listings), and
  원조숯불닭불고기집 (낙원길 28-4, trading since 1961) is the same. There is no document to read,
  so there is no licence to find. The one Commons-shaped escape was swept and closed this run —
  see criterion (k) above — and the Collab variant of the same question fails one field earlier,
  criterion (l).
- **Option 3 (licensed stock) — legal, available, and Carousel-only.** §3 limits it to "a
  non-venue-specific editorial Carousel". Today is a Reel, so the hatch is shut on **format**
  regardless of how the subject is framed; a dish-level angle does not help, for the reason
  first set out on 09-15.

Stopped under §0: "If rights, venue existence, or current operation cannot be verified, stop
without adding a queue item."

### Verified working this run

- WebSearch and WebFetch both work. `english.visitkorea.or.kr` and the `commons.wikimedia.org`
  API both return content to the runner.
- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json` renders
  **7 slides** with no errors, and slide 01 was **looked at**, not merely exit-code checked
  (09-16's lesson): clean English copy, no overflow, no box collision.
- `scripts/reel.py` produces a **1080 × 1920, 22.20 s** MP4 once ffmpeg is installed ad hoc —
  see the ffmpeg note above.
- `validate_rights()` (`scripts/publish.py:78`) re-read: it still never inspects `format`,
  confirming 12-07's finding. Unchanged, so no new measurement was spent on it.

### Standing human asks, unchanged

1. **Re-authorise `IG_ACCESS_TOKEN`.** Worth more than any §3 unblock; nothing publishes until
   it is done.
2. **Decide §3 for Reels.** Drop original **photos** into `assets/photos/` (not footage —
   `reel.py` cannot ingest video, 12-07), or move the venue-specific days to Carousel, or
   restore a stock allowance in the prose. The code needs no change to permit the last of
   these; it is already permissive (12-07).
3. **Add the format × source check** to `validate_rights()` plus an authoring-time preflight,
   so the rule that has now produced sixty-one skips exists somewhere other than prose.
4. **Install ffmpeg in `daily-content.yml`** (needs `workflows: write`, or a human commit).

---

## 2026-12-07 (Mon), reel / restaurant — SKIPPED

Sixtieth consecutive Reel-day skip. No content JSON, no rendered output committed, no
change to `queue.json`. Stopped at §3 under §0 ("If rights ... cannot be verified, stop
without adding a queue item"). §2 **passed**, so the stop is purely §3 — the same
isolation recorded on 2026-09-20 and 2026-12-06, now on the restaurant pillar.

### §0 / §1 checks

- `TZ=Asia/Seoul date` → **Mon 2026-12-07 14:00 KST**; `%u` = **1** → **reel /
  restaurant**, Collab *optional*. Agrees with the prompt's format. (Runner clock is
  UTC: 2026-12-07 05:00.)
- `queue.json` holds **55** items — **42 `held`, 13 `published`, 0 `pending`**. No
  `2026-12-07` string appears anywhere in it, and `content/` has no `2026-12-07-*`
  file. §0's same-day gate is clear.
- No ramp flag: `grep -rn -i ramp` over `*.json`/`*.yml`/`*.yaml` returns nothing; the
  only repo-wide hits are the rules themselves (`PIPELINE.md:29`, `CONTENT.md:20`).
- Working tree clean at start (`git status --porcelain --untracked-files=all` → 0 lines).
- Not caught up: §0 forbids catching up missed days, and the 42 `held` items stay held.

### §2 — passed, on the city tourism board's official listing

Candidate: **우래옥 / Woo Lae Oak**, Jung-gu, Seoul — Pyongyang naengmyeon and bulgogi,
open since 1946. A Monday restaurant pick with unusually strong English search demand
("Woo Lae Oak Seoul", "Pyongyang naengmyeon Seoul").

Verified from **Visit Seoul**, the official tourism portal of the **Seoul Tourism
Organization** (`korean.visitseoul.net/restaurants/우래옥-Wooraeok/KOP003207`, fetched
2026-12-07 KST) — §2's "official listing":

- **Address** — "04546 서울 중구 창경궁로 62-29 (우래옥)", i.e. 62-29 Changgyeonggung-ro,
  Jung-gu, Seoul 04546, Jugyo-dong. ~99 m from Euljiro 4-ga station exit 4.
- **Phone** — 02-2265-0151.
- **Hours** — "11:30 ~ 21:00 (20:20 라스트오더)".
- **Closed** — "월요일, 명절 휴무" — **Mondays** and Korean holidays.
- **Signature** — 평양냉면, 순면, 불고기. Price band given only as "1만원대".
- Not marked closed, temporarily closed or relocated.

**Price, verified separately and dated**, because §2 requires any price used in copy to
be verified: 우래옥 raised 평양냉면 from **₩16,000 to ₩18,000 in April 2026**, +12.5%
(Asia Economy, 2026-04-17; Maeil Business, 2026-05-18). Peers at the same date:
남포면옥 ₩16,000 (up from ₩15,000), 을밀대 ₩16,000, 필동면옥 / 을지면옥 / 평양면옥
₩15,000. For context the Korea Consumer Agency 참가격 Seoul average for one naengmyeon
was **₩12,615 in May 2026**, +4.8% year on year. Trade reporting attributes the rises to
한우 양지 for the broth, labour and rent.

Three notes for whichever run finally writes this post:

- **An address discrepancy exists and is resolved.** Listings split between 창경궁로
  **62-29** and **62-39**; Visit Seoul, the Seoul city media hub and the postcode (04546)
  all give **62-29**. Use 62-29.
- **Do not put a founding year in copy without re-checking.** The Michelin Guide says
  **1946**; the Korea Tourism Organization's English listing says **1949**. Two official
  channels, two years. The 1946 reading is the common one and matches the "originally
  서북관, renamed 우래옥 after the war" account, but §2 has not settled it.
- **Closed Mondays.** A Monday-published Reel about a Monday-closed restaurant needs the
  closure in the first card, not the caption's last line.

**Recency caveat, stated rather than glossed:** the Visit Seoul listing carries a 2026
copyright line and is not marked closed, and coverage is continuous through 2026 (April
price rise, July visit reports), but the newest *dated* evidence of trading found this run
is **July 2026**. A run that writes this should re-confirm on the day.

### §3 — the stop. Option 2 has nothing to read.

- **Option 1 — original, owner-supplied.** Unavailable. `assets/photos/` holds 55 JPEGs,
  every one pipeline-fetched stock; the repo contains **zero** video or audio files
  (re-measured today, still zero since the 2026-11-19 finding). No owner media has ever
  been committed.
- **Option 2 — venue/creator media with written permission.** **Unreachable: the operator
  publishes nothing.** 우래옥 has no official website, no official Instagram, no press or
  media page and no media contact. This is the third point on the range 12-03 and 12-06
  built — photos + silence, photos + prohibition, and now **no channel at all** — and it
  is the restaurant pillar's normal case. See criterion **(j)** in the preamble.
- **Option 3 — licensed stock.** Permitted only on a non-venue-specific editorial
  **Carousel**. Today is a Reel about a named venue, so it does not apply.
- **The Commons hunt was deliberately NOT run**, per the 2026-12-06 finding: Commons'
  permission apparatus is photographer-facing, so a Commons file can never be
  `partner_licensed`, only `licensed_stock` → option 3 → Carousel. Re-running it would
  have burned the run to re-derive a known impossibility. Commons remains fine for the
  Wed/Sat Carousels.

Re-confirmed in passing, both already in the ledger: `guide.michelin.com` returns an
**empty body** to WebFetch rather than an error (11-23), and a Korean public body's
consumer-facing site states its rights posture differently from its licence portals —
Visit Seoul's footer reads **"© 2026 Seoul Tourism Organization. All rights reserved"**
with no 공공누리 badge anywhere (12-01). Seoul Tourism Organization is a 지자체 body in any
case, and 11-30 retired that channel on 공공누리 제4유형.

### Two findings from inside the repo, both re-measurable in one command

Full detail is in the two 2026-12-07 blocks in the preamble; in short:

1. **`publish.py` does not enforce the §3 Reel media rule.** `validate_rights()` never
   reads `format`. A synthetic `reel` + `licensed_stock` spec **passes** it; only the
   Collab clause is actually enforced. The gate that has produced sixty skips is prose
   only.
2. **`reel.py` cannot consume supplied footage.** It reads `slides`, `slug`, `pillar` and
   nothing else, and builds every segment with `ffmpeg -loop 1 -i <slide>.jpg`. An
   owner-supplied MP4 would be silently unused; owner-supplied **stills** would work the
   same day.

### §4 — render path verified end to end again

Exercised this run so the report states it rather than inherits it:

- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json <out>`
  → **7** slides, **1080 × 1350**, RGB, exit 0.
- The cover was **looked at**, not just exit-code checked (the 2026-09-16 rule): English
  copy, no overflow, handle and 7-dot indicator correct, no collision.
- ffmpeg **absent** at start — so `daily-content.yml` still installs only pillow, and the
  2026-11-15 correction still stands on 2026-12-07. `sudo apt-get install -y ffmpeg`
  installed **8.0.1-3ubuntu2** with no interaction.
- `python3 scripts/reel.py` on the same spec → **1080 × 1920 / h264 / 30 fps / 666 frames
  / 22.20 s**, 7,170,053 bytes, AAC audio synthesized at run time (`local.mp3` is
  registered in `tracks.json` but gitignored, as documented). Exit 0.

Nothing on the render side blocks a Reel. §3 is still the sole obstacle.

### Publish-side state, unchanged

No new evidence this run — a Reel day queues nothing, so the credential cannot be tested.
It stands at **nine** consecutive code-190 holds (10-10, 10-17, 10-21, 10-31, 11-04,
11-07, 11-11, 11-18, 12-05), last tested **2026-12-05**, last successful publish
**2026-10-07** — **61 days** ago. The next item that could test it is the Wed **2026-12-09**
Carousel.

### Environment notes

- **WebSearch works** (standard and extended). **WebFetch works** (`korean.visitseoul.net`).
- `guide.michelin.com` still returns an empty body to WebFetch — not an error, an empty
  document, which is easy to misread as "page has no such field".

### Unblocking options, in the order a human should take them

1. **Re-authorise `IG_ACCESS_TOKEN`.** Nine straight code-190 holds, nothing published in
   61 days. Until this is done, nothing this pipeline authors can reach the account.
2. **Drop original *still photos* into `assets/photos/`** for the venues to be covered and
   name them in each spec's `bg_image`. This is the only route that makes `asset_source:
   original` possible and the only one that unblocks Reels outright. **Reworded today:
   stills, not footage** — `reel.py` has no video input path, so a dropped MP4 would be
   silently unused.
3. **Decide the §3 question editorially** — either restore a stock allowance for Reels
   (but see 12-03's in-repo receipt: the old allowance shipped one byte-identical photo as
   the cover of two different named bars) or move the venue-specific days to Carousel and
   keep Reels for editorial topics. **New today:** whichever way this goes, also make it
   true in code — `validate_rights()` currently permits `reel` + `licensed_stock`, so the
   status quo is unenforced and option 3's permissive branch needs no code change at all.
4. **Raise `--max-turns`** in `daily-content.yml` — four of five Carousel days were killed
   by the cap in November, and Carousel is the only format that can still ship.
5. **Add the ffmpeg install step** to `daily-content.yml` (a committed one-liner; an agent
   cannot push it — see the 2026-09-15 entry).

---
## 2026-12-06 (Sun), reel / cafe — SKIPPED

Fifty-ninth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. Stopped at §3 under §0 ("If rights ... cannot be verified,
stop without adding a queue item"). §2 **passed** this run, so the stop is purely §3 —
the same isolation the 2026-09-20 entry recorded, on a different venue.

### §0 / §1 checks

- `TZ=Asia/Seoul date` → **Sun 2026-12-06 13:49 KST**; `%u` = **7** → **reel / cafe**,
  Collab *optional*. Agrees with the prompt's format. (Runner clock is UTC:
  2026-12-06 04:49.)
- `queue.json` holds **55** items — **42 `held`, 13 `published`, 0 `pending`**. The only
  `2026-12-06` string anywhere in the queue is the `held_at` of *yesterday's* Carousel;
  no slug and no `publish_at` claims today, and `content/` has no `2026-12-06-*` file.
  §0's same-day gate is clear.
- No ramp flag: `grep -rn -i ramp` over `*.json`/`*.yml`/`*.yaml` returns nothing, and
  the only repo-wide hits are the rules themselves (`PIPELINE.md:29`, `CONTENT.md:20`).
- Working tree clean at start (`git status --porcelain --untracked-files=all` → 0 lines).

### The credential was finally re-tested — and it is still dead

Correction to the 12-04 entry, which named Sat **2026-12-05** as "the next possible
test". The test **happened**. 12-05 was a Carousel day, it ran, it queued
`2026-12-05-korea-street-food-carts-en`, and the publisher attempted it at
**2026-12-06T03:42:58 KST**. It was held with **code 190** — *"Error validating access
token: The session has been invalidated because the user changed their password or
Facebook has changed the session for security reasons."*

So after **17 days** without a test the answer is unchanged. That is the **ninth**
consecutive code-190 hold (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11, 11-18,
12-05), and the last successful publish is still **2026-10-07** — **59 days** ago.

Worth stating plainly, because it reorders the human fix list: re-authorising
`IG_ACCESS_TOKEN` is now worth more than any §3 unblock. Even a perfect Reel, cleared
on rights and rendered, would be `held` on arrival.

### §2 — passed, on the operator's own listing

Candidate: **NUDAKE**, the dessert house operated by IICOMBINED (the Gentle Monster
group) — a Sunday cafe/dessert pick with a strong English-search profile.

Verified from the **operator's own official store listing**
(`www.nudake.com/kr/en/store`, read 2026-12-06 KST), which is §2's "official listing"
in the strictest available sense — the operator publishing its own trading details:

- **NUDAKE TEAHOUSE** — "5F 433, Ttukseom-ro, Seongdong-gu, Seoul, Republic of Korea";
  Mon–Sun, Tea Lounge **12:00 — 21:00**, Gift Shop **11:00 — 21:00**; +82-70-5147-0772.
- **HAUS NOWHERE DOSAN** — "50, Apgujeong-ro 46-gil, Gangnam-gu, Seoul, Republic of
  Korea"; Mon–Sun, **11:00 — 21:00**; +82-70-4128-2122.

Neither is marked closed or temporarily closed. Two notes for whichever run finally
gets to write this post:

- **The venue's own name has moved and the English web has not noticed.** The
  Apgujeong site is listed by its operator as **HAUS NOWHERE DOSAN**. Every English
  listing surfaced by search — Hypebae (2021), Creatrip, Trip.com, Visit Gangnam —
  still calls it "Haus Dosan" / "House Dosan". Under §2 the operator's spelling wins.
- **No price could have gone into copy.** English guides give the signature PEAK cake
  at ₩23,000 (a 2024 guide) and ₩25,000 (elsewhere), undated and mutually
  inconsistent. §2 requires any price used in copy to be verified, so it would have
  been left out rather than guessed.

### §3 — finding 1: Commons can *never* produce `partner_licensed`, and now it is measured

This is the structural one, and it retires a whole channel rather than one file.

Every policy-v2 photo this repo has ever shipped came from Wikimedia Commons, and
every Reel-day run in this ledger has re-run some version of the Commons hunt. The
hunt cannot succeed, for a reason that has nothing to do with any individual file's
licence: **Commons' permission apparatus is photographer-facing.** A `{{PermissionTicket}}`
records that the *photographer* confirmed their own licence to VRT. It never records
that the *venue* authorised anything. §3 option 2 needs the opposite — a grant from
the operator — so the best a Commons file can ever be is `licensed_stock`, which
§3 option 3 confines to a non-venue-specific editorial **Carousel**.

Measured this run against the Commons search API (`list=search`, `srnamespace=6`,
paced ~1.5 s/request with a User-Agent; unpaced querying returns HTTP 429):

| category | direct files | with a VRT/OTRS permission ticket |
|---|---|---|
| `Cafés in South Korea` | 30 | **0** |
| `Restaurants in South Korea` | 43 | **2** |
| `Bakeries in South Korea` | 18 | **0** |
| `Coffeehouses in South Korea` | 0 | 0 |
| `Bars in South Korea` | 0 | 0 |
| `Tea houses in South Korea` | 0 | 0 |

The two hits were then opened, and both confirm the rule rather than break it — both
are **Flickr photographs by unaffiliated individuals**, uploaded by Commons user
`Caspian blue`:

- `File:Korea-Tongyeong-Lighthouse Hoe Restaurant-01.jpg` — `{{PermissionTicket|id=2009092210040338}}`,
  CC BY-SA 3.0, author "by Junho Jung at Flickr", source
  `flickr.com/photos/phploveme/3506613202`. The ticket is the photographer's.
- `File:Korea-Sokcho-Daepo Port-Hoe restaurants-01.jpg` — same shape.

Broadening past the categories changes nothing. `insource:"PermissionTicket" Seoul cafe`
returns **exactly one** file across all of Commons:
`File:Korean shaved ice-Green tea bingsu-09.jpg` — `{{PermissionTicket|id=2008082510026576}}`,
CC BY-SA 2.0, author "by ericdrakee at Flickr", dated **2007-02-19**, described as
"a Korean shaved ice dessert made with green tea **at a cafe in Insadong, Seoul**"
with the cafe left unnamed, at **1024 × 768** — below the ≥1600 px criterion on its
own, and unattributable to a venue in any case.

Hence criterion **(h)**: *audit the licensor's identity, not only the licence.* A
permission ticket, a VRT reference and a clean Commons API record are all evidence
about the **photographer**. None of them is evidence that the venue granted anything.

12-04's criterion (g) asked whether the licence on a Commons file is really what
Commons says. (h) asks the prior question — whether the person who granted it had any
relationship to the venue — and for Korean F&B venues the measured answer is that
essentially nobody does. **Practical consequence: stop running the Commons hunt on
Reel days.** It is not that it keeps failing; it is that it cannot succeed. Commons
remains perfectly good for what it has always supplied here — Wed/Sat Carousel stock.

### §3 — finding 2: the first channel whose terms bar the *fetch itself*

Option 2 was then tested against the venue's own channel. NUDAKE is its own operator
and publishes its own photography on its own site, so this is the cleanest possible
option-2 target: no intermediary, no agency, the rights holder speaking for itself.

It has **no press room at all** (unlike 12-03's Four Seasons) and no licence badge
(unlike 11-26/11-29's government pages). What it has is an explicit prohibition.
`www.nudake.com/kr/en/legal/terms-and-conditions`, read 2026-12-06 KST:

- **Art. 22 ¶1** — "회사가 작성한 저작물에 대한 저작권 기타 지적재산권은 회사에 귀속합니다."
- **Art. 22 ¶2** — users may not "복제, 송신, 출판, 배포, 방송 기타 방법에 의하여 **영리목적으로**
  이용하거나 제3자에게 이용하게" company IP without prior consent. An @-handle posting to
  grow its own audience is commercial use, on this ledger's settled reading.
- **Art. 20 ③** — "몰에 게시된 정보의 **변경**" is prohibited. `cardnews.py` cover-crops,
  applies a duotone wash and overlays English text; that is a 변경. Same clause family
  that killed 11-30's 공공누리 제4유형 and 12-04's korea.net no-manipulation term.
- **Art. 20 ⑫** — bots, crawlers and scrapers are barred from accessing the site.

That last one is new to this ledger, and it generalises. Every prior entry asked *may
we use this image?* This is the first channel where **retrieving** it is separately
prohibited. The file sits behind CloudFront and would return HTTP 200 to the runner —
12-01's criterion (f) ("retrievable at full resolution without credentials") is
*satisfied* — while the fetch is contractually forbidden.

Hence criterion **(i)**: *retrievability must be permitted, not merely possible.*
(f) is a capability test; (i) is a permission test; this is the first candidate where
they disagree, and (f) alone would have waved it through.

Across the three private-sector option-2 tests the ledger now holds a clean spectrum,
and neither end is "written permission":

| run | channel | what the operator published | verdict |
|---|---|---|---|
| 12-03 | Four Seasons press room | photos + **silence** on rights | a download button is an invitation, not a licence |
| 12-06 | NUDAKE brand site | photos + an **explicit prohibition** | bars use *and* bars the fetch |

For completeness: Commons holds **zero** files for `Nudake`, `누데이크`,
`Gentle Monster Haus Dosan` or `Haus Nowhere Dosan` (4 searches, 0 hits), so even the
Carousel-only stock route has nothing venue-specific for this one.

### §3 option 1 — re-measured, still nothing

- **No human commit exists in this repository's history.** Every commit is
  `claude[bot]` or `github-actions[bot]`.
- The newest asset additions are all pipeline-fetched Carousel stock — most recently
  `assets/photos/2026-12-05-korea-street-food-carts-en.jpg` (aab52d5, 12-05).
- `git ls-files | grep -iE '\.(mp4|mov|mp3|wav|m4a|webm)$'` → **zero** tracked video or
  audio files. The 2026-11-19 finding still holds on 2026-12-06.

### Repo census, re-measured this run

`content/` now holds **55** files. **15** are policy-v2, and the `asset_source` census
over those 15 is `{licensed_stock: 15}` — **zero** `original`, **zero**
`partner_licensed`, ever. All 15 are `format: carousel`.

That is up from 14 of 54 on 12-01, and the 15th (12-05's Carousel) is stock too. The
§3 Reel gate has now been open for 59 Reel days and has never once been cleared, by
any file, in either direction.

### §4 — render path verified end to end, again

Exercised this run so the report could state it rather than inherit it:

- `python3 scripts/cardnews.py content/2026-12-05-korea-street-food-carts-en.json <out>`
  → **7** slides, **1080 × 1350**, exit 0.
- The cover was **looked at**, not just exit-code checked — the 2026-09-16 rule. English
  copy, no overflow at minimum font size, no collision between the source list and the
  CTA box.
- ffmpeg was absent at start (so `daily-content.yml` still installs only pillow);
  `sudo apt-get update && sudo apt-get install -y ffmpeg` installed **8.0.1-3ubuntu2**
  with no interaction.
- `scripts/reel.py` on `2026-08-26-anthracite-en` → **1080 × 1920 / h264 / 30 fps /
  666 frames / 22.20 s**, 6,106,696 bytes, with synthesized audio (`cafe.mp3` is
  registered in `tracks.json` but gitignored, as documented).
- **Gotcha worth recording:** `reel.py` does not render slides. It expects them to
  already exist in the out directory and dies at the first ffmpeg input
  (`Error opening input file ... _01.jpg`) if they do not. Run `cardnews.py` first.

Nothing on the render side blocks a Reel. §3 is still the sole obstacle.

### Environment notes

- **WebSearch works**; **WebFetch works** (`nudake.com`, `/kr/en/store`,
  `/kr/en/legal/terms-and-conditions`).
- `nudake.com` 301s to `www.nudake.com` (CloudFront). The site is a JS SPA: the footer
  links are not in the served HTML, so `curl | grep href` for a terms page finds
  nothing and guessed paths 404. The legal paths *are* present in the raw JS payload —
  grep the bundle rather than the markup.
- The **Commons API returns HTTP 429** under rapid unpaced querying. Pace requests
  (~1.5 s) and send a User-Agent; an unpaced loop silently truncates a licence audit,
  which on this pipeline is a correctness problem, not a performance one.

### Unblocking options, in the order a human should take them

1. **Re-authorise `IG_ACCESS_TOKEN`.** Nine straight code-190 holds, nothing published
   in 59 days. Until this is done, nothing this pipeline authors can reach the account.
2. **Drop original photos into `assets/photos/`** for the venues to be covered — the
   only route that makes `asset_source: original` possible and the only one that
   unblocks Reels outright.
3. **Decide the §3 question editorially**: either restore a stock allowance for Reels
   (but see 12-03's in-repo receipt — the old allowance shipped one byte-identical
   photo as the cover for two different named bars), or move the venue-specific days to
   Carousel and keep Reels for editorial topics.
4. **Raise `--max-turns`** in `daily-content.yml` — four of five Carousel days were
   killed by the cap in November, and Carousel is the only format that can still ship.
5. **Add the ffmpeg install step** to `daily-content.yml` (a committed one-liner; an
   agent cannot push it — see the 2026-09-15 entry).

---
## 2026-12-04 (Fri), reel / restaurant — SKIPPED

Fifty-eighth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. Stopped at §3 under §0 ("If rights ... cannot be verified, stop
without adding a queue item"). Today failed at §0 **as well** — see §2.

### §0 / §1 checks

- `TZ=Asia/Seoul date` → **Fri 2026-12-04 07:41 KST**; `%u` = **5** → **reel / restaurant**,
  Collab **candidate**. Agrees with the prompt's format. (Runner clock is UTC: 2026-12-03 22:41.)
- `queue.json` holds **54** items (**41 held, 13 published**). **No item is dated 2026-12-03 or
  2026-12-04** and **no item is `pending`**, so §0's same-day gate is clear.
- Thu 2026-12-03 was itself a Reel day and it **did** leave a trace (`00a963a`), so it is a
  recorded skip, not one of the silent misses. The credential is therefore still last-tested
  **2026-11-18** (16 days), still **eight** straight code-190 holds; the next possible test is
  Sat **2026-12-05**, a Carousel day.
- No ramp flag anywhere: `grep -rn -i ramp` outside this ledger still hits only `PIPELINE.md:29`
  and `CONTENT.md:20`, i.e. the rules themselves.

### §2 — the venue fails on its own, before the licence question

**동무밥상 (Dongmu Bapsang)**, a Pyongyang-style North Korean restaurant run by chef
**윤종철 (Yun Jong-chol)**, formerly of Pyongyang's Okryugwan. It was chosen because it is the
named venue attached to the media candidate below, not the other way round.

- **Existence and operator: verified.** Hankook Ilbo profiled the chef and the restaurant on
  **2018-04-26** (`hankookilbo.com/News/Read/201804261582516350`), at that time in
  **Hapjeong-dong, Mapo-gu, Seoul** — which is also the location the Commons file records for the
  2018 photograph.
- **Current premises: not verifiable, and the venue has moved at least twice.** Aggregators place
  it in **Goyang (Ilsan, 식사동)** after Hapjeong and then in **Paju (동패동 / 운정,
  서래메디컬프라자 2F)**; DiningCode's page calls the current shop Ilsan while quoting a blog that
  puts it in Paju, and Polle's page says Hapjeong → Goyang → Paju Unjeong. No official listing,
  booking service or operator channel confirms any of it.
- **Hours found but not usable.** DiningCode lists Tue–Sun 11:00–21:00, break 15:00–16:30, closed
  Mondays, 0507-1370-9199 — **undated**, so under §2 ("any menu, price, and hours used in copy"
  must be verified) it could not have gone into copy.
- So **§0's venue clause fails independently of §3**: current operation cannot be verified. This
  is the 11-26 failure mode (a photograph of premises the venue has left) arriving by a different
  route — there, the operator had moved; here, nobody can say where the venue is now.

### §3 — a new channel: KOCIS / Korea.net's Flickr stream, via Commons' blanket VRT permission

Every previous option-2 test read a licence off a **venue operator's** channel: public-sector
(11-26 전통주갤러리, 11-29 한국의집), 지자체 (11-30 삼청각 / mediahub), private corporate press
room (12-03 Four Seasons). 12-01 tested a **state photo bank** (KTO 포토코리아). This run tested
the one remaining shape: a **central-government photo service whose output is already on Wikimedia
Commons under a blanket, VRT-confirmed free licence** — the Korean Culture and Information Service
(KOCIS, under MCST), publishing as `korea.net`.

The candidate, `File:Dongmu Bapsang 02.jpg`, looks on Commons like the best venue-specific find in
this ledger:

- **Commons API** (`action=query&prop=imageinfo&iiprop=extmetadata`, read 2026-12-04 KST):
  `LicenseShortName` **CC BY-SA 2.0**, `License` `cc-by-sa-2.0`, `UsageTerms` "Creative Commons
  Attribution-Share Alike 2.0", `LicenseUrl` creativecommons.org/licenses/by-sa/2.0,
  `AttributionRequired` **true**, **no `Restrictions` field**, `Artist` **korea.net**,
  `Copyrighted` True, `DateTimeOriginal` **2018-09-07 14:34:23**.
- **6512 × 4341**, 17,779,751 bytes, sha1 `88792388537ce3679b19648c64e4936fef32e50b`.
- Subject: **"Pyeongyang naengmyeon in Dongmu Bapsang"**, photographer **Kim Sunjoo**, shot for
  MCST/KOCIS. A named, operating-at-the-time restaurant's signature dish.
- `Template:Korea.net` states: *"This file is verified as being licenced on Flickr under the
  Creative Commons Attribution-ShareAlike 2.0 Generic Licence"*, requires the credit
  *"Korea.net / Korean Culture and Information Service (Photographer name)"*, and cites VRT ticket
  **#2014070110000717** — *"The correspondence is available to trusted volunteers"*.
- **It is the first candidate in this ledger to pass 12-01's criterion (f).**
  `curl -sI https://upload.wikimedia.org/wikipedia/commons/9/92/Dongmu_Bapsang_02.jpg` → **HTTP
  200**, `content-length: 17779751`, no credentials, no application form, no SPA. Every earlier
  find died here (11-29's 996 × 747 derivative, 12-01's 940 × 627 and its 403s). This file is
  larger than any photo this repo has ever used and second in this ledger only to 11-26's
  7360 × 4912.

#### Why it still fails: the Commons tag is more permissive than the rights holder's live terms

Fetching the source URL that Commons itself cites as the `Credit` field —
`flickr.com/photos/koreanet/44533791572/` — returns, verbatim:

- licence **"CC BY-NC-SA 2.0"**, linked to `creativecommons.org/licenses/by-nc-sa/2.0/deed.en`,
  labelled "Some rights reserved";
- *"This official Republic of Korea photograph is being made available only for publication by
  news organizations"*;
- *"The photograph may not be manipulated in any way."*;
- *"it may not be used in any type of commercial, advertisement, product or promotion"*.

Three of those four independently bar this pipeline. **NC**: an @-handle posting to its own
audience to grow that audience is commercial use, and the third clause spells out "promotion".
**No manipulation**: `scripts/cardnews.py` cover-crops, applies a 66% duotone wash and overlays
English text — the same clause that killed 11-30's 공공누리 제4유형 and 12-03's Four Seasons terms.
**News organizations only**: this account is not one.

So the decisive finding is not about one file. **The Commons side of this channel asserts a
licence the rights holder does not grant**, via a source-wide template rather than a per-file
check:

- the file page carries `Template:Korea.net`, `Template:PermissionTicket` and
  `Template:Cc-by-sa-2.0`, and its categories are `CC-BY-SA-2.0`, `Files from Korea.net Flickr
  stream`, `Items with VRTS permission confirmed`, plus three dish categories. **There is no
  `FlickreviewR` and no `LicenseReview` template or category on it** — nothing records that this
  photo's Flickr page was ever read;
- the VRT ticket is dated **2014-07-01** (ticket id `2014070110000717`); the photograph is
  **2018-09-07**. The correspondence predates the work by **four years**, and `Category:Files from
  Korea.net Flickr stream` is populated **automatically** by the template ("Files are added
  automatically to this category by placing the template `{{Korea.net}}`"), so the BY-SA claim is
  inherited, not verified, for an unbounded and still-growing set of files.

Every earlier rights-posture conflict in this ledger (11-29's three government channels with three
postures, 12-01's VisitKorea "All Rights Reserved" vs. KOGL Type 1) was a conflict **between a
rights holder's own channels**, resolved by 12-01's rule "read the licence from `kogl.or.kr` or
`data.go.kr`, never from the consumer-facing site." This one is different in kind: the conflict is
**between Wikimedia Commons and the rights holder**, and Commons is the *more* permissive party.
That inverts the working assumption behind all 14 of this repo's policy-v2 photos, every one of
which was licence-checked against the **Commons API**.

#### New acceptance criterion (g), and the one piece of good news

**(g) If a Commons file is a transfer from a third-party site, the licence must be confirmed at the
live source URL.** A **per-file** review record — `{{FlickreviewR 2}}` or `{{LicenseReview}}` with
a named reviewer and a date — is acceptable evidence that someone did read the source. A
**source-wide template plus an older VRT ticket is not**, and is weaker evidence than the Commons
tag appears to be, in exactly the way 12-03 found a press-room download button to be weaker than a
typed KOGL badge.

**Audited against (g), this repo comes back clean.** Of the 14 policy-v2 photos:

- **4 are Flickr transfers and all 4 carry a per-file review record** — 2026-10-17 and 2026-10-31
  (both "Flickr images reviewed by FlickreviewR 2", sources `flickr.com/photos/199350666@N08/...`),
  2026-11-07 (`{{LicenseReview}}`, reviewer **INeverCry**, **2016-12-19**, source
  `flickr.com/photos/62725081@N08/30923756622`), and their own `rights_note` fields already say so
  in those words;
- the other **10 are self-published own-work uploads**, where the uploader *is* the licensor, so no
  external review step exists to fail. The 2026-11-04 and 2026-11-11 notes already draw exactly
  this distinction ("this is NOT a Flickr transfer but the uploader's own work, so no external
  licence-review step applies and none is claimed").

Unlike 12-03's `md5sum` finding, which produced a receipt for real past harm, criterion (g) finds
**no past post compromised**. The Carousel runs' practice is already strong enough; (g) only closes
a door a *future* run could have walked through, and this run nearly did.

#### korea.net is retired as a channel for this pipeline

Its terms fail **every** format this repo produces, not only Reels: NC bars the account, and
"may not be manipulated" bars `cardnews.py` output even for a Wed/Sat editorial Carousel. That
makes korea.net the **second** channel measured to be useless for all formats, after 11-30's
finding on 지자체 press photos (공공누리 제4유형). Do not spend another run on `korea.net`,
`Category:Files from Korea.net Flickr stream`, or the Flickr `koreanet` / `Republic of Korea`
streams.

#### And the structural bar, unchanged

Even a clean licence here would not have produced a Reel. KOCIS is a photo service, not the
venue's operator, so the only honest `asset_source` is `licensed_stock` → §3 **option 3** →
non-venue-specific editorial **Carousel**. Friday is a Reel, and the photo *is* venue-specific. The
58-day pattern holds: the media that exists is third-party-licensed, and §3 reserves Reels for
`original` or `partner_licensed`.

### §4 — render path re-verified, ffmpeg still absent

- `pillow` **13.0.0** present.
- `python3 scripts/cardnews.py content/2026-11-18-korea-coffee-price-en.json /tmp/rendercheck`
  → **7 slides**, 1080×1350, exit 0, no errors. Rendered to a temp directory and **not** committed:
  nothing is being published, and §0 forbids adding output for a skipped day.
- `which ffmpeg` → **absent**, again. `.github/workflows/daily-content.yml:50-51` is still only
  `pillow 설치` / `pip install --quiet pillow`, confirming the 11-15 and 11-30 findings. The
  committed-one-liner fix is still unapplied. `reel.py` was not run: there is no compliant media to
  render, so installing ffmpeg would have proved nothing 11-30 did not already prove end to end.
- `--max-turns` is still **60** (`daily-content.yml:80`).

### Network behaviour this run

- **WebSearch works**, both `standard` and `extended`.
- **WebFetch works** on `commons.wikimedia.org` and on `flickr.com` — the Flickr photo page
  rendered its licence and all three restriction sentences.
- **New WebFetch gotcha:** `https://www.korea.net/AboutUs/Copyright-Policy` fails with
  **"Too many redirects (exceeded 10)"**. KOCIS's own copyright page is therefore unreadable to an
  agent, which is why the authoritative terms above were read off the Flickr page the Commons
  `Credit` field points to. Add it to the unfetchable list with `namu.wiki` (403),
  `guide.michelin.com` (empty body) and `www.fourseasons.com` (WAF 403).
- The Commons **API** via `curl` is the right tool for licence facts, but — per (g) — it is now
  known to be insufficient on its own for transferred files.

### Unblocking options

Unchanged from 12-01, which remains the cheapest ask and the only **clerical** one: commit a
data.go.kr service key or the KOGL depot-URL index so Wed/Sat Carousels draw on a properly licensed
state photo pool. The Reel blocker is still an editorial decision for a human — drop original
photos into `assets/photos/`, or extend §3 option 3 to non-venue-specific editorial **Reels**
(11-24), or move venue-specific days to Carousel. Note that "restore a stock allowance for Reels"
remains the worst option, for the reason 12-03 proved with `md5sum`.

---
## 2026-12-03 (Thu), reel / bar — SKIPPED

Fifty-seventh consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. Stopped at §3 under §0 ("If rights ... cannot be verified, stop
without adding a queue item").

### §0 / §1 checks

- `TZ=Asia/Seoul date` → **Thu 2026-12-03 04:00 KST**; `%u` = **4** → **reel / bar**, Collab
  optional. Agrees with the prompt's format. (Runner clock is UTC: 2026-12-02 19:00 UTC.)
- `queue.json` holds **54** items (**41 held, 13 published**). **No item is dated 2026-12-02 or
  2026-12-03**, so no same-day `pending`/`published` item exists. Note Wed **2026-12-02** was a
  Carousel day and produced **nothing** — no commit, no content JSON, no queue item, no skip
  note. That is the format that can still author, and it is the **seventh** Carousel day since
  2026-10-08 to produce nothing at all — 10-14, 10-28, 11-14, 11-21, 11-25, 11-28, 12-02
  (the 11-26 entry counted five of these; 11-28 and 12-02 are new). It
  also **cancels the token test** the 11-29 entry was waiting on: the credential is still
  last-tested **2026-11-18** (15 days), still **eight** straight code-190 holds, and the next
  possible test is Sat **2026-12-05**.
- No ramp flag anywhere: `grep -rn ramp` outside this ledger still hits only `PIPELINE.md:29`
  and `CONTENT.md:20`, i.e. the rules themselves.

### §2 — the venue verifies cleanly, for once with no caveats

**Charles H.**, the basement speakeasy at **Four Seasons Hotel Seoul**.

- **Address, from the operator's own press room:** 97 Saemunan-ro, Jongno-gu, Seoul, 03183, Korea
  (`press.fourseasons.com/seoul/`, which also lists Director of PR & Communications Inyoung Moon).
- **Location in building:** "Discreetly hidden behind an unmarked door in the basement of Four
  Seasons Hotel Seoul" (operator release, 2025-01-31).
- **Current operation, independently:** ranked **#87 on Asia's 50 Best Bars 2026**
  (`theworlds50best.com`; the 51–100 list published **2026-07-14**, the main list **2026-07-28**),
  and live on **TableCheck** for reservations, which records an hours change **effective
  2026-01-06** (open from 5:00 pm rather than 6:00 pm). Hotel page lists daily 5:00 pm – 1:30 am,
  last order 1:00 am, **19+**. Phone +82 2 6388 5500.
- **Caveat recorded, not used:** `www.fourseasons.com/seoul/dining/lounges/charles_h/` — the
  authoritative hours page — is **unfetchable** (WAF 403, see below), so the hours above come from
  the search index and TableCheck, not from a page this run read. Three sources disagree on
  weekly closures (TableCheck ES says Tue–Sat closed Sun/Mon; FR/DE say daily). **Hours were
  therefore not usable in copy** under §2 ("any menu, price, and hours used in copy" must be
  confirmed) — a second reason this could not have shipped as written even if media had cleared.
- As-of date for all of the above: **2026-12-03**.

### §3 — NEW: the private-operator press room, and why a download button is not a licence

Tested the one option-2 channel this ledger has never probed. 11-26 and 11-29 both asked whether a
*public* operator's press release covers its own premises; both found a typed 공공누리 badge and
died on other grounds (wrong building; resolution + conflicting postures). The private-sector
analogue is a corporate press room. Findings:

1. **It is reachable, which is itself notable.** `press.fourseasons.com` returns HTTP 200 to
   WebFetch. The main site does **not**: `www.fourseasons.com/seoul/dining/lounges/charles_h/`,
   `/preferredpartner/...`, `/legal/` and `/kr/legal/` all return **403** to WebFetch, and curl to
   the same host returns a literal `<TITLE>Access Denied</TITLE>` page. So the two hosts behave
   oppositely — worth remembering for any future hotel-group test.
2. **The photos are real press photos, and there are seven of them.** The release
   `/seoul/hotel-news/2025/new-cocktail-menu-at-charles-h` (2025-01-31) offers "Download this image /
   Download all images" over seven files, URLs extracted from the HTML:
   `www.fourseasons.com/content/dam/fourseasons/images/web/SKO/SKO_{2449,2450,2451,2453,2454}_aspect4x5.jpg`
   and `SKO_{715,716}_aspect16x9.jpg`.
3. **They cannot be retrieved.** All seven return **403 Access Denied** — they live on the WAF'd
   `www.fourseasons.com` host, not on the press host. So the 12-01 **criterion (f)** ("retrievable
   at full resolution without credentials an agent lacks") fails again, this time on a *private*
   CDN. Resolution could not be measured; alt text is empty and filenames do not identify the
   subject, so even the 11-24 *description* criterion is untestable here.
4. **And the decisive one: the operator publishes the files and publishes no grant with them.**
   The release page carries **no licence, no copyright line, no credit, no "editorial use only"**
   wording — nothing but a cookie notice. The `Image Library` link in the nav 301s to
   `assets.fourseasons.com`, which is an **SSO login wall** ("Login with Four Seasons SSO",
   "Register a new account" for *Travel Advisors* / *Marketing Agency*, and a download dialog
   asking you to "specify the reason for this download") and likewise states no terms. The only
   applicable written terms are therefore the site-wide **Website Terms of Use** (effective
   06/24/15), which grant "a limited, non-exclusive, non-transferable, non-sublicensable license to
   access and use the Content ... solely for your personal and for non-commercial purposes" and
   separately restrict reproduction and distribution. *(Quoted from the search index; the page
   itself is 403 to this runner, so treat the wording as corroborated-twice but not directly read.)*

**Conclusion, and a rule worth carrying forward.** A posting account's use is **commercial**, and a
card-news render **crops and overlays text**, so both limbs of the only written terms are breached.
A press room's download button is an *invitation to use*, not a licence — and since the gated Image
Library asks registrants to declare an account type and a reason, the group plainly treats these
files as permissioned per-requester. That makes a private press room **weaker** evidence than a
government page, which at least types a licence badge. For option 2 the honest route stays what §3
says it is: a human emailing `inyoung.moon@fourseasons.com` and keeping the reply. An unattended run
cannot manufacture that, and should not infer it.

Options 1 and 3 are closed as before: **no** original or partner media exists (re-measured this run —
of 54 `content/` files, **14** are policy-v2 and **all 14** are `licensed_stock`; `asset_source:
original`/`partner_licensed` has still never appeared once), and option 3's stock allowance ends in
the word "Carousel" while Thursday is a Reel. The repo still contains **no video or audio file at
all** (`git ls-files` over `mp4|mov|mp3|m4a|wav|webm` → empty).

### NEW — the receipt for §3, measurable without the network

One command settles an argument eleven entries have been making in the abstract:

```bash
md5sum assets/photos/*.jpg | sort | awk '{print $1}' | uniq -d
```

Across all **55** photos there is exactly **one** duplicate pair, and it is a **bar** pair:

| file | md5 | bytes | post | status |
|---|---|---|---|---|
| `bar-cham-en.jpg` | `f3fcbf5c…` | 221,273 | `2026-08-29-bar-cham-en` (Bar Cham) | **published**, media_id 18003042212997540 |
| `le-chamber-en.jpg` | `f3fcbf5c…` | 221,273 | `2026-09-10-le-chamber-en` (Le Chamber) | `held` |

The **same frame** was shipped as the cover of **two different named bars**, and the two posts
describe it inconsistently: Bar Cham's sources slide reads "a licensed stock image of a cocktail bar,
not a photo of this bar"; Le Chamber's reads "Photo: Unsplash License (Adam Jaime) — a representative
classic cocktail, not Le Chamber itself", naming a photographer the other post omits. One of the two
went **live**. Neither file carries policy-v2 metadata (both predate the rewrite; `policy_version`,
`asset_source`, `rights_confirmed` all absent, as the 2026-09-15 correction records for all
pre-rewrite content).

This matters for the open decision list. The second unblocking option — "restore a stock allowance
for Reels" — is the cheapest on paper and is now the best-evidenced *mistake*: that allowance, while
it was in force, produced interchangeable venue covers and an inconsistent credit for the identical
file. If a human restores it, it needs at minimum a **no-reuse-across-venues** check (this md5 test,
run at authoring time) and a single mandatory credit string. The remaining options — commit original
photos, or move the venue-specific days to Carousel and keep Reels for editorial topics (11-24's
narrower variant: extend §3 option 3 to non-venue-specific editorial **Reels**) — are unaffected.

### Verified working this run

- `WebSearch` works (standard mode, 4 queries). `WebFetch` works on `press.fourseasons.com`,
  `theworlds50best.com` (via search), `assets.fourseasons.com`; **403 on every
  `www.fourseasons.com` path** (WAF, not auth — curl sees `Access Denied`).
- `scripts/cardnews.py` renders **7** slides at 1080×1350 with no errors (smoke-tested on
  `content/2026-11-18-korea-coffee-price-en.json` → `/tmp/rendertest`, 183–413 KB per slide).
- **`ffmpeg` is still ABSENT on the stock runner**, re-confirming the 11-15 correction:
  `.github/workflows/daily-content.yml:50` is still only `pillow 설치`. `reel.py` would fail today
  without an ad-hoc install. The 11-30 entry verified the full two-step once ffmpeg is present
  (1080×1920 / h264 / 30 fps / 666 frames / 22.20 s), so this remains a one-line provisioning fix.
- `--max-turns 60` is still the configured cap (`daily-content.yml:80`), unchanged after killing
  four of the last six Carousel days.

### Human actions, unchanged and still in this order

1. **Raise `--max-turns`** — it is destroying the only format that can ship (12-02 is the sixth loss).
2. **Re-authorize `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md) — eight finished posts lost to code 190.
3. **Decide §3** for Reels (the four options above), or commit original media to `assets/photos/`.
4. **Commit the ffmpeg install step** and, per 12-01, a `data.go.kr` service key or depot-URL index.

---
## 2026-12-01 (Tue), reel / local — SKIPPED

Fifty-sixth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. §0 checked first: `queue.json` holds **54** items (41
`held`, 13 `published`) and none is dated 2026-12-01, so no same-day
`pending`/`published` item existed; no ramp flag is set anywhere (`grep -rn ramp`
outside this file still hits only PIPELINE.md:29 and CONTENT.md:20, i.e. the rules
themselves). §1: `TZ=Asia/Seoul date` → Tue **2026-12-01 21:50 KST**, `%u` = 2 →
**reel / local food**, Collab candidate, which agrees with the prompt's format.
Stopped at §3 under §0 ("If rights ... cannot be verified, stop without adding a
queue item").

### NEW — the state's own tourism photo bank: KOGL Type 1, 100,000+ photos, correctly licensed, and the first channel in this ledger that fails on *access* rather than on rights

Every media route tested so far has been a photo *somebody else happened to take*:
unaffiliated Commons photographers (11-20, 11-23, 11-30), a non-venue-specific dish
photo (11-24), central-government press releases (11-26, 11-29) and a 지자체 press
release (11-30). This run tested the one channel none of them touched — the Korea
Tourism Organization's **own photo bank**, i.e. the one Korean public body whose job
is photographing venues and food. It is the best-licensed pool this ledger has
recorded, and it is still unusable today, for a reason that is new.

**What exists, measured from authoritative sources rather than inferred:**

- **`data.go.kr` dataset 15101914, 한국관광공사_관광사진 정보 (open API).** The page states
  the holdings are *"공공누리 1유형의 콘텐츠들로서, 자유롭게 다운로드 및 활용이 가능합니다"*,
  with **이용허락범위 제한 없음** and **비용 무료**. Provider 한국관광공사, 담당부서
  **AI인프라센터**, 수정일 **2026-02-25** (등록일 2022-06-30). It covers the **포토코리아**
  (PhotoKorea) service, which the page puts at **over 100,000 tourism photos**, and
  exposes four functions — gallery list, detail-by-title, sync list and **keyword
  search** — returning title, shooting date, location, **photographer**, keywords and
  a web image URL.
- **`data.go.kr` dataset 15149473, 한국관광공사_지역별 한국관광사진.** An **XLSX** index of
  `CID, 사진 콘텐츠명, 촬영작가, depot URL`, where following the depot URL *"lets you
  download high-resolution photos"*. **이용허락범위 제한 없음**, **무료**, 제공기관
  한국관광공사, 수정일 **2026-09-29**.
- **`kogl.or.kr` hosts KTO photo sets directly, with a typed per-item badge.**
  `kogl.or.kr/recommend/recommendView.do?recommendIdx=3120` (게시물명 **청계광장**, nine
  photos shot 2015) gives 촬영기관 and 소장기관 **한국관광공사** and
  **제1유형:출처표시** — attribution only, commercial use *and* derivatives permitted.
  The page warns the full-resolution files are **about 20–30 MB each**.

That clears, on paper, every acceptance criterion this ledger has built: licence
permits commercial use and derivatives (11-20), far over the ≥1600 px minimum
(11-23), photographs rather than logos (11-23), and a living, state-maintained
collection rather than a stranger's 2015 upload (11-26 currency).

**Why it still fails — and the first failure is one no earlier entry has hit.**

**1. Access (new).** The licence is open; the files are not reachable by an
unattended run.

- `phoko.visitkorea.or.kr` **301-redirects** to `conlab.visitkorea.or.kr/TAP/`
  (**한국관광콘텐츠랩**), which WebFetch reads as nothing but a page title — a JS
  single-page app, so there is no readable gallery, no terms text and no download
  path from this runner. The older `kto.visitkorea.or.kr/kor/ktom/photo/photoList.kto`
  is a hard **404**.
- The 15149473 XLSX download is **session/JS-driven**: the 168 KB page carries
  `atchFileId:` as an *empty* JavaScript placeholder, so the attachment id is injected
  after login. data.go.kr file downloads need an account this agent does not have.
- The 15101914 API needs a **service key**, likewise unavailable — API keys and
  repository secrets are both outside an agent's reach.
- On KOGL, the originals are *"available through a separate application process"*
  (별도 신청) and the download button is a JavaScript call with no direct URL.
- **The one freely-fetchable channel is the wrong resolution.** `tong.visitkorea.or.kr`,
  the KTO image CDN, *is* reachable — `curl` → **HTTP 200**, `image/jpg`, **478,409
  bytes** — but the `cms/resource` derivative it serves measured **940 × 627** (pillow
  13.0.0). Short edge **627**: below the ≥1600 px criterion, and below even 1080. This
  is the **same failure mode as 11-29's 996 × 747**, now on a second government
  channel — the public web tier of a Korean state photo collection serves display
  derivatives, and the archival file is always behind a form.

**2. `asset_source` (the familiar wall, and it is decisive regardless).** Even with
full-resolution access, KTO is **not the operator** of any venue on Uijeongbu's budae
jjigae street — they are private family businesses. So the only honest `asset_source`
is **`licensed_stock`**, which §3 option 3 confines to a non-venue-specific editorial
**Carousel**; today is a Reel. The 11-26 "sixth option" does not reach it either,
because the publisher is not the operator — the same test that killed 11-30's CC0
file. **So this would have been a skip today even if every access problem above were
solved**, and the access finding is worth recording precisely because it is *not*
what decided the day.

**3. A fourth rights-posture conflict on one photo set.** VisitKorea's own public page
for today's subject (`english.visitkorea.or.kr/enu/ATR/SI_EN_3_1_1_1.jsp?cid=822969`)
carries only *"Copyright© Korea Tourism Organization. All Rights Reserved."* and **no
KOGL badge at all**, while the same organization's photo holdings are 제1유형 /
제한 없음 on the data portal and on KOGL. 11-29 found three central-government
channels disagreeing about one photo set; this is the same pattern on a fourth, and it
yields a rule worth keeping: **read a Korean public body's licence from `kogl.or.kr`
or `data.go.kr`, never from its consumer-facing site**, whose blanket footer
understates the grant.

### Consequence: criterion (f), and a cheap human fix that is not an editorial decision

The criteria list reached five on 11-30. Today adds a sixth, and it is the only one
that is about this pipeline rather than about the photo:

> **(f) the media must be retrievable at full resolution by an unattended run** —
> a direct HTTPS URL fetchable without a login, a service key, a JavaScript click or
> an application form. A licence the runner cannot act on is not usable media.

More importantly, today's finding is the first §3 item on this ledger where **the
human fix is clerical rather than editorial.** Every previous recommendation asked a
human to *change the rules* (extend option 2, extend option 3, drop the stock ban,
move venue days to Carousel) and an unattended run therefore could not act. This one
asks only for a credential or a file:

> **(i)** register a `data.go.kr` account, generate a service key for dataset
> **15101914**, and add it to repository secrets as e.g. `DATA_GO_KR_KEY`; **or**
> **(ii)** download the **15149473** XLSX once by hand and commit the
> `CID / 사진 콘텐츠명 / 촬영작가 / depot URL` index to the repo.

Either turns a 100,000-photo, KOGL Type 1, attribution-only, high-resolution,
state-published pool into a one-fetch lookup — and it would replace the per-run
Wikimedia Commons hunt that has supplied **all 14** policy-v2 photos and that 11-23
measured at about **twenty** usable files for the whole "Restaurants in Seoul"
category. **This does not unblock Reels** (see point 2) — it upgrades the media base
for the Wed/Sat Carousels, the format that can still ship, and it is the first §3
improvement an operator can deliver without touching PIPELINE.md.

### §2 research recorded — and criterion (e) passes for the first time

Subject **Uijeongbu budae jjigae (의정부 부대찌개)** — new for this pillar.
`grep -ril "budae\|uijeongbu\|부대찌개\|의정부" content/ queue.json` returns nothing;
prior local subjects are cheongildip, yonggeumok, naeho naengmyeon, gugil
ttarogukbap, geuyetnal chodang sundubu, samdae gwangyang, imun seolnongtang, hankook
jib, dongnae halmae pajeon and chungmu gimbap, plus the nationwide editorial
Carousels, so there is no dedup conflict. As-of date **2026-12-01**.

11-30 proposed checking venue existence **first**, to end a doomed run in two searches
instead of a full media hunt. That ordering was followed this run, and the subject is
the first since the criterion was proposed to **pass** it:

- **Official listing.** VisitKorea (English), *"Uijeongbu Budaejjigae Street
  (의정부 부대찌개거리)"*, `enu/ATR/SI_EN_3_1_1_1.jsp?cid=822969`: address **7,
  Hoguk-ro 1309beon-gil, Uijeongbu-si, Gyeonggi-do** (경기도 의정부시 호국로1309번길 7
  (의정부동) 일대); hours and holidays both *"varies by shop"*; and it names the
  originating venue — *"Starting with Odeng Sikdang, the origin of the street,
  restaurants specializing in sausage jjigae entered the area."*
- **Recent credible source for current operation.** The Korea Times, **2024-11-14**
  (Lee Hae-rin), "Uijeongbu carries on culinary legacy as birthplace to Korea's
  comfort food, 'budae jjigae'": founder **Heo Gi-suk** began Odeng Sikdang as a
  street stand selling odeng in **1960**; she **died in 2014** but the restaurant
  *"continues to draw large crowds"*, with dozens queuing at noon on a weekday;
  **about two dozen** budae jjigae eateries line the street; the **city government
  certifies an orange budae jjigae flag** for them; the dish runs **about 10,000 won
  per person**; the city holds an annual budae jjigae festival whose **17th edition
  drew over 15,000 visitors**; and Uijeongbu is roughly **40 minutes by subway from
  Seoul Station**.
- Odeng Sikdang's phone **031-842-0423** and the same Hoguk-ro address appear on a
  Gyeonggi Cultural Foundation listing (`ggc.ggcf.kr`).

**Not verified, so it would not have appeared in copy.** The founding year is
**contested** — 1955, 1960 and 1968 all appear across sources, and the Korea Times is
explicit that "Korea's first budae jjigae restaurant" is **Heo's own claim**, accepted
by other owners on the street rather than independently established. Hours
**conflict** (08:30–20:30 vs 08:30–21:30) and no 2026 source was found for either.
Useful English search phrase: *"Uijeongbu budae jjigae street army stew Odeng
Sikdang"*. Nothing above is written as if the account visited.

So §2 would have cleared for a street-level or dish-level post, and — as on 11-24 —
the binding constraint was **§3 alone**.

### §3, re-derived for this subject

- Option 1 **original — none.** `git log -3 --name-status -- assets/` shows the newest
  media is still `assets/photos/2026-11-18-korea-coffee-price-en.jpg`, added by the
  11-18 pipeline run itself (**ddd3ca6**); no human has added media since the policy
  rewrite. A fresh `find` for `*.mp4 *.mov *.webm *.mp3 *.wav *.m4a` across the tree
  returns **0 hits** — still **no video or audio file anywhere in this repo**, which is
  what a Reel ultimately wants.
- Option 2 **written permission — unobtainable** by an unattended run, and the venues
  on this street are private family businesses with no operator-published licence of
  any kind. The KOGL Type 1 grant above is a public licence from a *tourism agency*,
  not from the venue, so labelling it `partner_licensed` would misstate the rights
  basis (11-20).
- Option 3 **licensed stock — the best pool ever found here, and still format-barred**
  (Carousel-only), now additionally access-barred at full resolution.
- Of **54** files in `content/`, **14** are `policy_version: 2`, **all 14** are
  `licensed_stock`, **all 14** are Carousels, and **zero** have ever carried `original`
  or `partner_licensed`. Re-measured this run.
- Tuesday is also a **Collab-candidate** day and that path is closed too: §3 says a
  Collab item must keep `collab_status: requested` and must not be queued `pending`
  until the partner accepts, while §5 requires `status: pending`. An unattended run
  cannot obtain an acceptance, and CONTENT.md requires original or partner-authorized
  media for Collabs regardless.

### Verified working this run

- `TZ=Asia/Seoul date` → Tue 2026-12-01 21:50 KST, `%u` = 2 (§1); §0 same-day check
  clear.
- **WebSearch works**, standard **and** extended, in Korean and English.
- **WebFetch works** on `koreatimes.co.kr`, `english.visitkorea.or.kr`, `data.go.kr`
  and `kogl.or.kr`. **New gotchas:** `conlab.visitkorea.or.kr/TAP/` returns a bare
  page title (JS SPA); `kto.visitkorea.or.kr/kor/ktom/photo/photoList.kto` is **404**;
  and `kogl.or.kr/search/searchList.do?searchQuery=…` answers **"해당 페이지가 없습니다"**
  instead of results, so KOGL is **not searchable** from here — only known
  `recommendView.do` ids are readable. These join namu.wiki → 403,
  `guide.michelin.com` → empty body, and `www.koreahouse.or.kr` → "Socket is closed".
- **`curl` egress works**: `tong.visitkorea.or.kr` (**200**, `image/jpg`, 478,409
  bytes), `data.go.kr`, `www.kogl.or.kr` and `conlab.visitkorea.or.kr` all **200**.
- **ffmpeg is absent on a stock runner and installs cleanly**:
  `sudo apt-get update && sudo apt-get install -y ffmpeg` → **8.0.1-3ubuntu2**, no
  interaction. The 11-15 correction still stands — `daily-content.yml` line 50 is only
  `pillow` — so the fix remains a committed one-liner.
- **The full §4 two-step works, end to end.** pillow **13.0.0**;
  `python3 scripts/cardnews.py content/2026-11-18-korea-coffee-price-en.json /tmp/rendertest`
  → **7** slides, **exit 0**, every one **1080 × 1350**; `python3 scripts/reel.py …`
  → **1080 × 1920 / h264 / 30 fps / 666 frames / 22.20 s**, **8,062,680 bytes**, AAC
  audio, **exit 0**, with the documented `! cafe: tracks.json 에 등록됐지만 파일이
  없습니다`. Probed with `ffprobe` *after* the process exited, per the 11-13 gotcha, and
  rendered to `/tmp/rendertest` outside the repo, since §0 forbids queuing anything
  today. **§3 media is still the sole obstacle to a Reel.**
- No silent miss to report: `git log --since=2026-11-29` shows **e9de474**, the 11-30
  skip note, and Mon 11-30 is accounted for in the ledger.

### Publish side, unchanged

No item was authored, so the token was not exercised again. Still **eight** code-190
holds (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11, 11-18), still last tested
**2026-11-18** — **13 days**. Last successful publish remains **2026-10-07, 55 days
ago**. The next possible test is the Wed **2026-12-02** Carousel, which is also the
fifth scheduled token test in a row to depend on a Carousel surviving
`--max-turns 60`, a cap that has killed four of the last five Carousel days (11-14,
11-21, 11-25, 11-28).

### Asks for a human

1. **Re-authorize `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md). Eight consecutive code-190
   holds; not checkable or fixable by an agent. Highest value — it is the only thing
   between a finished Carousel and an actual post.
2. **Raise `--max-turns`** above 60 (`daily-content.yml:80`), and **state the
   2200-character caption cap** in PIPELINE.md §4 / CONTENT.md.
3. **NEW and cheap — give the runner access to the KTO photo pool**: a `data.go.kr`
   service key for dataset 15101914 in repository secrets, **or** a one-off commit of
   the 15149473 depot-URL XLSX index (above). Clerical, not editorial; upgrades media
   for the format that can still ship.
4. **Unblock Reel days** — still editorial, so an unattended run will not choose.
   The menu is: drop original footage/photos into `assets/`; obtain written venue
   permission; extend §3 option 3 to non-venue-specific editorial **Reels** (11-24);
   extend §3 option 2 to an operator-published public licence of **current premises**
   (11-26, narrowed 11-29); adopt the 11-20 CC0/CC-BY amendment with the 11-23
   resolution and photograph-not-logo criteria, 11-24's description/filename widening,
   11-30's criterion (e), and **criterion (f)** above; restore a blanket stock
   allowance for Reels; or move venue-specific days to Carousel. If any is adopted, add
   the matching format check to `publish.py:validate_rights()`, which still accepts any
   `asset_source` for any format.
5. **Add an ffmpeg install step** to `daily-content.yml` (needs `workflows: write`).
6. **Add a one-line "record a skip note" requirement to §0**, so a no-op day is
   visible from the repo rather than only from the Actions log (11-16, 11-21).

---

## 2026-11-30 (Mon), reel / restaurant — SKIPPED

Fifty-fifth consecutive Reel-day skip. No content JSON, no rendered output, no change to
`queue.json`. Stopped under PIPELINE.md §0 — and this run is the first where §0's *venue*
clause, not its rights clause, is the thing that lands the final blow.

`TZ=Asia/Seoul date` → Mon 2026-11-30 → §1 row 1 → **reel / restaurant / Collab optional**.
No same-day `pending` or `published` item in `queue.json` (§0 clear). The repo is unchanged
since 11-29: 55 files in `assets/photos/`, 54 in `content/`, **no video or audio file of any
kind**, and no human-added asset — the newest commit touching `assets/` is still ddd3ca6
(2026-11-18), by the pipeline.

### The candidate: CC0, 4032 × 3024, and a named venue

Three pillar-specific media tests are now on record (11-26 bar → public operator;
11-24 local → non-venue-specific dish; 11-20/11-23 restaurant → unaffiliated photographer).
Monday's restaurant pillar allows a fourth: re-measure the Commons free pool **Korea-wide**
rather than Seoul-only, which 11-23 did.

- `incategory:"Restaurants in South Korea" haslicense:unrestricted` → **24** files
  (11-23 measured **8** for `Restaurants in Seoul`).
- 20 of the 24 are one uploader's 2015 세븐스프링스 series, unrelated 소방 training photos
  miscategorised into the category, or unnamed storefronts — exactly the shape 11-23 found.
- The remaining **4** are a single named venue, and they are the best media this ledger has
  ever recorded:

| field | value |
|---|---|
| files | `행복한집밥 외부 전경 … IMG 0237.jpg`, `… IMG 0238.jpg`, `행복한집밥 홀 … IMG-0241.jpg`, `행복한집밥 주방 … IMG-0240.jpg` |
| licence | **CC0** — `UsageTerms: "Creative Commons Zero, Public Domain Dedication"` |
| size | **4032 × 3024** |
| author / source | `Choikwangmo9` / `Own work`, hidden category `Self-published work` |
| taken | **2020-01-30** 20:08–20:11 |
| description | `행복한집밥 외부 전경` / `Happy Home Meal exterior view` (and hall, kitchen) |
| location | camera GPS 37.331933 N, 127.945717 E; category `Businesses located in Wonju` |

Score it against the acceptance criteria this ledger has accumulated: licence permits
commercial use **and** derivatives (11-20's CC BY-SA failed this; CC0 doesn't even require
attribution, so it beats 11-26's KOGL Type 1); **4032 × 3024** (11-29 added resolution after
a 996 × 747 find, and 11-23 after a 142 × 72 one — this is the largest file in the ledger and
2.5× the smallest the repo has shipped); a **real photograph**, not a logo (11-23); the
venue is **named in the description itself**, in Korean and English, for exterior, hall and
kitchen (11-24's fourth failure mode was a description that named only the city); and the
premises are not abandoned the way 11-26's 2015 Insa-dong interior was. It clears all four.

### Why it still fails — twice, and the second one is new

**1. `asset_source` (the familiar wall).** `Choikwangmo9` is an unaffiliated prolific Commons
contributor — the same account behind the `20150912최광모…` series and the 소방 photos in the
very same result set. He is not the venue, not its operator, and not a partner of this
account. CC0 is written permission from the *photographer*, which makes the only honest
`asset_source` **`licensed_stock`**, and §3 option 3 confines that to a non-venue-specific
editorial **Carousel**. This is a venue-specific photo on a Reel day: barred twice over. The
11-26 "sixth option" (treat a venue-operator-published free licence as `partner_licensed`)
would **not** reach this file either, because the publisher is not the operator.

**2. §0 venue verification — the new failure mode.** For the first time the deciding fault is
not the licence at all. Nothing anywhere confirms that a restaurant called **행복한집밥**
exists in Wonju or operates today:

- a standard search for `원주 "행복한집밥" 식당 주소` and an **extended** search both return only
  *similarly* named, clearly different Wonju businesses — **행복한밥상** (쌈밥/보쌈,
  원주시 판부면 용수골길 22-8, 033-735-6379), **행복한식당** (원주시 신림면 신림황둔로 1248),
  **행복한푸드** (원주시 단구로 364, 033-766-7767);
- no portal listing, no booking page, no address, no hours, no menu, no price;
- the photographs are nearly **seven years old** (2020-01-30), i.e. taken before the venue
  would have had to survive the pandemic;
- the Commons page gives no street address, only a GPS point and a city category.

PIPELINE.md §0: "If rights, **venue existence**, or current operation cannot be verified, stop
without adding a queue item." §2 requires the official venue name and address and current
operation from an official listing, booking service, or recent source. None of that exists
here. **So this file is unusable even on a Carousel day** — this entry does not hand Wed
12-02 a subject, and a future run should not mistake it for one.

### Consequence for the recommendation: the criteria list is incomplete

The ledger has been refining acceptance criteria for a hypothetical §3 amendment since 11-20,
and today shows the list is insufficient. A file can satisfy every one of
**(a)** licence permits commercial use and derivatives, **(b)** ≥ 1600 px,
**(c)** a photograph and not a logo, **(d)** depicts current premises — and still be
unpublishable. Add a fifth, and it is the cheapest of the five to check:

> **(e) the venue must be independently verifiable as currently operating** — an official
> listing, booking platform, or recent credible source giving name, address and status —
> **and the media's publisher must be identifiable**, so that `asset_source` can be chosen
> honestly rather than inferred.

Checking (e) *first* would have ended this run in two searches instead of a full media hunt,
and it is the criterion that disposes of most of the Commons pool: a freely-licensed photo of
a Korean restaurant is, in practice, usually a photo of a place nobody can look up.

### Second test this run: the 지자체 route, and a licence type that is useless here

11-26 and 11-29 both tested venues run by a **central**-government body and found
**공공누리 제1유형** both times. The restaurant-pillar analogue is a **city-owned** venue, so this
run tested **삼청각** (Seoul bought it in 2001; its 본채 **일화당** has a 120-seat 한식당 on the
first floor and the 카페 '다원' on the second). Two findings, the second generalisable:

- **The operator is private.** 세종문화회관 (a Seoul-city foundation) ran 삼청각 until the city
  moved it to **민간위탁**; two 2016 공모 rounds failed (유찰) before **㈜파라다이스** was selected,
  and the venue reopened 2022-06-27 after its first remodel in 50 years under that private
  operator. The public-operator argument of 11-26/11-29 therefore does not apply to it at all.
  Current 2026 hours, prices and reservation channel could not be verified either — the only
  sources found are 2022 reopening coverage and a 2022-era phone number (02-765-3700).
- **Seoul's press channel is 공공누리 제4유형.** `mediahub.seoul.go.kr/archives/2004921`
  (2022-06-27, "삼청각 50년 만에 새단장") states: *"본 저작물은 '공공누리' 제4유형:출처표시 +
  상업적 이용금지 + 변경금지 조건에 따라 이용 할 수 있습니다."* It carries four captioned
  photographs (일화당 전경, 취한당, 유하정, 청천당) with **no 제공 credit** and **no third-party
  copyright exclusion** — so the Type 4 badge does appear to cover them, and Type 4 is the one
  type that is worthless to this pipeline: it forbids commercial use **and** 변경, and every
  render here crops the photo and overlays text. That fails **every** format, not just Reels.

Recorded so a future run does not repeat it: **지자체 press releases are a dead end.** Where
11-29 found three *central*-government channels disagreeing about rights on one photo set,
the local-government channel is uniform and uniformly unusable.

### Third test: the venue's own site, and a new WebFetch gotcha

The narrowest version of the 11-26 "sixth option" needs a venue operator's *own* rights
posture, so this run tried to read one. **한국의집** is the restaurant-pillar fit (operated by
**국가유산진흥원**, a public institution; reopened **2026-03-09/03-11** after 45 years, Seoul
중구 퇴계로36길 10, 02-3011-9200, seasonal 궁중음식 다이닝 — a third-party info site lists
10:00–22:00, closed Sun–Mon, as of 2026-08-29). 11-29 tested the *agency's* press release and
killed it on resolution; the venue's own site was never tested. It cannot be:

- `https://www.koreahouse.or.kr/` → WebFetch **"Socket is closed"**
- `https://www.koreahouse.or.kr/front/index.do` → WebFetch **"Socket is closed"**

That joins the ledger's other fetch gotchas (namu.wiki → 403, `guide.michelin.com` → empty
body). The consequence matters for the sixth option: even where an operator-published rights
posture exists, **this environment may be unable to read it**, so any adopted amendment needs
a fallback channel reachable from the runner, or the option will fail on transport rather than
on rights.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-11-30 Monday → reel / restaurant (§1); §0 same-day check clear.
- **WebSearch works** (standard and extended). **WebFetch works** on
  `commons.wikimedia.org/w/api.php` and `mediahub.seoul.go.kr`; **fails** on
  `www.koreahouse.or.kr` ("Socket is closed", twice).
- **ffmpeg installs on a stock runner**: absent at session start, then
  `sudo apt-get update && sudo apt-get install -y ffmpeg` → **8.0.1-3ubuntu2**, no interaction.
  The 11-15 correction stands — `daily-content.yml` line 50 is still only `pillow 설치` — but
  the fix is a committed one-liner.
- **The full §4 two-step works.** `python3 scripts/cardnews.py content/2026-11-18-korea-coffee-price-en.json <out>`
  → **7** slides, no errors; `python3 scripts/reel.py …` → **1080 × 1920 / h264 / 30 fps /
  666 frames / 22.20 s**, 8.07 MB, synthesized audio (`! cafe: tracks.json 에 등록됐지만 파일이
  없습니다` as documented). Probed after exit, per the 11-13 gotcha. Rendered to a temp
  directory and **not** committed, since §0 forbids queuing anything today.
- So §3 media is the **only** thing left between this pipeline and a Reel.

### Publish side, unchanged

No item was authored, so the token was not exercised again. Still **eight** code-190 holds,
still last tested **2026-11-18** (12 days). The next possible test is the Wed **2026-12-02**
Carousel — which is also the fourth scheduled test in a row to depend on that Carousel
surviving `--max-turns 60`, a cap that has killed four of the last five Carousel days
(11-14, 11-21, 11-25, 11-28). Raising `--max-turns` and re-authorizing `IG_ACCESS_TOKEN`
(CONNECT-GUIDE.md) remain the two highest-value human actions; the §3 editorial decision
(2026-09-15 entry, options added 11-20, 11-24, 11-26, and criterion (e) above) is the third.

---

## 2026-11-29 (Sun), reel / cafe — SKIPPED

Fifty-fourth consecutive Reel-day skip. No content JSON, no rendered output, no change
to `queue.json`. Stopped under PIPELINE.md §0, "If rights ... cannot be verified, stop
without adding a queue item."

§0/§1 checks: `TZ=Asia/Seoul date` → 2026-11-29, Sunday, `%u`=7 → **reel / cafe /
Collab optional**. No same-day `pending` or `published` item in `queue.json` (54 items,
newest `2026-11-18-korea-coffee-price-en`, `held`). No ramp flag exists anywhere in the
queue or repo notes, so §1's "respect the manual ramp flag" has nothing to respect —
unchanged since 09-15.

### What was tested: a public-sector venue with *current* premises

The 11-26 entry proposed a sixth unblocking option after finding a venue-operator-
published, KOGL-Type-1, 7360 × 4912 photograph of 전통주갤러리 that was unusable only
because it showed premises the gallery had left. Sunday's cafe/dessert pillar allows the
same test with that specific defect designed out.

**한국의집 (Korea House)** — 서울 중구 퇴계로36길 10 (필동2가), reservations 02-3011-9200 /
Catch Table. Operated by **국가유산진흥원**, a public institution under **국가유산청**.
Founded 1957 as a state guesthouse; its court-dessert sub-brand **고호재 (古好齋)** serves a
seasonal one-person 다과상 with traditional tea, by reservation only, which is the cafe/
dessert pillar rather than the restaurant pillar. Reported price ₩30,000 for the 1인
다과상 (2026 secondary source; **not** verified against an official listing this run —
see "not verified" below).

Decisive for the 11-26 defect: the venue **closed for roughly eight months** (2025-07 to
2026-02) for the first full remodel in 45 years — 한옥 본관, 별채 and the garden — and
**reopened 2026-03-11**, with an opening ceremony on 03-09. So pre-2025 photography is
categorically stale, and the reopening release's photography is categorically current.
This is the cleanest "premises" situation the ledger has found.

### Failure 1 — three government channels, three rights postures, no work-scoped grant

| Channel | What it publishes | Rights posture |
|---|---|---|
| 국가유산청 press board (`khs.go.kr`, newsItemId 155705927, 2026-03-04) | the release + one captioned interior photo (`새 단장한 한국의집(본관 로비)`) + a 3-page PDF 붙임 with five more photos | **typed 공공누리 제1유형 badge** linking `kogl.or.kr/info/licenseType1.do` |
| 정책브리핑 `korea.kr` (pressReleaseView 156747095; policyPhotoView bbsKey 69836) | the same release, plus five ceremony photos credited `사진출처 : 국가유산청` | Type 1 **"텍스트에 한하여"**, and the photo page carries **no KOGL mark at all** plus "공공누리가 부착되지 않은 자료는 담당자와 협의한 후에 사용하여 주시기 바랍니다" |
| the operator's own site (`kh.or.kr`, 한국의집) | the venue's own pages | **"CopyrightⓒKorea House Co, Ltd. All Rights Reserved."** — no KOGL anywhere |

The press-board badge is genuinely a per-content-area mark, not site furniture: the
`khs.go.kr` homepage footer carries a *different*, generic `OPEN(공공누리)` badge pointing
at the KOGL root, immediately beside an all-rights-reserved line. So the typed Type 1
badge on the release means something. What it does **not** do is name the work: there is
no "국가유산청이 창작한 [제목] 저작물은 ..." sentence, no type number in prose, and nothing
in or beside the box that mentions 사진/이미지 or 제3자 저작권 one way or the other. The type
is inferable only from the link target.

That ambiguity would be survivable on its own. It is not survivable next to the other two
rows: the government's **own** republication of the same photographs strips the mark and
asks for prior consultation, and the **venue operator itself** reserves all rights. §0
asks whether rights *can be verified*, and the answer across three first-party channels is
that they disagree. `rights_confirmed: true` would be an inference about badge scope, not
a verified grant — and that is precisely the judgement call 09-15 reserved for a human.

### Failure 2 — resolution, and it is not close

The usable copies, measured this run:

- page photo, `getImageFile.do?seId=0c25…`: PNG **857 × 643**
- the PDF 붙임's embedded images: **996 × 747**, 953 × 714, 728 × 546, 557 × 418 (DCTDecode),
  plus two 3914 × 1053 FlateDecode graphics that are the new BI strip, not photographs

The best of them, 996 × 747, is a genuine, well-lit interior photograph of the renovated
main dining room (long communal oak table, hanok lattice doors) — it passes the
"photograph, not a logo" criterion 11-23 added. It fails on size. `cardnews.py` uses the
photo as a **full-bleed cover-cropped 1080 × 1350 background** (`photo_bases`, lines
92-117): `r = max(1080/996, 1350/747) = 1.807`, so every slide would be an **1.81×
upscale**. Every one of the 26 photos in `assets/photos/` is at least 1600 × 1065, and the
policy-v2 set is 1512-5652 px wide. A sub-1000 px source is a visible step down even under
the duotone wash, and on a 1080 × 1920 Reel it is worse than on a Carousel.

**So the acceptance criteria now stand at four**, three of them derived after 11-20:
a free licence that permits commercial use and derivatives; a photograph rather than a
logo (11-23); a description that actually names the venue (11-24); and — new today — a
**minimum of about 1600 px on the long edge**, matching what the repo has always used.

### Narrowing the 11-26 "sixth option"

11-26 proposed admitting venue-operator-published public-licence media as §3 option 2.
Today refines it. The option is worth having — this is the second time in four runs that
it came close — but as written it would have accepted this photo, and this photo should
not be accepted. If a human adopts it, require all of:

1. the KOGL (or equivalent) mark is **work-scoped** — a sentence naming the work, not a
   bare badge on a board template;
2. **no first-party channel contradicts it.** Cheap to check and decisive here: compare
   the agency press board, the `korea.kr` republication, and the operator's own footer;
3. the media meets the four acceptance criteria above, resolution included;
4. the photograph post-dates the venue's most recent renovation or relocation (11-26).

Rule 2 is the new one and it is the one that bites. A badge on a CMS template is a claim
about a *board*; what is needed is a claim about a *file*.

### Also measured this run

- **Fri 11-27 and Sat 11-28 both failed at `--max-turns 60`** (runs 45947467445 and
  46111832419, step `콘텐츠 작성`, `error_max_turns`). 11-28 was the Carousel named as the
  next token test, so the token is **still eight** code-190 holds, last tested
  **2026-11-18**; next possible test Wed **2026-12-02**. Four of the last five Carousel
  days died this way. Correction to 11-22/11-26: 11-21 and 11-25 leave no trace *in the
  repo* but are `conclusion: failure` in the Actions log, not green like 11-16.
- **Renderer still healthy.** `python3 scripts/cardnews.py content/2026-11-18-korea-coffee-price-en.json`
  → 7 slides, 1080 × 1350, exit 0, no errors.
- **ffmpeg is still absent on a stock runner** (`which ffmpeg` → nothing);
  `daily-content.yml:50` is still only `pillow 설치`. The 11-15 correction stands, so
  `reel.py` could not have run today even with compliant media.
- **No owner-supplied media has appeared.** Every file added to `assets/photos/` since the
  09-14 policy rewrite (8128750) was fetched by a pipeline run for a Carousel; still zero
  files with `asset_source: original` or `partner_licensed`, still no video or audio file
  in the repo.
- WebSearch works. WebFetch works on `khs.go.kr`, `korea.kr`, `kogl.or.kr`;
  `koreahouse.or.kr` returns `Socket is closed`, and both `kh.or.kr` board endpoints
  return "서비스에 일시적인 장애가 발생했습니다", which is why the §2 operation check below is
  incomplete.

### Not verified — do not reuse these as sourced facts

The run stopped at §3, so §2 was not completed to the standard PIPELINE.md requires.
Confirmed from official sources: the operator, the 2026-03-11 reopening, the renovation
scope, the reservation channel and phone number, the 고호재 brand. **Not** confirmed from
an official listing: that 한국의집/고호재 is operating **today**, current hours, closed days,
and the ₩30,000 1인 다과상 price — the only prices and hours found came from secondary
blogs and listings that disagree with each other, and both official endpoints were down.
Any future run that picks this venue up must redo §2 from scratch.

---
## 2026-11-26 (Thu), reel / bar — SKIPPED

Fifty-third consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. §0 checked first: `queue.json` holds **54**
items (41 `held`, 13 `published`) and **none is dated 2026-11-25 or 2026-11-26**, so
no same-day `pending`/`published` item existed; no ramp flag is set anywhere
(`grep -rn ramp` outside this file still hits only PIPELINE.md:29 and CONTENT.md:20,
i.e. the rules themselves). §1: `TZ=Asia/Seoul date` → Thu 2026-11-26 14:50 KST,
`%u` = 4 → **reel / bar**, Collab optional, which agrees with the prompt's format.
Stopped at §3 under §0 ("If rights ... cannot be verified, stop without adding a
queue item"). The day was in fact barred **twice over** — see the renderer section.

### NEW — the public-sector venue test: the best media candidate ever found here, of a building the venue no longer occupies

Every previous media test in this ledger probed a *third-party* rightsholder:
11-20 an unaffiliated photographer (CC BY-SA, excluded), 11-23 the right licence on a
142×72 trademark, 11-24 a correctly-licensed but non-venue-specific dish photo.
Thursday's bar pillar allows a test none of them could run, and it goes directly at
§3 **option 2** rather than option 3:

> If the venue's **own operator** is a public body that releases its material under a
> public licence, is the operator's photo of its own premises "venue/creator media
> with written permission"?

**The factual leg checks out, and more convincingly than anything before it.**

- **The venue is public-sector.** 전통주갤러리 (The Sool Gallery) is operated by the
  **Ministry of Agriculture, Food and Rural Affairs (농림축산식품부)** and the **Korea
  Agro-Fisheries & Food Trade Corporation (aT)** — confirmed both in English by
  The Korea Times, 2026-07-09, and in a MAFRA release describing it as "2015년에
  농림축산식품부와 한국농수산식품유통공사가 설립한 우리 술 소통공간".
- **The operators' own press release is KOGL Type 1.** `mcst.go.kr`
  `/site/s_notice/press/pressView.jsp?pSeq=14057` (MAFRA + MCST joint release,
  2015-02-10) states verbatim: *"…저작물은 「공공누리」 1유형(출처표시) 공공저작물
  자유이용허락 조건에 따라 이용할 수 있습니다."* **Type 1 permits commercial use and
  derivative works, requiring only attribution** — so it is strictly more permissive
  than the CC BY-SA file rejected on 11-20, and it carries **no**
  "제3자 저작권 있음" exclusion, which ministry pages often do.
- **The photo is real, and enormous.** The release embeds two images captioned
  "전통주 갤러리 내부 모습" (interior of the gallery). One was downloaded and measured
  with pillow this run: `K20150210143313526_EMB00000d140001.jpg`, **7360 × 4912**,
  **21.9 MB**, JPEG — an un-downsized camera original. Short edge 4912 against the
  ≥1080 minimum the 11-23 entry asked for; a photograph, not a logo or a map, which
  is the other 11-23 criterion. For scale, the best previous candidate (11-24) was
  2489 × 1659.

**And then it fails, on a test no previous entry had to apply: the photo is of the
wrong building.** The 2015 release opens the gallery **in Insa-dong**
("…문체부와 손 잡고 인사동에 '전통주 갤러리' 개소"). The gallery is no longer there.
It now operates at **18 Bukchon-ro, Jongno-gu**, on the ground floor of the
한식문화공간 이음 (Korean Food Culture Space "Eum"), and a **second branch opened
2026-07-10** on **B2 of Doota Mall, Dongdaemun**, opposite the DDP. A MAFRA release
confirms both are current, referring to September tasting-and-sales events at
"북촌(1호), 동대문 두타몰(2호)".

So presenting an eleven-year-old interior of a vacated address as The Sool Gallery
would be precisely the thing §3 exists to forbid — "Do not use a mood photo as if it
depicts the named place" — with the aggravating factor that it is not a mood photo
but a *specific wrong room*. A reader who went to Bukchon expecting it would be
misled. This is a §2/§3 failure on **currency**, and it is a **fifth** distinct
failure mode for the media hunt, after licence (11-20), absence (11-22), subject
(11-23, a trademark) and description (11-24).

**No KOGL-licensed photo of either current location was found this run.** Two
dead ends worth recording so the next run does not repeat them:

- the second embedded image, `K20150210143313526_EMB00000d140008.jpg`, is
  **unretrievable** — `curl` exits **52** (empty reply from server) on both a plain
  and a `-L` request, while its sibling on the identical path downloads fine;
- **MAFRA's press-release board is not searchable by plain GET.**
  `mafra.go.kr/bbs/home/792/artclList.do?srchColumn=sj&srchWrd=<term>` returns
  **HTTP 200** with a well-formed page containing **zero** article rows for both
  "전통주 갤러리" and "두타몰". The listing is evidently built client-side or by POST.
  A `site:mafra.go.kr` WebSearch did surface individual `artclView.do` releases, so
  that is the working route in.

**A classification caveat, in case a current-venue KOGL photo is found later.** Even
then, `asset_source` is a judgment call this agent will not make alone. KOGL Type 1 is
a *blanket public licence*, not a grant to this account; by the same reasoning the
11-20 entry applied to CC BY, labelling it `partner_licensed` would overstate the
relationship, which leaves `licensed_stock` and its Carousel-only clause. The
difference from 11-20 is real and worth weighing, though: there the licensor was a
stranger to the venue, whereas here **the licensor *is* the venue's operator**, which
is the substance §3 option 2 is reaching for.

**Recommended amendment — a sixth option, and the narrowest one yet.** Unlike the
11-24 proposal it does not loosen the stock rule for Reels at all:

> Extend §3 **option 2** from "venue/creator media with written permission" to
> "venue/creator media with written permission, **including a public licence granted
> by the venue's own operator** (e.g. KOGL Type 1, CC BY) **where the media depicts
> the venue's current premises**", recording `asset_source: partner_licensed`, and
> requiring the licence type, the publishing body, the source URL and the photo's
> date in `rights_note` and on the sources slide.

Why this is the safest of the six on the menu: it keeps the blanket prohibition on
stock-as-venue fully intact, it requires an affiliation between licensor and venue
that a stranger's CC BY file can never satisfy, and the explicit **currency** clause
is what today's candidate failed on — without it the amendment would have licensed
exactly the misleading post described above. It unblocks venue-specific Reels for
public-sector and publicly-funded venues (traditional-liquor galleries, municipal
markets, museum cafes, 찾아가는 양조장 breweries), which is a meaningful slice of this
account's beat, with no new photography and no partner negotiation. Still editorial,
so an unattended run will not make it.

### §2 research recorded (venue verified; hours and prices deliberately not)

Subject **The Sool Gallery / 전통주갤러리** — new for this pillar. Prior bar subjects
are Zest, Ahn Makgeolli, Bar Cham, MMS, Charles H., Alice Cheongdam, Soko Hannam,
Le Chamber and Gong Gan, so there is no dedup conflict. As-of date **2026-11-26**.

**Verified, and safe for copy:**

- Official name 전통주갤러리 (The Sool Gallery); **1호점** on the 1st floor of the
  한식문화공간 이음, **18 Bukchon-ro, Jongno-gu, Seoul** (across from the
  Constitutional Court, near Anguk station).
- Operated by **MAFRA + aT**; **established 2015** (MAFRA release; The Korea Times
  2026-07-09).
- **2호점 opened 2026-07-10** on **B2, Doota Mall, Dongdaemun**, opposite the DDP, a
  mall the ministry puts at ~14,000 visitors a day with a high share of foreign
  visitors (The Korea Times 2026-07-09; Newsis 2026-07-09).
- The second branch's stated programme: guided tasting sessions by flavour profile,
  **traditional-liquor cocktail** demonstrations aimed at younger drinkers, and
  pop-ups rotating breweries from around the country.
- Both branches were current as of a MAFRA release scheduling September
  award-winner tastings at "북촌(1호), 동대문 두타몰(2호)".

**Reported but NOT verified to §2 standard — must not appear in copy:**

- **Hours.** Seoul city citizen-reporter pieces give Tue–Sun 10:00–19:00 for the
  Bukchon branch, but the most recent confirmation is 2024/2025 and an older piece
  gives 10:00–20:00 for the previous Gangnam-era location. No official current
  listing was reachable this run.
- **Tasting format and cost.** "Free monthly rotating tasting, five people at a
  ㅁ-shaped bar in the centre of the gallery, reserved online and filling within
  minutes" is consistently reported; a ₩5,000 no-show deposit refunded on
  attendance appears in a 2023 piece only. Reservation is variously said to be via
  Naver (Gangnam era) and via the 한식진흥원 site (current). Unconfirmed.
- The count of liquors shown (≈300 displayed / ≈80 sampled and sold) comes from a
  neighbourhood guide, not the operator.

**A WebFetch gotcha:** `english.visitkorea.or.kr/svc/searchList.do?keyword=...`
returns **HTTP 404**; the English VisitKorea search path used by older notes no
longer resolves. Third-party mirrors expose what look like VisitKorea content IDs
(e.g. `3080695`) but the official detail URL for them was not recovered this run.

Nothing above was written as if the account visited. Useful English search phrase for
travellers: "Sool Gallery Bukchon traditional Korean liquor free tasting reservation".

### §3, re-derived for this subject

Option 1 **original — none.** `git log --name-status -- assets/` shows the newest
media is still `assets/photos/2026-11-18-korea-coffee-price-en.jpg`, added by the
11-18 pipeline run itself (ddd3ca6). The only human-added photo in repo history is
still `cheongildip-en.jpg` (392aefd, 2026-08-25), which predates the policy rewrite
and carries no stated provenance, so it cannot be claimed as `original` either. A
fresh `find` for `*.mp4 *.mov *.m4v *.webm *.mp3 *.wav *.m4a` across the tree still
returns **0 hits** — still no video or audio file in this repo at all.
Option 2 **written permission — unobtainable** by an unattended run, and the
public-licence variant tested above fails on currency (and needs a wording decision
besides). Option 3 **licensed stock — format-barred**: today is a Reel. Of **54**
files in `content/`, **14** are `policy_version: 2`, **all 14** are
`licensed_stock`, **all 14** are Carousels, and **zero** have ever carried
`original` or `partner_licensed`. The §3 gate has still never been cleared.

### The renderer: Carousel path clean, Reel path still dead on this runner

The day was barred twice, and the second bar is worth stating plainly because it
would survive any §3 amendment:

- `python3 scripts/cardnews.py content/2026-11-18-korea-coffee-price-en.json
  /tmp/rendertest` → **exit 0, 7 slides, every one 1080 × 1350**, no errors, pillow
  **13.0.0**. Rendered outside the repo, so nothing was committed. Per the 2026-09-14
  warning that renders must be *looked at* and not merely exit-code checked, slide 01
  was opened and inspected: photo-backed cover, English copy, headline and subline
  inside their boxes, no overflow or collision.
- `python3 scripts/reel.py …` → **`FileNotFoundError: [Errno 2] No such file or
  directory: 'ffmpeg'`, exit 1.** `which ffmpeg ffprobe` → both absent.
  `.github/workflows/daily-content.yml:50-51` is still only `pillow 설치` /
  `pip install --quiet pillow`. The 2026-11-15 correction stands: the Reel renderer
  itself is proven (2026-11-13, a real 1080×1920 / h264 / 22.2s MP4), but **the
  runner has never been provisioned for it**. So even with perfect media, §4's
  two-step would have failed today at step two.

### Publish side: a third cancelled token test, and Carousel days are now the fragile ones

Wed **2026-11-25** was named by the 11-24 entry as the next possible test of
`IG_ACCESS_TOKEN`. `git log --since=2026-11-24` returns exactly one commit — 098c555,
the 11-24 skip note — and `queue.json` has no 2026-11-25 item. So 11-25 produced **no
commit, no content JSON, no queue entry and no skip note**: the **third** silent miss,
after 11-16 and 11-21, and the **third** consecutive cancellation of the token test.
Diagnosable only from the Actions log, which this agent cannot read.

- Token status unchanged: **eight** consecutive code-190 holds (10-10, 10-17, 10-21,
  10-31, 11-04, 11-07, 11-11, 11-18), last tested **2026-11-18**. Last successful
  publish **2026-10-07 — 50 days ago**. Next possible test: Sat **2026-11-28**.
- Measured this run, and it reframes the priorities: of the **14** Carousel days from
  2026-10-08 to 2026-11-25, **9 were authored and 5 produced nothing** (10-14, 10-28,
  11-14 to the turn cap; 11-21 and 11-25 silently) — and **three of the last four**
  Carousel days produced nothing at all. The Reel blocker costs days that were never
  publishable anyway while the token is dead; the Carousel misses cost the only days
  that could have proved the token one way or the other. On current evidence
  **raising `--max-turns` and adding the §0 skip-note requirement are now worth more
  than any §3 amendment.**

### Verified working this run

- `TZ=Asia/Seoul date` → Thu 2026-11-26 14:50 KST, `%u` = 4 (§1).
- **WebSearch works**, English and Korean, standard and extended modes.
- **WebFetch works** on `mcst.go.kr` and `koreatimes.co.kr`. **New gotcha:**
  `english.visitkorea.or.kr/svc/searchList.do` → **HTTP 404**.
- **`curl` egress works** to `mcst.go.kr` and `mafra.go.kr`, including downloading a
  21.9 MB image. Two new gotchas recorded above (curl exit 52 on one sibling image;
  MAFRA's board search returning 200 with no rows).
- **Commons is empty for this pillar**, measured rather than assumed:
  `incategory:"Bars in Seoul"` → **0** files, with and without `haslicense:`;
  `incategory:"Drinking establishments in South Korea"` → **0**. Neither category
  exists; a namespace-14 search finds no Korean bar category at all. `Category:Soju`,
  `Category:Makgeolli` and `Category:Cocktails with soju` do exist, but those are
  drink categories, i.e. 11-24's non-venue-specific case, which is format-barred.
- `scripts/cardnews.py` renders 7 clean slides; `scripts/reel.py` fails on ffmpeg
  (both above).

### Unchanged asks for a human (none actionable by this agent)

1. **Re-authorize `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md). Eight code-190 holds, last
   tested 2026-11-18, last successful publish 2026-10-07 — **50 days**. Still the
   highest-value action, and three straight attempts to even re-test it have been
   cancelled by silent misses.
2. **Raise `--max-turns`** above 60 (`daily-content.yml:80`) and **add a one-line
   "record a skip note" requirement to §0.** Promoted above the Reel blocker this
   run: three of the last four Carousel days — the only format that can ship —
   produced nothing, and two of those were invisible from this repo.
3. **Unblock Reel days** by one of six now: drop original footage/photos into
   `assets/`; obtain written venue permission; restore a blanket stock allowance for
   Reels; move venue-specific days to Carousel; extend §3 option 3 to
   non-venue-specific editorial Reels (11-24); or **extend §3 option 2 to a public
   licence from the venue's own operator, with a currency clause** (this entry —
   narrowest, and the only one that unblocks *venue-specific* Reels without weakening
   the stock prohibition). Editorial, so an unattended run will not choose. If any is
   adopted, add the matching format check to `publish.py:validate_rights()`, which
   still accepts any `asset_source` for any format.
4. **Add an ffmpeg install step** to `daily-content.yml` (needs `workflows: write`);
   without it the first Reel fails at `reel.py` even with compliant media — verified
   again today.
5. **State the 2200-character caption cap** in PIPELINE.md §4 / CONTENT.md.

---

## 2026-11-24 (Tue), reel / local — SKIPPED

Fifty-second consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. §0 checked first: `queue.json` holds 54 items
(41 `held`, 13 `published`) and none is dated 2026-11-24, so no same-day
`pending`/`published` item existed; no ramp flag is set anywhere (`grep -rn ramp`
outside this file still hits only PIPELINE.md:29 and CONTENT.md:20, i.e. the rules
themselves). §1: `TZ=Asia/Seoul date` → Tue 2026-11-24 16:27 KST, `%u` = 2 →
**reel / local food**, Collab candidate, which agrees with the prompt's format.
Stopped at §3 under §0 ("If rights ... cannot be verified, stop without adding a
queue item").

### NEW — the local-food pillar is the first one where the media is substantively fine, and *only* the format clause blocks it

Three pillars had been tested against the 11-20 CC0/CC-BY amendment and all three
failed on the media itself: 11-20 (restaurant) found the right photo under the
excluded CC BY-SA, 11-22 (cafe) found no file at all, 11-23 (restaurant) found the
right licence on a 142×72 trademark. Tuesday's pillar is different, and the
difference matters for whoever decides the fix.

Measured this run against the Commons search API for 충무김밥 / chungmu gimbap:

- `chungmu gimbap haslicense:unrestricted` → **0** files.
- `chungmu gimbap haslicense:attribution` → **1** file.
- `충무김밥`, any licence → **7** files, including the first **video** file this
  ledger has ever turned up.

The one attribution-licensed file clears every acceptance criterion the previous
three runs derived:

- `commons.wikimedia.org/wiki/File:Korea-Tongyeong_food-Chungmu_gimbap-01.jpg`
- **CC BY 3.0** — attribution only, **not** share-alike, so the 11-20 licence
  filter passes and the adaptation/SA worry from that entry does not arise;
- **2489 × 1659**, short edge 1659, comfortably over the ≥1080 minimum the 11-23
  entry asked for;
- a real **photograph**, not a logo, map or signage crop — the 11-23 criterion;
- author **Junho Jung** (Flickr `phploveme`), source
  `flickr.com/photos/phploveme/3505721145`, dated 2009-05-04.

So for the first time the binding constraint is **not** the licence, the
resolution, or logo-vs-photograph. It is the Carousel-only clause in §3 option 3.

**One honest correction to that, found by WebFetching the file page rather than
trusting the filename.** The file's own *description* reads only "View of Tongyeong,
South Gyeongsang province, South Korea" (Korean: 대한민국 경상남도 통영시 풍경). It
names neither a venue **nor the dish** — "Chungmu gimbap" appears only in the
filename and the category tags. So this file would also fail the 11-20 amendment as
written, whose test is that *the file's own description identifies the named venue*.
That is a **fourth** distinct failure mode, and it suggests the amendment's test
should read "the file's description, filename or categories," because Commons
descriptions are routinely this thin.

But the amendment is the wrong lever for this pillar anyway, which is the actual
finding:

> A dish-focused local-food post does not need a file that names a venue. It needs a
> file that is honestly **not** venue-specific — and this one is exactly that. It
> depicts chungmu gimbap in Tongyeong and claims nothing about any particular shop.

That is textbook §3 **option 3** material: correctly licensed stock for a
non-venue-specific editorial piece, with no risk of the thing §3 actually forbids
(passing a mood photo off as the named place). It is blocked solely because option 3
ends in the word "Carousel" and Tuesday is a Reel. This is the case the 2026-09-15
entry predicted in the abstract — "even a dish-focused editorial angle cannot use
stock, because §3 option 3 permits stock only for a Carousel" — now confirmed
against a specific, verified, fully compliant file.

**So the cheapest fix for Tue/local is narrower than the 11-20 amendment and needs
no new acceptance criteria:**

> Extend §3 option 3 (and CONTENT.md's matching sentence) from "a non-venue-specific
> editorial **Carousel**" to "a non-venue-specific editorial **Carousel or Reel**",
> keeping `asset_source: licensed_stock`, keeping the "never presented as the actual
> venue" prohibition, and requiring author, licence and file URL in `rights_note`
> and on the sources slide.

This unblocks the dish-and-custom half of the Reel schedule (Tue/local, and
editorial angles on other days) without any new photography, any partner
negotiation, or any blanket stock allowance for venue-specific Reels — which should
stay blocked, because that is the prohibition with teeth. Still editorial, so an
unattended run will not make it.

The video file is **not** a usable escape hatch, for the record:
`File:(윰댕) 충무김밥 + 깍두기 꿀조합♥ 먹방♥.webm`, CC BY 3.0, is **640 × 360** — below
even 720p, let alone 1080×1920 — and it is a third-party YouTube mukbang, not
documentary footage of the dish or a venue. It fails the resolution criterion by a
wide margin. Worth noting only because the repo still contains no video at all and
this is the first candidate ever identified.

### §2 research recorded (dish level clears; venue level does not)

Subject **chungmu gimbap (충무김밥)** — new for this pillar. Prior local subjects are
cheongildip, yonggeumok, naeho naengmyeon, gugil ttarogukbap, geuyetnal chodang
sundubu, samdae gwangyang, imun seolnongtang, hankook jib and dongnae halmae
pajeon, plus the nationwide editorial Carousels, so there is no dedup conflict.

- **Carried by an official listing.** `english.visitkorea.or.kr` (VisitKorea,
  `rgnContentsView.do?vcontsId=85867`) covers chungmu gimbap and names Ttungbo
  Halmae Gimbap in Tongyeong's Jungang Traditional Market as a known spot for it.
- **Dish facts that are consistent across sources** and would have been safe in
  copy: Tongyeong was formerly named **Chungmu**, and the dish takes its name from
  the old name; the rice is rolled **plain, with no fillings**, and the toppings —
  seasoned squid and radish kimchi — are served **alongside** rather than inside;
  the standard explanation of why is that fillings spoiled quickly at sea, so
  separating them kept a sailor's meal from going off. Also reported, less firmly:
  a vendor named **Eo Du-i** popularized the dish at a 1980s government festival.
- **Not verified, so it must not appear in copy.** Which shop *originated* the dish
  is **contested** — guides variously credit Ttungbo Halmae Gimbap (325
  Tongyeonghaean-ro) and Chungmu Halmae Gimbap (129-1 Jung-ang-dong). Hours
  conflict (06:00–22:00 vs 06:00–00:00). No price was confirmable at all. A
  venue-specific post would have failed §2 on top of §3; the dish-focused angle is
  what the research actually supports, which is the same angle §3's format clause
  forbids.
- As-of date **2026-11-24**. Useful English search phrase: "Chungmu gimbap Tongyeong
  Jungang Market plain rice rolls squid". Nothing above was written as if the account
  visited.

### §3, re-derived for this subject

Option 1 **original — none.** `git log --name-status -- assets/` shows the newest
media is still `assets/photos/2026-11-18-korea-coffee-price-en.jpg`, added by the
11-18 pipeline run itself (ddd3ca6); no human has added media since the policy
rewrite. A fresh `find` for `*.mp4 *.mov *.m4v *.webm *.mp3 *.wav *.m4a` across the
tree still returns **0 hits** — there is still no video or audio file in this repo.
Option 2 **written permission — unobtainable** by an unattended run; and note the
CC BY grant above is a public licence from an unaffiliated photographer, not a
partner relationship, so labelling it `partner_licensed` would misstate the rights
basis (11-20). Option 3 **licensed stock — substantively satisfied but
format-barred**, as set out above. Of **54** files in `content/`, **14** are
`policy_version: 2`, **all 14** are `licensed_stock`, **all 14** are Carousels, and
**zero** have ever carried `original` or `partner_licensed`.

Tuesday is also a Collab-candidate day, and that path is closed too: §3 says a
Collab item must keep `collab_status: requested` and must not be queued as
`pending` until the partner accepts, while §5 requires `status: pending`. An
unattended run cannot obtain an acceptance, and CONTENT.md requires original or
partner-authorized media for Collabs regardless.

### Verified working this run

- `TZ=Asia/Seoul date` → Tue 2026-11-24 16:27 KST, `%u` = 2 (§1).
- **WebSearch works** (English and mixed English/Korean queries both usable).
- **WebFetch works on `commons.wikimedia.org`** and was decisive this run — it is
  what caught that the description names only the city. The 11-23 Michelin gotcha
  was not re-tested.
- **`curl` egress to the Commons API works**, including `list=search` with
  `haslicense:` and `prop=imageinfo&iiprop=extmetadata|size|url|mime`. The `sleep 2`
  between back-to-back calls and the empty-body tolerance are both still needed.
- **`scripts/cardnews.py` renders cleanly: exit 0, 7 slides, every one 1080×1350,
  no errors** (pillow **13.0.0**, run against
  `content/2026-11-18-korea-coffee-price-en.json` into `/tmp/rendertest` outside the
  repo, so nothing was committed).
- **`scripts/reel.py` still dies on ffmpeg:** `FileNotFoundError: [Errno 2] No such
  file or directory: 'ffmpeg'`, **exit 1**. `which ffmpeg` → not found, and
  `.github/workflows/daily-content.yml:50-51` is still only
  `pip install --quiet pillow`. Renderer proven 2026-11-13; runner still not
  provisioned.
- No silent miss to report: `git log --since=2026-11-23` shows 1d9ff7e, the 11-23
  skip note, and Mon 11-23 is accounted for in the ledger.

### Unchanged asks for a human (none actionable by this agent)

1. **Re-authorize `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md). Still eight consecutive
   code-190 holds (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11, 11-18), last
   tested **2026-11-18**; the next possible test is the Wed **2026-11-25** Carousel,
   i.e. tomorrow. Last successful publish **2026-10-07 — 48 days ago**. Highest
   value; not checkable by an agent.
2. **Unblock Reel days.** This run adds a fifth and cheapest option to the menu —
   extend §3 option 3 to non-venue-specific editorial **Reels** (above) — alongside:
   drop original footage/photos into `assets/`; obtain written venue permission;
   restore a blanket stock allowance for Reels; move venue-specific days to
   Carousel; or adopt the 11-20 CC0/CC-BY amendment with the 11-23 resolution and
   photograph-not-logo criteria plus the description/filename widening found today.
   Editorial, so an unattended run will not choose. If any is adopted, add the
   matching format check to `publish.py:validate_rights()`, which still accepts any
   `asset_source` for any format.
3. **Add an ffmpeg install step** to `daily-content.yml` (needs `workflows: write`);
   without it the first Reel fails at `reel.py` even with compliant media.
4. **Raise `--max-turns`** above 60 (`daily-content.yml:80`), and **state the
   2200-character caption cap** in PIPELINE.md §4 / CONTENT.md.
5. **Add a one-line "record a skip note" requirement to §0**, so a no-op day is
   visible from the repo rather than only from the Actions log (11-16 and 11-21).

---

## 2026-11-23 (Mon), reel / restaurant — SKIPPED

Fifty-first consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. §0 checked first: `queue.json` holds 54 items
and none is dated 2026-11-23, so no same-day `pending`/`published` item existed; no
ramp flag is set anywhere (`grep -rn ramp` still hits only PIPELINE.md:29 and
CONTENT.md:20, i.e. the rules themselves). §1: `TZ=Asia/Seoul date` → Mon 2026-11-23
13:34 KST, `%u` = 1 → **reel / restaurant**, Collab optional, which agrees with the
prompt's format. Stopped at §3 under §0 ("If rights ... cannot be verified, stop
without adding a queue item").

### NEW — the first numeric measure of the free-licence pool, and it bounds the 11-20 amendment

The 2026-11-20 entry proposed amending §3 to allow CC0/CC BY third-party media whose
description names the venue, and called it the fix that "unblocks all five Reel
days." 2026-11-22 narrowed that to "necessary but not sufficient" from one cafe
subject. This run measured the pool itself rather than one venue, for Monday's
restaurant pillar, straight against the Commons search API:

- `incategory:"Restaurants in Seoul" haslicense:unrestricted` → **8 files total**.
- `incategory:"Restaurants in Seoul" haslicense:attribution` → **12 files total**.

**Twenty freely-licensed files for the whole Seoul-restaurants category**, and the
contents are worse than the count suggests. Four are an unnamed 2007 set (`August
2007, restaurant in Seoul`, …`2`, …`3`, plus one of its toilets); three more are
unnamed Insadong storefronts (`Seoul-Insadong-Restaurant-01`,
`…-A restaurant entrance-01`, `…-Gruel shop-01`); the clearly identifiable ones are
chains or novelties — `Mcdonalds seoul.JPG`, `McDonald's Delivery Fleet.jpg`,
`Bored & Hungry exterior.jpg`, `Boeing 747 Restaurant Outside.jpg`. An unnamed
storefront is exactly the "mood photo standing in for the named place" that §3
forbids outright, so the amendment would not reach it: the amendment's own test is
that *the file's description identifies the venue*. The named, non-chain residue of
the entire category is roughly two files. That is the ceiling on what the licence
change can deliver for one pillar in one city, and it should be stated plainly to
whoever decides.

### NEW — the restaurant pillar fails the amendment on a *third* distinct ground

Subject chosen for §2 was **우래옥 / Woo Lae Oak**, Jung-gu — the oldest active
Pyongyang-naengmyeon house in Seoul, a Michelin Bib Gourmand listing, open since
1946. Commons holds **exactly one** file for it, and it is instructive:

- `File:우래옥(又來屋).png` — **CC BY 4.0** (`LicenseShortName: CC BY 4.0`,
  `LicenseUrl creativecommons.org/licenses/by/4.0`, `AttributionRequired: true`),
  `Artist: 우래옥`, `Credit: 우래옥 상표`, `DateTimeOriginal: 1969-07-05`. The licence
  is exactly the one the 11-20 amendment asks for, and the description names the
  venue.
- It is **142 × 72 pixels**, and it is a **trademark** — the restaurant's wordmark,
  not a photograph of the restaurant. It cannot fill a 1080×1920 Reel frame (it is
  13% of the frame's width), and a brand mark is not a depiction of the venue in the
  sense §3 means. There is also no evidence the Commons uploader held the rights to
  release a company's trademark, and a CC licence over a mark does not clear
  trademark use in the first place.

Three pillars have now been tested against the proposed amendment and all three
fail, each for a different reason, which is why this is worth recording rather than
repeating:

| Run | Pillar | Venue | Why the amendment would not have helped |
|---|---|---|---|
| 11-20 | restaurant | 안동장 | A real venue-named photo exists, but **CC BY-SA** — the licence 11-20 itself excludes |
| 11-22 | cafe | NUDAKE | **Zero files**; the non-SA fallbacks were 1024×768 or "Now closed" |
| 11-23 | restaurant | 우래옥 | Right licence, names the venue — but a **142×72 trademark**, not a photo |

So the honest recommendation to a human is now narrower still: if the amendment is
adopted, it needs **two acceptance criteria beyond the licence** — a minimum source
resolution (≥1080 on the short edge for a 1080×1920 Reel) and "a photograph of the
place, not a logo, map, menu scan or signage crop." Licence alone has not been the
binding constraint in two of the three tests.

### §2 research recorded (partial clear — see the caveat)

Done to PIPELINE.md §2 standard so the work is not lost. Subject **Woo Lae Oak
(우래옥)**, which is new: the restaurant pillar's prior subjects are onjium (×2),
mingles, le dorer (×2), balwoo gongyang, gogung jeonju, giwakang, yong fu jeju,
gosari express and sosuheon, so there is no dedup conflict.

- **Name and address**, consistent across every source: 우래옥 / Woo Lae Oak,
  **62-29 Changgyeonggung-ro, Jung-gu, Seoul 04546**, about one minute from Euljiro
  4-ga station (Lines 2/5). Phone +82 2-2265-0151.
- **Current operation**: carried by the **Michelin Guide Seoul** listing (Bib
  Gourmand) and by Korean listing/press coverage dated 2026. Opened **1946**;
  Wikipedia records a Pyongyang predecessor, 명월관.
- **Closed Mondays** — agreed by Michelin and the Korean listings, and worth noting
  because Monday is this account's restaurant-Reel slot. A Monday post telling
  travelers to go today would have been wrong on the one fact that matters most.
- **Not verified, so it must not appear in copy.** Hours conflict three ways
  (11:30–21:00 Michelin / 11:20–21:00 a 2026 Korean listing / 11:30–21:30 a 2022
  Seoul city media piece), and the naengmyeon price conflicts between **18,000 won**
  and **16,000 won** in sources of similar date. Reservation policy ("4+ guests, one
  week ahead" vs "two weeks ahead") is equally unsettled.
- **Caveat on the source quality, stated plainly:** `guide.michelin.com` is **not
  fetchable from this runner** — plain `curl` gets **HTTP 202** (bot challenge) and
  **WebFetch returns an empty body** on both the `/en/` and `/kr/ko/` paths. So the
  Michelin facts above come from search-result summaries, not from the page itself,
  and no official Seoul/VisitKorea tourism listing for this venue surfaced at all.
  Had §3 not stopped the run first, this would have needed one more pass on a
  fetchable official or booking source before anything shipped. **New gotcha for
  later runs: WebFetch "works" is not a global property — it works on
  visitseoul/visitgangnam/commons and fails closed, with an empty body rather than
  an error, on Michelin.** An empty body is easy to mistake for a page that says
  nothing.
- As-of date **2026-11-23**. Useful English search phrase: "Woo Lae Oak Euljiro
  Pyongyang naengmyeon Seoul". Nothing above was written as if the account visited.

### §3, re-derived for this subject

Option 1 **original — none.** `git log --name-status -- assets/` shows the newest
media is still `2026-11-18-korea-coffee-price-en.jpg`, added by the 11-18 pipeline
run itself; no human has added media since the policy rewrite. A fresh `find` for
`*.mp4 *.mov *.m4v *.webm *.mp3 *.wav *.m4a` across the tree still returns **0
hits** — there is no video or audio file in this repo. Option 2 **written permission
— unobtainable** by an unattended run. Option 3 **licensed stock — forbidden here**:
§3 confines it to a non-venue-specific editorial Carousel and CONTENT.md says it
"must never be presented as the actual venue." Today is a Reel and the constraint
binds on format, so no re-angling rescues it. Of **54** files in `content/`, **14**
are `policy_version: 2`, **all 14** are `licensed_stock`, **all 14** are Carousels,
and **zero** have ever carried `original` or `partner_licensed`.

### Verified working this run

- `TZ=Asia/Seoul date` → Mon 2026-11-23 13:34 KST, `%u` = 1 (§1).
- **WebSearch works** (English and Korean queries both returned usable results).
- **WebFetch is partial** — see the Michelin finding above.
- **`curl` egress to the Commons API works**, including `list=search` with
  `haslicense:` and `prop=imageinfo&iiprop=extmetadata|size|sha1`. The 11-22 gotcha
  reproduced: a `sleep 2` between back-to-back calls is still needed, and the parse
  must tolerate an empty body.
- **`scripts/cardnews.py` renders cleanly: exit 0, 7 slides, every one 1080×1350,
  no errors** (pillow **13.0.0**, run against
  `content/2026-11-18-korea-coffee-price-en.json` into `/tmp` outside the repo, so
  nothing was committed).
- **`scripts/reel.py` still dies on ffmpeg:** `FileNotFoundError: [Errno 2] No such
  file or directory: 'ffmpeg'`, **exit 1**. `which ffmpeg` → not found, and
  `.github/workflows/daily-content.yml:50-51` is still only
  `pip install --quiet pillow`. Renderer proven 2026-11-13; runner still not
  provisioned.
- No silent miss to report for the last cycle: `git log --since=2026-11-21` returns
  44c7a6a, the 11-22 skip note, and Sun 11-22 was a Reel day with no shippable
  format, so nothing is missing from the ledger between then and now.

### Unchanged asks for a human (none actionable by this agent)

1. **Re-authorize `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md). Still eight consecutive
   code-190 holds (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11, 11-18), last
   tested **2026-11-18**, next possible test the Wed **2026-11-25** Carousel. Last
   successful publish **2026-10-07 — 47 days ago**. Highest value; not checkable by
   an agent.
2. **Unblock Reel days**, and note this run narrows the menu: drop original
   footage/photos into `assets/`; obtain written venue permission; restore a stock
   allowance for Reels; move venue-specific days to Carousel; and/or adopt the
   CC0/CC-BY amendment — which, on three pillar tests, needs the resolution and
   photograph-not-logo criteria above and still only reaches a handful of files.
   Editorial, so an unattended run will not choose. If adopted, add the matching
   format check to `publish.py:validate_rights()`, which still accepts any
   `asset_source` for any format.
3. **Add an ffmpeg install step** to `daily-content.yml` (needs `workflows: write`);
   without it the first Reel fails at `reel.py:45` even with compliant media.
4. **Raise `--max-turns`** above 60 (`daily-content.yml:80`), and **state the
   2200-character caption cap** in PIPELINE.md §4 / CONTENT.md.
5. **Add a one-line "record a skip note" requirement to §0**, so a no-op day is
   visible from the repo rather than only from the Actions log (11-16 and 11-21).

---

## 2026-11-22 (Sun), reel / cafe — SKIPPED

Fiftieth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. §0 checked first: `queue.json` holds 54 items and none is
dated 2026-11-22, so no same-day `pending`/`published` item existed; no ramp flag is
set anywhere (`grep -rn ramp` hits only PIPELINE.md:29 and CONTENT.md:20, i.e. the
rules themselves). §1: `TZ=Asia/Seoul date` → Sun 2026-11-22 12:54 KST, `%u` = 7 →
**reel / cafe**, Collab optional, which agrees with the prompt's format. Stopped at
§3 under §0 ("If rights ... cannot be verified, stop without adding a queue item").

### NEW AND IMPORTANT — Sat 2026-11-21 is a second silent miss, and it cost the token test

The 2026-11-19 and 2026-11-20 entries both named Sat **2026-11-21** (Carousel /
local — the one format that can still ship) as the next real test of
`IG_ACCESS_TOKEN`. **That run produced nothing at all.** Measured this run:

- `git log --since=2026-11-20` returns exactly one commit, 0470820 (the 11-20 skip
  note). There is no 11-21 commit of any kind.
- `content/` has no `2026-11-21-*` file; `out/` has no 11-21 directory; `queue.json`
  is unchanged at 54 items, newest `2026-11-18-korea-coffee-price-en`.
- No skip note was written either.

So 11-21 is the **second known silent miss** after Mon 2026-11-16, and the first to
fall on a *shippable* day. Consequences, all of which change the state the previous
two entries recorded:

- **The token is still last-tested 2026-11-18**, not 11-21. The count stands at
  **eight** consecutive code-190 holds (10-10, 10-17, 10-21, 10-31, 11-04, 11-07,
  11-11, 11-18), not nine. The next possible test is the Wed **2026-11-25**
  Carousel.
- **Last successful publish is 2026-10-07 — 46 days ago** as of today.
- A Carousel day was lost to something other than the three known publish faults.
  Whether it was the turn cap (`--max-turns 60`, still unraised at
  `.github/workflows/daily-content.yml:80`), a scheduling miss, or a run that went
  green while committing nothing (the 11-16 failure mode) is **not determinable from
  this repo** — only from the Actions log. That is exactly the gap flagged on
  2026-11-17: §0 carries no skip-note requirement, so a no-op day leaves no trace
  here. Two silent misses in seven days moves ask 5 below up the list.

### §2 passed this run — today's failure is purely §3

Research was carried out to PIPELINE.md §2 standard so the work is not lost, and
unlike most entries in this ledger the verification actually cleared. Subject:
**NUDAKE (누데이크), Haus Dosan** — a dessert-led cafe, which fits Sunday's
cafe/dessert pillar.

- Official name and address, from the **Seoul city tourism listing** (official):
  Gentle Monster Haus Dosan, **50 Apgujeong-ro 46-gil, Gangnam-gu, Seoul 06020**,
  with "Nudake Café on B1". Hours **daily 11:00–21:00**, phone 1660-1010, nearest
  station **Apgujeong Rodeo (Suin-Bundang Line) Exit 5, 690 m**. The page was
  published 2023-06-28 and carries an **Edited Date of 2026-08-08**, so current
  operation is confirmed from an official listing within the last four months.
  `english.visitseoul.net/shopping/GentleMonsterHausDosan/ENPozt8oi`
- Corroborated by the **Gangnam district tourism listing** (official), which adds
  the one fact a traveler needs and the city page omits: the cafe is **"closed the
  first Monday of each month."** It names the signature item as the **Peak Cake**
  (matcha cream inside a squid-ink pastry shell) and places Nudake on B1 of House
  Dosan. Phone 070-4128-2125.
  `visitgangnam.net/en/places/nudake-haus-dosan-sweetness-between-art-and-gourmet`
- **Not verified, so it must not appear in copy:** the Peak Cake price (neither
  official listing gives one), and the 070 phone number, which the two Gangnam
  listings give inconsistently (…2125 vs …2126). A third-party aggregator pass on
  Fritz Coffee (Dohwa) was also run first and **discarded**: its hours conflicted
  three ways across trip.com/timeout/tablejourney with no official listing behind
  any of them, which is a §2 failure in its own right. Recorded so the next cafe run
  does not repeat it.
- As-of date **2026-11-22**. Useful English search phrase for travelers:
  "Nudake Haus Dosan Apgujeong dessert cafe". Nothing above was written as if the
  account visited.

As-of this entry the cafe pillar's published subjects are anthracite (×2),
hanyakbang, terarosa (×2), momos, onion anguk, hakrim dabang, suyeonsanbang,
sungsimdang, mido dabang plus six editorial Carousels; Nudake is new, so there is no
dedup conflict.

### NEW — the 2026-11-20 "fourth option" would NOT have unblocked today

This is the substantive correction this run adds. The 2026-11-20 entry proposed
amending §3 to permit third-party media under an irrevocable public licence (CC0 or
CC BY, **not** CC BY-SA) where the file's own description names the venue, and
presented it as the cheap fix that "unblocks all five Reel days." Measured against
an actual cafe-pillar subject, it is **necessary but not sufficient**:

- **For Nudake there is no freely-licensed photo at all.** Commons search returns
  **0 hits** for `Nudake`, **0** for `누데이크`, and **0 relevant** for `Haus Dosan`
  (the three hits are unrelated German-language PDFs). An amended §3 grants nothing
  where no file exists.
- **The venue-named Korean cafe photos that do exist are all the excluded licence.**
  `File:Hakrim Dabang 01.jpg` and `02.jpg` (author **Seefooddiet**, own work,
  2025-01-10, 3024×4032 and 4032×3024) and `File:Sungsimdang 2019.jpg` +
  `File:Sungsimdang display stand.jpg` (author **Trainholic**, own work, 2019-06-08)
  are **all CC BY-SA 4.0** — precisely the licence 11-20 ruled out, and note that
  Hakrim Dabang and Sungsimdang are both already published subjects here.
- **The non-SA, venue-named pool is effectively empty.** A `haslicense:
  attribution-only|unrestricted` sweep surfaced exactly two usable-looking
  candidates, and both fail for non-licence reasons:
  `File:Cafe Pascucci, Apgujeong-dong, Seoul, South Korea.jpg` is **Public domain**
  but is a 2006 chain-franchise photo at **1024×768** — below the 1080×1920 Reel
  frame, so it cannot fill it; and `File:Cafe Seoul 20190324 131853.jpg` is **CC0**
  but its own description ends "**Now closed**", which is a §2 current-operation
  failure before §3 is even reached.

So the honest version of the 11-20 recommendation is narrower: **CC0/CC BY coverage
of named Korean cafes is too thin to carry a venue pillar on its own.** Adopting the
fourth option is still worth doing — it is free and it would unblock the occasional
day where a good file happens to exist — but for the cafe pillar it has to be paired
with option 1 (owner photography) or option 2 (written venue permission), or the
venue days have to move to Carousel. Whoever makes the call should not expect the
licence amendment alone to produce five Reel days a week.

§3 as it stands today, re-derived for this subject: option 1 **original — none**
(`git log --name-status -- assets/` shows the newest photo is
`2026-11-18-korea-coffee-price-en.jpg`, added by the 11-18 pipeline run; no human
has added media since the policy rewrite). Option 2 **written permission —
unobtainable** by an unattended run. Option 3 **licensed stock — forbidden here**,
being limited to a non-venue-specific editorial Carousel; today is a Reel, and the
constraint binds on format, so no re-angling rescues it. Re-measured: of **54**
files in `content/`, **14** are `policy_version: 2`, **all 14** are
`licensed_stock`, **all 14** are Carousels, and **zero** have ever carried
`original` or `partner_licensed`. There is still **no video or audio file anywhere in
the tree** (`find` for `*.mp4 *.mov *.m4v *.webm *.mp3 *.wav *.m4a` → 0 hits).

### Verified working this run

- `TZ=Asia/Seoul date` → Sun 2026-11-22 12:54 KST, `%u` = 7 (§1).
- **WebSearch works.** **WebFetch works** on `english.visitseoul.net` and
  `visitgangnam.net` (both returned full structured listings).
- Plain `curl` egress to the **Commons API works** (`list=search`,
  `prop=imageinfo&iiprop=extmetadata` both returned licence metadata). **New gotcha:**
  called back-to-back in a shell loop it intermittently returns an **empty body**,
  which crashes a naive `json.load`. Put a `sleep 2` between calls and parse
  defensively — three of ten probes failed this way before the sleep was added.
- **`scripts/cardnews.py` renders cleanly: exit 0, 7 slides at 1080×1350, no
  errors** (pillow **13.0.0**, run against `content/2026-11-18-korea-coffee-price-en.json`
  into a scratch directory outside the repo, so nothing was committed).
- **`scripts/reel.py` fails exactly as predicted:** `FileNotFoundError: [Errno 2] No
  such file or directory: 'ffmpeg'` at `scripts/reel.py:45`, **exit 1**. This is the
  first time the stock-runner failure has been reproduced by running it rather than
  inferred from `which ffmpeg`. The 2026-11-15 correction stands:
  `.github/workflows/daily-content.yml:51` is still only `pip install --quiet pillow`,
  so the renderer is proven (2026-11-13) but **the runner is not provisioned** and the
  first Reel would die here even with compliant media in hand.

### Unchanged asks for a human (none actionable by this agent)

1. **Re-authorize `IG_ACCESS_TOKEN`** (CONNECT-GUIDE.md) — eight lost posts, **46
   days** without a publish. Still highest value. Not checkable by an agent; the
   token is a repository secret. Next possible test: Wed **2026-11-25**.
2. **Unblock Reel days.** Now four options, and per the measurement above the
   licence amendment is the cheapest but not self-sufficient: drop original
   footage/photos into `assets/`; get written venue permission; restore a stock
   allowance for Reels; move venue-specific days to Carousel; and/or adopt the
   CC0/CC-BY amendment as a supplement. Editorial, so an unattended run will not
   choose. If the amendment is adopted, also add the matching format check to
   `publish.py:validate_rights()`, which still accepts any `asset_source` for any
   format.
3. **Add an ffmpeg install step** to `daily-content.yml` (needs `workflows: write`),
   without which the first Reel fails at `reel.py:45` even with media.
4. **Raise `--max-turns`** above 60 (`daily-content.yml:80`), and **state the
   2200-character caption cap** in PIPELINE.md §4 / CONTENT.md.
5. **Add a one-line "record a skip note" requirement to §0.** Promoted this run:
   with 11-16 and now **11-21** both invisible from the repo, a no-op day is
   detectable only from the Actions log, and 11-21 silently cancelled the token test
   two entries had been waiting on.

---

## 2026-11-20 (Fri), reel / restaurant — SKIPPED

Forty-ninth consecutive Reel-day skip. No content JSON, no rendered output, no
change to `queue.json`. §0 checked first: `queue.json` holds 54 items and none is
dated 2026-11-20, so no same-day `pending`/`published` item existed. §1: `date +%u`
→ 5 → reel / restaurant / Collab candidate, which agrees with the prompt's format.
Stopped at §3 under §0 ("If rights ... cannot be verified, stop without adding a
queue item").

**NEW — the blocker is the format rule, not media scarcity, and that is now backed
by a verified example rather than asserted.** Every entry from 2026-09-14 onward
says "no compliant media exists." That is true only of *this repo*. Measured this
run: venue-accurate, commercially-reusable, third-party-licensed media of a
qualifying Friday restaurant exists publicly and is verifiable in a single WebFetch.

- `commons.wikimedia.org/wiki/File:Andongjang.jpg` — author **Seefooddiet**, own
  work, dated 2024-07-16, released under **CC BY-SA 4.0**, and the file's own
  description identifies it as 안동장 (安東莊), "a historic chinese restaurant in
  Seoul, South Korea."
- The venue checks out as a §2 subject: 서울 중구 을지로 124, near Euljiro 3-ga
  station, opened **1948**, third generation, and widely credited as the origin of
  굴짬뽕 (oyster jjamppong) — confirmed across siksinhot.com and polle.com listings.
  (Current hours were *not* confirmable from an official listing, which would have
  been its own §2 failure, but §3 decided it first.)

**Why that still does not clear §3, and why the run skipped anyway.** The honest
`asset_source` label for a photo taken by an unaffiliated Commons photographer is
`licensed_stock`: `original` is false, and `partner_licensed` would misstate the
rights basis because there is no partner — not the venue, not the photographer.
CONTENT.md limits `licensed_stock` to "an occasional editorial Carousel" and says it
"must never be presented as the actual venue"; §3 option 3 says the same. §3 option
2 ("venue/creator media with written permission") *could* be read to cover a
standing public CC grant from the media's creator, and that reading would let a Reel
ship today — but it only works by relabelling the single metadata field that exists
to record the rights basis. That defeats the gate instead of passing it, so an
unattended run will not take it. Widening the policy stays a human decision.

Second, narrower point for whoever makes that decision: **CC BY-SA is the wrong
licence to start with.** Share-alike plausibly makes a Reel built from the photo an
adaptation, which would put the post itself under SA. CC0 and CC BY files carry no
such term and Commons holds plenty of both, so this is a filter criterion, not an
obstacle.

**A fourth human fix, cheaper than the three in the 2026-09-15 entry.** Those three
(ship original photos, restore a blanket stock allowance, or move venue days to
Carousel) all assume media must be created, negotiated, or given up on. This one
does not:

> Amend §3 to permit third-party media under an irrevocable public licence (CC0 or
> CC BY — **not** CC BY-SA) on any format, *only* where the file's own description
> identifies the named venue; keep `asset_source: licensed_stock`; and require the
> author, licence and file URL in `rights_note` and on the sources slide.

That leaves both of §3's actual prohibitions intact — nothing is scraped from venue
social media, and no mood photo is passed off as the named place — while unblocking
all five Reel days (Mon/Tue/Thu/Fri/Sun) without the owner photographing anything.
If it is adopted, also add the matching format check to
`publish.py:validate_rights()`, which today accepts any of the three
`asset_source` values regardless of format (noted 2026-09-15 and still true).

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-11-20 Friday → §1 reel / restaurant.
- WebSearch works. WebFetch works on commons.wikimedia.org. Plain `curl` egress
  works (Commons API query returned the `Restaurants in Seoul` category listing).
- `scripts/cardnews.py` renders **7 slides at 1080×1350, exit 0, no errors**
  (re-run this session against `content/2026-11-18-korea-coffee-price-en.json`;
  pillow 13.0.0).

### Still standing, unchanged by this run

- **Token, top priority.** Eight straight code-190 holds; last tested 2026-11-18.
  Next real test is the Sat **2026-11-21** Carousel. Not checkable by an agent.
- **ffmpeg still not provisioned.** `which ffmpeg` → not found, and
  `.github/workflows/daily-content.yml` line 50 is still only `pillow 설치`. The
  renderer itself is proven (2026-11-13); the runner is not. Not re-tested here
  because the §3 gate stopped the run before any Reel needed building.
- `--max-turns 60` unraised; this lean skip run cleared it comfortably.
- §0 still carries no skip-note requirement, so a silent miss like 2026-11-16
  remains invisible from the repo alone.

---

## 2026-11-19 (Thu), reel / bar — SKIPPED

Forty-eighth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and still
decisive. Every number below was measured this run, not inherited from the
2026-11-17 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Thu 2026-11-19 13:54 KST, `%u` = 4 → **reel / bar**,
  Collab optional. No ramp flag exists in `queue.json` or any repo note (grepped
  this run: "ramp" appears only in PIPELINE.md:29 and CONTENT.md:20, i.e. the rules
  themselves, never as a set flag).
- §0: no `pending` or `published` queue item for 2026-11-19. Clear to proceed.
- §3 option 1 — **owner-supplied original: none.** `git log --name-status --
  assets/photos/` shows every one of the 14 photos added since the policy rewrite
  (8128750, 2026-09-14) was added by a pipeline run and is Carousel stock. The last
  human-added photo, `cheongildip-en.jpg` (392aefd), predates the policy.
- §3 option 2 — **written venue permission: unobtainable** by an unattended run.
- §3 option 3 — **licensed stock: available and legal, but forbidden here.** Stock
  is permitted only for a non-venue-specific editorial *Carousel*. Today is a Reel,
  so the exemption does not apply. The constraint binds on **format**, so no
  editorial re-angling rescues the day.

Stopped under §0: "If rights ... cannot be verified, stop without adding a queue
item." Re-measured this run and worth stating precisely, because it is the whole
blocker in one line: of the **54** files in `content/`, **14** carry
`policy_version: 2`, **all 14** of those carry `asset_source: licensed_stock`, and
**zero** have ever carried `original` or `partner_licensed`. The §3 gate has never
been cleared in the history of this repo.

**New measurement this run — there is no video or audio file in the repo at all.**
Previous entries established that no compliant *photo* exists. A `find` across the
whole tree for `*.mp4 *.mov *.m4v *.webm *.mp3 *.wav` returns **zero** hits. So the
Reel gap is not "a stock photo we may not use" — it is the total absence of moving
footage, and `assets/music/` is gitignored to `tracks.json` + `README.md`, i.e. the
registered tracks have no files either. A human dropping in photos alone still
leaves `reel.py` synthesizing its audio, as documented on 2026-09-15.

### Renderer: Carousel path verified again; Reel path would fail on this runner

- `python3 scripts/cardnews.py content/2026-11-18-korea-coffee-price-en.json
  <scratch>` → exit 0, **7 slides at 1080×1350**, no errors. Rendered to a scratch
  directory outside the repo, so nothing was committed. pillow 13.0.0.
- **`ffmpeg` and `ffprobe` are both ABSENT** on this runner, re-confirmed this run
  (`which` → nothing). `.github/workflows/daily-content.yml:50-51` is still only
  `pillow 설치` / `pip install --quiet pillow`. The 2026-11-15 correction stands
  unchanged: the Reel renderer is proven (2026-11-13, a real 1080×1920 / h264 /
  22.2s MP4), but **the runner is not provisioned for it**, so §4's two-step would
  die at `scripts/reel.py` today even if media appeared. The one-line workflow fix
  in the 2026-09-15 entry is still unapplied and still needs `workflows: write`,
  which this agent does not have.

### Publish side: the token blocker claimed an eighth item, 2026-11-18

The 2026-11-17 entry named Wed 2026-11-18 as "the next real test" of the token. It
ran, and it failed the same way. `2026-11-18-korea-coffee-price-en` was authored,
rendered and queued `pending` (ddd3ca6), the 19:00 KST publisher picked it up, and
it was **held** at **2026-11-19T03:45:36 KST** with `hold_reason:
publish_failed_manual_review` and OAuthException **code 190**, "session has been
invalidated" (`fbtrace_id AZnGr_CckiGBGmxpU5BmWy1`, commit 155b9f4).

- That is the **eighth consecutive code-190 hold**: 10-10, 10-17, 10-21, 10-31,
  11-04, 11-07, 11-11, 11-18. (10-24 sits inside that run of dates but was the
  caption-cap fault, not the token.)
- **Last successful publish is 2026-10-07 — 43 days ago** as of today. Eight
  finished, correct posts have been thrown away by this credential, nine in total
  since 10-10 counting the 10-24 caption-cap loss.
- `--max-turns 60` did **not** bite on 11-18: the run produced a complete item.
- Re-authorizing `IG_ACCESS_TOKEN` through Instagram Login (CONNECT-GUIDE.md)
  remains the **top-priority human action**. An agent cannot do it; the token is a
  repository secret. Note this is publish-side and does not affect today's
  decision, which is a §3 skip regardless.
- Minor, introduced by that commit: `queue.json` now ends **without a trailing
  newline** (155b9f4 shows `\ No newline at end of file`). Harmless to the parser,
  but it will show as noise in the next queue diff.

### Verified working this run

- `TZ=Asia/Seoul date` → Thu 2026-11-19, `%u` = 4 (§1).
- `WebSearch` works.
- `WebFetch` works, **with a new gotcha worth recording**: `theworlds50best.com`
  now **301-redirects to `the50.com`**, and WebFetch does not follow cross-host
  redirects — it returns the target for a second call. The redirected story page
  fetched fine; `the50.com/bars/best-in-asia/list/1-10` returns **404**, so the
  list-path URLs under the old host no longer resolve on the new one. Use the
  `/stories/News/...` pages, and expect one extra call per 50 Best URL.
- `scripts/cardnews.py` renders 7 slides cleanly (above). `scripts/reel.py` not
  exercised: no ffmpeg, and no media to feed it.

### Research done anyway — a ready bar candidate for whoever shoots first

Thursday is the bar pillar, so §2 research was carried out even though §3 closes
the day. It is recorded here so the work is not lost. **Asia's 50 Best Bars 2026**
was announced 2026-07-28 in Macau; Hope & Sesame (Guangzhou) took No. 1. **Seoul
placed four bars**: **Zest No. 2** (also The Best Bar in Korea, third straight
year), **Alice No. 13**, **Bar Cham No. 33**, **MMS No. 42**. Sources: Korea Times
2026-07-29 (`koreatimes.co.kr/lifestyle/travel-food/20260729/seoul-claims-4-spots-on-asias-50-best-bars-2026-zest-retains-no-2-ranking`),
Herald Corp (`biz.heraldcorp.com/article/10827855`) for the ranks 13/33/42, and the
official Destination Awards page for Best Bar in Korea. As-of date **2026-11-19**;
hours and addresses were **not** verified to §2 standard because the day cannot
ship — do that before use.

Two things follow for a human:

- All four already exist in this repo — `zest-seoul-en` (published 2026-08-25),
  `alice-cheongdam-en`, `bar-cham-en`, `mms-bar-en` (all `held`) — and all four
  photos are pipeline-fetched stock. So the obvious Reel is blocked not for lack of
  a subject but for lack of one authorized frame of any of them.
- The ranking angle would make a strong **non-venue-specific editorial Carousel**
  ("Seoul's four bars on Asia's 50 Best 2026, and what the list actually measures"),
  which §3 option 3 *does* permit. It does not fit Sat 2026-11-21 (local /
  neighborhood) but would fit a Wed cafe-or-bar slot or a human-chosen editorial
  day. Flagged, not queued: changing the weekly slot table is an editorial decision
  and §0 forbids an unattended run from inventing one.

### Unchanged asks for a human (none actionable by this agent)

1. **Re-authorize `IG_ACCESS_TOKEN`** — eight lost posts, 43 days without a
   publish. Highest value.
2. **Unblock Reel days** by one of: dropping original footage/photos into
   `assets/`; restoring a stock allowance for Reels in §3; or moving venue-specific
   days to Carousel. Editorial, so an unattended run will not choose.
3. **Add the ffmpeg install step** to `daily-content.yml` (needs `workflows:
   write`), without which the first Reel fails even with media.
4. **Raise `--max-turns`** above 60, and **state the 2200-character caption cap**
   in PIPELINE.md §4 / CONTENT.md.
5. **Add a one-line "record a skip note" requirement to §0** so a no-op day is
   detectable from the repo rather than only from the Actions log (2026-11-17).

---
## 2026-11-17 (Tue), reel / local — SKIPPED

Forty-seventh consecutive Reel-day skip, and the first entry that has to cover
**two** days: Mon **2026-11-16** was also a Reel day, it ran, it succeeded, and it
left **nothing behind** — no content JSON, no queue change and no skip note (see
below). So the 46th skip is recorded here retroactively and today's is the 47th.
No content JSON, no rendered output committed, no change to `queue.json` this run
either. The §3 media blocker is unchanged. Every number below was measured this
run, not inherited from the 2026-11-15 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Tue 2026-11-17 14:35 KST, `%u` = 2 → **reel / local
  food**, Collab *candidate*. The task prompt independently specified `reel`; the
  two agree.
- §0: **no `pending` or `published` item for 2026-11-17.** `queue.json` holds **53**
  entries (**13** `published`, **40** `held`, **0** `pending`) — unchanged from
  11-15, because nothing has been written since. Grepping the whole serialised
  queue for `2026-11-17` returns **zero** hits, so neither a slug nor a
  `publish_at` claims today, and `content/` has no `2026-11-17-*` file. Still **no
  ramp flag**: the union of all keys across all 53 entries is exactly `error,
  format, held_at, hold_reason, media_id, pillar, publish_at, published_at, slug,
  status`, and the only "ramp" matches in the repo remain the prose at
  CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag §1 says to respect.
- §3 option 1 (owner original): **empty.** Resolved every `assets/photos/`
  reference across all **53** `content/*.json`: **54** on disk, **54** referenced,
  **zero unreferenced** — so not one frame on disk is an unclaimed owner photo.
  (This is a small correction to the 11-15 entry, which reported 53 referenced and
  called `2026-09-16-korea-cup-rules-en.jpg` unreferenced. It *is* referenced —
  by `2026-09-16-korea-cup-rules-en.json`, which uses the `-cover` variant as its
  cover `bg_image` and the plain file elsewhere. The conclusion is unchanged and
  in fact slightly stronger.) `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff|cr2|arw` returns **zero**
  files, so there is no owner footage for a Reel either, and
  `git status --untracked-files=all` is **clean** — nothing was dropped in for this
  run.
- §3 option 2 (venue/creator media with written permission): **no paperwork
  exists.** Re-measured across all 53 content files: **13** carry policy v2 and
  **all 13** are `format: carousel` + `asset_source: licensed_stock`; the other 40
  predate the policy and carry no `asset_source` at all. The `(format,
  asset_source)` tally is exactly `{(carousel, licensed_stock): 13, (none, none):
  40}`. Zero files have ever carried `original` or `partner_licensed`. No file sets
  a `partner_handle`, and no file has a `collab_status` other than
  `not_requested`. Obtaining real permission means contacting a venue, which an
  unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel. Note the bar is on the
  **format**, not only the subject: even a non-venue-specific editorial *Reel*
  could not use stock, so there is no "editorial Reel" escape hatch. And Tuesday is
  a Collab *candidate* day, which CONTENT.md ("Media and rights") restricts to
  original or written-partner media — so today is blocked twice over.

So §0 applies and the run stops without a queue item. The three possible fixes
remain editorial and reserved for a human — see the 2026-09-15 entry.

### NEW — Mon 2026-11-16 ran, succeeded, and wrote nothing: a *silent successful* skip

This is a new failure mode and it is worth separating from the turn-cap misses,
because it does not look like a failure from any angle an automated check can see.
Run **43799347964**, created 2026-11-16T03:38:00Z, finished 03:44:50Z
(**6m50s**), conclusion **`success`**, every step green including `콘텐츠 작성`.
And yet `git log` has no 11-16 commit at all: HEAD is still
**624921a** ("skip: 2026-11-15 …"), measured this run with `git rev-parse HEAD`.
No content JSON, no queue change, **and no SKIPPED.md entry**.

The decision itself was almost certainly correct — 11-16 was a Monday Reel and the
§3 blocker above applied identically — so this is not a bad call, it is an
**unrecorded** call. That distinction matters for three reasons:

- **The skip ledger silently lost a day.** Without this entry the file would have
  jumped from "45th" on 11-15 to "46th" today, and the count of consecutive skips —
  the single number that tells a human how long this blocker has stood — would have
  been permanently one short.
- **It is invisible to every existing check.** The turn-cap misses (09-30, 10-03,
  10-14, 10-28, 11-14) at least show `conclusion: failure` in the Actions list. This
  one shows `success`. The watchdog, which only counts whether a run *exists*
  (watchdog.yml:24-28, see the 11-15 entry), was satisfied twice over.
- **It cost nothing and proves nothing.** Six minutes and fifty seconds of model
  time produced no artifact, so the run cannot be distinguished after the fact from
  one that never reached a decision.

Causes that were **ruled out** this run: not the turn cap (the run succeeded, and
`error_max_turns` appears nowhere in its log); not a push failure (no commit object
exists to have failed to push); not a DRY-RUN flag (the `DRY RUN 여부` env var is
present but **empty** on the 11-16 run's own recorded prompt, identical to today's,
and empty is not `true`). What remains is that the run reached the correct §3 skip
and then simply did not perform the §0 bookkeeping — PIPELINE.md §0 says "stop
without adding a queue item" and never says to write a skip note, so a literal
reading of §0 permits exactly what 11-16 did. **The repo convention of committing a
skip note lives only in `git log` and in this file, not in the source of truth.**

**Recommended human fix (flagged, not done — an agent should not edit the source of
truth on its own judgment):** add one line to PIPELINE.md §0 making the skip note
mandatory, e.g. *"When stopping under this section, append a dated entry to
SKIPPED.md recording which gate stopped the run, and commit it. Do not add a queue
item."* That turns a silent success into a committed artifact and makes a missing
day detectable by looking at the repo instead of the Actions log. A cheap companion
check: have the watchdog require that a Reel day produced *either* a queue item or
a new SKIPPED.md entry.

### Day-loss tally, restated with 11-16 included

Of the last **nine** scheduled content days, **three** produced no artifact of any
kind: 11-14 (Carousel, turn cap, `failure`), 11-16 (Reel, silent success, this
entry), and — for a different and legitimate reason — every Reel day produced no
*queue* item by design. Separating the two kinds of loss:

- **Carousel days lost to `--max-turns 60`: five** — 09-30, 10-03, 10-14, 10-28,
  11-14. `.github/workflows/daily-content.yml:80` still reads `--max-turns 60`.
  Raising it (120 is a safe start; `timeout-minutes: 30` at line 37 is the real
  ceiling and 11-14 used only 14 min) remains the **single highest-value human
  fix**, because it is the only known fault that blocks the format that can still
  ship. Today's run, for calibration, reached its §3 decision in roughly 20 turns.
- **Reel days lost to §3 media: 47 consecutive**, correctly and by design.
- **Days lost to missing bookkeeping: one, new** — 11-16, above.

### Publish side: unchanged, and the next real test is tomorrow

Nothing has been authored since the 11-11 Carousel, so nothing was due at 19:00 KST
on 11-16 and the publish run (**43947573894**, 2026-11-16T20:13:45Z) succeeded with
nothing to pick up — as did 11-15's. So the code-190 tally is still **seven**
(10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11), the newest `held_at` is still
**2026-11-12T02:49:50**, and the last successful publish is still
`2026-10-07-seoul-cafe-churn-en` — now **41 days** ago. Re-authorizing
`IG_ACCESS_TOKEN` through Instagram Login (CONNECT-GUIDE.md) is still the
top-priority human action and still impossible for an agent: it is a repository
secret. The item that will actually test it is whatever survives Wed
**2026-11-18** — tomorrow, a cafe Carousel, with a ready angle handed off below.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-11-17 (Tue), `%u` = 2.
- `scripts/cardnews.py` renders **7 slides at 1080×1350 with no errors** — run for
  real against `content/2026-11-11-korea-cafe-cup-rules-en.json` into a temp
  directory, so the renderer is proven on this runner without touching the
  committed `out/` tree. Pillow **13.0.0**.
- **WebSearch works. WebFetch works** — WebFetch verified on `segye.com`, which
  returned full article body including figures and quoted sentences.
- **`ffmpeg` is still missing** (`command -v ffmpeg` → nothing), and still not
  committed: `grep -n ffmpeg .github/workflows/daily-content.yml` returns nothing
  and line 50 is still just `pillow 설치`. `scripts/reel.py` would die here. Moot
  today (§3 stops first), but whoever ships the first Reel needs that step
  committed, which needs `workflows: write`.

### Hand-off for Wed 2026-11-18 (cafe Carousel) — the caveat is now closed

The 11-15 entry handed off the cafe contraction/consolidation split with one
load-bearing caveat: both headline counts came *through* outlets citing the NTS,
never from a second independent outlet or from source. **That caveat is now
narrower.** A third outlet, found and fetched this run, carries the same April 2026
figures and adds survival data the earlier pair did not have:

- Segye Ilbo, published **2026-10-09 05:00 KST**:
  [segye.com/newsView/20261009501247](https://www.segye.com/newsView/20261009501247)
  — "전국 커피음료점은 올해 4월 기준 9만3551곳으로 1년 전보다 1699곳 줄었다."
  That is **93,551 as of April 2026, down 1,699 (−1.8%) from 95,250**, a **second
  consecutive annual decline** — digit-for-digit the News1 (2026-06-07) figures,
  from a different outlet on a different date. Two independent outlets now agree on
  the same number, so it is safe to use **attributed to the outlets**.
- **New from the same piece, and a better hook than the raw count:** cafe survival
  rates, attributed to the NTS's *100대 생활업종 생존율* release of April 2025
  (2023 basis) — **1-year 83.5%, 3-year 53.2%, 5-year 34.6%**. The article's own
  framing: "카페 세 곳이 문을 열면 5년 뒤 영업을 이어가는 곳은 한 곳 정도라는
  의미다" — of three cafes that open, about one is still trading five years later.
  This is a *rate*, not a closure count, which is what keeps it clear of the ground
  10-07 (`seoul-cafe-churn`) and 11-11 already covered.

**Still true and still load-bearing:** `tasis.nts.go.kr` was **not** fetched this
run either, so nothing here is verified at source. Attribute to the outlet on the
sources slide, as 10-10 through 11-11 did. The consolidation contrast (big-5
discount chains from under 3,000 stores in 2020 to over 10,000 in 2025; Mega MGC
~4,400 by Aug 2026) is in the 11-15 entry and is still the recommended frame —
**fewer cafes, more cafe chains, one in three surviving five years.** Do not lead
with "cafes are closing."

Also still true: keep `caption` + hashtags under ~2000 characters against
`MAX_CAPTION = 2200` (measure before committing), source a non-venue-specific CC0
photo and verify the licence against the Wikimedia Commons `extmetadata` API for
the exact file, and **do not** build on the Starbucks `cagongjok` equipment ban
(covered by 09-23).

### Topic research for today's slot (not the blocker)

Recorded so the effort is not spent twice. Today's slot was local food, and the
angle that looked most promising is **착한가격업소** — the value-price shops that
local governments designate and list publicly, with set menu prices (kimchi stew
and kalguksu at ₩6,000, doenjang stew at ₩9,000 on Dongdaemun-gu's own 2026 list;
a Seoul city media piece from June 2026 covers a shop where every item is ₩6,000).
This is worth keeping because it is **structurally stock-eligible**: the subject is
a government scheme and a price list, not a venue, so it fits §3 option 3 on a
**Saturday local Carousel** without recommending anywhere. Park it as the backup
for **Sat 2026-11-21**, behind the origin-labelling board from the 2026-11-13 entry,
which is fully verified and still unconsumed. Caveat: the Dongdaemun-gu page is a
single district's list and the Seoul piece is five months old, so prices need
re-checking against the national 착한가격업소 listing before any number goes in
copy. A related inflation hook — kalguksu showing the steepest rise among Seoul
dining-out staples, per Korea Times — was found **undated** in search results and
is **not** usable until the publication date is confirmed.

---
## 2026-11-15 (Sun), reel / cafe — SKIPPED

Forty-fifth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
number below was measured this run, not inherited from the 2026-11-13 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Sun 2026-11-15 12:39 KST, `%u` = 7 → **reel /
  cafe-dessert**, Collab *optional*. The task prompt independently specified
  `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-15.** `queue.json` holds **53**
  entries (**13** `published`, **40** `held`, **0** `pending`); grepping the whole
  serialised queue for `2026-11-15` returns **zero** hits, so neither a slug nor a
  `publish_at` claims today, and `content/` has no `2026-11-15-*` file. Still **no
  ramp flag**: the union of all keys across all 53 entries is exactly `error,
  format, held_at, hold_reason, media_id, pillar, publish_at, published_at, slug,
  status`, and the only "ramp" matches in the repo remain the prose at
  CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag §1 says to respect.
- §3 option 1 (owner original): **empty.** Resolved every `assets/photos/`
  reference across all **53** `content/*.json`: **54** on disk, **53** referenced.
  The one unreferenced file is `2026-09-16-korea-cup-rules-en.jpg`, which is itself
  Carousel stock belonging to a policy-v2 item — not an unclaimed owner frame.
  `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff|cr2|arw` returns **zero**
  files, so there is no owner footage for a Reel either, and
  `git status --untracked-files=all` is **clean** — nothing was dropped in for this
  run.
- §3 option 2 (venue/creator media with written permission): **no paperwork
  exists.** Re-measured across all 53 content files: **13** carry policy v2 and
  **all 13** are `format: carousel` + `asset_source: licensed_stock`. Zero files
  have ever carried `original` or `partner_licensed`. No file sets a
  `partner_handle`, and no file has a `collab_status` other than `not_requested`.
  Obtaining real permission means contacting a venue, which an unattended run must
  not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel, and a Sunday
  cafe/dessert Reel is venue-specific by construction.

So §0 applies and the run stops without a queue item. The three possible fixes
remain editorial and reserved for a human — see the 2026-09-15 entry.

### NEW — Sat 2026-11-14 died on the turn cap, and it was the run that was ready

The fifth Carousel day lost this way, and the most expensive one. The 2026-11-13
entry handed it a **fully primary-verified** angle (the 29-item origin-labelling
board, checked against Seoul's own food-safety portal) precisely so the run would
be cheap. It still failed: run **43554040429**, 2026-11-14T03:55Z, **13m49s**,
failing step `콘텐츠 작성`, `Action failed with error: Claude execution failed:
Reached maximum number of turns (60)`. No content JSON, no queue entry, no skip
note — a silent miss, confirmed from the Actions log this run.

Carousel days lost to `--max-turns 60`: **09-30, 10-03, 10-14, 10-28, 11-14** —
five, against 13 lifetime published posts. `.github/workflows/daily-content.yml:80`
still reads `--max-turns 60`. Raising it (120 is a safe start;
`timeout-minutes: 30` at line 37 is the real ceiling and 11-14 only used 14 min of
it) remains the single highest-value human fix, because it is the only one of the
known faults that blocks the format that can still ship.

### NEW — the watchdog cannot recover a turn-cap failure, by design

Worth recording because it looked like a second failure on 11-14 and is not: the
watchdog *did* run (2026-11-14T07:04Z, after the pipeline had already failed) and
reported success without restoring anything. That is its specification, not a bug.
`.github/workflows/watchdog.yml:24-28` counts `daily-content.yml` runs created
since 00:00 UTC and re-dispatches only `if: steps.check.outputs.count == '0'`. It
tests whether a run **exists**, never whether it **succeeded**, so a run that
fires and dies on the turn cap satisfies it. PIPELINE.md §6's "the watchdog may
restore a missed content-generation run" is therefore true only for a *dropped*
GitHub schedule, not for a failed run.

Consequence: **every turn-cap failure is unrecoverable for that day.** The two
faults compound — the cap kills the Carousel, the watchdog declines to retry it.
The jq filter would need `select(.conclusion == "success")` (or `!= "failure"`)
added at watchdog.yml:27; the job already holds `actions: write`. Flagged, not
done: this agent's token has no `workflows: write`, and changing recovery
behaviour is a human call.

### Publish side: unchanged, and 11-14 produced no new evidence

Because 11-14 wrote nothing, nothing was due at 19:00 KST, and the publish run
(2026-11-14T16:29Z) succeeded in **15s** with nothing to pick up. So the code-190
tally is still **seven** (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11), the
newest `held_at` is still **2026-11-12T02:49:50** (the 11-11 Carousel), and the
last successful publish is still `2026-10-07-seoul-cafe-churn-en` — now **39 days**
ago. Re-authorizing `IG_ACCESS_TOKEN` through Instagram Login (CONNECT-GUIDE.md)
is still the top-priority human action and still impossible for an agent: it is a
repository secret. The next item that will actually test it is whatever survives
Wed **2026-11-18**.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-11-15 (Sun), `%u` = 7.
- `scripts/cardnews.py` renders **7 slides at 1080×1350 with no errors** — run for
  real this run against `content/2026-11-11-korea-cafe-cup-rules-en.json` into a
  temp directory, so the renderer is proven on this runner without touching the
  committed `out/` tree.
- **WebSearch works. WebFetch works** on `hankyung.com`; `news1.kr`'s AMP URL
  returns only headline and subheadline, not the article body.
- **`ffmpeg` is missing again.** The 2026-11-13 run proved the Reel path end to end
  only because it installed ffmpeg ad hoc in its own session — **no install step was
  ever committed**: `grep -n ffmpeg .github/workflows/daily-content.yml` returns
  nothing and line 50 is still just `pillow 설치`. `scripts/reel.py` would die here.
  Moot today (§3 stops first), but whoever ships the first Reel needs that step
  committed, which needs `workflows: write`.

### Hand-off for Wed 2026-11-18 (cafe Carousel) — the contraction/consolidation split

Two angles are now ready and neither needs fresh research. **11-21 (Sat, local):**
take the origin-labelling board from the 2026-11-13 entry — it is fully verified
and was never consumed. **11-18 (Wed, cafe):** the cafe-count angle below, which
this run upgraded from the "NOT yet primary-verified" state the 11-09/11-11
hand-offs left it in.

The numbers, all now attached to dated, attributed reports:

- **93,542** coffee/beverage businesses (커피음료점) nationwide **as of June 2026**,
  **down 1.5% YoY**, a **second consecutive annual decline** since June 2024.
  Attributed to 국세청 (NTS) by Hankyung, published **2026-08-31**.
  [hankyung.com/article/202608314344g](https://www.hankyung.com/article/202608314344g)
- **April 2026: 93,551**, down **1,699 (-1.8%)** from 95,250 in April 2025, after a
  **peak of 96,300 in April 2024**. News1, published **2026-06-07**.
  [news1.kr/economy/trend/6189108](https://www.news1.kr/economy/trend/6189108)
- The counter-movement, which is the actual story: the **big-5 low-cost chains went
  from under 3,000 stores in 2020 to over 10,000 in 2025**. As of April 2026 Mega
  MGC ~**4,000** stores (~**4,400** by August 2026), Compose ~**3,000**, 빽다방
  ~**1,800**. Seoul coffee *franchise* outlets were **6,766 in Q4 2025, down 368
  YoY** — so even the chain total fell in Seoul while the discount brands grew.
  Same Hankyung piece.
- Supporting cost pressure: coffee **import prices up 14%** with continued drought
  in Brazil; independent operators quoted that one discount brand opening nearby
  halves their sales. News1 subheadline, 2026-06-07.

**Frame it as the split, not the decline** — Korea has fewer cafes than two years
ago *and* more cafe chains, so the cafe a traveler walks past is likelier to be a
₩1,500 chain counter than it was in 2024. That framing is also what keeps the post
off ground already covered: **10-07 (`seoul-cafe-churn`) and 11-11 already used raw
closure counts**, so a post that leads with "cafes are closing" repeats them. Lead
with the consolidation contrast or drop the angle.

**Caveat, unchanged and load-bearing:** both headline counts still come *through
news outlets citing the NTS*, not from an NTS/TASIS release fetched directly —
`tasis.nts.go.kr` was **not** fetched this run. Re-verify at source before a number
goes in a caption, or attribute to the outlet in the sources slide. This pair
supersedes the 11-09/11-11 hand-off's "95,337 in Q1 2025, down 743 from 96,080",
which is a year older and a different reference period. One trap: a
`thecheck.co.kr` startup-info page carries an impossible "2028년 1분기" figure —
do not use that page.

Also still true: keep `caption` + hashtags under ~2000 characters against
`MAX_CAPTION = 2200` (measure before committing), source a non-venue-specific CC0
photo and verify the licence against the Wikimedia Commons `extmetadata` API for
the exact file, as 10-10 through 11-11 did, and **do not** build on the Starbucks
`cagongjok` equipment ban (covered by 09-23).

---

## 2026-11-13 (Fri), reel / restaurant — SKIPPED

Forty-fourth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
number below was measured this run, not inherited from the 2026-11-12 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Fri 2026-11-13 12:57 KST, `%u` = **5** → **reel /
  restaurant**, Collab **candidate**. The task prompt independently specified
  `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-13.** `queue.json` holds **53**
  entries (**13** `published`, **40** `held`, **0** `pending`). Grepping the whole
  serialised queue for `2026-11-13` returns **zero** hits — unlike 11-12, not even a
  `held_at` collision. `content/` has no `2026-11-13-*` file. Still **no ramp flag**
  anywhere: a regex for `"*ramp*"` keys across `queue.json` returns nothing, and the
  only "ramp" matches in the repo remain the prose at CONTENT.md:20 and
  PIPELINE.md:29 that *describe* the flag §1 says to respect.
- §3 option 1 (owner original): **empty.** Resolved every image reference across all
  **53** `content/*.json` against `assets/photos/`: **54** on disk, **54**
  referenced, **unused set = zero**, missing set = zero — no unclaimed frame is
  sitting in the repo. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff|tif|cr2|arw` returns
  **zero** files, so there is no owner footage for a Reel either. `git status
  --untracked-files=all` is **clean** — nothing was dropped in for this run. The last
  human-committed photo is still `cheongildip-en.jpg` (392aefd, **2026-08-25**),
  which predates the policy rewrite (8128750, 2026-09-14) by three weeks; every
  photo commit since is a `claude[bot]` Carousel-stock fetch.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — a post *about* licence
  types, not a licence grant. Obtaining real permission means contacting a venue,
  which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format, and today doubly so.**
  Stock is limited to "a non-venue-specific editorial Carousel". Today is a Reel, and
  the Friday `restaurant` pillar is a single-venue recommendation by construction, so
  the escape hatch is closed on both counts. Friday is also a **Collab candidate**,
  and §3 is stricter again there: a Collab "must use original or written
  partner-authorized media" (CONTENT.md, Media and rights), and a Collab item must
  stay held until `collab_status: accepted`, which needs a human operator because the
  Instagram Login integration cannot invite collaborators. So the Collab branch is
  not a way around the media gate; it is the same gate plus a second one.
- Rights audit across `content/`: the set of
  `(policy_version, format, asset_source)` triples is exactly
  `{(2, carousel, licensed_stock): 13, (none, none, none): 40}`. **Zero** files at any
  policy version carry `original` or `partner_licensed`, so no compliant Reel *input*
  has ever existed. For today's pillar specifically, the account's last `restaurant`
  Reel was `2026-09-13`; re-running one the pre-8128750 way — a stock photo as the
  cover with a disclosure buried in sources-slide prose, as `2026-09-03-charles-h-en`
  did — is exactly what the policy rewrite withdrew and is not available.

### NEW this run: the Reel render path works, measured end to end

This is the first positive measurement of the Reel path in **52 days** (the previous
newest was 2026-09-22) and it changes the standing framing in the header. Sequence,
exactly as PIPELINE.md §4 prescribes it:

```
sudo apt-get install -y ffmpeg                  → exit 0, ffmpeg 6.1.1-3ubuntu5
python3 scripts/cardnews.py content/2026-11-11-korea-cafe-cup-rules-en.json OUT
                                                → exit 0, 7 slides, all 1080×1350 RGB
python3 scripts/reel.py     content/2026-11-11-korea-cafe-cup-rules-en.json OUT
                                                → exit 0, <slug>_reel.mp4
```

`ffprobe` on the result: **h264, 1080×1920, 30/1 fps, 666 frames, 22.200 s, 7.70 MB**,
plus an **AAC 44.1 kHz mono** track. 9:16 confirmed by measurement, and 22.2 s sits
inside CONTENT.md's 15–30 s window. Audio is the **synthesised** pillar fallback, not
the licensed track: `reel.py` printed `! cafe: tracks.json 에 등록됐지만 파일이
없습니다 → assets/music/cafe.mp3`, which is correct and expected — `.gitignore`
excludes `assets/music/*` so the Incompetech mp3s are never in a fresh checkout. Per
assets/music/README.md a Reel that needs the licensed track must be built where the
mp3 exists; a CI-built Reel will always carry synth audio, which is copyright-safe.

Two mechanical traps found by hitting them, worth writing down because the next
person to ship a Reel will hit both:

1. **`reel.py` does not render its own slides.** Run against a fresh empty output
   directory it fails — with ffmpeg *absent* at `reel.py:45` (`FileNotFoundError:
   'ffmpeg'`, the error all seven previous entries recorded), and with ffmpeg
   *present* at `reel.py:65`, where ffmpeg itself reports `Error opening input file
   .../<slug>_01.jpg`. It consumes the JPGs `cardnews.py` leaves in
   `<out>/<slug>/`, so §4's two commands are a mandatory order into the **same**
   output directory, not a convenience. Earlier entries only ever saw trap 1 because
   ffmpeg was missing first, and so read the crash as the whole story.
2. **Probe the MP4 only after the process exits.** `ffprobe` run while `reel.py` was
   still writing reported `moov atom not found / Invalid data found`, on a file that
   was already 4.98 MB and finished valid at 7.70 MB. A render check that probes
   early will report a corrupt Reel that is in fact fine.

So ffmpeg remains a per-run setup step (2026-09-22 finding, now re-confirmed) and the
renderer is sound. **§3 media is the only thing blocking a Reel.**

### Also verified working this run

- `scripts/cardnews.py` on `content/2026-11-11-korea-cafe-cup-rules-en.json`:
  exit **0**, **7** slides, every one **1080×1350** RGB, opened and measured with
  Pillow afterwards rather than trusted on exit code (the 2026-09-17 lesson).
- **WebSearch works. WebFetch works** — see the Saturday hand-off below, which
  upgraded a fact the 11-12 entry explicitly flagged as unverified.
- `python3` **3.12.16** and Pillow **13.0.0** are present.
- `--max-turns 60` did not fire this run.
  `.github/workflows/daily-content.yml:80` still reads `--max-turns 60`, unraised.

### Publish side: no new evidence, by construction

Nothing shipped to the API since the 11-12 entry and nothing could have: 11-12 and
11-13 were both Reel skip days, so the 19:00 KST publisher had no due item to pick
up either evening. `queue.json` is byte-identical on the publish side — newest
`held_at` is still **2026-11-12T02:49:50** (the 11-11 Carousel), and the code-190
tally is still **seven** (10-10, 10-17, 10-21, 10-31, 11-04, 11-07, 11-11). Last
successful publish remains `2026-10-07-seoul-cafe-churn-en`, now **37 days** ago.
Re-authorizing `IG_ACCESS_TOKEN` through Instagram Login (CONNECT-GUIDE.md) is still
the **top-priority human action** and still not something an agent can do — the token
is a repository secret. Saturday 2026-11-14 is the next item that will actually test
it, and on current evidence it will be the eighth code-190 hold.

### Hand-off for Sat 2026-11-14 (local / neighborhood Carousel)

**The 11-12 hand-off stands and its one open item is now closed.** Angle unchanged:
the origin-labelling board on the restaurant wall. Read the 11-12 entry for the
framing — lead with enforcement scale, not the prison term.

The 11-12 entry said the labelled-item list was "**NOT yet primary-verified, do not
publish as-is**" because secondary guides disagreed and one contradicted itself. It
is now verified against a **government** source — Seoul's official food-safety
portal, [fsi.seoul.go.kr 음식점 원산지 표시](https://fsi.seoul.go.kr/front/M0000067/content/view.do)
— which gives the full list and the fine schedule:

- **29 items = 6 + 3 + 20**, confirming the count the 11-12 entry could not.
- **Livestock (6):** beef, pork, chicken, duck, lamb, goat (incl. dairy goat) —
  covering meat, packaged meat and processed meat products.
- **Agricultural (3):** rice (in 밥/죽/누룽지, incl. glutinous and brown);
  soybeans (두부류 excl. processed tofu and yuba, 콩비지, 콩국수); napa-cabbage
  kimchi, **labelled for both the cabbage and the chilli powder**.
- **Seafood (20):** olive flounder, Korean rockfish, red sea bream, loach, eel,
  webfoot octopus, mackerel, hairtail, pollack (excl. dried 황태/북어), squid,
  swimming crab, yellow croaker, tuna, monkfish, baby octopus, scallop, sea squirt,
  yellowtail, abalone, bluefin croaker. Plus **live seafood held in a tank** for
  cooking, which is covered on top of the 20. The last five were the 2023-07-01
  expansion from 15 species, so **any page still saying 15 or 12 is stale** — and
  several district-office pages are (Gangdong says 15, Seoul's welfare pages say 12,
  a 2013 Gunsan PDF says 16). Do not source the list from a district office.

**One correction to carry into the copy.** The 11-12 entry's "administrative fine up
to 10 million won" is the statutory *ceiling*, not what a restaurant actually faces.
The schedule for non-labelling is **₩300,000 / 600,000 / 1,000,000** by violation
count for each listed item, rising to **₩1m / 2m / 3m** for beef specifically;
labelling-*method* violations run ₩150,000–500,000, and ₩250,000–1.5m for beef. Live
seafood is the only line that reaches ₩10m (₩50,000–10,000,000). False labelling is
the serious one and is unchanged: **up to 7 years or ₩100m**. Two or more violations
in 2 years can also get the business **publicly named online** plus mandatory
education — a good, under-used slide fact.

**One dead link to skip.** The 해양수산부 release on the 15→20 expansion
(`mof.go.kr/doc/ko/selectDoc.do?docSeq=48425`) now **404s**; the expansion is
attested by the fsi.seoul.go.kr list above instead. Also still true from the 11-12
entry: `law.go.kr` serves statute **titles only** (client-rendered), so do not spend
turns there — and the 2026-10-22 delivery-app amendment is still sourced only to a
payments-industry explainer, so verify at 농식품부 or drop it; the post works without.

Carried forward unchanged from 11-12: the 농관원 Chuseok sweep figures (**7–23 Sept
2026**, **13,251** businesses inspected, **256** caught — **104** false labelling
referred for criminal charges, **152** non-labelling fined **₩35.87m** total, release
1 Oct 2026, [mafra.go.kr 579325](https://www.mafra.go.kr/bbs/home/792/579325/artclView.do)
and [578682](https://www.mafra.go.kr/bbs/home/792/578682/artclView.do)) — that is
still the cover stat. Keep `caption` + hashtags under ~2000 characters against
`MAX_CAPTION = 2200`, and source a non-venue-specific CC0 photo (an origin board, a
market meat counter, a generic restaurant interior) verifying the licence against the
Wikimedia Commons `extmetadata` API for the exact file, as 10-10 through 11-11 did.

Also still true from earlier entries: **do not** build on the Starbucks `cagongjok`
equipment ban (covered by 09-23) or on cafe closure counts (covered by 10-07 and
11-11's hand-off).

---

## 2026-11-12 (Thu), reel / bar — SKIPPED

Forty-third consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
number below was measured this run, not inherited from the 2026-11-10 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Thu 2026-11-12 13:45 KST, `%u` = 4 → **reel / bar**,
  Collab *optional*. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-12.** `queue.json` holds **53**
  entries (**13** `published`, **40** `held`, **0** `pending`). Grepping the whole
  serialised queue for `2026-11-12` returns exactly **one** hit, and it is the
  `held_at` timestamp of the *11-11* Carousel — **not** a `slug` or a `publish_at`,
  so it is not a same-day item and does not trigger §0. `content/` has no
  `2026-11-12-*` file. Still **no ramp flag** anywhere in the queue or repo notes;
  the only "ramp" matches remain the prose at CONTENT.md:20 and PIPELINE.md:29 that
  *describe* the flag §1 says to respect.
- §3 option 1 (owner original): **empty.** Resolved every image reference across all
  **53** `content/*.json` against `assets/photos/`: **54** on disk, **54**
  referenced, **unused set = zero**, missing set = zero — no unclaimed frame is
  sitting in the repo. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff|cr2|arw` returns **zero**
  files, so there is no owner footage for a Reel either. `git status
  --untracked-files=all` is **clean** — nothing was dropped in for this run.
  Separately re-confirmed against history: of the **14** files added to
  `assets/photos/` since the policy rewrite (8128750, 2026-09-14), **all 14** are
  pipeline-fetched editorial stock named for a Carousel slug. The last
  human-committed photo is still `cheongildip-en.jpg` (392aefd, **2026-08-25**),
  which predates the policy by three weeks.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — a post *about* licence
  types, not a licence grant. Obtaining real permission means contacting a venue,
  which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel, and the Thursday `bar`
  pillar is a single-venue recommendation by construction, so the escape hatch is
  closed on both counts. Swapping the day to a Carousel is one of the three
  editorial fixes in the 2026-09-15 entry and is explicitly reserved for a human.
- Rights audit across `content/`: the set of
  `(policy_version, format, asset_source)` triples is exactly
  `{(2, carousel, licensed_stock): 13, (none, none, none): 40}`. **Zero** files at any
  policy version carry `original` or `partner_licensed`, so no compliant Reel *input*
  has ever existed. Note what this implies for the one `bar` Reel the account has
  authored: `2026-09-03-charles-h-en` ran a stock bar photo as its `bg_image` cover
  and disclosed it only in sources-slide prose ("Cover photo is a licensed stock
  image of a bar, not a photo of this bar"). That disclosure pattern is exactly what
  8128750 withdrew, so re-running today's pillar the old way is not available.

### Verified working this run

- `scripts/cardnews.py` on `content/2026-11-11-korea-cafe-cup-rules-en.json`:
  exit **0**, **7** slides, every one **1080×1350** RGB, opened and measured with
  Pillow afterwards rather than trusted on exit code (the 2026-09-17 lesson).
- **WebSearch works. WebFetch works** — the Wikimedia Commons `extmetadata` API
  re-returned `License: cc0` for the 11-11 cover file, and `mafra.go.kr` article
  579325 returned a full press-release body.
- **New WebFetch datapoint: `law.go.kr` is useless to this pipeline.** Fetching
  `law.go.kr/법령/농수산물의원산지표시등에관한법률` returns the statute *title only* —
  the article text is client-rendered. Statutory figures must therefore be sourced
  from a 농관원/농식품부 press release or a ministry PDF, not from the statute page.
  Worth knowing before a future run burns turns on it.
- `python3` **3.12.16** and Pillow **13.0.0** are present.

### Re-confirmed: `scripts/reel.py` still cannot run here

`python3 scripts/reel.py content/2026-11-11-korea-cafe-cup-rules-en.json
/tmp/reelcheck2` → exit **1**, uncaught `FileNotFoundError: [Errno 2] No such file or
directory: 'ffmpeg'` at `scripts/reel.py:45`. `which ffmpeg` is empty on this runner
image. Identical to the 2026-11-06 / 11-08 / 11-09 / 11-10 measurements. Per the
2026-09-22 finding this is a per-run setup step rather than a true blocker — `sudo
apt-get install -y ffmpeg` succeeds here and `reel.py` then produces a valid
1080×1920 MP4 — but the Reel path has now been unexercised for **forty-three**
consecutive Reel days, so "it worked on 2026-09-22" is still the newest evidence
there is.

### Publish side: NEW evidence today — the seventh code-190 hold

Unlike 11-10, this run *does* carry new publish evidence, because 11-11 was a
Carousel that actually shipped to the API. `2026-11-11-korea-cafe-cup-rules-en` was
authored and rendered correctly off the 11-10 hand-off, then **held** at
**2026-11-12T02:49:50 KST** with `hold_reason: publish_failed_manual_review` and
OAuthException **code 190** (`fbtrace_id AwAKaH9ZaIvG-8NNUDYj2Ia`) — the same
"session has been invalidated because the user changed their password" message.

That makes **seven** code-190 holds (10-10, 10-17, 10-21, 10-31, 11-04, 11-07,
11-11) and moves the token blocker's last-tested date from 2026-11-08 to **today**.
It is not stale and it is not intermittent: **every** Carousel authored since 10-10
has died on it. Last successful publish is still `2026-10-07-seoul-cafe-churn-en`,
now **36 days** ago. Re-authorizing `IG_ACCESS_TOKEN` through Instagram Login
(CONNECT-GUIDE.md) remains the **top-priority human action** and is not something an
agent can do. Note the compounding waste: the authoring side is working — 11-04,
11-07 and 11-11 were all produced on schedule — and all three were thrown away at
19:00 KST by one expired credential.

`--max-turns 60` did not fire again this run;
`.github/workflows/daily-content.yml:80` still reads `--max-turns 60`, unraised.

**Caption cap: no longer drifting.** Measured across all 13 policy-v2 Carousels,
caption + hashtags runs 929, 1229, 1374, 1689, 1526, 1572, 1964, 2104, **2328**,
2051, 2110, 2069, **1915**. The 10-24 breach (2328) is still the only one over
`MAX_CAPTION = 2200`, and the last four runs have held 90–285 characters under it,
so the explicit budget the 10-25 entry asked for is being honoured in practice. The
10-25 recommendation stands anyway: the cap is still **unwritten** in PIPELINE.md §4
and CONTENT.md, so compliance currently depends on each run reading this file.

### Hand-off for Sat 2026-11-14 (local / neighborhood Carousel)

The 11-10 dessert-cycle hand-off was **consumed** by 11-11, so Saturday needs a new
angle. Researched and partly verified this run — a non-venue-specific editorial
topic, so §3 option 3 applies and it can ship:

**"The board on the wall tells you where your meat came from — and lying on it is a
7-year offence."** Korea's 원산지표시법 (Act on Origin Labelling of Agricultural and
Fishery Products) obliges *every* 일반음식점 / 휴게음식점 / 위탁급식소 / 집단급식소 to
post origin for a fixed list of items, which is why that small print board hangs by
the door of restaurants travelers eat in daily. Useful to an English audience
because it is a trust tool they can actually read: the country name is in the board
even when the menu is not.

Facts gathered, with their verification state:

- **Penalties — verified at an official source.** 농관원/농식품부 releases state false
  labelling (거짓표시) carries **up to 7 years' imprisonment or a fine up to 100
  million won**, while non-labelling or wrong-method labelling (미표시·표시방법 위반)
  carries an **administrative fine up to 10 million won**. Sources:
  [mafra.go.kr 579325](https://www.mafra.go.kr/bbs/home/792/579325/artclView.do),
  [mafra.go.kr 578682](https://www.mafra.go.kr/bbs/home/792/578682/artclView.do).
- **Enforcement scale — verified, and the strongest stat for a cover.** In a 17-day
  Chuseok sweep, **7 Sept – 23 Sept 2026**, 농관원 inspected **13,251** businesses and
  caught **256**: **104** for false labelling (referred for criminal charges) and
  **152** for non-labelling (fines totalling **35.87 million won**). Release dated
  1 Oct 2026, same mafra.go.kr/579325 URL above.
- **The labelled item list — NOT yet primary-verified, do not publish as-is.**
  Secondary guides agree on **6 meats** (beef, pork, chicken, duck, lamb, goat
  incl. dairy goat) and **3 agricultural items** (rice; napa-cabbage kimchi, which
  must carry origin for *both* the cabbage and the chilli powder — e.g. "배추김치
  (배추 국내산, 고춧가루 중국산)"; and soybeans for tofu/soy dishes), plus **20
  seafood species** for **29** total. One of those guides contradicts itself on the
  total within the same page. Confirm the list and count against the 농관원 고시 or a
  ministry PDF before it goes in a slide — and per the WebFetch note above, do not
  expect law.go.kr to serve it.
- **A live 2026 change worth one line.** An amendment effective **22 Oct 2026**
  requires delivery-app operators to notify listed restaurants of the origin-labelling
  rules and sanctions; the underlying duty on the restaurant is unchanged. Sourced
  only to a payments-industry explainer
  ([tossplace](https://tossplace.com/story/food_delivery_apps_origin)) — verify at
  농식품부 before using, or drop it, since the post works without it.

Angle guidance: lead with the 13,251-inspected / 256-caught enforcement figure, not
with the prison term — the useful message is "this board is checked", not "Korean
restaurants lie". Keep `caption` + hashtags under ~2000 characters against
`MAX_CAPTION = 2200`, and source a non-venue-specific CC0 photo (a restaurant origin
board, a market meat counter, or a generic Korean restaurant interior) the way 10-10
through 11-11 did, verifying the licence against the Wikimedia Commons `extmetadata`
API for the exact file as 11-11 did.

Also still true from earlier entries: **do not** build on the Starbucks `cagongjok`
equipment ban (covered by 09-23) or on cafe closure counts (covered by 10-07 and
11-11's hand-off).

---

## 2026-11-10 (Tue), reel / local — SKIPPED

Forty-second consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
number below was measured this run, not inherited from the 2026-11-09 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Tue 2026-11-10 14:04 KST, `%u` = 2 → **reel / local**,
  Collab *candidate*. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-10.** `queue.json` holds **52**
  entries (**13** `published`, **39** `held`, **0** `pending`); grepping the whole
  serialised queue for `2026-11-10` returns **zero** hits in either `slug` or
  `publish_at`, and `content/` has no `2026-11-10-*` file. Nothing to stop on. Still
  **no ramp flag** anywhere in the queue or repo notes — the only "ramp" matches
  remain the prose at CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag §1
  says to respect.
- §3 option 1 (owner original): **empty.** Resolved every image reference across all
  **52** `content/*.json` against `assets/photos/`: **53** on disk, **53**
  referenced, **unused set = zero**, missing set = zero — no unclaimed frame is
  sitting in the repo. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff|cr2|arw` returns **zero**
  files, so there is no owner footage for a Reel either. `git status
  --untracked-files=all` is **clean** — nothing was dropped in for this run.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — a post *about* licence
  types, not a licence grant. Obtaining real permission means contacting a venue,
  which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel, and the Tuesday
  `local` (local food) pillar is a venue/dish recommendation by construction, so the
  escape hatch is closed on both counts. Swapping the day to a Carousel is one of the
  three editorial fixes in the 2026-09-15 entry and is explicitly reserved for a
  human.
- Rights audit across `content/` is unchanged: the set of
  `(policy_version, format, asset_source)` triples is exactly
  `{(2, carousel, licensed_stock): 12, (none, none, none): 40}`. **Zero** files at any
  policy version carry `original` or `partner_licensed`, so no compliant Reel *input*
  has ever existed.

### Verified working this run

- `scripts/cardnews.py` on `content/2026-11-07-korea-old-shop-plaques-en.json`:
  exit **0**, **7** slides, every one **1080×1350** RGB, opened and measured with
  Pillow afterwards rather than trusted on exit code (the 2026-09-17 lesson).
- **WebSearch works. WebFetch works** on `koreaherald.com` (article 10550038 returned
  a full article body).
- `python3` **3.12.16** and Pillow **13.0.0** are present.

### Re-confirmed: `scripts/reel.py` still cannot run here

`python3 scripts/reel.py content/2026-11-07-korea-old-shop-plaques-en.json
/tmp/reelcheck` → exit **1**, uncaught `FileNotFoundError: [Errno 2] No such file or
directory: 'ffmpeg'` at `scripts/reel.py:45`. `which ffmpeg` is empty on this runner
image. Identical to the 2026-11-06, 11-08 and 11-09 measurements. Per the 2026-09-22
finding this is a per-run setup step rather than a true blocker — `sudo apt-get
install -y ffmpeg` succeeds here and `reel.py` then produces a valid 1080×1920 MP4 —
but the Reel path has now been unexercised for **forty-two** consecutive Reel days,
so "it worked on 2026-09-22" is still the newest evidence there is.

### Publish side: no new evidence today, by construction

`queue.json` carries **0** `pending` entries and 2026-11-09 was itself a Reel-day
skip, so the 19:00 KST publisher had nothing to pick up and produced no new token
evidence. The dead-token blocker stands exactly as last tested on **2026-11-08** (the
11-07 Carousel, held 2026-11-08T01:15:12 KST, OAuthException **code 190**,
`fbtrace_id AHyBd06xD_cDwGNXiT_kZD7`) — the sixth code-190 hold, last successful
publish **2026-10-07**. Re-authorizing `IG_ACCESS_TOKEN` through Instagram Login
(CONNECT-GUIDE.md) remains the **top-priority human action** and is not something an
agent can do. `--max-turns 60` did not fire again this run;
`.github/workflows/daily-content.yml:80` still reads `--max-turns 60`, unraised.

### Hand-off for Wed 2026-11-11 (cafe Carousel) — still the dessert-cycle angle

The 2026-11-08 entry's sourced Carousel angle (Korea's 2025–26 dessert cycle,
non-venue-specific so §3 option 3 applies) is **still unconsumed** — 11-09 and 11-10
both skipped as that entry predicted. Tomorrow is a Carousel, the one format that can
still be authored and rendered end to end. Start from that hand-off rather than
re-researching, re-verify each figure at its primary source, keep `caption` +
hashtags under ~2000 characters against `MAX_CAPTION = 2200`, and source a
non-venue-specific CC0 photo the way 10-10 through 11-07 did.

**One upgrade from this run: the NTS lead the 11-09 entry flagged *unverified* now has
numbers.** National Tax Service TASIS data puts registered coffee/beverage shops at
**95,337 in Q1 2025, down 743** from 96,080 a year earlier — reported as the first
decline since the series began, and the national counterpart to 10-07's Seoul-only
492-closure figure. A later Segye report gives **93,551 as of April 2026, down 1,699
YoY**, i.e. a second consecutive annual fall. **Caveat unchanged and important:** both
figures still came through news outlets citing TASIS, not the NTS release itself — the
primary TASIS table was *not* fetched directly this run, so re-verify at source before
either number goes in a caption, and note the Segye piece carries a 2026-10 publication
date against an April 2026 reference period. Sources:
[newsis](https://www.newsis.com/view/NISX20250526_0003189542),
[insideretail.asia](https://insideretail.asia/2025/05/27/cafe-boom-reverses-for-first-time-in-years-as-market-saturation-bites/),
[segye](https://www.segye.com/newsView/20261009501247).

Also unchanged from the 11-09 entry: **do not** build 11-11 on the Starbucks
`cagongjok` equipment ban — `korea-cafe-seat-time` (09-23) already covers that
seat-economics story.

---

## 2026-11-09 (Mon), reel / restaurant — SKIPPED

Forty-first consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
number below was measured this run, not inherited from the 2026-11-08 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Mon 2026-11-09 12:30 KST, `%u` = 1 → **reel /
  restaurant**, Collab *optional*. The task prompt independently specified `reel`;
  the two agree.
- §0: **no `pending` or `published` item for 2026-11-09.** `queue.json` holds **52**
  entries (**13** `published`, **39** `held`, **0** `pending`); grepping the whole
  serialised queue for `2026-11-09` returns **zero** hits, so neither a slug nor a
  `publish_at` claims today. Nothing to stop on. Still **no ramp flag**: the union of
  all keys across all 52 entries is exactly `error, format, held_at, hold_reason,
  media_id, pillar, publish_at, published_at, slug, status`, and the only "ramp"
  matches in the repo remain the prose at CONTENT.md:20 and PIPELINE.md:29 that
  *describe* the flag PIPELINE.md §1 says to respect.
- §3 option 1 (owner original): **empty.** Resolved every `photo`/`bg_image` key
  across all **52** `content/*.json` against `assets/photos/`: **53** on disk, **53**
  referenced, **unused set = zero**, missing set = zero — so there is no unclaimed
  frame sitting in the repo waiting to be used. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff|cr2|arw` returns **zero**
  files — no owner footage for a Reel either. `git status --untracked-files=all` is
  **clean**, so nothing was dropped in for this run.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — a post about licence
  types, not a licence grant. Obtaining real permission means contacting a venue,
  which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel, and the Monday
  `restaurant` pillar is a venue recommendation by construction, so the escape hatch
  is closed on both counts.

### Measured this run: the Reel format has never once been produced under policy v2

Worth stating plainly, because forty-one skip entries describe the blocker without
quantifying how total it is. Auditing `policy_version` / `format` / `asset_source` /
`rights_confirmed` across all **52** files in `content/`:

- **40** files (2026-08-25 → 2026-09-13) carry **none** of the four v2 rights keys.
  These are the pre-rewrite posts that relied on the mood-stock allowance 8128750
  removed; as the 2026-09-14 entry notes, none of them would be publishable today.
- **12** files carry `policy_version: 2`, and the set of `(policy_version, format)`
  pairs among them is exactly `{(2, 'carousel')}` — all twelve are Carousels, all
  twelve are `asset_source: licensed_stock`, all twelve `rights_confirmed: true`.
- **Zero** files in the repo, at any policy version, carry `asset_source: original`
  or `partner_licensed`.

So the §3 gate has never been cleared by anything. "The Reel path is unexercised" is
not merely a rendering observation (below) — no compliant Reel *input* has ever
existed either. The three editorial fixes in the 2026-09-15 entry remain the only
ways out, and all three are human decisions.

### Verified working this run

- `scripts/cardnews.py` on `content/2026-11-07-korea-old-shop-plaques-en.json`:
  exit **0**, **7** slides, every one **1080×1350** RGB, opened and measured with
  Pillow afterwards rather than trusted on exit code (the 2026-09-17 lesson).
- **WebSearch works.** **WebFetch works** on `koreaherald.com` — a full article body
  came back (article 10550038, the Starbucks Korea `cagongjok` equipment ban).
- `python3` **3.12.16** and Pillow **13.0.0** are present, as the prompt states.

### Re-confirmed: `scripts/reel.py` still cannot run here

`python3 scripts/reel.py content/2026-11-07-korea-old-shop-plaques-en.json
/tmp/rendercheck` → exit **1**, uncaught `FileNotFoundError: [Errno 2] No such file
or directory: 'ffmpeg'` at `scripts/reel.py:45` (`subprocess.run` inside `run()`,
called from `build_segment` at `reel.py:65`, from `build_reel` at `reel.py:244`).
`which ffmpeg` is empty on this runner image. Identical to the 2026-11-06 and
2026-11-08 measurements.

Per the 2026-09-22 finding this is a per-run setup step, not a true blocker — `sudo
apt-get install -y ffmpeg` succeeds here and `reel.py` then produces a valid
1080×1920 MP4 — but the Reel path has now been unexercised for **forty-one**
consecutive Reel days, so "it worked on 2026-09-22" is still the newest evidence
there is. `run()` should also fail with a readable message ("ffmpeg not found —
install it") instead of a bare traceback; the first run that ever gets past the §3
gate should not have to diagnose this too.

### Publish side: no new evidence today, by construction

Nothing was due at the 19:00 KST publisher on Sun 2026-11-08, because 11-08 was
itself a Reel-day skip and `queue.json` carries **0** `pending` entries. The
publisher therefore had nothing to pick up and produced no new token evidence. The
dead-token blocker stands exactly as last tested on **2026-11-08** (the 11-07
Carousel, held 2026-11-08T01:15:12 KST, OAuthException **code 190**, `fbtrace_id
AHyBd06xD_cDwGNXiT_kZD7`) — the sixth code-190 hold, last successful publish
2026-10-07. Re-authorizing `IG_ACCESS_TOKEN` through Instagram Login
(CONNECT-GUIDE.md) remains the **top-priority human action** and is not something an
agent can do; `refresh-token.yml` cannot help, because `refresh_access_token`
extends a live token rather than resurrecting an invalidated session.

`--max-turns 60` did not fire again this run. `.github/workflows/daily-content.yml:80`
still reads `--max-turns 60`, unraised; it stays worth raising as cheap insurance,
not as the first fix.

### Hand-off: the 2026-11-11 topic is already researched — do not redo it

The 2026-11-08 entry closes with a fully sourced Carousel angle for **Wed
2026-11-11 (cafe)** — Korea's 2025–26 dessert cycle, non-venue-specific so §3
option 3 applies. It is **still unconsumed**, since 11-09 and 11-10 are both Reel
days and will both skip. The 11-11 run should start from that hand-off rather than
re-researching: re-verify each figure at its primary source, keep caption +
hashtags under ~2000 characters against `MAX_CAPTION = 2200`, and source a
non-venue-specific CC0 photo the way 10-10 through 11-07 did.

Checked this run for overlap, since four cafe-pillar Carousels already exist and a
fifth must not repeat them: `korea-cup-rules` (09-16, reusable-cup discounts),
`korea-cafe-seat-time` (09-23, the 91-minute americano — this is the `cagongjok`
seat-economics story, so **the Korea Herald Starbucks-equipment article fetched
above is already covered; do not build 11-11 on it**), `seoul-cafe-churn` (10-07,
492 Seoul closures) and `korea-cafe-licence` (11-04, licence types). The dessert-cycle
angle is clear of all four. One adjacent lead surfaced and is flagged *unverified*:
National Tax Service data reported as the **first nationwide decline** in coffee-shop
count since the series began, which is a national counterpart to 10-07's Seoul-only
figure — if 11-11 prefers it, pull it from the NTS release itself, as the search hits
were aggregators.

---

## 2026-11-08 (Sun), reel / cafe — SKIPPED

Fortieth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. The §3 media blocker is unchanged. Every number below was
measured this run, not inherited from the 2026-11-06 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Sun 2026-11-08 12:08 KST, `%u` = 7 → **reel /
  cafe**, Collab *optional*. The task prompt independently specified `reel`; the
  two agree.
- §0: **no `pending` or `published` item for 2026-11-08.** `queue.json` holds **52**
  entries (**13** `published`, **39** `held`, **0** `pending`); no entry has a
  `2026-11-08` slug or `publish_at`. Nothing to stop on. Still **no ramp flag** in
  `queue.json` or repo notes — the only "ramp" matches are the prose at
  CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag.
- §3 option 1 (owner original): **empty.** Resolved every `photo`/`bg_image` key
  across all **52** `content/*.json` against `assets/photos/`: **53** on disk, **53**
  referenced, **unused set = zero**, missing set = zero. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff` returns **zero** files —
  no owner footage for a Reel either. `git status --untracked-files=all` is **clean**,
  so nothing was dropped in for this run.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — not a grant.
  Obtaining permission means contacting a venue, which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel, and the Sunday
  `cafe`/dessert pillar is a venue recommendation by construction, so the escape
  hatch is closed on both counts.

A note on one tempting non-escape, because this run's prompt pre-empted it: a
typography-only Reel cover would clear §3 by using no photograph at all, and it is
**not** an option. This is a food and venue account; the prompt states outright that
a typography-only cover "doesn't work here", and CONTENT.md's format standard asks
for original venue footage. Rendering text over a flat background to dodge the media
gate would satisfy the letter of §3 while producing something the account should not
post. The skip is the correct output.

### Verified working this run

- `scripts/cardnews.py` on `content/2026-11-07-korea-old-shop-plaques-en.json`:
  exit **0**, **7** slides, every one **1080×1350**, opened and measured with Pillow
  afterwards rather than trusted on exit code (the 2026-09-17 lesson).
- **WebSearch works.** **WebFetch works** on `koreatimes.co.kr` — a full article
  body came back, see the topic hand-off below.
- `python3` 3.12.16 and Pillow are present, as the prompt states.

### Re-confirmed: `scripts/reel.py` still cannot run here

`python3 scripts/reel.py content/2026-11-07-korea-old-shop-plaques-en.json
/tmp/rendercheck` → exit **1**, uncaught `FileNotFoundError: [Errno 2] No such file
or directory: 'ffmpeg'` at `scripts/reel.py:45` (`subprocess.run` inside `run()`,
called from `build_segment`, `reel.py:65`). `which ffmpeg` is empty on this runner
image. Identical to the 2026-11-06 measurement.

Per the 2026-09-22 finding this is a per-run setup step, not a true blocker — `sudo
apt-get install -y ffmpeg` succeeds here and `reel.py` then produces a valid
1080×1920 MP4 — but two things are worth a human's attention. First, the Reel path
has now been *unexercised* for forty consecutive Reel days, so "it worked on
2026-09-22" is the newest evidence there is. Second, `run()` should fail with a
readable message ("ffmpeg not found — install it") instead of a bare traceback; the
first run that ever gets past the §3 gate should not also have to diagnose this.

### Publish side: the dead token produced fresh evidence overnight

The token blocker is no longer last-tested 2026-11-04. Yesterday's Carousel,
`2026-11-07-korea-old-shop-plaques-en`, was authored, rendered and queued correctly
by the 11-07 run (commit 4f0d9d2), the 19:00 KST publisher picked it up, and it was
**held** at **2026-11-08T01:15:12 KST** with `hold_reason:
publish_failed_manual_review` and the same OAuthException **code 190** — "The
session has been invalidated because the user changed their password or Facebook has
changed the session for security reasons" (`fbtrace_id AHyBd06xD_cDwGNXiT_kZD7`).
That is the **sixth** code-190 hold (10-10, 10-17, 10-21, 10-31, 11-04, 11-07) and
`queue.json` now carries **39** held items against 13 published, last success
2026-10-07.

So the standing diagnosis holds exactly: re-authorizing `IG_ACCESS_TOKEN` through
Instagram Login (CONNECT-GUIDE.md) remains the **top-priority human action**, it is
not something an agent can do, and `refresh-token.yml` cannot help because
`refresh_access_token` extends a live token rather than resurrecting an invalidated
session. Everything the authoring side is still able to produce — Wed/Sat Carousels
— is being written correctly and then lost eight hours later at the final step.

Two sub-faults are *not* currently firing, which is worth recording so nobody fixes
the wrong thing first:

- **The caption cap is being respected.** `2026-11-07`'s `caption` + 8 hashtags
  measure **2069** characters against `MAX_CAPTION = 2200` — the item reached the
  Graph API and died on the token, not on `build_caption()`. The explicit budget
  recommended on 10-25 is working; keep it.
- **`--max-turns 60` did not fire.** `.github/workflows/daily-content.yml:80` still
  reads `--max-turns 60`, unraised, but the 11-07 Carousel run completed inside it.
  That is now three Carousel days in a row — 10-31, 11-04 and 11-07, each with a
  content commit (77ff22c, b0ef5c0, 4f0d9d2) — that cleared the cap. It stays worth
  raising as cheap insurance, not as the first fix.

### Hand-off: a researched Carousel topic for Wed 2026-11-11 (cafe)

§2 research ran before the §3 gate closed the day, so rather than discard it: the
next Carousel day is **Wed 2026-11-11, cafe pillar**, and Korea's 2025–26 dessert
cycle is a strong *non-venue-specific editorial* angle — it names no venue, so §3
option 3 applies and the day can actually ship. Sources found this run, with the
usual caveat that these are **leads for the 11-11 run to verify, not pre-verified
copy**:

- **The Korea Times / Hankook Ilbo, 14 January 2026** — "dujjonku" (두쫀쿠, Dubai
  chewy cookie) traced from the 2024 Dubai-chocolate trend into convenience stores
  and hotel dining. Fetched in full this run. Figures cited there: CU's kataifi
  chocolate chewy rice cake past **1.8 m units in three months** and Dubai-themed
  lines past **8.3 m** overall; GS25 past **1 m units** at a **97%** sell-through
  since October 2025; 7-Eleven's Kadayif Ball lifting dessert-category sales
  **250%** in 11 days; Emart24's two kataifi mochi lines past **180,000** units a
  month. Pierre Gagnaire à Séoul at Lotte Hotel Seoul served a dujjonku-inspired
  petit four, substituting Pailleté Feuilletine because kataifi had become hard to
  source — a nice concrete detail, and note it is a *past* seasonal menu.
- **Korea Credit Data, Q4 2025 small-business report** (via asiae.co.kr, 9 March
  2026) — bakery and dessert sales **+9.5%**, with an explicit warning that the
  fading dujjonku craze leaves small operators holding inventory. Private data, so
  attribute it to Korea Credit Data rather than presenting it as official.
- **Open Survey, Cafe Trend Report 2025** — over **40%** of consumers name bakery
  and dessert as a cafe-choice factor. Also private data.
- **MAFRA / KREI coffee industry analysis, 21 August 2026** — domestic coffee market
  past **KRW 3.7 trillion**; per Korea JoongAng Daily on the same dataset, roasted
  coffee overtook liquid coffee (KRW 1.1 tn in 2024) for the first time since the
  series began in 2018. This is the **official** anchor; pull the primary report
  from mafra.go.kr rather than relying on the summaries.
- **Rejected as unusable:** gitnux.org (aggregator, figures not traceable to a
  primary source) and the Expert Market Research / travel-blog pages. Do not cite.

The arc writes itself and needs no venue: a craze starts abroad, Korean
convenience-store R&D industrialises it in about ten weeks, hotels cite it, the
ingredient runs short, then the inventory bill arrives — with the official coffee
numbers underneath as the stable baseline. Whoever takes 11-11 should re-verify
every figure at the primary source, keep caption + hashtags under ~2000 characters,
and source the photo as a non-venue-specific CC0 frame the way 10-10 through 11-07
did.

---

## 2026-11-06 (Fri), reel / restaurant — SKIPPED

Thirty-ninth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
number below was measured this run, not inherited from the 2026-11-05 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Fri 2026-11-06 13:00 KST, `%u` = 5 → **reel /
  restaurant**, Collab *candidate*. The task prompt independently specified
  `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-06.** `queue.json` holds **51**
  entries (**13** `published`, **38** `held`, **0** `pending`); no entry has a
  `2026-11-06` slug or `publish_at`. Nothing to stop on. Still **no ramp flag** in
  `queue.json` or repo notes — the only "ramp" matches are the prose at
  CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag.
- §3 option 1 (owner original): **empty.** Resolved every `photo`/`bg_image` key
  across all **51** `content/*.json` against `assets/photos/`: **52** on disk, **52**
  referenced, **unused set = zero**, missing set = zero. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff` returns **zero** files —
  no owner footage for a Reel either. `git status --untracked-files=all` is **clean**,
  so nothing was dropped in for this run.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — not a grant.
  Obtaining permission means contacting a venue, which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** Stock is limited to "a
  non-venue-specific editorial Carousel". Today is a Reel, and the `restaurant`
  pillar is inherently venue-specific, so the escape hatch is closed on both counts.

Friday is additionally a **Collab candidate** day, which closes the gap a second
time: even with compliant media, §3 requires `collab_status: requested` and forbids
queueing the item as `pending` until a partner accepts — and an unattended run
cannot solicit that acceptance.

So §0 applies and the run stops without a queue item. The three possible fixes
remain editorial and reserved for a human — see the 2026-09-15 entry.

### Why this run did not ship a stock-photo restaurant Reel

Restating the 2026-11-05 finding because it still holds and nothing in code
prevents the breach: `validate_rights()` (scripts/publish.py:78) accepts
`asset_source: licensed_stock` for **any** `format`, so a stock-photo restaurant
Reel would have passed the publisher. It was not written because it would breach
PIPELINE.md §3 and CONTENT.md's "Generic stock must never be presented as the actual
venue" — it would show a stranger's photo of some other dining room as a named Seoul
restaurant. The policy/enforcement gap is the finding, not a licence to use it.

### Correction to the 2026-09-22 withdrawal: reel.py was exercised this run, and it fails

The 2026-09-22 note above withdrew the ffmpeg blocker and the 2026-11-05 entry could
not test it ("`scripts/reel.py` could not be exercised because there was no compliant
Reel to render"). **This run exercised it anyway**, against the existing
`2026-11-04-korea-cafe-licence-en` content, and recorded the actual failure:

```
File "scripts/reel.py", line 65, in build_segment -> run([...])
File "scripts/reel.py", line 45, in run -> subprocess.run(cmd, ...)
FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'
```

`command -v ffmpeg` returns nothing, and `daily-content.yml` installs **pillow only**
(line 50-51) with no ffmpeg step. The 2026-09-22 withdrawal is still *technically*
right — the install is available at runtime — but two things are worth recording:
`reel.py` has **no preflight and no graceful failure**, it dies with a raw
`FileNotFoundError` partway through segment building; and the `ffmpeg 설치` step
requested on 2026-09-15 **still has not landed** in `.github/workflows/`, which an
agent cannot push. So the day media is unblocked, the first Reel run will crash
unless it remembers to `apt-get install -y ffmpeg` first. Cheap human fixes: add the
workflow step, and/or add an ffmpeg check to `reel.py`'s entry point.

### §2 research was done and works; the blocker is media, not facts

Research was carried out before the §3 stop, so the blocker is confirmed to be media
alone. Candidate for whenever a human unblocks media — a **new 2026 Bib Gourmand**
restaurant, none of which this account has covered except Gosari Express
(`2026-09-07-gosari-express-en`):

- **Oilje (오일제)** — perilla-seed seaweed soup (*deulkkae miyeok-guk*) and rice
  cooked to order in a cast-iron/stone pot in an open kitchen. **29 Hangang-daero
  62da-gil, Yongsan-gu, Seoul.** Current operation confirmed by its live Michelin
  Guide listing (an official listing per §2). Michelin's English page states
  "Reservations are not available for this restaurant on our site", so hours are
  **unconfirmed** and must be checked on Naver before any copy claims them.
- Other new 2026 Bib entries in Seoul, uncovered: **Andeok** (beef *naengguksu* and
  *mandutguk*, Jongno-gu), **3rd Samgyetang** (Seocho-gu), **Sobakeeri Suzu** (Korean
  buckwheat soba; neighborhood not given in source).
- Bib Gourmand price cap: a full meal **under 45,000 KRW** (~$31) per person.
- Useful English search phrase for travelers: "Michelin Bib Gourmand Seoul under
  45,000 won".

Sources: Korea JoongAng Daily, "Michelin releases 2026 Bib Gourmand, adds 8 new
Korean restaurants", 2026-02-26; Michelin Guide restaurant listing for Oilje.
As-of date 2026-11-06. Search totals for the 2026 Bib list **conflict across
outlets** (51 Seoul vs. 71 Korea-wide vs. a 77/58 figure from a blog that appears to
predate the final release); the Michelin site/app is authoritative and the count was
deliberately **not** used as a fact here.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-11-06 Friday → reel / restaurant (§1).
- No same-day `pending`/`published` queue item (§0).
- **WebSearch works.** **WebFetch works** on koreajoongangdaily.com. WebFetch on
  `guide.michelin.com` returned an **empty document** (JS-rendered); the Oilje
  address came from the search index instead. Treat Michelin pages as search-only.
- **`scripts/cardnews.py` works:** re-rendered `2026-11-04-korea-cafe-licence-en` to
  a scratch directory — **7 slides, 1080×1350, exit 0, no errors** (pillow 13.0.0).
  Nothing was committed from this test.
- **`scripts/reel.py` is broken on this runner** — see the ffmpeg correction above.

### Still true: publishing is dead downstream of authoring

Unchanged and not re-tested this run (no item to publish). The last six Carousels
are all `held`; five carry the invalidated-token OAuthException code 190 and
`2026-10-24` carries the 2200-character caption cap. `2026-11-04-korea-cafe-licence-en`
was held 2026-11-05T02:54:43 KST on the same token error. Authoring a Reel today
would not have reached Instagram even if §3 had allowed it.

---

## 2026-11-05 (Thu), reel / bar — SKIPPED

Thirty-eighth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged. Every
claim below was measured this run, not inherited from the 2026-11-03 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Thu 2026-11-05 13:04 KST, `%u` = 4 → **reel / bar**,
  Collab *optional*. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-05.** `queue.json` holds **51**
  entries (**13** `published`, **38** `held`, **0** `pending`) and no entry has a
  `2026-11-05` slug or `publish_at`. Nothing to stop on. Still **no ramp flag** in
  `queue.json` or repo notes — the only "ramp" occurrences are the prose at
  CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag.
- §3 option 1 (owner original): **empty.** Resolved every `photo` and slide
  `bg_image` across all **51** `content/*.json` files against `assets/photos/`:
  **52** photos on disk, **52** referenced, **unused set = zero**. `git ls-files`
  filtered for `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff` returns
  **zero** files — no owner footage for a Reel either. The working tree is clean
  with `--untracked-files=all`, so nothing was dropped in for this run.
- §3 option 2 (venue/creator media with written permission): **no paperwork
  exists.** `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|
  incoming|upload|submission|footage` returns **9** paths, and all 9 are the
  `2026-11-04-korea-cafe-licence-en` slug matching on "licen" — not a grant.
  Obtaining permission means contacting a venue, which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** It is limited to "a
  non-venue-specific editorial Carousel"; today's slot is a Reel, and the `bar`
  pillar is inherently venue-specific.

So §0 applies and the run stops without a queue item. The three possible fixes
remain editorial and reserved for a human — see the 2026-09-15 entry.

### Why this run did not simply ship a stock-photo bar Reel

Worth stating plainly, because nothing in code would have stopped it.
`validate_rights()` (scripts/publish.py:78) accepts `asset_source: licensed_stock`
for **any** `format` — it does not encode §3's Carousel-only limit on stock. A
stock-photo bar Reel would therefore have passed the publisher and shipped. It was
not written because it would breach PIPELINE.md §3 and CONTENT.md's "Generic stock
must never be presented as the actual venue" — i.e. it would show a stranger's
photo of some other room as a named Seoul bar. The gap between the policy and its
enforcement is the finding here, not a licence to use it.

### §2 research was done and works; the blocker is media, not facts

Research was carried out before the §3 stop, so the blocker is confirmed to be
media alone. `Asia's 50 Best Bars 2026` (announced 2026-07-28, Wynn Palace, Macau)
puts **four** Seoul bars on the 1–50 list: **Zest** (No. 2, Cheongdam-dong, best in
Korea three years running), **Alice** (No. 13, Gangnam), **Bar Cham** (No. 33, a
restored hanok in Jongno, down from No. 6) and **M+MS** (No. 42, new entry).
Source: Korea Times, 2026-07-29, as-of date 2026-11-05.

Note for a future bar run: **all four are already covered** by this account —
`2026-08-25-zest-seoul-en`, `2026-09-05-alice-cheongdam-en`, `2026-08-29-bar-cham-en`,
`2026-09-01-mms-bar-en`. One outlet (Korea Stripes) reports eight Seoul bars rather
than four, presumably counting the 51–100 "bubbling under" list; that was not
resolved this run and should be checked against the official list before use.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-11-05 Thursday → reel / bar (§1).
- No same-day `pending`/`published` queue item (§0).
- **WebSearch works.** **WebFetch works** on koreatimes.co.kr.
- **`scripts/cardnews.py` works:** re-rendered `2026-11-04-korea-cafe-licence-en`
  to a scratch directory — **7 slides, 1080×1350, no errors** (pillow 13.0.0).
  Nothing was committed from this test.
- **ffmpeg is absent from the runner image again** this run (`ffmpeg -version`
  returns nothing). Per the 2026-09-22 withdrawal above this is a per-run install
  step, not a blocker, but `scripts/reel.py` could not be exercised because there
  was no compliant Reel to render in the first place.

### Still true: publishing is dead downstream of authoring

`2026-11-04-korea-cafe-licence-en` — the Carousel authored yesterday, the one format
that can still be written — was **held at 2026-11-05T02:54:43 KST** with the same
invalidated-token error (code 190) that took 10-10, 10-17, 10-21 and 10-31. So the
last successful publish remains **2026-10-07**. Authoring a compliant Carousel still
produces a held item; the token needs a human.

---

## 2026-11-03 (Tue), reel / local — SKIPPED

Thirty-seventh consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run, not inherited from the 2026-11-02 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Tue 2026-11-03 13:26 KST, `%u` = 2 → **reel / local**,
  Collab *candidate*. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-11-03.** `queue.json` holds **50**
  entries (**13** `published`, **37** `held`, **0** `pending`) and the string
  `2026-11-03` does not appear in it. Nothing to stop on. No ramp flag is set in
  `queue.json` or repo notes — the only occurrences of "ramp" are the prose in
  CONTENT.md:20 and PIPELINE.md:29 that *describe* the flag.
- §3 option 1 (owner original): **empty.** All **51** files in `assets/photos/` are
  referenced by one of the **50** `content/*.json` files (resolved every `photo` and
  every slide `bg_image`), so the unused set is **zero**. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|tiff` returns **zero** files, so
  there is no owner footage for a Reel either. The newest photos added (2026-10-31,
  10-24, 10-21, 10-17) are all editorial Carousel stock covers.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|footage` returns **zero** paths. Obtaining permission means
  contacting a venue, which an unattended run must not do.
- §3 option 3 (licensed stock): **barred for this format.** It is limited to "a
  non-venue-specific editorial Carousel"; today's slot is a Reel, and the `local`
  pillar on a Collab-candidate day is venue-specific. Also §3's Collab rule would
  hold the item at `collab_status: requested` regardless.

So §0 applies and the run stops without a queue item. The three possible fixes
remain editorial and reserved for a human — see the 2026-09-15 entry.

### Correction to the 2026-09-15 entry: policy-v2 metadata is no longer unimplemented

That entry recorded that **zero** of the then-40 `content/` files carried
`policy_version`, `asset_source`, `rights_confirmed` or `rights_note`. That is now
stale. Measured this run: **10 of 50** files carry **all four** fields. Every one of
the 10 declares `asset_source: licensed_stock` with `rights_confirmed: true`, a
specific per-photo `rights_note` (named photographer, licence, Wikimedia/Commons
file, verification date), and `format: carousel`.

The practical reading: policy v2 is implemented and being followed correctly, but it
has only ever been exercised in the **one** combination §3 permits — stock on an
editorial Carousel. The Reel blocker is therefore purely **media acquisition**, not
missing plumbing. Nothing in the authoring path needs fixing for a compliant Reel to
be written; the media simply does not exist in the repo.

### The dead token is confirmed fresher than the log claimed

The 2026-10-25 entry said the token blocker was "last-tested 10-17 and should still
be assumed to stand". It has since been tested twice more and still stands:
`2026-10-31-seoul-tourist-zones-en` was held **2026-11-01T00:41:00 KST** with
`hold_reason: publish_failed_manual_review` and OAuthException **code 190**, "The
session has been invalidated because the user changed their password". So the token
is dead as of **2026-11-01**, not 10-17. Re-authorisation remains a human step; the
monthly refresh cron cannot fix an invalidated session.

### The caption-cap drift reversed — the 10-24 lesson was applied

The 2026-10-25 entry predicted the next Carousel would also run over 2200. It did
not. Measured across the ten policy-v2 Carousels (caption + 2 + hashtags):

929, 1229, 1374, 1689, 1526, 1572, 1964, 2104, **2328 (held 10-24)**, **2051 (10-31)**

The 10-31 run came in **149 characters under** the cap, so the explicit budget
worked. The recommended human fix still stands and is still unapplied: neither
PIPELINE.md §4 nor CONTENT.md states the 2200-character cap, so the budget survives
only as advice in this file. `build_caption()` (scripts/publish.py:65-75) still
raises at *publish* time, hours after the run that could have fixed it.

### Still open: publish.py is more permissive than PIPELINE.md §3

Re-verified in source this run. `validate_rights()` (scripts/publish.py:78-93) skips
all rights checks when `policy_version < 2` (40 of 50 files), and for v2 content
accepts any `asset_source` in `{original, partner_licensed, licensed_stock}`
**regardless of `format`**. It does not encode §3's "stock only for a
non-venue-specific editorial Carousel" rule, so a stock-photo Reel would pass the
publisher while violating PIPELINE.md. It does correctly enforce the Collab gate
(`collab_status == "accepted"`).

### Verified working this run — the environment is sound

The blocker is editorial only. Everything mechanical works:

- `TZ=Asia/Seoul date` → 2026-11-03 Tuesday (§1).
- **WebSearch works.** **WebFetch works** (fetched `english.visitkorea.or.kr`
  successfully).
- `python3 scripts/cardnews.py` renders **7 slides at 1080×1350** with no errors
  (pillow 13.0.0).
- **ffmpeg is absent from the runner image but `sudo apt-get install -y ffmpeg`
  succeeded this run** (6.1.1-3ubuntu5), confirming the 2026-09-22 withdrawal of the
  ffmpeg blocker. With it, `scripts/reel.py` produced a valid **1080×1920, 22.2s**
  MP4 end-to-end. The only warning is the expected gitignored-music one
  (`local.mp3` absent → ffmpeg-synthesized audio).

Both renders were written to `/tmp`, not `out/`, to leave the tree clean.

---

## 2026-11-02 (Mon), reel / restaurant — SKIPPED

Thirty-sixth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run, not inherited from the 2026-11-01 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Mon 2026-11-02 12:10 KST, `%u` = 1 → **reel /
  restaurant**, Collab optional. The task prompt independently specified `reel`;
  the two agree.
- §0: **no `pending` or `published` item for 2026-11-02.** `queue.json` holds **50**
  entries (**13** `published`, **37** `held`, **0** `pending`) and the string
  `2026-11-02` does not appear in it. Nothing to stop on.
- §3 option 1 (owner original): **empty.** All **51** files in `assets/photos/` are
  referenced by one of the **50** `content/*.json` files (resolved every `photo` and
  every slide `bg_image`), so the unused set is **zero**. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|png|tiff` returns **zero** files,
  so there is no owner video for a Reel either. No human commit since **2026-09-14**
  (`git log` by author: 84 claude[bot], 60 github-actions[bot], 14 Steve, none of the
  latter since 09-14), and no human-added photo since `cheongildip-en.jpg` on
  2026-08-25 (392aefd), which predates the policy.
- §3 option 2 (venue/creator media with written permission): **no paperwork exists.**
  `git ls-files` filtered for `right|permis|licen|consent|partner|inbox|incoming|
  upload|submission|original|footage` returns **zero** paths. `git fetch --all` leaves
  `main` level with `origin/main` at 42a3bba, `main` is the only branch, tree clean —
  no new media channel appeared. Obtaining permission means contacting a venue, which
  an unattended run must not do. The Creative-Commons reading of option 2 was tested
  and rejected on 2026-11-01; not re-litigated here.
- §3 option 3 (licensed stock): legal and available, but restricted to a
  **non-venue-specific editorial Carousel**. The restriction binds on **format**, so
  the escape hatch of writing a venue-less editorial restaurant topic is closed too —
  it would still be a Reel. A fresh audit agrees: of 50 content files, **10** carry
  `policy_version: 2` and all ten are `('carousel', 'licensed_stock')`. **Zero** files
  anywhere declare `original` or `partner_licensed`.
- No ramp flag is set in `queue.json` or `.github/` (PIPELINE.md §1), so the ramp
  constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### CORRECTION — the last successful publish is 2026-10-07, not 2026-09-26

The 2026-11-01 entry states the account "has not [shipped] since 2026-09-26." That
is wrong, and it understates the account by one post. `queue.json` has **13**
`published` items and the newest is **`2026-10-07-seoul-cafe-churn-en`**, media_id
**17885158536504317**, posted 2026-10-08T02:22:59 KST. (The 2026-10-18 entry records
this correctly; the 11-01 entry contradicts it.) The 09-26 date is the *first*
success after the action-block run, not the last success.

This matters for the token timeline a human will reconstruct: the token **worked on
2026-10-07** and first failed on **2026-10-10**. So code 190 dates from somewhere in
10-08…10-10, which is consistent with a password change or forced session reset in
that window rather than a long-standing fault. Holds on code 190 since: 10-10,
10-17, 10-21, 10-31 (10-24 was the caption cap, not the token). Five items have been
held since the last success.

### The caption drift broke — the 10-25 budget advice worked, but only just

The 2026-10-25 entry predicted the caption would keep climbing past 2200 unless the
budget was made explicit. Measured across all ten policy-v2 Carousels this run
(`caption` + 2 + hashtags joined by spaces, i.e. what `publish.py:build_caption()`
concatenates):

| Date | total | | Date | total |
|---|---|---|---|---|
| 09-16 | 929 | | 10-10 | 1572 |
| 09-19 | 1229 | | 10-17 | 1964 |
| 09-23 | 1374 | | 10-21 | 2104 |
| 09-26 | 1689 | | 10-24 | **2328 — over** |
| 10-07 | 1526 | | 10-31 | **2051 — under** |

10-31 is the **first decrease since 09-16** and the first Carousel authored after the
cap was documented here, so the advice landed. But 2051 is only **149 characters**
under the limit, which is less headroom than 10-21 had before it went over. The
recommendation from 10-25 therefore still stands unchanged and is still a human fix:
state the 2200-character cap in PIPELINE.md §4 / CONTENT.md, or move
`build_caption()`'s length check into an authoring-time preflight so an over-length
caption fails the run that can still fix it.

### Restaurant-beat research, for whenever §3 opens — and two traps in it

The 2026-10-30 entry listed four uncovered Michelin subjects. Verified and expanded
this run from Asia Economy's English report on the **Michelin Guide Seoul & Busan
2026** announcement (5 March 2026, Signiel Busan), fetched this run:

- Three stars: **Mingles** (second consecutive year) — already covered (08-28).
- Two stars: **Mosu** (returned after a closure) and **Sosuheon** (promoted from one
  star). Ten two-star restaurants were awarded across Seoul and Busan; the article
  names only these two.
- New Seoul one stars: **Collage**, **Giwagang**, **Restaurant San**, **Sushi
  Kanesaka**. Promoted from Michelin-selected: **Gaggan by Choi Junho**,
  **Restaurant Jueun**, **Hakushi**. Busan: **Ledohé**.

Against the 11 existing `pillar: restaurant` posts (Onjium ×2, Mingles, Le DORER ×2,
Balwoo Gongyang, Gogung Jeonju, GiwaKang, Yong Fu Jeju, Gosari Express, Sosuheon),
the uncovered and newly-ranked set is **Mosu, Collage, Restaurant San, Sushi
Kanesaka, Gaggan by Choi Junho, Restaurant Jueun, Hakushi** — seven subjects, all
verifiable from an official listing, which satisfies §2 comfortably. The well is not
dry.

Two traps found while checking Mosu, both of which would have produced a false
statement in a published post:

1. **Mosu has two stars, not three.** A Daum/Hankyung headline still in search
   results calls it "Michelin 3-star Mosu Seoul." The 2026 guide gives it **two**;
   Mingles is Korea's only three-star. Do not take a star count from a headline.
2. **Mosu's Hannam address is stale.** It closed, then reopened in **March 2025** in
   Yongsan-gu — secondary sources give `4 Hoenamu-ro 41-gil, Yongsan-gu, Seoul
   04344`, near Grand Hyatt Seoul, and warn that older listings still show
   Itaewon/Hannam. **This address is not verified** — `guide.michelin.com`'s Mosu page
   returned an empty body to WebFetch this run, so no official listing was read.
   Treat the address as unconfirmed and re-verify from the venue or the Michelin
   listing before it is used in copy. The general lesson for §2: for any venue that
   has closed and reopened, an address found in pre-2025 coverage fails the
   "current operation" test even when the venue itself is fine.

Also unchanged from 10-30: **Sosuheon's existing 09-09 post predates its two-star
promotion** and may state the wrong star count. Worth a human check before reuse.

### Verified working this run

- `scripts/cardnews.py` renders **7 slides**, exit 0, each **1080×1350** — run on
  `content/2026-10-31-seoul-tourist-zones-en.json` into `/tmp/rendercheck`, outside
  the repo. **Nothing was committed from it.**
- `pillow` **13.0.0** present without installing anything.
- **WebSearch works.** **WebFetch works** on `asiae.co.kr` (returned the full 2026
  Michelin rating list). **WebFetch returned an empty body for
  `guide.michelin.com`** — a new data point; the Carousel days have relied on
  `commons.wikimedia.org`, which was last proven 2026-11-01.
- **`ffmpeg` still absent** from the runner image (`which ffmpeg` → nothing), and the
  `ffmpeg 설치` step requested on 2026-09-15 still has not landed in
  `daily-content.yml`. Per 2026-09-22 this is a per-run install, not a blocker; it was
  not installed today because the §3 gate fails upstream of §4, so `scripts/reel.py`
  was **not** exercised. Treat the MP4 path as last-proven 2026-10-29.
- `--max-turns 60` is still at `daily-content.yml:80`. This run stayed well inside it
  by batching each audit into a single `python3`/`git` call. **The next run that can
  produce anything is Wed 2026-11-04 (Carousel, cafe)** — it faces the turn cap, then
  the 2200-character caption budget, then the dead token.

### One note on this run's invocation

The operator prompt's `DRY RUN 여부:` field again arrived **empty** (same as
2026-11-01). Treated as not true, i.e. a live run, so this skip note is committed. No
content, queue or asset change was made either way. The prompt also instructed the
run to render seven slides and commit them alongside a content JSON; PIPELINE.md is
the stated source of truth and its §0/§3 gate fails before §4, so no content was
authored and nothing was rendered into the repo. The render path was proven
separately, to a temp directory, as recorded above.

---

## 2026-11-01 (Sun), reel / cafe — SKIPPED

Thirty-fifth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived from the repo this run, not inherited from the 2026-10-30 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Sun 2026-11-01 12:00 KST, `%u` = 7 → **reel / cafe**,
  Collab optional.
- §0: no `pending` or `published` queue item for 2026-11-01. 50 queue entries, the
  newest being the 10-31 Carousel (`held`). Nothing to stop on there.
- §3 option 1 (owner original): still nothing. `git log --author=steve.seil.oh`
  shows **no human commit since 2026-09-14** and no human-added media since
  `assets/photos/cheongildip-en.jpg` on 2026-08-25 (392aefd), which predates the
  policy. All 51 files in `assets/photos/` were fetched by pipeline runs.
- §3 option 2 (venue/creator media with written permission): unobtainable by an
  unattended run — see the new finding below for the one route that looked open.
- §3 option 3 (licensed stock): legal and available, but limited to a
  **non-venue-specific editorial Carousel**. Today is a Reel, so it is closed.
  CONTENT.md "Media and rights" agrees independently: "Venue-specific Reels and
  Collabs must use original or written partner-authorized media."

### NEW — the Creative Commons route was checked properly and does not open §3

Previous entries asserted option 2 was unobtainable without testing it. This run
tested the strongest version of it: a third-party photo under a standing public
license, which is arguably "written permission" already granted. Searched
Wikimedia Commons and government open-license galleries. What exists:

- `File:Coffee_Prince_interior.JPG` on Commons — interior of the first Coffee
  Prince shop, Hongdae, Mapo-gu. **CC BY-SA 3.0 Unported**, author "Michaela den"
  (own work), shot **2012-09-20**.
- Mapo-gu's tourism gallery (600+ photos) is **KOGL/Public Nuri Type 1** — free
  commercial use with attribution. Busan's tourism archive has Type 0 images.
  Both are real, usable licenses.

So compliant *licensing* is genuinely obtainable. It still fails, for two
independent reasons, and the second is the load-bearing one:

1. **This candidate also fails §2.** A 2012 interior photo cannot honestly
   illustrate the venue in 2026, and Coffee Prince's current operation was not
   verified. §2 requires current operation; §3 forbids presenting a photo as a
   place it no longer depicts.
2. **A stranger's CC photo is option 3, not option 2.** "Venue/creator media with
   written permission" most plausibly means media from the venue or a creator the
   account has an exchange with. A Commons upload or a district tourism gallery is
   third-party licensed media — exactly what option 3 describes, and option 3 is
   Carousel-only. Reading it into option 2 would route around the restriction the
   owner added deliberately: 8128750 (2026-09-14) **removed** the previous §4
   allowance for mood-matched Unsplash stock. An unattended run reinstating that
   by reinterpretation would be overriding the source of truth on its own
   judgment, which §0 and CONTENT.md both forbid.

**For a human this is the cheapest of the three fixes in the 2026-09-15 entry.**
KOGL Type 1 and CC BY are commercially usable with attribution, and the pipeline
already renders an attribution line on the sources slide. If the intent is that
publicly licensed media which *genuinely and currently depicts the named venue*
is acceptable for a Reel, then **say so in PIPELINE.md §3 as a fourth option**
with the two guards that matter — the photo must depict the named venue, and it
must be recent enough to still be true — and Reel days unblock immediately
without reopening the mood-photo loophole. That edit is one paragraph and it is
the only one of the three fixes that needs no new assets and no human photography.

### The token is still dead, and the publisher's commit message hides it

Fourth confirmation, and the most misleading one yet. The 10-31 Carousel
(`2026-10-31-seoul-tourist-zones-en`) was authored and rendered correctly, picked
up by the 19:00 KST publisher, and **held** at 2026-11-01T00:41:00 KST with the
same OAuthException **code 190** "session has been invalidated"
(`fbtrace_id AUUIJ0wwDxsBQWmFFGZT4C5`). Holds on this fault: 10-10, 10-17, 10-21,
10-31. The 10-24 hold was the caption cap, not the token.

**The commit that recorded this is titled `publish: mark posted` (f397f80).** Its
only change is `status: pending` → `status: held` with a code 190 error. A human
skimming `git log` sees "publish: mark posted" on 11-01 and reasonably concludes
the account is shipping; it is not, and has not since 2026-09-26. Worth fixing in
`scripts/publish.py` so the message reflects the outcome — this is the kind of
fault that stays invisible precisely because the log claims success.

`IG_ACCESS_TOKEN` must be re-authorized through Instagram Login by a human
(CONNECT-GUIDE.md). An agent cannot: it is a repository secret, and
`refresh-token.yml` only extends still-valid tokens.

### Verified working this run

- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0, no errors
  (smoke-tested on the 10-31 content JSON to a temp dir, not committed).
- WebSearch works. WebFetch works on `commons.wikimedia.org`.
- pillow 13.0.0 present. **ffmpeg still absent** from the runner image — per the
  2026-09-22 entry it is installable at runtime, so it remains a per-run setup
  step rather than a blocker, and it was not needed today.

### One note on this run's invocation

The operator prompt's `DRY RUN 여부:` field arrived **empty**. Treated as not
true, i.e. a live run, so this skip note is committed; no content, queue or asset
change was made either way, so the two readings differ only in whether this
paragraph exists. If the field was meant to carry `true`, the dry-run contract was
still honoured in substance.

---

## 2026-10-30 (Fri), reel / restaurant — SKIPPED

Thirty-fourth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-29 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Fri 2026-10-30 12:21 KST, `%u` = 5 → **reel /
  restaurant / Collab candidate**. The task prompt independently specified `reel`;
  the two agree.
- §0: **no `pending` or `published` item for 2026-10-30.** `queue.json` holds **49**
  entries (**13** `published`, **36** `held`, **0** `pending`) and the string
  `2026-10-30` does not appear in it. Nothing to stop on, so the run proceeded.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel** — the restriction binds on **format**,
  and CONTENT.md "Media and rights" says the same independently ("limited to an
  occasional editorial Carousel"). So the Friday escape hatch of writing an
  editorial restaurant topic with no named venue is closed too: it would still be a
  Reel.
- **Neither option 1 nor option 2 exists in the repo.** All **50** files in
  `assets/photos/` are referenced by one of the **49** `content/*.json` files
  (checked by resolving every `photo` and every slide `bg_image`), so the unused set
  is **empty**. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|png` returns **zero** files, so
  there is no owner video for a Reel either.
- A fresh audit of all 49 content files: **9** carry `policy_version: 2` and all nine
  are `asset_source: licensed_stock` on a `carousel`. **Zero** files anywhere in the
  repo declare `original` or `partner_licensed`.
- No rights paperwork exists to support option 2: `git ls-files` filtered for
  `right|permis|license|consent|partner` returns **zero** paths. Obtaining written
  permission would mean contacting a venue, which an unattended run must not do.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at 375c240, `main` is the only branch, the tree is clean, and no
  `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/`, `originals/` or
  `footage/` path exists. No human has added media since 2026-08-25.
- No ramp flag is set in `queue.json` or `.github/` (PIPELINE.md §1), so the ramp
  constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### Verified working this run

- `scripts/cardnews.py` renders **7 slides**, exit 0, each **1080×1350** — run on
  `content/2026-10-24-korea-address-system-en.json` into `/tmp/rendercheck`, outside
  the repo. **Nothing was committed.**
- `pillow` **13.0.0** is present without installing anything.
- **WebSearch works** and **WebFetch works** (`koreajoongangdaily.com` returned the
  Michelin Seoul & Busan 2026 star list; `commons.wikimedia.org`'s `api.php`
  returned `extmetadata` with a parseable `LicenseShortName` / `AttributionRequired`
  pair, which is the licence-verification path the Carousel days depend on).
- **`ffmpeg` is still absent from the runner** (`which ffmpeg` → nothing) and the
  `ffmpeg 설치` step requested on 2026-09-15 still has not landed in
  `daily-content.yml`. Per the 2026-09-22 note this is a per-run install, not a
  blocker, and it was **not** installed this run because the §3 gate fails upstream
  of §4 — so `scripts/reel.py` was not exercised today. Treat the MP4 path as
  last-proven on 2026-10-29.
- `--max-turns 60` is still in `daily-content.yml:80`, so the Carousel-day risk
  recorded on 2026-10-29 (four of the last nine Carousels lost to the turn cap) is
  unchanged. This run stayed well inside it by batching the audit into single
  `python3`/`git` calls.

### Worth knowing before the next restaurant day: the Michelin well is not dry

Unlike the bar beat (2026-10-29 found all eight ranked Seoul bars already covered),
the restaurant beat still has unused verified subjects. The **11** existing
`pillar: restaurant` posts are Onjium (twice, 08-26 and 09-11), Mingles, Le DORER
(twice, 08-30 and 09-13), Balwoo Gongyang, Gogung Jeonju, GiwaKang, Yong Fu Jeju,
Gosari Express and Sosuheon.

From **Michelin Guide Seoul & Busan 2026**, announced 5 March 2026 (Korea JoongAng
Daily, fetched this run, article modified 11 March 2026): the two Seoul two-star
promotions were **Mosu** and **Sosuheon**, and the four Seoul one-star debuts were
**GiwaKang**, **SAN**, **Sushi Kanesaka** and **Collage**. Of those six, GiwaKang and
Sosuheon are already covered — so **Mosu, SAN, Sushi Kanesaka and Collage are
uncovered, newly-ranked, and verifiable from an official listing**, which satisfies
§2 comfortably. Note also that Sosuheon's existing 09-09 post predates the promotion
and may describe it at the wrong star count; worth a human check before it is reused.

None of this was verified to full §2 standard (address and current operation were not
confirmed) because there was no point: the gate that fails is upstream, and no amount
of verified venue fact produces a publishable Reel without compliant media. It is
recorded so that whoever supplies original photos knows **which four venues to shoot
first** — that is the single action that converts this backlog into posts.

**Not done, deliberately:** the format was not swapped to Carousel to get a post out.
PIPELINE.md §1 assigns Friday a Reel and the task prompt says `reel`; moving venue
days to Carousel is one of the three fixes listed in the 2026-09-15 entry and is an
editorial decision for a human. A stock photo was not used on a Reel, and a
typography-only cover was not used either — the task prompt rules it out for this
account, and §3 would reject the first. Also not done: setting `collab_required` on a
speculative Friday Collab (§3 forbids queueing one as pending before a partner
accepts, and no partner has been contacted), reviving any of the 36 `held` items
(§0), catching up 2026-10-28 or any other missed day (§0), and editing PIPELINE.md /
CONTENT.md / `daily-content.yml` — those are changes to the source of truth and to a
workflow file, and are reserved for a human.

---

## 2026-10-29 (Thu), reel / bar — SKIPPED

Thirty-third consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-27 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Thu 2026-10-29 12:19 KST, `%u` = 4 → **reel / bar /
  Collab optional**. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-10-29.** `queue.json` holds **49**
  entries (**13** `published`, **36** `held`, **0** `pending`) and the string
  `2026-10-29` does not appear in it. Nothing to stop on, so the run proceeded.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**, and CONTENT.md "Media and rights" says
  the same independently. This binds on **format**, so the Thursday/bar escape — a
  drink or a cocktail style as the subject rather than one venue — is closed too.
- **Neither option 1 nor option 2 exists in the repo.** All **50** files in
  `assets/photos/` are referenced by one of the **49** `content/*.json` files, so the
  unused set is **empty**. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng|png` returns **zero** files, so
  there is no owner video for a Reel either.
- A fresh audit of all 49 content files: **9** carry `policy_version: 2` and all nine
  are `asset_source: licensed_stock` on a `carousel`. **Zero** files anywhere in the
  repo declare `original` or `partner_licensed`.
- Primary evidence that the existing bar photos are the forbidden case, read this run
  from the file rather than from an earlier entry: the sources slide of
  `content/2026-09-10-le-chamber-en.json` ends "Photo: Unsplash License (Adam Jaime)
  — a representative classic cocktail, **not Le Chamber itself**". That is precisely
  §3's "Do not use a mood photo as if it depicts the named place." The same pattern
  covers all nine `pillar: bar` posts, so none of their photos can be reused today.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at f1e947d, `main` is the only branch, the tree is clean, and no
  `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/`, `originals/` or
  `footage/` path exists. No human has added media since 2026-08-25.
- No ramp flag is set in `queue.json`, `.github/` or `scripts/` (PIPELINE.md §1), so
  the ramp constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### Verified working this run — the whole render path, including the MP4

This is the first entry to prove **both** §4 render steps in one run, which isolates
§3 as the only remaining blocker on a Reel day:

- `scripts/cardnews.py` renders **7 slides**, exit 0, each **1080×1350**.
- `sudo apt-get install -y ffmpeg` **succeeds on this runner** (exit 0,
  `/usr/bin/ffmpeg`), and with it `scripts/reel.py` produced a valid
  **1080×1920, 22.20s** MP4 — 9:16 confirmed by `ffprobe`, not by filename. Before
  the install, `reel.py` fails with `FileNotFoundError: 'ffmpeg'` at
  `scripts/reel.py:45`; note it exits **0** on that traceback, so a caller that
  checks only the exit status would read the failure as success.
- Both were run on `content/2026-10-24-korea-address-system-en.json` into
  `/tmp/rendertest`, outside the repo. **Nothing was committed.**
- The `ffmpeg 설치` step requested on 2026-09-15 still has not landed in
  `daily-content.yml`; it costs each run an install but blocks nothing.
- **WebSearch works** and **WebFetch works** (`korea.stripes.com` returned the
  Asia's 50 Best Bars 2026 Seoul set). Recorded as a tool check — see below for the
  one editorially useful fact that fell out of it.

### Worth knowing before the next bar day: the bar beat is fully covered

Not a blocker, but it changes what a human should supply media for. The eight Seoul
entries on **Asia's 50 Best Bars 2026** are Zest No. 2, Alice No. 13, Bar Cham
No. 33, M+MS No. 42, Space No. 74, Charles H. No. 87, Le Chamber No. 88 and Soko
No. 89 (`korea.stripes.com`, fetched this run). **All eight already have posts** —
and note that "Space" is 공간/**Gong-Gan**, covered on 2026-09-12 at the same No. 74,
so the two names are one venue and the set really is exhausted. Mr. Ahn's Craft
Makgeolli, the obvious non-ranked candidate, was covered on 2026-08-27.

So the next bar Reel needs either a venue off that list or a fresh angle on a covered
one, and the ranked-list well is dry. Candidates that surfaced but were **not
verified to §2 standard** and must not be used as-is: Damotori, Neulin Maeul Brewery
(Euljiro) and Juan Makgeolliano — all three appeared only in blogs and travel
aggregators, with no official listing or credible recent source behind them. Full
§2 verification was not attempted, because the gate that fails is upstream: no amount
of verified venue fact produces a publishable Reel without compliant media.

**Not done, deliberately:** the format was not swapped to Carousel to get a post out.
PIPELINE.md §1 assigns Thursday a Reel and the task prompt says `reel`; moving venue
days to Carousel is one of the three fixes listed in the 2026-09-15 entry and is an
editorial decision for a human. Also not done: reviving any of the 36 `held` items
(§0), catching up 2026-10-28 or any other missed day (§0), and editing PIPELINE.md /
CONTENT.md to document the caption cap or raise `--max-turns` — those are changes to
the source of truth and to a workflow file, and are likewise reserved for a human.

---

## 2026-10-27 (Tue), reel / local — SKIPPED

Thirty-second consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-26 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Tue 2026-10-27 11:46 KST, `%u` = 2 → **reel / local /
  Collab candidate**. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-10-27.** `queue.json` holds **49**
  entries (36 `held`, 13 `published`, **0 `pending`**) and contains no `2026-10-27`
  string at all. Nothing to stop on, so the run proceeded.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**; CONTENT.md "Media and rights" says the
  same independently ("Venue-specific Reels and Collabs must use original or written
  partner-authorized media"). Note this binds on **format**, so even a
  dish-as-subject editorial angle — the obvious Tuesday/local escape — cannot use
  stock today.
- **Neither option 1 nor option 2 exists in the repo.** All **50** files in
  `assets/photos/` are referenced by one of the **49** `content/*.json` files, so the
  unused set is **empty**. `git ls-files` filtered for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng` returns **zero** files, so
  there is no owner video for a Reel either.
- A fresh audit of all 49 content files: **9** carry `policy_version: 2` and all nine
  are `asset_source: licensed_stock` on a `carousel`. **Zero** files anywhere in the
  repo declare `original` or `partner_licensed`. The one human-added photo,
  `assets/photos/cheongildip-en.jpg` (392aefd, 2026-08-25), remains rejected for the
  reasons set out on 2026-10-25.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at ed4f7ec, `main` is the only branch, the tree is clean, and no
  `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/`, `originals/` or
  `footage/` path exists. Every `assets/` addition since the policy-v2 rewrite is a
  `claude[bot]` content commit fetching stock for that day's Carousel; no human has
  added media since 2026-08-25.
- No ramp flag is set in `queue.json`, `.github/` or `scripts/` (PIPELINE.md §1), so
  the ramp constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item." Venue research was not carried out,
because the gate that fails is upstream of it: no amount of verified venue fact
produces a publishable Reel without compliant media.

### Verified working this run

- `scripts/cardnews.py` renders **7 slides** with no error, exit 0, each 1080×1350
  RGB (run on `content/2026-10-24-korea-address-system-en.json` into
  `/tmp/render-check`, outside the repo; nothing committed). Slide 04 — the most
  text-heavy `list` slide — was opened and inspected by eye: all four item titles and
  bodies sit inside the text column with no collision and no clipping, per the
  2026-09-14 note that `fit()` overflows silently and exit 0 proves nothing.
- **WebSearch works** (MICHELIN Guide Seoul & Busan 2026 Bib Gourmand query returned
  current results). **WebFetch works** on koreajoongangdaily.com, which confirmed the
  2026 Bib Gourmand detail: announced 26 Feb 2026, 71 restaurants (51 Seoul / 20
  Busan), ceiling KRW 45,000 per person, 8 new entries. Recorded only as a tool
  check — **no content was authored from it.**
- **ffmpeg is still absent from the runner image** (`which ffmpeg` → not found), so
  §4's `scripts/reel.py` step would need `sudo apt-get install -y ffmpeg` first. Not
  a blocker (installable per-run) and moot today, but the `ffmpeg 설치` step
  requested on 2026-09-15 still has not landed in `daily-content.yml`.

### The publish-side faults, re-checked (all still open)

- **The caption cap is still undocumented, and the run it threatens is tomorrow.**
  `scripts/publish.py:36` still sets `MAX_CAPTION = 2200` and raises at publish time;
  a grep for `2200` across PIPELINE.md and CONTENT.md still returns nothing. The
  drift was re-measured from source this run, not inherited — caption + hashtags
  across the nine policy-v2 Carousels: 929, 1229, 1374, 1689, 1526, 1572, 1964, 2104,
  **2328** (2026-10-24, the one that was held). **The next Carousel run is Wed
  2026-10-28 — the very next run after this one.** It must budget the caption
  itself: aim at ~2000 total, and verify before committing with
  `python3 -c "import json;d=json.load(open(F));print(len(d['caption'].rstrip())+2+sum(len(t)+1 for t in d['hashtags'])-1)"`.
- **`--max-turns 60` is still unraised** (`.github/workflows/daily-content.yml:80`;
  `timeout-minutes: 30` at `:37`). Unchanged and still human-only to fix.
- The dead `IG_ACCESS_TOKEN` (OAuthException code 190) was not re-tested this run —
  nothing was queued, so nothing reached the publisher — and remains last-proven
  2026-10-17. Assume it stands. Note what this means for tomorrow: even a
  correctly-budgeted Carousel on 10-28 will be `held` on the token, so fixing the
  caption cap buys a valid item, not a published one.

**Not done, deliberately:** the format was not swapped to Carousel to get a post
out. PIPELINE.md §1 assigns Tuesday a Reel and the task prompt says `reel`; moving
venue days to Carousel is one of the three fixes listed in the 2026-09-15 entry and
is an editorial decision for a human. Also not done: reviving any of the `held`
items (§0), catching up the missed days (§0), and editing PIPELINE.md / CONTENT.md
to document the caption cap — that is a change to the source of truth and is
likewise reserved for a human.

---

## 2026-10-26 (Mon), reel / restaurant — SKIPPED

Thirty-first consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-25 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Mon 2026-10-26 11:09 KST, `%u` = 1 → **reel /
  restaurant / Collab optional**. The task prompt independently specified `reel`;
  the two agree.
- §0: **no `pending` or `published` item for 2026-10-26.** `queue.json` holds **49**
  entries (36 `held`, 13 `published`) and contains no `2026-10-26` string at all.
  Nothing to stop on, so the run proceeded.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**; CONTENT.md "Media and rights" says the
  same independently ("Venue-specific Reels and Collabs must use original or written
  partner-authorized media").
- **Neither option 1 nor option 2 exists in the repo.** All **50** files in
  `assets/photos/` are referenced by one of the **49** `content/*.json` files, so the
  unused set is **empty**. A repo-wide `git ls-files` filter for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng` returns **zero** files, so
  there is no owner video for a Reel either.
- A fresh audit of all 49 content files (not inherited): **9** carry
  `policy_version: 2` and all nine are `asset_source: licensed_stock` on a
  `carousel`. **Zero** files anywhere in the repo declare `original` or
  `partner_licensed`. The one human-added photo, `assets/photos/cheongildip-en.jpg`
  (392aefd, 2026-08-25), remains rejected for the reasons set out on 2026-10-25: it
  predates the policy-v2 rewrite and its post records no rights metadata, so
  "supplied by the owner" cannot be verified — and it is the wrong pillar besides.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at 06bb749, `main` is the only branch, the tree is clean, and no
  `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/`, `originals/` or
  `footage/` path exists.
- No ramp flag is set in `queue.json`, `.github/` or `scripts/` (PIPELINE.md §1), so
  the ramp constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item." Research was not carried out, because
the gate that fails is upstream of it: no amount of verified venue fact produces a
publishable Reel without compliant media.

### Verified working this run

- `scripts/cardnews.py` renders **7 slides** with no error, exit 0, each 1080×1350
  (run on `content/2026-10-24-korea-address-system-en.json` into a scratch dir
  outside the repo; nothing committed). Slide 04 — the most text-heavy `list` slide —
  was opened and inspected by eye: all four item titles and bodies sit inside the
  text column with no collision and no clipping, per the 2026-09-14 note that `fit()`
  overflows silently and exit 0 proves nothing.
- **WebSearch works** (MICHELIN Guide Seoul & Busan 2026 query returned current
  results). **WebFetch works** on korea.stripes.com.
- **ffmpeg is still absent from the runner image** (`which ffmpeg` → not found), so
  §4's `scripts/reel.py` step would need `sudo apt-get install -y ffmpeg` first. Not
  a blocker (installable per-run) and moot today, but the `ffmpeg 설치` step
  requested on 2026-09-15 still has not landed in `daily-content.yml`.

### The two publish-side faults, re-checked (both still open)

- **The caption cap is still undocumented.** `scripts/publish.py:36` still sets
  `MAX_CAPTION = 2200` and raises at publish time (`:73-74`), and a grep of
  PIPELINE.md and CONTENT.md for `2200` still returns nothing. The 2026-10-25 header
  note's recommendation stands unactioned, so **the next Carousel run (Wed
  2026-10-28) must budget the caption itself**: keep `caption` + hashtags under 2200,
  aim at ~2000, and verify before committing with the one-liner in that note.
- **`--max-turns 60` is still unraised** (`.github/workflows/daily-content.yml:80`;
  `timeout-minutes: 30` at `:37`). Unchanged and still human-only to fix.
- The dead `IG_ACCESS_TOKEN` (OAuthException code 190) was not re-tested this run —
  nothing was queued, so nothing reached the publisher — and remains last-proven
  2026-10-17. Assume it stands.

**Not done, deliberately:** the format was not swapped to Carousel to get a post
out. PIPELINE.md §1 assigns Monday a Reel and the task prompt says `reel`; moving
venue days to Carousel is one of the three fixes listed in the 2026-09-15 entry and
is an editorial decision for a human. Also not done: reviving any of the `held`
items (§0) and catching up the missed days (§0).

---

## 2026-10-25 (Sun), reel / cafe — SKIPPED

Thirtieth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. The §3 media blocker is unchanged and was re-derived
mechanically this run rather than inherited from the 2026-10-23 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Sun 2026-10-25 11:08 KST, `%u` = 7 → **reel /
  cafe-dessert / Collab optional**. The task prompt independently specified `reel`;
  the two agree.
- §0: **no `pending` or `published` item for 2026-10-25.** `queue.json` holds **49**
  entries and contains no `2026-10-25` string at all. Nothing to stop on, so the run
  proceeded.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**; CONTENT.md "Media and rights" says the
  same independently ("Venue-specific Reels and Collabs must use original or written
  partner-authorized media").
- **Neither option 1 nor option 2 exists in the repo.** All **50** files in
  `assets/photos/` are referenced by one of the **49** `content/*.json` files, so the
  unused set is **empty**. A repo-wide `git ls-files` filter for
  `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng` returns **zero** files, so
  there is no owner video for a Reel either.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at cc50134, `main` is the only branch, the tree is clean, and no
  `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/` or `originals/` path
  exists.
- No ramp flag is set in `queue.json`, `.github/` or `scripts/` (PIPELINE.md §1), so
  the ramp constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### Checked and rejected this run: the one human-added photo

Earlier entries assert that the only human-added asset predates policy v2. That was
re-checked directly this run, because if it qualified under §3 option 1 ("original
footage/photo supplied by the account owner") a Reel could in principle proceed.
It does not qualify:

- `assets/photos/cheongildip-en.jpg` was committed by Steve
  (`steve.seil.oh@gmail.com`) in 392aefd on 2026-08-25, "content: English +
  photo-required pivot; first English test post" — i.e. **before** the policy-v2
  rewrite in 8128750 (2026-09-14).
- Its post, `content/2026-08-25-cheongildip-en.json`, carries **no** rights metadata
  at all: `policy_version`, `asset_source`, `rights_confirmed` and `rights_note` are
  all absent. Nothing records the photo as owner-shot rather than sourced, so
  "supplied by the owner" cannot be distinguished from "committed by the owner",
  and §0 forbids proceeding on rights that cannot be verified.
- It is also the wrong pillar (that post is `local`, today is `cafe`) and the venue
  is already covered.

An audit of all 49 content files found **9** with `policy_version: 2`, and all nine
are `asset_source: licensed_stock` on a `carousel`. **Zero** policy-v2 Reels exist,
and no `original` or `partner_licensed` asset exists anywhere in the repo.

### Verified working this run

- `scripts/cardnews.py` renders **7 slides** with no error (run on
  `content/2026-10-24-korea-address-system-en.json` into a scratch dir outside the
  repo; nothing committed). A sample slide was opened and inspected — text inside
  its box, no collision — per the 2026-09-14 note that `fit()` overflows silently
  and exit 0 proves nothing.
- WebSearch works. WebFetch works on koreaherald.com.
- **ffmpeg is again absent from the runner image** (`which ffmpeg` → not found), so
  §4's `scripts/reel.py` step would need `sudo apt-get install -y ffmpeg` first, as
  on 2026-09-22. Not a blocker (installable per-run) and moot today, but the
  `ffmpeg 설치` step requested on 2026-09-15 still has not landed in
  `daily-content.yml`.

**Not done, deliberately:** the format was not swapped to Carousel to get a post
out. PIPELINE.md §1 assigns Sunday a Reel and the task prompt says `reel`; moving
venue days to Carousel is one of the three fixes listed in the 2026-09-15 entry and
is an editorial decision for a human. Also not done: reviving any of the `held`
items (§0) and catching up the missed days (§0).

---

## 2026-10-23 (Fri), reel / restaurant — SKIPPED

Twenty-ninth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-22 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Fri 2026-10-23 11:24 KST, `%u` = 5 → **reel /
  restaurant / Collab candidate**. The task prompt independently specified `reel`;
  the two agree.
- §0: **no `pending` or `published` item for 2026-10-23.** `queue.json` still holds
  **48** entries and contains no `2026-10-23` string at all. Nothing to stop on, so
  the run proceeded to §2.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**, and CONTENT.md "Media and rights" says
  the same independently.
- **Neither option 1 nor option 2 exists in the repo.** Re-checked mechanically:
  all **49** files in `assets/photos/` are referenced by one of the **48**
  `content/*.json` files, so the unused set is **empty** — unchanged from 10-22, and
  no asset has been added since `2026-10-21-korea-no-kids-zones-en.jpg`. A repo-wide
  `git ls-files` filter for `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng`
  returns **zero** files, so there is no owner video for a Reel either.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at 80fb3af, `main` is the only branch, the working tree is clean,
  and no `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/` or `originals/`
  path exists.
- No ramp flag is set in `queue.json` or any repo note (PIPELINE.md §1) — the only
  `ramp` hits are prose in CONTENT.md, PIPELINE.md and this file — so the ramp
  constrained nothing and the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

**Not done, deliberately: the format was not swapped to Carousel to get a post out,**
and no licensed-stock Reel was attempted. Friday is a Reel in PIPELINE.md §1 and
nothing in §0–§7 authorises substituting a format to dodge a blocked day; §3 option 3
says *Carousel*, and CONTENT.md repeats that stock is "limited to an occasional
editorial Carousel". Both changes are editorial decisions for a human.

### §2 research — the restaurant slot now has a strong, unused 2026 hook

**As-of date 2026-10-23.** As with the bar slot on 10-22, research is not the
constraint for the restaurant pillar; the photo is.

- **Michelin Guide Seoul & Busan 2026 Bib Gourmand**, announced **26 February 2026**
  ahead of the star reveal in Busan on 5 March 2026: **8 new entries** across both
  cities, of which **5 are in Seoul**. Bib Gourmand means a full meal under
  **45,000 won** per person. New Seoul names reported: **3rd Samgyetang** (Seocho;
  same family since 1973), **Gosari Express** (Sindang-dong Jungang Market; gosari
  oil sauce), **Sobakeeri Suzu** (Korean-buckwheat soba), **Andeok** (beef naengguksu,
  mandutguk) and **Oilje** (perilla-seed miyeok-guk).
  **Verification status, stated plainly: this came from a single standard WebSearch
  pass and the primary sources were not fetched this run.** The 8-entry total and the
  45,000-won ceiling were consistent across sources, but **Oilje's location was not
  confirmed as Seoul**. Before any of this is written up, fetch the Michelin release
  directly (`guide.michelin.com/.../korea-bib-gourmand-2026`) and corroborate with
  Korea JoongAng Daily (`/lifestyle/michelin-releases-2026-bib-gourmand-adds-8-new-korean-restaurants/12491521`).
  **Note for whoever uses this:** the repo already has `content/2026-09-07-gosari-express-en.json`
  and a photo for it — but that photo is stock, so it does **not** unblock a Reel.
- The **affordability** angle is the honest one here: a Michelin-listed meal with a
  published price ceiling is checkable, non-subjective and useful to a traveller,
  which suits CONTENT.md's "no unsupported superlatives" rule.

### Correction for Saturday: the full 서울미식 100선 list *is* readable after all

The 10-20 and 10-22 entries recorded that text sources only ever name the **25 new**
venues and that the full 100 "appears only as images and on the festival site". That
is now out of date, and it matters for the next post that can ship:

- `tasteofseoul.visitseoul.net` **was reachable this run**, from the same tooling that
  got `ECONNREFUSED 115.68.17.176:443` on 10-19 and 10-22. So the site is confirmed
  **intermittent across days** — treat reachability as a coin flip, not as fixed
  either way.
- `tasteofseoul.visitseoul.net/restaurants/list` serves the **full 100선 as a
  paginated, filterable list** — "100개의 지점이 검색되었습니다", pages 1–9, filters for
  all seven categories (한식·양식·아시아·그릴·채식·바&펍·디저트&카페) and all 25
  districts. Page 1 alone named 12 venues (9 디저트&카페, 3 한식). A run that needs
  venue names beyond the new 25 **can** get them here — but only while the site is up,
  so capture them in the content JSON when it is.
- The festival index now lists **8 programs**, not the 4 in the press release:
  서울레스토랑위크, 서울미식마켓, 서울미식투어, **서울미식클래스** (the release called
  it 워크숍), **서울미식어워즈**, 서울 바비큐 페스티벌, 도곡시장 푸드컬처 페스타,
  마장동 한우바비큐 체험.
- **Per-program dates are still unpublished even on day 1.** The index carries no
  dates, and the city's line is unchanged: schedules release 순차적으로 on the site and
  `instagram.com/tasteofseoul_official`. So the gap the 10-22 entry hoped would close
  by Saturday has **not** closed. Do not invent a schedule; the festival window
  (**23–29 October 2026, DDP and citywide**) is the only date fact confirmed by the
  city itself (mediahub.seoul.go.kr/archives/2019580).
- Separately confirmed and still unused: **디저트 50선** is a distinct list of 50 cafes
  and dessert spots, **presented separately for the first time this year**, judged on
  drink/dessert quality, the space, popular appeal and accessibility for foreign
  tourists. It is *not* the 9 디저트&카페 entries inside the 100선. That is a clean
  editorial Carousel topic for a future cafe slot.

### Note for the next slot that can ship — Sat 2026-10-24 (Carousel, local)

The 10-22 recommendation still stands and is now better supported: 서울미식주간 will be
**day 2 of 7** on Saturday, it is editorial and non-venue-specific, and it clears §3
option 3 on licensed stock with no venue photo. Two honest hooks, both verified above:
the official 100선 list *is* now readable in full on the city's site, while the
**per-program schedule for a festival already running is still not published** — the
city opened the week without telling people when its own programs happen.

### Verified working this run

- **WebSearch works** (2 queries, standard, both returned results). **WebFetch works**
  — `koreaherald.com`, `mediahub.seoul.go.kr`, `tasteofseoul.visitseoul.net/` and
  `tasteofseoul.visitseoul.net/restaurants/list` all returned full text. **No fetch
  failed this run**, which is itself the evidence for the intermittency finding above.
- **`python3 scripts/cardnews.py` works.** Rendered
  `content/2026-10-21-korea-no-kids-zones-en.json` into `/tmp` → **7 slides, exit 0**,
  no errors. Rendered to `/tmp` and **not committed**, since §3 produced no new content
  to render.
- `ffmpeg` is still **absent** from the runner image (installable at runtime per the
  2026-09-22 entry). Moot today: the Reel never reached §4, so `scripts/reel.py` was
  not exercised.
- The dead-token publish blocker is unchanged and **not checkable by an agent**
  (`IG_ACCESS_TOKEN` is a repository secret); the three confirmations recorded in the
  10-22 entry (10-10, 10-17, 10-21, all OAuthException **code 190**) stand, and no new
  evidence arrived because nothing was queued since. Re-authorizing `IG_ACCESS_TOKEN`
  through Instagram Login (CONNECT-GUIDE.md) remains the top-priority human action —
  **Saturday's Carousel will be lost the same way unless it happens first.** Nothing
  was queued this run, so no item was exposed to it today.
- `--max-turns 60` did not bite: a Reel-day run stops at the §3 gate well inside budget.

---

## 2026-10-22 (Thu), reel / bar — SKIPPED

Twenty-eighth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-20 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Thu 2026-10-22 11:18 KST, `%u` = 4 → **reel / bar /
  Collab optional**. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-10-22.** `queue.json` now holds
  **48** entries (**35 `held`**, 13 `published`) — one more than the 2026-10-20
  entry recorded, which is yesterday's Carousel being added and then held. The only
  `2026-10-22` string in the file is the `held_at` timestamp of
  `2026-10-21-korea-no-kids-zones-en` (held 2026-10-22T00:00:14 KST), which is not a
  same-day item. Nothing to stop on, so the run proceeded to §2.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**, and CONTENT.md "Media and rights" says
  the same independently.
- **Neither option 1 nor option 2 exists in the repo.** Re-checked mechanically this
  run: all **49** files in `assets/photos/` are referenced by an existing
  `content/*.json` (48 content files), so the unused set is **empty**. A repo-wide
  `git ls-files` filter for `mp4|mov|m4v|avi|webm|mkv|mp3|wav|m4a|heic|raw|dng`
  returns **zero** files, so there is no owner video for a Reel either.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at b8e8031, `main` is the only branch, the working tree is clean, and
  no `inbox/`, `incoming/`, `uploads/`, `media/`, `submissions/` or `originals/` path
  exists.
- No ramp flag is set in `queue.json` or any repo note (PIPELINE.md §1), so the ramp
  constrained nothing — the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

**Not done, deliberately: the format was not swapped to Carousel to get a post out.**
A Carousel would clear §3 on option 3, but PIPELINE.md §1 fixes Thursday as a Reel
and nothing in §0–§7 authorises substituting a format to dodge a blocked day.
Changing the weekly slot is an editorial decision for a human, so this run skipped
rather than quietly rewriting the schedule.

### §2 research — the bar slot is fully researched; only media is missing

**As-of date 2026-10-22.** Worth recording plainly: for the *bar* pillar the research
is no longer the constraint. Two independent 2026 rankings cover the exact venues the
repo already has content files for, and the only thing that has ever stopped these
posts is the photo.

- **Asia's 50 Best Bars 2026**, announced at the Macau ceremony on **28 July 2026**
  (extended 51–100 list published **14 July 2026**), by UK publisher William Reed on
  votes from bartenders, bar owners and drinks writers across Asia. Seoul entries as
  reported by The Korea Times, 29 July 2026: **Zest No. 2** (Cheongdam-dong; also
  **The Best Bar in Korea for a third consecutive year**; zero-waste, seasonal local
  ingredients), **Alice No. 13**, **Bar Cham No. 33**, **MMS No. 42**, plus four more
  in the 51–100 band — **Charles H No. 87** is confirmed by name in the William Reed
  release, and **eight Seoul bars** are in the top 100 in total.
  **Caveat for whoever writes this up:** sources disagree on one 51–100 name — one
  list gives **Gonggan at No. 74** where another gives "Space". Do not print that one
  without the official list. Tokyo also took four of the 51–100 places.
- **2026 서울미식 100선** (Seoul Metropolitan Government, press release **6 October
  2026**): seven categories — Korean 27, Western 23, Asian 15, Grill 10, Café &
  Dessert 9, Vegetarian 8, **Bar & Pub 8** (sums to 100). Selected by **60 domestic
  food experts** (food journalists, food travel writers, academic researchers, chefs,
  tourism specialists); each recommended three venues per category (21 each),
  recommendations were rank-weighted, and the city chose the final 100 on
  세계성·전문성·화제성 (global standing, expertise, buzz). **25 venues are new**, of
  which the four new Bar & Pub entries are **백곰막걸리 (Baekgom Makgeolli), 앨리스
  청담 (Alice Cheongdam), 장생건강원 (Jangsaeng Geonganwon), 참 제철 (Cham Jecheol)**.
  **The other four Bar & Pub names are not in any text source** — the city's release,
  Wikitree and the city mediahub article all name only the new four, and the full 100
  appears only as images and on the festival site. Do not guess them.
  *Unverified observation, flagged as such:* 앨리스 청담 and 참 제철 look like the
  same businesses as Alice (No. 13) and Bar Cham (No. 33) on the 50 Best list, which
  would be a strong hook — "newly official at home, long ranked abroad" — but the
  identity of 참 제철 with Bar Cham was **not** confirmed this run and must be checked
  before it is written.
- **서울미식주간 2026 runs Fri 2026-10-23 → Thu 2026-10-29** at DDP and across Seoul,
  with four programs (서울레스토랑위크, 서울미식마켓, 서울미식투어, 서울미식워크숍).
  **Per-program dates are still unpublished** as of this run — the city's own release
  says they will be released in stages (순차적으로 공개) on the festival site and
  `instagram.com/tasteofseoul_official`. The 미식마켓 theme is reported as 집밥
  (home cooking). The festival opens **tomorrow**.

### Correction to the 2026-10-20 entry: the official site is intermittent, not fixed

The 2026-10-20 entry recorded `tasteofseoul.visitseoul.net` as **reachable again**
after being down on 10-19, and told future runs to source the lists from it directly.
**That does not hold.** Both `https://tasteofseoul.visitseoul.net/` and
`https://tasteofseoul.visitseoul.net/restaurants/list` failed this run with
`connect ECONNREFUSED 115.68.17.176:443` — the same error as 10-19, from the same IP.
So the site is **intermittent across days**, not recovered, and a run that needs the
full 100선/50선 lists cannot count on it. `mediahub.seoul.go.kr` and
`seoul.go.kr/news/news_report.do` both served full text this run and are the reliable
fallback, at the cost of only ever naming the 25 new venues rather than all 100.

### Note for the next slot that can ship — Sat 2026-10-24 (Carousel, local)

Wed 2026-10-21 used the cafe slot on no-kids zones, so the 카페·디저트 50선 angle
recommended by the 10-19 and 10-20 entries is still unused. For Saturday's *local*
Carousel the stronger option is **서울미식주간 itself**, which will be mid-run on
10-24 (day 2 of 7): it is editorial, non-venue-specific and city-sourced, so it clears
§3 option 3 on licensed stock with no venue photo. By then the per-program schedules
should have been released, which is the one thing missing today. Note the honest hook
is the same one that made 10-21 work — an official list that the public cannot
actually read in full, because the site serving it keeps refusing connections.

### Verified working this run

- **WebSearch works** (4 queries, standard and extended, all returned results).
  **WebFetch works** — `mediahub.seoul.go.kr`, `seoul.go.kr/news/news_report.do`,
  `wikitree.co.kr` and `kyodonewsprwire.jp` all returned full text. Two failures were
  the remote's fault, not the tool's: `tasteofseoul.visitseoul.net` ECONNREFUSED (see
  above) and an `epicureasia.com` article URL that 404s.
- **`python3 scripts/cardnews.py` works.** Rendered
  `content/2026-10-21-korea-no-kids-zones-en.json` into a temp dir → **7 slides,
  all 1080×1350, exit 0**, pillow 13.0.0. Rendered to `/tmp` and **not committed**,
  since §3 produced no new content to render.
- `ffmpeg` is still **absent** from the runner image (installable at runtime per the
  2026-09-22 entry). Moot today: the Reel never reached §4, so `scripts/reel.py` was
  not exercised.
- The dead-token publish blocker is unchanged and **not checkable by an agent**
  (`IG_ACCESS_TOKEN` is a repository secret). It now has a **third** confirmation
  without any agent action: `2026-10-21-korea-no-kids-zones-en` was queued and
  rendered correctly yesterday and was **held** at 2026-10-22T00:00:14 KST with the
  identical fault — `hold_reason: publish_failed_manual_review`, OAuthException
  **code 190**, "session has been invalidated" (`fbtrace_id AQcvjaPt8uL-8QcaTKLYmYA`).
  **Three consecutive Carousels — 10-10, 10-17, 10-21 — have now been authored
  correctly and lost at the final step.** Re-authorizing `IG_ACCESS_TOKEN` through
  Instagram Login (CONNECT-GUIDE.md) remains the top-priority human action; until it
  happens, Saturday's Carousel will be lost the same way. Nothing was queued this
  run, so no item was exposed to it today.
- `--max-turns 60` did not bite: `.github/workflows/daily-content.yml` is unchanged,
  but a Reel-day run stops at the §3 gate and stays well inside the budget.

---

## 2026-10-20 (Tue), reel / local — SKIPPED

Twenty-seventh consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-19 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Tue 2026-10-20 11:29 KST, `%u` = 2 → **reel / local /
  Collab candidate**. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-10-20.** `queue.json` holds the
  same 47 entries as yesterday (34 `held`, 13 `published`); a string search for
  `2026-10-20` across the file returns nothing. Nothing to stop on, so the run
  proceeded to §2.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**, and CONTENT.md "Media and rights" says
  the same independently.
- **Neither option 1 nor option 2 exists in the repo.** Re-checked mechanically this
  run: all **48** files in `assets/photos/` are referenced by an existing
  `content/*.json`, so the unused set is **empty** (47 content files). A repo-wide
  `git ls-files` filter for `mp4|mov|m4v|mp3|wav|heic|avi|webm` returns **zero**
  files, so there is no owner video for a Reel either.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at 0c9d9a4, `main` is the only branch, and no `inbox/`, `incoming/`,
  `uploads/`, `media/` or `submissions/` path exists.
- No ramp flag is set in `queue.json` or any repo note (PIPELINE.md §1), so the ramp
  constrained nothing — the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### §2 research — the official 미식주간 site is reachable again

**As-of date 2026-10-20.** The 2026-10-19 entry recorded
`tasteofseoul.visitseoul.net` as **unreachable** (`ECONNREFUSED 115.68.17.176:443`)
and told future runs to source the lists from the mediahub press article instead.
**That has changed: the site now responds and serves the lists directly.** This is
the one materially new fact this run.

- **`https://tasteofseoul.visitseoul.net/cafe/list` works.** It is the official
  **서울 카페·디저트 50선** list, paginated 5 pages × 12, header count **50**. Page 1
  fetched cleanly: 고호재 (Jung-gu), 기욤 청담점, 김씨부인 (Seocho-gu), 김영모과자점
  강남구청점, 껠끄쇼즈, 누데이크 하우스 노웨어 도산, 당옥, 더 라운지 파크 하얏트 서울,
  동병상련 (Jongno-gu), 떼헤브 (Gangseo-gu), 띠띠빵빵, 라뜰리에 이은 — nine of the
  twelve in Gangnam-gu. The 100선 equivalent is
  `https://tasteofseoul.visitseoul.net/restaurants/list`.
- Selection criteria for the 50선, quoted from the city's own article: "음료와
  디저트의 완성도를 비롯해 공간에서의 경험, 대중적 인기, **외국인 관광객의 접근성** 등을
  종합적으로 고려해 선정." The selecting body is not named (the 60 expert panel is
  attributed only to the 100선). Published 2026-10-06 17:13 KST.
  Source: https://mediahub.seoul.go.kr/archives/2019580
- **서울미식주간 2026 runs 2026-10-23 → 10-29** at DDP and across Seoul, with four
  programs: 서울레스토랑위크, 서울미식마켓, 서울미식투어, 서울미식워크숍. Per-program
  dates were still unpublished as of this run; the city says they appear on the
  누리집 and `instagram.com/tasteofseoul_official`.
- **Note for Wed 2026-10-21 (Carousel, cafe) — the next slot that can ship.** The
  50선 remains the strongest available cafe topic and the recommendation from
  2026-10-19 stands, now with a working primary source and a sharper angle: the list
  was built partly on *foreign-visitor accessibility*, it is the city's first, and it
  lands **two days before** the festival opens. It is editorial and
  non-venue-specific, so it clears §3 option 3 on licensed stock and needs no venue
  photo. Whoever runs it should pull all 5 pages for a district breakdown — the
  Gangnam concentration visible on page 1 is a real, checkable hook, but page 1 alone
  is not evidence for the full 50.

### Verified working this run

- WebSearch works. WebFetch works — `mediahub.seoul.go.kr` and
  `tasteofseoul.visitseoul.net/cafe/list` both returned full text (the latter a
  change from yesterday, see above).
- `python3 scripts/cardnews.py content/2026-10-17-bukchon-visiting-hours-en.json`
  into a temp dir → **7 slides, 1080×1350, exit 0**, pillow 13.0.0. Rendered to
  `/tmp` and not committed, since §3 produced no new content to render.
- `ffmpeg` is still **absent** from the runner image (installable at runtime per the
  2026-09-22 entry). Moot today: the Reel never reached §4.
- The dead-token publish blocker is unchanged and **not checkable by an agent**
  (`IG_ACCESS_TOKEN` is a repository secret). Nothing was queued this run, so no item
  was exposed to it. It remains the top-priority human action — see the header.

---

## 2026-10-19 (Mon), reel / restaurant — SKIPPED

Twenty-sixth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run rather than inherited from the 2026-10-18 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Mon 2026-10-19, `%u` = 1 → **reel / restaurant /
  Collab optional**. The task prompt independently specified `reel`; the two agree.
- §0: **no `pending` or `published` item for 2026-10-19.** `queue.json` holds the
  same 47 entries as yesterday (34 `held`, 13 `published`); a string search for
  `2026-10-19` across the file returns nothing. Nothing to stop on, so the run
  proceeded to §2.
- §3: a Reel needs option 1 (owner original) or option 2 (venue/creator media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**, and CONTENT.md "Media and rights" says
  the same independently.
- **Neither option 1 nor option 2 exists in the repo.** Checked mechanically: all
  **48** files in `assets/photos/` are referenced by an existing `content/*.json`
  (`photo` or `slides[].bg_image`), so the unused set is **empty**.
  `git log --author=Steve -- assets/photos/` returns exactly one human-supplied
  file, `cheongildip-en.jpg` (392aefd, 2026-08-25) — it predates policy v2 and is
  already consumed by `2026-08-25-cheongildip-en`. The other 46 are `claude[bot]`
  pipeline commits, all third-party stock (Unsplash / Wikimedia CC0) whose own
  sources slide states the photo is not the venue, so none can be promoted.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at 90597d7, `main` is the only branch, and no `inbox/`, `incoming/`,
  `uploads/`, `media/` or `submissions/` path exists. A repo-wide search for
  `*.mp4 *.mov *.m4v *.mp3 *.wav *.heic` returns **zero** files, so there is no
  owner video for a Reel either (`assets/music/*` is gitignored by design).
- No ramp flag is set in `queue.json` or any repo note (PIPELINE.md §1), so the ramp
  constrained nothing — the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### §2 research — tooling works, and the restaurant pillar has a live hook

Recorded for the next run that can actually ship. **As-of date 2026-10-19.**

- Seoul city's **2026 서울미식 100선** was published **2026-10-06** on the city's own
  mediahub (official source, fetched this run): 한식 27 / 양식 23 / 아시안 15 /
  그릴 10 / 채식 8 / 카페&디저트 9 / 바&펍 8, with **25 newly selected** venues
  (한식 10, 아시안 5, 양식 4, 그릴 1 = 몽탄, 채식 1 = 고사리 익스프레스, 바&펍 4 =
  백곰막걸리 / 앨리스 청담 / 장생건강원 / 참제철). Newly selected 한식: 리북방,
  면서울, 산초, 서령, 수퍼판, 유록, 품서울, 하모, 한식공간 소반, 해남천일관.
  Source: https://mediahub.seoul.go.kr/archives/2019580
- **서울미식주간 (Taste of Seoul) runs 2026-10-23 → 10-29** at DDP and across Seoul
  (서울레스토랑위크 / 미식마켓 / 미식투어 / 미식워크숍), same source. Note for
  whoever runs **Wed 2026-10-21 (Carousel, cafe)**: the first-ever **서울 카페·디저트
  50선** published alongside the 100선 is an *editorial, non-venue-specific* cafe
  topic that lands two days before the festival opens — it needs no venue photo and
  so clears §3 option 3. That is the strongest available use of the next Carousel
  slot.
- **Caveat on the official site:** `https://tasteofseoul.visitseoul.net/` is
  **unreachable from this runner** — `connect ECONNREFUSED 115.68.17.176:443`, not a
  404. The 50선 full list lives there per the city article, so a future run should
  expect to source it from the mediahub/press release instead.
- Venue candidate checked for the restaurant pillar: **해남천일관** (Haenam
  Cheonilgwan), a newly-selected 한식 entry. Michelin Guide Korea has an official
  listing (`guide.michelin.com/kr/ko/.../restaurant/haenam-cheonilgwan`) giving hours
  as Mon–Fri 11:30–14:30 / 17:30–21:30, Sat 10:00–14:30 / 17:30–21:00, closed
  Sunday. **Not fully §2-verified:** the Michelin page itself renders via JS and came
  back empty to WebFetch (hours above are from the search index, not the page), the
  address conflicts across aggregators (서초구 반포대로39길 36-1 vs. a 역삼동 branch
  claim), and no 천일코스 price could be confirmed. So even with media in hand this
  venue would need address and price nailed down before it could be written up.

### Verified working this run

- WebSearch works (4 queries, Korean and English). WebFetch works — mediahub.seoul.go.kr
  returned full text; `tasteofseoul.visitseoul.net` ECONNREFUSED and the Michelin
  venue page returned a blank body (JS-rendered), both noted above.
- `python3 scripts/cardnews.py content/2026-10-17-bukchon-visiting-hours-en.json`
  into a temp dir → **7 slides, 1080×1350, exit 0**, pillow 13.0.0. Rendered to
  `/tmp` and not committed, since §3 produced no new content to render.
- `ffmpeg` is still **absent** from the runner image (installable at runtime per the
  2026-09-22 entry). Moot today: the Reel never reached §4.
- The dead-token publish blocker is unchanged and **not checkable by an agent**
  (`IG_ACCESS_TOKEN` is a repository secret). Nothing was queued this run, so no item
  was exposed to it.

---

## 2026-10-18 (Sun), reel / cafe — SKIPPED

Twenty-fifth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-derived mechanically this run, not inherited from the 2026-10-16 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Sun 2026-10-18, `%u` = 7 → **reel / cafe / Collab
  optional**. The task prompt independently specified `reel`, so the two agree.
- §0: **no `pending` or `published` item for 2026-10-18** in `queue.json` (47
  entries: 34 `held`, 13 `published`; newest is 2026-10-17, `held`). Nothing to
  stop on, so the run proceeded to §2.
- §3: a Reel needs option 1 (owner original) or option 2 (partner media with
  written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**. CONTENT.md "Media and rights" says the
  same independently: "Venue-specific Reels and Collabs must use original or
  written partner-authorized media. Generic stock ... is limited to an occasional
  editorial Carousel."
- **Neither option 1 nor option 2 exists in the repo.** Checked mechanically rather
  than assumed: all **48** files in `assets/photos/` are already referenced by an
  existing `content/*.json` (`photo` or `slides[].bg_image`), so the unused set is
  **empty**. `git log -- assets/photos/` attributes every one of them to a
  `claude[bot]` pipeline commit; no human-supplied asset has landed. Every existing
  photo is third-party licensed stock (Unsplash / Wikimedia CC0) whose own sources
  slide states it is not the venue, so none can be promoted to a Reel asset.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at a707112, there is no other branch, and no `inbox/`, `incoming/`,
  `uploads/`, `media/` or `submissions/` path exists for owner uploads.
- No ramp flag is set in `queue.json` or any repo note (PIPELINE.md §1), so the ramp
  constrains nothing this run — the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### The §2 research passed — the stop is purely at §3

Worth recording because it is the strongest cafe-pillar topic to appear in weeks and
it is **editorial, not venue-specific**, so it would need no venue photo at all on a
Carousel day:

- Seoul city announced **「2026 서울미식 100선」** on **2026-10-06**, and alongside it
  the first-ever **「서울 카페·디저트 50선」**, a separate list aimed explicitly at
  tourists who travel to Seoul for coffee and desserts.
- The 100 list breaks down as 한식 27 / 양식 23 / 아시안 15 / 그릴 10 / 채식 8 /
  카페·디저트 9 / 바·펍 8, judged by ~60 domestic food experts; **25 venues are new
  this year**.
- **서울미식주간 (Seoul Gourmet Week) runs 2026-10-23 → 10-29** at DDP and across
  Seoul, with 서울레스토랑위크, 서울미식마켓, 서울미식투어 and 서울미식워크숍.
- Useful English search phrase: "Seoul Cafe and Dessert 50" / "Seoul Gourmet Week
  2026".

Sources (as of 2026-10-18): <https://mediahub.seoul.go.kr/archives/2019580>
(Seoul city media hub, published 2026-10-06 17:13, fetched and verified this run);
corroborated by <https://www.wikitree.co.kr/articles/1164258>. Supporting trend
context from <https://en.fnnews.com/news/202602151316437950> (2026-02-17: A Twosome
Place's signature cake sold ~3.2M units, +~30% YoY; Open Survey "Cafe Trend Report
2025" found >40% of consumers weigh bakery/dessert when choosing a cafe).

The individual 50-venue list was **not** confirmed from a primary source this run,
so no specific cafe was named — and naming one would have re-triggered the §3 venue
photo requirement anyway.

### Deliberately not done

Switching the slot to an editorial Carousel would have unlocked §3 option 3 and
shipped the topic above today. **Not done, and an agent should not do it.** §1
assigns Sunday a Reel, §0 forbids catching up missed days, and PIPELINE.md contains
no format-substitution rule; reformatting the slot to dodge the media gate is the
editorial call reserved for a human in the 2026-09-15 entry. Writing a stock-photo
Reel is also technically possible — `validate_rights()` (`scripts/publish.py:78`)
would pass it, see the permissiveness note below — and is a straight §3 violation.
Not done. A typography-only cover was likewise not used: the task prompt rules it
out for this account, and it would not satisfy §3 regardless.

### Verified working this run

The whole render path, including the Reel-only MP4 step, was exercised end to end on
existing content in a temp dir (nothing committed — there is no new item to render):

- `python3 scripts/cardnews.py content/2026-10-17-bukchon-visiting-hours-en.json
  <tmp>` → **7 slides, all 1080×1350, exit 0**, no errors. Pillow 13.0.0.
- `sudo apt-get install -y ffmpeg` succeeded, then `python3 scripts/reel.py ... <tmp>`
  → **1080×1920, 22.200s MP4, exit 0** (ffmpeg 6.1.1), confirmed 9:16 via `ffprobe`.
  Only the known benign warning: `! local: tracks.json 에 등록됐지만 파일이 없습니다`
  (`assets/music/*.mp3` is gitignored, so cloud Reels use synthesized audio).
- **So there is no technical obstacle to a Reel today.** The blocker is the §3
  rights rule alone — if a compliant asset existed, this run would have shipped.
- WebSearch works (returned the 2026-10-06 Seoul list and current cafe-trend
  coverage). WebFetch works (`mediahub.seoul.go.kr` and `en.fnnews.com` both
  fetched and verified).
- `queue.json` parses; 47 entries.

### Still blocked for a human (unchanged, re-checked)

- **The Instagram access token is confirmed dead**, no longer merely presumed — see
  the header. This is now the highest-value fix: it is the only thing stopping the
  one format that can ship, and two consecutive correct Carousels have been lost to
  it. Needs re-authorization through Instagram Login and a new `IG_ACCESS_TOKEN`
  secret. It did not affect today's decision, which is a §3 call either way.
- **The §3 media gate** needs one of the three editorial fixes in the 2026-09-15
  entry (drop in original photos / allow disclaimed stock on Reels / move
  venue-specific days to Carousel). Twenty-five Reel days lost so far.
- **`--max-turns 60`** is still unraised at `.github/workflows/daily-content.yml:80`,
  but the 10-17 run cleared it, so it is not the live fault. Still worth raising.
- **`ffmpeg` is still absent from the runner image** (`which ffmpeg` → nothing until
  installed). Per the 2026-09-22 note this is a per-run setup step, not a blocker.
- **Next real chance to ship is Wed 2026-10-21, a Carousel day** (§1 day 3, cafe) —
  and the 「서울 카페·디저트 50선」 topic above is a ready-made fit for that slot and
  pillar. It will still be **held at publish** unless the token is fixed first. Not
  queued here: §0 allows at most one item per KST day and forbids working ahead.

---

## 2026-10-16 (Fri), reel / restaurant — SKIPPED

Twenty-fourth consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-verified from scratch this run rather than inherited from the 2026-10-15 entry.

### The §3 decision, re-derived this run

- §1: `TZ=Asia/Seoul date` → Fri 2026-10-16, `%u` = 5 → **reel / restaurant /
  Collab candidate**.
- §0: no `pending` or `published` item for 2026-10-16 in `queue.json` (46 entries,
  newest is 2026-10-10, `held`). Nothing to stop on.
- §3: a venue-specific Reel needs option 1 (owner original) or option 2 (partner
  media with written permission). Option 3 (licensed stock) is restricted to a
  non-venue-specific editorial **Carousel**, which today is not. CONTENT.md
  "Media and rights" says the same thing independently: "Venue-specific Reels and
  Collabs must use original or written partner-authorized media."
- **Neither option 1 nor option 2 exists in the repo.** Checked mechanically, not
  assumed: all **47** files in `assets/photos/` are already referenced by an
  existing `content/*.json` (`photo` or `slides[].bg_image`) — the unused set is
  **empty**. So no owner-supplied or partner-licensed asset has arrived. Every
  existing photo is third-party licensed stock (Unsplash / Wikimedia CC0) whose
  own sources slide says it is not the venue, so none of them can be promoted to
  a Reel asset either.
- No new media channel appeared: `git fetch --all` leaves `main` level with
  `origin/main` at b9fac80, there is no other branch, and no inbox/manifest path
  exists for owner uploads.
- No ramp flag is set in `queue.json` or any repo note (PIPELINE.md §1), so the
  ramp constrains nothing this run — the skip is decided on §3 grounds alone.

Stopped under §0: "If rights, venue existence, or current operation cannot be
verified, stop without adding a queue item."

### Deliberately not done

The one thing that would have shipped today is switching the format to an editorial
Carousel to unlock §3 option 3. **Not done, and it should not be done by an agent.**
§1 assigns Friday a Reel, §0 forbids catching up missed days, and PIPELINE.md has no
format-substitution rule. Reformatting the slot to dodge the media gate is the
editorial call reserved for a human in the 2026-09-15 entry. Writing a stock-photo
Reel is also technically possible — `validate_rights()` (scripts/publish.py:78)
would pass it, see the "publish.py is more permissive than PIPELINE.md" note below —
and is a straight §3 violation. Not done.

### Verified working this run

- `python3 scripts/cardnews.py content/2026-10-10-seoul-alley-spending-en.json
  <tmp>` → **7 slides, all 1080×1350, exit 0**, no errors. Rendered to a temp dir,
  not committed, since there is no new content item to render. Pillow 12.3.0.
- WebSearch works (MICHELIN Guide Seoul & Busan 2026 Bib Gourmand additions
  returned current results). WebFetch works — the Wikimedia Commons API still
  reports `License: cc0` / `AttributionRequired: false` for the 2026-10-10 cover
  photo, so that post's recorded rights basis re-verifies.
- `queue.json` parses; 46 entries.

### Still blocked for a human (unchanged, re-checked)

- **`ffmpeg` is absent from this runner** (`which ffmpeg` → nothing), so
  `scripts/reel.py` could not have produced the 9:16 MP4 today without a runtime
  `apt-get install`. Per the 2026-09-22 note this is a per-run setup step, not a
  blocker, but `.github/workflows/daily-content.yml` still has no install step.
- **`--max-turns 60` is still unraised** at `.github/workflows/daily-content.yml:80`.
  Unchanged since the 10-15 entry; it is what lost Wed 2026-10-14.
- **The Instagram access token is still presumed invalid** (code 190, session
  invalidated — see the header). Not checkable by an agent; assume it stands. It
  did not affect today's decision, which is a §3 media call either way.
- **Next real chance to ship is Sat 2026-10-17, a Carousel day** (§1 day 6, local).
  It needs the token fixed to actually publish, and a lean enough run to clear 60
  turns. Not queued here — §0 allows at most one item per KST day and forbids
  working ahead.

---

## 2026-10-15 (Thu), reel / bar — SKIPPED

Twenty-third consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. The §3 media blocker is unchanged and was
re-verified from scratch rather than inherited. **New this run: the 2026-10-14
Carousel gap is diagnosed (see the header) — it died on `--max-turns 60`, so the
one format that can ship lost a fourth day.**

`TZ=Asia/Seoul date` → Thursday 2026-10-15 11:13 KST, `+%u` → 4 → §1 row 4 → reel /
bar, Collab **optional**; the run prompt set the same format. Working tree clean at
start (`git status --porcelain --untracked-files=all` → 0 lines). `queue.json` holds
46 items — 33 `held`, 13 `published`, **zero** `pending`. No ramp flag (§1): still
only prose in CONTENT.md, PIPELINE.md and this file.

**§0 same-day check passes.** No `2026-10-15` string appears anywhere in
`queue.json`, so there is no same-day `pending` or `published` item. Nothing has
landed in the repo since the 2026-10-13 skip commit (b9037bd), whose only change was
to this file — note that this means **2026-10-14 left no trace in the repo at all**,
which is how the turn-cap failure stayed silent again.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. Re-checked this run:

- **No owner-supplied original media exists.** A `find` across the repo for
  `*.mp4`/`*.mov`/`*.heic`/`*.dng`/`*.m4v`/`*.webm`/`*.mp3`/`*.wav`/`*.png` outside
  `.git` returns **nothing** — still not one frame of video in a repo for a Reel-led
  account. A `find` for `*inbox*`/`*incoming*`/`*upload*`/`*owner*`/`*original*`/
  `*partner*` directories also returns nothing.
- **`assets/photos/` holds 47 files; 46 are agent-added stock.** Re-audited per file
  with `git log --diff-filter=A`: 46 of 47 were added by `claude[bot]` in `content:`
  pipeline commits between 2026-08-25 and 2026-10-10, all under the pre-2026-09-14
  policy that permitted mood-matched stock.
- **The one human-added file fails on three independent grounds today.**
  `cheongildip-en.jpg` (Steve, 392aefd, 2026-08-25):
  - **(a) Wrong pillar.** It is a `local` subject and today is the `bar` slot. The
    2026-10-13 entry noted this ground lapses on `local` Tuesdays; today it applies
    again.
  - **(b) Wrong venue.** It depicts Cheongildip, already published 2026-08-25
    (media_id 17966641104247745). §3 forbids using a photo "as if it depicts the
    named place" for any other venue, so it cannot carry a Reel about a bar.
  - **(c) No rights record, and the file argues against "owner-shot."** Re-confirmed
    this run: `content/2026-08-25-cheongildip-en.json` has **no** `policy_version`,
    `asset_source`, `rights_confirmed` or `rights_note` (its only keys are `slug`,
    `pillar`, `handle`, `publish_at`, `photo`, `slides`, `caption`, `hashtags`), and
    the image is 1600×939 progressive JPEG with **zero EXIF tags** — the signature of
    a web-delivered stock image, not a camera original. §3 requires those facts to be
    *confirmed*; the evidence points the other way.
- **Option 2 is unavailable.** No partner permission record exists anywhere in the
  repo, and an unattended run cannot obtain written permission from a venue.
- **Option 3 does not reach this format.** §3 limits licensed stock to a
  non-venue-specific editorial *Carousel*; the restriction is on the **format**, and
  CONTENT.md closes it from the other side ("limited to an occasional editorial
  Carousel"). §1 fixes Thursday as a Reel.

A typography-only cover is not an escape hatch either: this is a food/venue account
and the run brief requires a real licensed photo on every post.

### Not blocking: the bar pillar has verifiable material

Checked so the media finding is not confounded with "nothing to write about."
**Asia's 50 Best Bars 2026** (announced in Macau, reported 2026-07-29) puts four
Seoul bars in the top 50 — **Zest** No. 2 in Cheongdam-dong (Korea's best bar for a
third straight year), **Alice** No. 13 in Gangnam, **Bar Cham** No. 33 in a restored
hanok in Jongno, and **M+MS** No. 42, a newcomer — with Gonggan, Charles H, Le
Chamber and Soko in the 51–100 band. Source:
`koreatimes.co.kr/.../20260729/seoul-claims-4-spots-on-asias-50-best-bars-2026-zest-retains-no-2-ranking`
(WebFetch, as of 2026-10-15).

Two caveats for whoever picks this up. First, **all four top-50 Seoul bars are
already covered** by this account (`2026-08-25-zest-seoul-en`,
`2026-09-05-alice-cheongdam-en`, `2026-08-29-bar-cham-en`, `2026-09-01-mms-bar-en`),
as are all four of the 51–100 entries, so a venue-specific bar Reel would need either
a new venue or an explicit "2026 list moved" angle. Second, the one angle that is
genuinely new — the ranking shuffle itself — is **non-venue-specific editorial**,
which is exactly the shape §3 option 3 permits for a Carousel and forbids for a Reel.
That is worth noting to a human: the available material and the available media
licence point at opposite formats.

### Verified working this run

- WebSearch works. WebFetch works on `koreatimes.co.kr`.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0, re-run this session
  against `content/2026-10-10-seoul-alley-spending-en.json` into a scratch directory
  (not committed). Output dimensions checked per file, not just the exit code.
- The Reel MP4 path still needs `sudo apt-get install -y ffmpeg` at runtime; not
  exercised this run, as there was no compliant media to build from.

---

## 2026-10-13 (Tue), reel / local — SKIPPED

Twenty-second consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. **New this run: today's pillar is `local`,
which is the first time the slot pillar has matched the one human-added photo in the
repo.** Yesterday's entry rejected that file on three grounds, one of which was
"wrong pillar" — that ground lapses today, so grounds (a) and (b) were re-examined
directly rather than inherited. They hold, and new technical evidence strengthens
(a). Detail below.

`TZ=Asia/Seoul date` → Tuesday 2026-10-13 13:22 KST, `+%u` → 2 → §1 row 2 → reel /
local, **Collab candidate**; the run prompt set the same format. Working tree clean
at start (`git status --porcelain --untracked-files=all` → 0 lines). `queue.json`
holds 46 items — 33 `held`, 13 `published`, **zero** `pending`. No ramp flag (§1):
still only prose in CONTENT.md, PIPELINE.md and this file.

**§0 same-day check passes.** Zero queue items carry a `publish_at` on 2026-10-13,
and there is no `2026-10-13` string anywhere in `queue.json`. No same-day `pending`
or `published` item exists. Nothing has landed in the repo since the 2026-10-12 skip
commit (3d69f75), whose only change was to this file.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. Re-checked from scratch:

- **No owner-supplied original media exists.** Working tree clean. A `find` across
  the repo for `*.mp4`/`*.mov`/`*.heic`/`*.dng`/`*.m4v`/`*.webm`/`*.mp3`/`*.wav`
  outside `.git` returns **nothing** — still no video footage of any kind in a repo
  for a Reel-led account. A `find` for `*inbox*`/`*incoming*`/`*upload*`/`*owner*`/
  `*original*`/`*partner*`/`*submit*` directories also returns nothing.
- **`assets/photos/` holds 47 files; 46 are agent-added stock.** Re-audited per file
  this run with `git log --diff-filter=A`: 46 of 47 were added by `claude[bot]` in
  `content:` pipeline commits between 2026-08-25 and 2026-10-10, all under the
  pre-2026-09-14 policy that permitted mood-matched stock.
- **The one human-added file still does not qualify — and the provenance gap is now
  evidenced, not just unrecorded.** `cheongildip-en.jpg` (Steve, 392aefd,
  2026-08-25). Today it clears the pillar test — it is a `local` subject and this is
  the `local` slot — so the other two grounds carry the decision alone, and each is
  independently sufficient:
  - **(a) No rights record, and the file itself argues against "owner-shot."**
    `content/2026-08-25-cheongildip-en.json` carries no `asset_source`,
    `rights_confirmed` or `rights_note` (confirmed by reading it in full this run).
    New this run, the image was inspected rather than just its metadata record:
    **1600×939, progressive JPEG, zero EXIF** — no camera make/model, no capture
    timestamp, no lens or exposure data. That is the signature of a web-delivered
    stock image, not a camera original, whose EXIF would normally survive into a
    committed file. So the honest reading is not "owner media missing its
    paperwork"; it is "probably the same category of stock as the other 46, selected
    by a human under the old policy." §3 requires those facts to be *confirmed*, and
    the evidence points the wrong way.
  - **(b) Wrong venue.** It depicts Cheongildip, published 2026-08-25
    (media_id 17966641104247745). §3 forbids using a photo "as if it depicts the
    named place" for any other venue, so it cannot carry a Reel about a different
    local spot. Re-running Cheongildip itself is not a fix either: it would be a
    duplicate of a published post, and (a) would still block it.
- **Option 2 is unavailable.** No partner permission record exists anywhere in the
  repo, and an unattended run cannot obtain written permission from a venue.
- **Option 3 does not reach this format.** §3 limits licensed stock to a
  non-venue-specific editorial *Carousel*; the restriction is on the **format**, and
  CONTENT.md closes it from the other side ("limited to an occasional editorial
  Carousel"). §1 fixes Tuesday as a Reel.

### The Collab path does not unblock Tuesday either

Tuesday is the week's first **Collab candidate** slot (§1 row 2), which the Monday
entries above never had to address. It does not create a route to shipping, for two
independent reasons:

1. **It still needs compliant media first.** §3's Collab paragraph is additive to the
   media rules, not an alternative to them — CONTENT.md is explicit that "Venue-
   specific Reels **and Collabs** must use original or written partner-authorized
   media." A Collab item with `rights_confirmed: true` cannot be written today for
   exactly the reasons above, and writing one with `rights_confirmed: false` is not
   a schema the policy permits.
2. **Even a well-formed Collab item could not be queued today.** §3 says to keep
   `collab_status: requested` and "do not queue it as pending until the partner
   accepts," and CONTENT.md notes the current Instagram Login integration "cannot
   invite collaborators automatically; this step needs a human operator." So the
   best case for a Collab Tuesday is a non-pending item awaiting a human — not a
   post. §0's instruction to stop without adding a queue item reaches the same place.

### Not blocking: the local pillar has verifiable material

Checked so the media finding is not confounded with "nothing to write about." The
**KTO "K-Local Food 33"** program is a well-sourced, genuinely English-audience local
topic that this account has not covered. Verified by WebFetch against two Korea Times
articles:

- `koreatimes.co.kr/.../20250924/kto-launches-campaign-showcasing-koreas-hidden-culinary-gems`
  (published 2025-09-24, updated 2025-09-25): the Korea Tourism Organization runs
  "K-Local Food Trip: 33 Must-Try Destinations," co-curated with the Ministry of
  Culture, Sports and Tourism, covering 33 local food destinations; launched at
  Pyongyangok, a century-old eatery in Seoul's Seodaemun District; names Andong
  (North Gyeongsang) with jjimdak and Andong soju.
- `koreatimes.co.kr/.../20260826/food-hunters-sparks-enthusiasm-for-k-food-with-10-mil-views-on-social-media`
  (published 2026-08-26): the 2026 "K-Local Food Hunters 33" run drew 33 creators
  from 13 countries (~29M combined followers) on a five-day, four-night trip through
  Gangwon, Jeolla and Gyeongsang, producing ~900 posts and 10M+ cumulative views;
  top item was hanwoo mungtigi at ~447k views. KTO plans an official 33-dish list on
  VISITKOREA in four languages.

**Caveat for whoever writes this up:** the full official 33-item list was **not**
found on an official source this run — the per-city pairings in circulation come
from commercial travel sites (e.g. seoulstart.com, last updated 2026-06-05, which
lists Chuncheon/dakgalbi, Suwon/wanggalbi, Jeonju/bibimbap, Andong/jjimdak,
Busan/dwaeji gukbap and others) and sources disagree on details. §2 requires an
official listing, so the city-dish pairings would need confirmation against
VISITKOREA before going in copy; the program-level facts above are solidly sourced.
Note also that this is a **non-venue-specific editorial** topic — i.e. exactly the
shape §3 option 3 permits on a **Carousel**. It is a strong candidate for Wed
2026-10-14 or Sat 2026-10-17, not for today.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-13 Tuesday → §1 row 2 → reel / local.
- §0 same-day gate: no `pending`, no same-day `publish_at`.
- **WebSearch works** (2 queries returned results). **WebFetch works** — fetched both
  Korea Times articles above and seoulstart.com in full, with datelines.
- **`scripts/cardnews.py` renders 7 slides at 1080×1350 with no errors** (exit 0),
  run against `content/2026-10-10-seoul-alley-spending-en.json` into a scratch dir.
- **`scripts/reel.py` renders a valid 9:16 MP4** — `ffprobe` confirms 1080×1920,
  h264 + aac, 22.2s. `ffmpeg` was again **absent** from the runner image;
  `sudo apt-get install -y ffmpeg` succeeded (6.1.1) and the Reel leg then worked,
  re-confirming the 2026-09-22 finding that this is a per-run setup step, not a
  blocker. Audio is ffmpeg-synthesized because `assets/music/*.mp3` is gitignored
  (`! local: tracks.json 에 등록됐지만 파일이 없습니다`).
- One trap worth recording for future runs: the MP4 is **not** valid until `reel.py`
  exits. Probing it mid-write gives `moov atom not found`, which looks like a
  renderer failure but is just an unfinalized file — the render takes ~53s. Wait for
  exit before `ffprobe`.
- `pillow` 12.3.0, `python3` present. Render verification output was written to
  `/tmp`, **not** committed, since there is no publishable item today.

So the environment is fully healthy and the render path is proven end to end on both
formats. Nothing technical stopped this run; the §3 media rule did.

---

## 2026-10-12 (Mon), reel / restaurant — SKIPPED

Twenty-first consecutive Reel-day skip. No content JSON, no rendered output
committed, no change to `queue.json`. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. One blocker survives
the re-check and it is decisive: media. **New this run: the single human-added photo
in the repo was examined directly and ruled out on three independent grounds (see
below) — the first time that file has been assessed rather than waved past as
"predates the policy."**

`TZ=Asia/Seoul date` → Monday 2026-10-12 12:06 KST, `+%u` → 1 → §1 row 1 → reel /
restaurant, Collab optional; the run prompt set the same format. Working tree clean
at start (`git status --porcelain --untracked-files=all` → 0 lines). `queue.json`
holds 46 items — 33 `held`, 13 `published`, **zero** `pending`. No ramp flag (§1):
a repo-wide search for "ramp" still returns only prose in CONTENT.md, PIPELINE.md
and this file.

**§0 same-day check passes.** Checking `publish_at` specifically rather than
grepping the file (per the 2026-10-11 entry's recommendation): zero queue items
carry a `publish_at` on 2026-10-12, and there is no `2026-10-12` string anywhere in
`queue.json`. No same-day `pending` or `published` item exists.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked from
scratch:

- **No owner-supplied original media exists.** Working tree clean, so nothing was
  dropped in. `assets/` still holds only `fonts/`, `music/`, `photos/`. A `find`
  across the repo for `*.mp4`/`*.mov`/`*.heic`/`*.dng`/`*.m4v`/`*.webm`/`*.mp3`/
  `*.wav` outside `.git` returns **nothing** — there is still no video footage in
  this repo at all, which for a Reel account is the whole problem. A `find` for
  `*inbox*`/`*incoming*`/`*upload*`/`*owner*`/`*original*`/`*partner*`/`*submit*`
  directories also returns nothing.
- **`assets/photos/` holds 47 files; 46 are agent-added stock.** Audited per file
  this run with `git log --diff-filter=A` rather than by sampling the recent adds:
  every one of the 46 was added by `claude[bot]` in a `content:` pipeline commit
  between 2026-08-25 and 2026-10-10, all under the pre-2026-09-14 policy that
  permitted mood-matched stock.
- **The one human-added file does not qualify.** `cheongildip-en.jpg` was committed
  by Steve (392aefd, 2026-08-25, "content: English + photo-required pivot"). It
  fails on three counts, any one of which is sufficient: (a) **no rights record** —
  its content JSON (`content/2026-08-25-cheongildip-en.json`) carries no
  `asset_source`, `rights_confirmed` or `rights_note`, so there is nothing
  establishing it as owner-shot rather than stock Steve selected under the old
  policy, and §3 requires those facts to be confirmed; (b) **wrong venue** — it
  depicts Cheongildip, already published on 2026-08-25, and §3 forbids using it "as
  if it depicts the named place" for any other venue; (c) **wrong pillar** — it is a
  local/street-food subject, not today's restaurant slot. So the provenance gap is
  real, not merely a paperwork technicality.
- **Option 2 is unavailable.** No partner permission record exists anywhere in the
  repo, and an unattended run cannot obtain written permission from a venue.
- **Option 3 does not reach this format.** §3 limits licensed stock to a
  non-venue-specific editorial *Carousel*. The restriction is on the **format**, not
  merely on venue-specificity, so "a stock-photo editorial Reel" is not a loophole —
  CONTENT.md closes it from the other side too ("limited to an occasional editorial
  Carousel"). Converting Monday to a Carousel instead is fix option 3 in the
  2026-09-15 entry: an editorial decision, explicitly reserved for a human, and §1
  fixes Monday as a Reel.

The per-run restatement of the §3/publish.py mismatch still holds: `validate_rights`
(`scripts/publish.py:78`) would accept `asset_source: licensed_stock` on a Reel,
because it checks the value against `{original, partner_licensed, licensed_stock}`
without consulting `format`. The publisher is more permissive than the policy, so
the policy is enforced only here, by the authoring run declining to write the file.

### Not blocking: the restaurant pillar has verifiable material

Checked so the media finding is not confounded with "nothing to write about." The
2026 Michelin Bib Gourmand selection gives a well-sourced restaurant pool, verified
by WebFetch against Korea JoongAng Daily (`koreajoongangdaily.com/lifestyle/
michelin-releases-2026-bib-gourmand-adds-8-new-korean-restaurants/12491521`,
published 2026-02-26): 71 restaurants total, 51 in Seoul and 20 in Busan, threshold
"a full meal under 45,000 won per person", with eight new entries. Three Seoul
additions are uncovered by this account and would suit a Monday restaurant slot:

- **3rd Samgyetang** — Seocho District; samgyetang with a multi-ingredient broth
  topped with mung bean and pine nut purées and mugwort paste; founded 1973.
- **Andeok** — Jongno District; beef naengguksu and mandutguk.
- **Oilje** — Yongsan District; perilla seed miyeok-guk, rice cooked in a cast-iron
  pot in an open kitchen.

(The fourth new Seoul entry, **Gosari Express**, is already covered —
`2026-09-07-gosari-express-en`.) A separate long-running candidate, **Mijin**
(Jongno), surfaced as a cold-buckwheat-noodle specialist whose Michelin listing gives
Jongno-gu Jongno 19, Le Meilleur Jongno Town, and describes it as serving the
Gwanghwamun area since 1952 with its own noodle and broth factory in the basement —
but its **hours could not be confirmed from an official listing** and the unit number
differs between sources, so it would not clear §2 as written without further work.
The three Bib Gourmand entries above have no such gap at the pillar level.

That caveat is secondary: §2 is fixable by more research within a run, §3 is not
fixable by an agent at all. Had media been available, this run would have had a
publishable Monday restaurant topic.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-12 Monday → §1 row 1 → reel / restaurant.
- §0 same-day gate: no `pending`, no same-day `publish_at`.
- **WebSearch works** (3 queries returned results). **WebFetch works** — fetched the
  Korea JoongAng Daily article above in full with its dateline and figures, and
  `en.wikipedia.org` returned content. Two URLs failed for their own reasons, not
  the tool's: `guide.michelin.com` returns an **empty body** (client-rendered, so
  Michelin listings are unusable via WebFetch — worth knowing, since it is the
  natural §2 source for award facts), and `asianews.network` returns **HTTP 403**.
- **`scripts/cardnews.py` renders 7 slides at 1080×1350 with no errors** (exit 0),
  run against `content/2026-10-10-seoul-alley-spending-en.json` into a scratch dir.
- **`scripts/reel.py` renders a valid 9:16 MP4** — `ffprobe` confirms 1080×1920,
  22.2s. `ffmpeg` was **absent** from this runner image; `sudo apt-get install -y
  ffmpeg` succeeded (6.1.1) and the Reel leg then worked, re-confirming the
  2026-09-22 finding that this is a per-run setup step and not a blocker. Audio is
  ffmpeg-synthesized because `assets/music/*.mp3` is gitignored (`! local:
  tracks.json 에 등록됐지만 파일이 없습니다`).
- `pillow` 12.3.0, `python3` present. Render verification output was written to
  `/tmp`, **not** committed, since there is no publishable item today.

So the environment is fully healthy and the render path is proven end to end on both
legs. The blocker is editorial input, not tooling.

### Unchanged, still needing a human

- **The Instagram token is still dead** (see the header). Not checkable from here;
  the next Carousel day, Wed 2026-10-14, will be held unless it is reset first.
- **`--max-turns` is still 60.** `.github/workflows/daily-content.yml:80` re-checked
  this run and unchanged; `timeout-minutes: 30` at line 37. An agent cannot push it
  (no `workflows: write`).
- The prompt's `DRY RUN 여부:` line was **blank** again, consistent with the
  `schedule` trigger as diagnosed in the 2026-10-11 entry, so this was read as a
  real (non-dry) run and this entry is committed.

---

## 2026-10-11 (Sun), reel / cafe — SKIPPED

Twentieth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. Every gate re-checked against the runner and the repo
this run rather than inherited from the entries below. One blocker survives the
re-check and it is decisive: media. **New this run: the publish-side token is dead
(see the header) and the cafe pillar's candidate pool is healthy** — so, as on
2026-10-09 for restaurants, the media gate rather than topic exhaustion is what
stops Sunday.

`TZ=Asia/Seoul date` → Sunday 2026-10-11 11:42 KST, `+%u` → 7 → §1 row 7 → reel /
cafe, Collab optional; the run prompt set the same format. Working tree clean at
start (`git status --porcelain --untracked-files=all` → 0 lines). `queue.json` holds
46 items — 33 `held`, 13 `published`, **zero** `pending`. No ramp flag (§1): a
repo-wide search of `*.json`/`*.yml`/`*.yaml` for "ramp" still returns nothing, so
the only hits remain prose in CONTENT.md, PIPELINE.md and this file.

**§0 same-day check passes.** No queue item carries a `publish_at` on 2026-10-11.
`grep -c 2026-10-11 queue.json` returns 1, but that single hit is the **`held_at`**
of the 2026-10-10 item (held just after midnight), not a same-day post — exactly
the scheduled-vs-actual ambiguity the 2026-10-08 entry asked a human to fix in §0's
wording. Checking `publish_at` specifically rather than grepping the file resolves
it; the gate is clean either way, but the wording is still worth tightening.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked
from scratch:

- **No owner-supplied original media exists.** `git status --porcelain
  --untracked-files=all` returns 0 lines, so nothing has been dropped in. `assets/`
  still holds only `fonts/`, `music/`, `photos/`. A `find` across the repo for
  `*.mp4`/`*.mov`/`*.heic`/`*.dng`/`*.m4v`/`*.avi`/`*.webm`/`*.mp3`/`*.wav` outside
  `.git` returns **nothing** — there is no video footage in this repo at all, which
  for a Reel account is the whole problem. A `find` for
  `*inbox*`/`*incoming*`/`*upload*`/`*owner*`/`*submit*`/`*original*`/`*partner*`
  directories also returns nothing.
- **`assets/photos/` holds 47 files, all agent-added stock.** `git log` on that
  path shows the five most recent adds (adda1cb 10-10, 59fa888 10-07, 0d38369
  09-26, ffe577d 09-23, b1863f5 09-19) are every one of them `claude[bot]` Carousel
  stock. Nothing owner-supplied has ever been added, on any day.
- **Option 2 is unavailable.** No partner permission record exists anywhere in the
  repo, and an unattended run cannot obtain written permission from a venue.
- **Option 3 does not reach this format.** §3 limits licensed stock to a
  non-venue-specific editorial *Carousel*. The restriction is on the **format**,
  not merely on venue-specificity, so "a stock-photo editorial Reel" is not a
  loophole — CONTENT.md closes it from the other side too ("limited to an
  occasional editorial Carousel"). Converting Sunday to a Carousel instead is fix
  option 3 in the 2026-09-15 entry: an editorial decision, explicitly reserved for
  a human, and §1 fixes Sunday as a Reel.

The per-run restatement of the §3/publish.py mismatch still holds: `validate_rights`
(`scripts/publish.py:78`) would accept `asset_source: licensed_stock` on a Reel,
because it checks the value against `{original, partner_licensed, licensed_stock}`
without consulting `format`. The publisher is more permissive than the policy, so
the policy is enforced only here, by the authoring run declining to write the file.

### Not blocking: the cafe pillar has verifiable material

Checked so the media finding is not confounded with "nothing to write about." There
is a current, well-sourced cafe/dessert angle: the 2026 tteok dessert boom.
Verified by WebFetch against The Korea Herald (`mbiz.heraldcorp.com/article/10846414`,
dated 2026-08-20) — national tteok sales 929.1bn won in 2024, up 65% from 564.1bn
in 2018; E-mart frozen tteok +171.2% YoY for Aug 1-18; Shinsegae Sweet Park +31.1%
YoY Jul 1-Aug 17; Lotte main branch dessert +60% Aug 1-18; named brands Changuk
Tteok (pop-up at The Hyundai Seoul, Yeouido, from Aug 14; flagship in Gwangju),
Hanjeong-seon, Gyeonggi Tteokjip, Gyeonghoeru, Golden Piece, 1994 Seoul. Jaha
(Jongno, Gyeonghuigung 2-gil 7) surfaced as a tteok-cafe candidate, though its
address came from a review aggregator and **its hours could not be confirmed from
an official listing**, so it would not clear §2 as written without further work.

That caveat is secondary: §2 is fixable by more research within a run, §3 is not
fixable by an agent at all. Had media been available, this run would have had a
publishable Sunday cafe topic.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-11 Sunday → §1 row 7 → reel / cafe.
- §0 same-day gate: no `pending`, no same-day `publish_at`.
- **WebSearch works** (3 queries returned results). **WebFetch works** on
  `mbiz.heraldcorp.com` — returned the full article with dateline and statistics.
- **`scripts/cardnews.py` renders 7 slides at 1080×1350 with no errors**, run
  against `content/2026-10-10-seoul-alley-spending-en.json` into a scratch dir.
- **`scripts/reel.py` renders a valid 1080×1920 (9:16) 22.2s MP4**; `ffmpeg` was
  already present on this runner image at `/usr/bin/ffmpeg` (6.1.1), so no install
  was needed this run. As documented, audio is ffmpeg-synthesized because
  `assets/music/*.mp3` is gitignored (`! local: tracks.json 에 등록됐지만 파일이
  없습니다`).
- Render verification output was written to `/tmp`, **not** committed, since there
  is no publishable item today.

So the environment is fully healthy and the render path is proven end to end on
both legs. The blocker is editorial input, not tooling.

### Note on the dry-run flag

The prompt's `DRY RUN 여부:` line was **blank**, not `true`/`false`. That is the
`schedule` trigger: `daily-content.yml` interpolates `${{ inputs.dry_run }}`, which
is the empty string on a cron run, whereas `workflow_dispatch` would render the
literal `false` from its default. Read as a real (non-dry) run, which is why this
entry is committed. Worth making explicit in the workflow (`${{ inputs.dry_run ||
'false' }}`) so a future run does not have to infer it.

---

## 2026-10-09 (Fri), reel / restaurant — SKIPPED

Nineteenth consecutive Reel-day skip. No content JSON, no rendered output committed,
no change to `queue.json`. Every gate re-checked against the runner and the repo
this run rather than inherited. One blocker survives the re-check — media — and it
alone is decisive. **New this run: the restaurant pillar's candidate pool is
healthy, which is the opposite of what 2026-10-08 found for bars** — so the media
gate, not topic exhaustion, is what is stopping Friday.

`TZ=Asia/Seoul date` → Friday 2026-10-09 12:30 KST, `+%u` → 5 → §1 row 5 → reel /
restaurant, Collab **candidate**; the run prompt set the same format. Working tree
clean at start (`git status --porcelain --untracked-files=all` → 0 lines).
`queue.json` holds 45 items — 32 `held`, 13 `published`, **zero** `pending`. No ramp
flag (§1): a repo-wide search of `*.json`/`*.yml`/`*.yaml` for "ramp" still returns
nothing, so the only hits remain prose in CONTENT.md, PIPELINE.md and this file.

**§0 same-day check passes cleanly.** No queue item carries a `publish_at` on
2026-10-09, and `grep -c 2026-10-09 queue.json` returns 0 — so unlike 2026-10-08,
the scheduled-vs-actual ambiguity that entry flagged did not even arise this run.
That ambiguity is still unresolved in §0's wording and still worth a human fix.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked:

- **no owner-supplied original media exists.** `git status --porcelain
  --untracked-files=all` returns 0 lines, so nothing has been dropped in; `assets/`
  still holds only `fonts/`, `music/` and `photos/`; a `find` for
  `*inbox*`/`*incoming*`/`*upload*`/`*owner*`/`*submitted*`/`*original*` directories
  and for any `.mp4`/`.mov`/`.heic`/`.dng`/`.m4v`/`.avi`/`.webm` outside `.git`
  returns nothing. `assets/photos/` still holds **46** files, unchanged since
  2026-10-07; the three newest adds (59fa888 10-07, 0d38369 09-26, ffe577d 09-23)
  are all `claude[bot]` Carousel stock. **Nothing owner-supplied has ever been
  added, and nothing at all for 13 days;**
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.** The
  constraint binds on format, not only on venue-specificity, so an editorial
  Korean-fine-dining angle does not escape it either. Friday is a Reel, so option 3
  is closed.

Friday is additionally a **Collab candidate** day, which tightens the same gate
rather than loosening it: §3 requires a Collab to use original or partner-authorized
media and to stay `collab_status: requested` until a partner accepts, and an
unattended run can neither obtain the media nor solicit the acceptance.

Reusing an existing `assets/photos/` file would violate the rule twice — stock on a
Reel, and stock standing in for a named venue. Deliberately did **not** write
`asset_source: "licensed_stock"` + `rights_confirmed: true` for a Reel: that still
passes `validate_rights()` (scripts/publish.py has no format check; gap first logged
2026-09-15, **still open**) while violating §3. A typography-only cover with no
photo was also rejected — the run prompt independently ruled it out for this
food/venue account, matching §3/§4. The CC/KOGL public-licence reading of §3 option
2, raised and rejected on 2026-09-24 and 2026-09-25, is not reopened: loosening a
rights rule on a live account is outward-facing and not a call for an unattended
run. Switching Friday to a Carousel to dodge the gate is the same kind of editorial
decision and was likewise not taken.

### New: the restaurant pillar still has a well-documented candidate pool

The 2026-10-08 entry recorded that the **bar** pillar had exhausted its best-
documented candidates (all eight Seoul entries on Asia's 50 Best Bars 2026 already
covered). Checked the equivalent for restaurants this run, and the picture is the
reverse. Asia's 50 Best Restaurants 2026 (announced Hong Kong, 2026-03-25) put six
Seoul restaurants in the top 50: Mingles (4), Onjium (14), Eatanic Garden (26), Mosu
(41), Bium (43), 7th Door (49); San, a Gangnam restaurant opened 2024, took "One to
Watch", and Onjium's Cho Eun-hee took Asia's Best Female Chef 2026. Of those, only
**Mingles and Onjium** are already covered in `content/`. **Eatanic Garden, Mosu,
Bium, 7th Door and San are all unused** — five verified, currently-operating,
English-searchable restaurant subjects sitting ready.

So Friday is not short of subjects; it is short of one photo per subject. If a human
drops original or partner-licensed media into `assets/photos/` for any one of those
five, a Friday Reel can be authored immediately with no other change to the repo.

### Verified working this run

- `scripts/cardnews.py` rendered **7/7** slides at 1080×1350 from existing content,
  exit 0, and slide 1 was **opened and visually inspected** — English copy, no
  overflow, no collision, correct branding. (Per the 2026-09-16 lesson: `cardnews.py`
  clips silently and exits 0, so renders must be looked at, not exit-code checked.)
- `scripts/reel.py` produced a valid **1080×1920, 22.2s** MP4 (ffprobe-confirmed),
  exit 0, using synthesized audio — `assets/music/restaurant.mp3` is registered in
  `tracks.json` but gitignored and absent, as documented.
- **ffmpeg is still absent from the runner image** and was installed at runtime again
  (`sudo apt-get install -y ffmpeg` → 6.1.1-3ubuntu5, exit 0). Per-run setup step,
  not a blocker; adding it to `daily-content.yml` would still save the install.
- **WebSearch works. WebFetch works** (korea.stripes.com returned usable content).
  Two routing notes for future runs: `theasian50best.com` does **not** resolve
  (ENOTFOUND), and `theworlds50best.com/asia/...` now 301-redirects to `the50.com`,
  which then returns **404** — use a news source or the rebuilt site's own
  navigation rather than the old deep links.
- `.github/workflows/daily-content.yml:80` still reads `--max-turns 60`, and line
  25-27 still grants only `contents: write` / `id-token: write` — **no `workflows:
  write`**, so an agent still cannot raise it or add the ffmpeg step. Unchanged.

---

## 2026-10-08 (Thu), reel / bar — SKIPPED

Eighteenth consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. No content JSON, no
rendered output committed, no change to `queue.json`. One blocker survives the
re-check — media — and it alone is decisive. Both render paths were exercised end to
end this run and both work. **Two new things this run: the bar pillar has exhausted
its best-documented candidate pool (all eight Seoul entries on Asia's 50 Best Bars
2026 are already covered), and the 2026-10-07 Carousel shipped despite `--max-turns
60` never being raised — see the header.**

`TZ=Asia/Seoul date` → Thursday 2026-10-08 12:25 KST, `+%u` → 4 → §1 row 4 → reel /
bar, Collab **optional**; the run prompt set the same format. Working tree clean at
start (`git status --porcelain --untracked-files=all` → 0 lines). `queue.json` now
45 items — 32 `held`, 13 `published`, **zero** `pending`. No ramp flag (§1): a
repo-wide search of `*.json`/`*.yml`/`*.yaml` for "ramp" still returns nothing, so
the only hits remain prose in CONTENT.md, PIPELINE.md and this file.

**§0 same-day check, with a wrinkle worth recording.** No queue item whose
`publish_at` falls on 2026-10-08, so the gate passes. But `grep -c 2026-10-08
queue.json` returns 1, because `2026-10-07-seoul-cafe-churn-en` carries
`published_at: 2026-10-08T02:22:59+09:00` — the publisher posted it **after
midnight KST**, seven hours past its 18:30 slot. Read literally, §0's "if a
same-day `pending` or `published` queue item exists, stop" would consume today on
an item scheduled for yesterday. This run reads §0 as keyed on the **scheduled**
day (`slug`/`publish_at`), consistent with every entry below. It made no
difference today — the media gate stops this run anyway — but on a Wednesday or
Saturday it would decide whether a shippable Carousel gets written, so a human
should either tighten §0's wording or find out why the 19:00 KST publisher is
running past midnight.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked this
run:

- **no owner-supplied original media exists.** `git status --porcelain
  --untracked-files=all` returns 0 lines, so no file has been dropped in; `assets/`
  still holds only `fonts/`, `music/` and `photos/`; a `find` for
  `*inbox*`/`*incoming*`/`*upload*`/`*owner*`/`*submitted*` directories and for any
  `.mp4`/`.mov`/`.heic`/`.dng`/`.m4v`/`.avi` outside `.git` returns nothing.
  Provenance re-derived this run with `git log --diff-filter=A` over all **46** files
  in `assets/photos/`: every file has an add-commit (`comm` against the add-list
  returns empty), spread over 45 commits — 44 by `claude[bot]`, and the sole
  human-added one (`cheongildip-en.jpg`, 392aefd, Steve, 2026-08-25) predates the
  policy rewrite and is itself stock, with **no** `policy_version`, `asset_source`,
  `rights_confirmed` or `rights_note` field in its JSON, so it carries no documented
  rights basis and cannot stand in as owner-original media. The newest two adds are
  59fa888 (10-07) and 0d38369 (09-26), both bot-fetched Carousel stock. **No
  owner-supplied file has ever been added, and nothing at all for 12 days;**
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.** The
  constraint binds on format, not only on venue-specificity, so an editorial
  drinking-culture angle does not escape it either. Thursday is a Reel, so option 3
  is closed.

Reusing an existing file from `assets/photos/` would violate the same rule twice:
stock on a Reel, and stock standing in for a named venue. Deliberately did **not**
write `asset_source: "licensed_stock"` + `rights_confirmed: true` for a Reel — that
still passes `validate_rights()` (scripts/publish.py has no format check; gap first
logged 2026-09-15, still open) while violating §3. The CC/KOGL public-licence reading
of §3 option 2, raised and rejected on 2026-09-24 and 2026-09-25, is not reopened:
loosening a rights rule on a live account is outward-facing and not a call for an
unattended run. Switching Thursday to a Carousel to escape the gate is the same kind
of call — it is fix 3 for a human, not taken here.

### New: the bar pillar has run out of verifiable candidates

Done to prove §2 works; **not** written up as copy, because the media gate stops the
post before copy matters. This is a weaker research block than the entries below,
and the reason is itself the finding.

**Every Seoul bar on Asia's 50 Best Bars 2026 is already covered.** The list is
where this account has sourced its bar pillar, and it is now exhausted. Four in the
top 50 — **Zest** No. 2 (also Best Bar in Korea for the third straight year),
**Alice** No. 13, **Bar Cham** No. 33, **M+MS** No. 42 (debut) — and four on the
extended 51–100 list — **Gong-Gan** No. 74, **Charles H** No. 87, **Le Chambre**
No. 88, **Soko** No. 89. All eight have a `content/` file and a queue entry. Note
the account's Gong-Gan post already cites "No. 74 on Asia's 50 Best Bars 2026," and
the one source conflict here is on that slot: Herald Biz names Gong-Gan at 74 while
Korea Stripes names "Space." Unresolved from search snippets; the official 51–100
list would settle it, and a human should check it before that post is ever reused.
**No Busan bar appears anywhere on the 2026 list** — the bar pillar is Seoul-only by
construction, unlike the restaurant and local pillars, which the Bib Gourmand cycle
spreads across both cities.

**Three uncovered candidates were tried and all three failed §2, not §3.** Worth
recording because it means the bar pillar would stall on verification even if the
media gate were lifted tomorrow:

- **Dormer (도머), Haeundae-gu, Busan** — attic cocktail bar working with Korean
  ingredients, picked up by Fodor's Busan nightlife guide; Instagram `@dormer_haeundae`.
  **Rejected: address conflicts and no hours.** One result gives 11-2 Gunam-ro,
  Haeundae-gu; another places it in U-dong; a third address on Gunam-ro (17-1)
  belongs to a different bar, TBR. No Naver Place or DiningCode profile surfaced, so
  current operation is unverified. §2 requires address and current operation.
- **Don't Tell Mama (돈텔마마), Seoul** — the Le Chamber team's 2026 opening, signature
  Snow Cabin (basil-infused vodka, yogurt wash, Pinot Noir), 9PM–5AM. Good hook, and
  Le Chamber itself is already covered (2026-09-10), which makes the sequel angle
  natural. **Rejected: no address anywhere.** `diningcode.com/list.dc?query=돈텔마마`
  returns "2곳" in the page title and nothing else — the listing is client-side
  rendered, same site shape as `guide.michelin.com`.
- **Bar Namsan (바 남산), Seoul** — Kim Min-hong, World Class Korea 2023 winner;
  Wed–Mon 7PM–2AM; signature Sunbeam Doodles. **Rejected: the name collides with
  Namsan the mountain**, so search returns tourist pages and a Banyan Tree hotel bar
  that may or may not be the same venue. No address, no confirmation of the
  bartender's record.

Two further leads a human with Naver Map access could close quickly, both from the
same GQ Korea piece: **Tricycle (트라이싸이클)**, Yeonnam-dong, 6PM–2AM, by Kim Seo-yun
and Byun Sang-hyun; and **Hand in Hand (핸드인핸드)**, a Nonhyeon-dong alley, 7PM–3AM
(2AM Sundays), by Park Tae-woo, Campari Red Hands Korea 2024 winner. Also unverified
here: Esquire Korea ran a May-2026 feature on five Seoul *yajang* serving makgeolli,
yakju and soju-based cocktails from Euljiro to Oksu-dong — a traditional-liquor angle
the bar pillar has only touched once (Ahn Makgeolli, 2026-08-27) — but the article's
venue names did not surface in snippets.

- **Sources read this run:** The Korea Times, "Seoul claims 4 spots on Asia's 50 Best
  Bars 2026, Zest retains No. 2 ranking," 2026-07-29; Herald Biz article 10827855 (the
  Seoul Metropolitan Government list graphic); GQ Korea, "챔피언 바텐더들이 오픈한, 나만
  알고 싶은 서울 신상 바 4," 2026-06-05 (`gqkorea.co.kr/?p=381245`) — **fetched in
  full**, source of all four new-bar details above; GQ Korea's Macau ceremony report,
  2026-08-31; Fodor's "16 Best Bars in Busan"; DiningCode (`list.dc?query=돈텔마마`).

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-08 Thursday, `+%u` → 4 → reel / bar (§1); §0 gates
  pass (see the wrinkle above).
- **WebSearch works.** Five queries run, English and Korean, two in `extended` mode.
  The English queries carried the ranking; the Korean ones surfaced the new-bar leads.
- **WebFetch works.** `gqkorea.co.kr` returned the full article. `diningcode.com`
  returned a **title-only** body for `list.dc` (a search-results page) — note this is
  narrower than the 2026-10-06 result, where a DiningCode `profile.php` page fetched
  in full. Profile pages are server-rendered and work; list/search pages are not.
  Same client-side-rendering shape as `guide.michelin.com`, which has failed on
  2026-09-25, 10-02, 10-05 and 10-06. Not a tool failure.
- `scripts/cardnews.py` renders **7 slides at 1080×1350, exit 0**, from
  `content/2026-09-12-gong-gan-en.json` (bar pillar, matching today's slot). Slide 01
  was opened and **visually inspected** per the 2026-09-16 note about `fit()`
  overflowing silently: the three headline lines and the two-line subline sit inside
  the box, no collision with the `DEEP_DIVE_KOREA` wordmark or the seven pagination
  dots, no run-off at the canvas edge.
- `scripts/reel.py` renders a **1080×1920 (9:16) MP4, 22.200s, h264 + aac, exit 0**
  in 48s, confirmed with `ffprobe`, after `sudo apt-get install -y ffmpeg` (exit 0,
  ffmpeg 6.1.1-3ubuntu5). It warns `! bar: tracks.json 에 등록됐지만 파일이 없습니다`
  and synthesizes audio, because `assets/music/*.mp3` is gitignored. Unchanged from
  2026-09-22.
- Nothing was published and `publish.yml` was not invoked (§0).

### Still open for a human

1. **Raise `--max-turns` in `daily-content.yml` — still unapplied, now demoted from
   first to second place.** `.github/workflows/daily-content.yml:79-80` still reads
   `claude_args: |` / `--max-turns 60`. The 2026-10-07 Carousel shipped under that
   budget (see the header), so this is a flake, not a wall — but 09-30 and 10-03
   wrote nothing because of it, and it still costs a Carousel every few weeks. One
   line. An agent cannot push it (no `workflows: write`).
2. **The media blocker is the top item and has not moved in 24 days.** Three fixes,
   unchanged since 2026-09-15: drop original photos into `assets/photos/`; restore a
   stock allowance for Reels in §3; or move venue-specific days to Carousel and keep
   Reels for editorial topics. Five of seven days are Reels, so this is ~71% of the
   schedule.
3. **New: the bar pillar needs a candidate source.** Asia's 50 Best Bars 2026 is
   exhausted for Seoul and lists no Busan bar. Even with media solved, Thursday and
   the bar pillar will stall on §2 until someone with Naver Map access confirms a
   next venue — Tricycle and Hand in Hand above are the two closest to ready.
4. Unchanged from 2026-09-15: `publish.py`'s `validate_rights()` accepts
   `licensed_stock` regardless of format, so it does not enforce §3's Carousel-only
   restriction; and no ramp flag exists anywhere despite §1 saying to respect one.
   With publishing live again, CONTENT.md's recovery ramp is the binding limit —
   2026-09-26, 2026-10-07 are the only two posts in 38 days, so the ramp is not
   currently binding in practice, but nothing encodes it.
5. While here: `daily-content.yml` could also carry the `sudo apt-get install -y
   ffmpeg` step, saving the per-run install. Same `workflows: write` blocker.

---

## 2026-10-06 (Tue), reel / local — SKIPPED

Seventeenth consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. No content JSON, no
rendered output committed, no change to `queue.json`. One blocker survives the
re-check — media — and it alone is decisive. Both render paths were exercised end to
end this run and both work, and §2 research was verified against a listing platform
and a local daily. **New this run: the Feb-2026 Bib Gourmand announcement-date
discrepancy flagged on 2026-10-05 is resolved — see "Research a human can pick up".**

`TZ=Asia/Seoul date` → Tuesday 2026-10-06 12:42 KST, `+%u` → 2 → §1 row 2 → reel /
local, Collab **candidate**; the run prompt set the same format. No same-day
`pending` or `published` queue item (§0): `grep -c 2026-10-06 queue.json` → 0, and no
item whose `publish_at` starts with that date. Working tree clean at start
(`git status --porcelain --untracked-files=all` empty). `queue.json` unchanged at 44
items — 32 `held`, 12 `published`, **zero** `pending`. No ramp flag (§1): a repo-wide
search of `*.json`/`*.yml`/`*.yaml` for "ramp" still returns nothing, so the only
hits remain prose in CONTENT.md, PIPELINE.md and this file.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked this
run:

- **no owner-supplied original media exists.** `git status --porcelain
  --untracked-files=all` returns 0 lines, so no file has been dropped in; `assets/`
  still holds only `fonts/`, `music/` and `photos/`; a `find` for
  `*inbox*`/`*incoming*`/`*upload*`/`*original*`/`*owner*`/`*submitted*` directories
  and for any `.mp4`/`.mov`/`.heic`/`.dng`/`.m4v`/`.avi` outside `.git` returns
  nothing. Provenance re-derived this run with `git log --diff-filter=A` over all 45
  files in `assets/photos/`: 44 came from `claude[bot]` pipeline commits, and the
  sole human-added one (`cheongildip-en.jpg`, 392aefd, Steve, 2026-08-25) predates
  the policy rewrite — its JSON has **no** `policy_version`, `asset_source`,
  `rights_confirmed` or `rights_note` field at all, so it carries no documented
  rights basis and cannot stand in as owner-original media. `git log --since=
  2026-09-20 -- assets/` returns two commits, both bot-fetched Carousel stock (0d38369
  09-26, ffe577d 09-23). **Nothing has been added for 10 days;**
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.** The
  constraint binds on format, not only on venue-specificity, so an editorial local-food
  angle does not escape it either. Tuesday is a Reel, so option 3 is closed.

Reusing an existing file from `assets/photos/` would violate the same rule twice:
stock on a Reel, and stock standing in for a named venue. Deliberately did **not**
write `asset_source: "licensed_stock"` + `rights_confirmed: true` for a Reel — that
still passes `validate_rights()` (scripts/publish.py has no format check; gap first
logged 2026-09-15, still open) while violating §3. The CC/KOGL public-licence reading
of §3 option 2, raised and rejected on 2026-09-24 and 2026-09-25, is not reopened:
loosening a rights rule on a live account is outward-facing and not a call for an
unattended run. Switching Tuesday to a Carousel to escape the gate is the same kind
of call — it is listed below as fix 3 for a human, not taken here.

### Research a human can pick up

Done to prove §2 works; **not** written up as copy, because the media gate stops the
post before copy matters. Tuesday is local food, and 9 local-pillar items are already
queued or published (Cheongildip, Yonggeumok, Naeho Naengmyeon, Gugil Ttarogukbap,
Geuyetnal Chodang, Samdae Gwangyang, Imun Seolnongtang, Hankook Jib, Dongnae Halmae
Pajeon) plus two local-pillar editorial Carousels (Chuseok guide, market price rules).

**Moemiljip (뫼밀집), Marine City, U-dong, Haeundae-gu, Busan — uncovered, and the
strongest local-food hook left in the 2026 Bib Gourmand cycle.** `grep -ril
moemil content/` returns nothing; nothing in `content/` mentions makguksu or memil,
and the only buckwheat item is Naeho Naengmyeon (2026-08-29), a different dish and
a different province.

- **Hook:** a noodle house that mills **100% Korean buckwheat in-house** and serves
  it three ways, named a **new Bib Gourmand in the MICHELIN Guide Seoul & Busan
  2026** — one of three Busan rookies out of 20 Busan Bib Gourmands (71 total, 51
  Seoul). The angle writes itself against the usual Busan noodle story: this is memil,
  not milmyeon.
- **Dish detail:** MICHELIN's cited line is that the simple preparations — deulgireum
  (perilla-oil) memil and mul (cold-broth) memil — are what show the grain; the bibim
  version leads with chilli instead. House-made mandu and pyeonyuk (sliced boiled
  beef) are the side order.
- **Prices (DiningCode, checked 2026-10-06):** perilla-oil buckwheat noodles ₩17,000;
  water buckwheat ₩16,000; bibim buckwheat ₩16,000; red-bean buckwheat ₩16,000;
  handmade mandu 4pc ₩11,000; pyeonyuk ₩17,000 (taster ₩9,000). Consistent with the
  Bib Gourmand threshold of a full meal under ₩45,000 per person.
- **Address:** 23 Marine City 3-ro, Haeundae-gu, Busan 48118 — Byeoksan E Orange Plaza,
  **2nd floor**. Old-style form: U-dong 1435, Haeundae-gu. Phone 0507-1458-9948.
  Two hours' free parking in the building. The 2F detail matters for a traveler and
  should survive into copy.
- **Hours — two sources agree, still confirm on Naver Place before publishing.**
  Tue–Fri 11:30–20:30, Sat–Sun 11:00–20:30, break 15:30–17:00, last orders 15:00 and
  20:00, **closed Mondays**. DiningCode and the Michelin-derived search listing agree
  on the weekday figures; only DiningCode gives the weekend 11:00 open.
- **English search phrase for travelers:** "Moemiljip Haeundae buckwheat noodles" /
  "Busan memil guksu Michelin Bib Gourmand".
- **Sources read this run:** The Korea Herald, "Meet Bib Gourmand rookies in Michelin
  Guide Seoul & Busan 2026" (koreaherald.com/article/10684029) — **fetched in full**,
  gives all eight rookies and the ₩45,000 threshold. Busan Ilbo, 2026-02-26
  (mobile.busan.com, code 2026022609444186161) — **fetched in full**, gives the 20
  Busan Bib Gourmands, the three rookies, and places Moemiljip in Haeundae-gu's U-dong.
  DiningCode profile `xTJKwtUlMnwU` — **fetched in full**, gives address, phone, hours,
  full menu prices and no closure notice, i.e. current operation.
- **Discrepancy from the 2026-10-05 entry — RESOLVED.** That entry could not reconcile
  Korea JoongAng Daily dating the Bib Gourmand announcement 2026-02-26 against The
  Korea Herald's 2026-02-27. The Korean press settles it: Busan Ilbo and Kookje Shinmun
  both carry the story under **2026-02-26** datelines (article codes `20260226...`),
  so **2026-02-26 is the announcement date** and 2026-02-27 is the Herald's own
  publication date. Safe for copy.
- **Other uncovered Busan rookies, if Moemiljip does not suit:** **Songheonjip**
  (charcoal tteokgalbi with doenjang-jjigae in a renovated house) and **Pyongyangjip**
  (handmade mandu and nokdujeon in clear beef broth). Seoul rookies researched on
  earlier runs: Oilje (2026-10-05), Andeok, Sobakeeri Suzu, 3rd Samgyetang (2026-09-25).
  Note **Gosari Express is already published** — it is a 2026 rookie and the repo
  covered it on 2026-09-07.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-06 Tuesday, `+%u` → 2 → reel / local (§1); §0 gates
  all pass.
- **WebSearch works.** Four queries run, in English and Korean; the Korean-language
  queries are what resolved the address, hours and announcement date.
- **WebFetch works.** `koreaherald.com`, `mobile.busan.com` and `diningcode.com` all
  returned full articles/listings. `guide.michelin.com` again returned an **empty
  body** (the Bib Gourmand ceremony article this time) — unchanged from 2026-09-25,
  2026-10-02 and 2026-10-05, and still a site-shape problem (client-side rendering),
  not a tool failure. MICHELIN's own pages remain reachable from this runner only via
  search snippets.
- `scripts/cardnews.py` renders **7 slides at 1080×1350, exit 0**, from
  `content/2026-09-12-dongnae-halmae-pajeon-en.json` (local pillar, matching today's
  slot). Slide 01 was opened and **visually inspected** per the 2026-09-16 note about
  `fit()` overflowing silently: the three headline lines and the two-line subline sit
  inside the box, no collision with the `@deep_dive_korea` handle or the seven
  pagination dots, no run-off at the canvas edge.
- `scripts/reel.py` renders a **1080×1920 (9:16) MP4, 22.200s, h264 + aac, exit 0**,
  confirmed with `ffprobe`, after `sudo apt-get install -y ffmpeg` (exit 0, ffmpeg
  6.1.1-3ubuntu5). It warns `! local: tracks.json 에 등록됐지만 파일이 없습니다` and
  synthesizes audio, because `assets/music/*.mp3` is gitignored. Unchanged from
  2026-09-22.
- Nothing was published and `publish.yml` was not invoked (§0).

### Still open for a human

1. **Raise `--max-turns` in `daily-content.yml` — still the top item, still unapplied.**
   Re-checked this run: `.github/workflows/daily-content.yml:79-80` still reads
   `claude_args: |` / `--max-turns 60`, and `timeout-minutes: 30` at line 37 is still
   the real backstop. See the header for the diagnosis: this is the sole cause of the
   09-30 and 10-03 silent Carousel gaps and of the red check on the otherwise-successful
   09-26 run. One line, and it unblocks the only format that can currently ship. An
   agent cannot push it (no `workflows: write`). **The next Carousel day is Wednesday
   2026-10-07 — tomorrow — and it will fail the same way unless this lands today.**
2. The media blocker's three fixes are editorial and unchanged: drop original photos
   into `assets/photos/`; restore a stock allowance for Reels in §3; or move
   venue-specific days to Carousel and keep Reels for editorial topics.
3. Unchanged from 2026-09-15: `publish.py`'s `validate_rights()` accepts
   `licensed_stock` regardless of format, so it does not enforce §3's Carousel-only
   restriction; and no ramp flag exists anywhere despite §1 saying to respect one.
   With publishing live again, CONTENT.md's recovery ramp is the binding limit and
   nothing encodes it.
4. While here: `daily-content.yml` could also carry the `sudo apt-get install -y
   ffmpeg` step, saving the per-run install. Same `workflows: write` blocker.

---

## 2026-10-05 (Mon), reel / restaurant — SKIPPED

Sixteenth consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. No content JSON, no
rendered output committed, no change to `queue.json`. One blocker survives the
re-check — media — and it alone is decisive. Both render paths were exercised end to
end this run and both work. **The one new thing this run: the silent Carousel
failures are diagnosed — see the header. They are `--max-turns 60` exhaustion, not
runs that failed to fire.**

`TZ=Asia/Seoul date` → Monday 2026-10-05 11:51 KST, `+%u` → 1 → §1 row 1 → reel /
restaurant, Collab **optional**; the run prompt set the same format. No same-day
`pending` or `published` queue item (§0): `grep -c 2026-10-05 queue.json` → 0, and
no item whose `publish_at` starts with that date. Working tree clean at start
(`git status --porcelain --untracked-files=all` empty). `queue.json` unchanged at 44
items — 32 `held`, 12 `published`, **zero** `pending`. No ramp flag (§1): a repo-wide
search of `*.json`/`*.yml`/`*.yaml` for "ramp" still returns nothing, so the only
hits remain prose in CONTENT.md, PIPELINE.md and this file.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked this
run:

- **no owner-supplied original media exists.** `git status --porcelain
  --untracked-files=all` returns nothing, so no file has been dropped in; `assets/`
  still holds only `fonts/`, `music/` and `photos/`; a `find` for
  `*inbox*`/`*incoming*`/`*upload*`/`*original*`/`*owner*` directories and for any
  `.mp4`/`.mov`/`.heic`/`.dng`/`.m4v` outside `.git` returns nothing. Provenance
  re-derived this run with `git log --diff-filter=A` over all 46 files in
  `assets/photos/`: 45 came from `claude[bot]` pipeline commits, and the sole
  human-added one (`cheongildip-en.jpg`, 392aefd, Steve, 2026-08-25) predates the
  policy rewrite and is itself stock. The three newest adds are 0d38369 (09-26),
  ffe577d (09-23) and b1863f5 (09-19) — all bot-fetched Carousel stock. **Nothing
  has been added for 9 days;**
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.** The
  constraint binds on format, not only on venue-specificity, so an editorial
  restaurant angle does not escape it either. Monday is a Reel, so option 3 is
  closed.

Reusing an existing file from `assets/photos/` would violate the same rule twice:
stock on a Reel, and stock standing in for a named venue. Deliberately did **not**
write `asset_source: "licensed_stock"` + `rights_confirmed: true` for a Reel — that
still passes `validate_rights()` (scripts/publish.py has no format check; gap first
logged 2026-09-15, still open) while violating §3. The CC/KOGL public-licence
reading of §3 option 2, raised and rejected on 2026-09-24 and 2026-09-25, is not
reopened: loosening a rights rule on a live account is outward-facing and not a call
for an unattended run.

### Research a human can pick up

Done to prove §2 works; **not** written up as copy, because the media gate stops the
post before copy matters. Monday is restaurant, and 11 restaurant-pillar items are
already queued or published (Onjium ×2, Mingles, Le Dorer ×2, Balwoo Gongyang,
Gogung Jeonju, Giwakang, Yong Fu Jeju, Gosari Express, Sosuheon).

**Oilje (오일제), Samgakji, Yongsan-gu — uncovered, and the best remaining hook from
the 2026 Bib Gourmand cycle.** `grep -ril oilje content/` returns nothing.

- **Hook:** a one-dish shop that cooks perilla-seed *miyeok-guk* (seaweed soup) and
  little else, named a **new Bib Gourmand in the MICHELIN Guide Seoul & Busan
  2026**. One of eight rookies — five Seoul, three Busan — out of 71 Bib Gourmands
  total (51 Seoul, 20 Busan).
- **Dish detail (search-level):** first-harvest seaweed from Geogeum Island, Korean
  beef broth, perilla seed powder from Gangjin; rice cooked in a cast-iron pot in an
  open kitchen; reportedly ~50 bowls a day.
- **Price frame:** Bib Gourmand in Korea means a full meal under ₩45,000 per person.
  Treat as the Bib threshold, **not** as this shop's menu price — the actual price
  was not verified this run.
- **Address (aggregator-level):** 29 Hangang-daero 62da-gil, Yongsan-gu, Seoul
  04382. A second aggregator gives 180-1 Hangangno 1-ga, Yongsan-gu — these are the
  new-style and old-style forms of the same lot, but **confirm on Naver Place before
  either reaches copy.**
- **Hours — NOT verified, do not publish as-is.** The only figures found (Mon–Fri
  10:00–13:30, closed Sat/Sun) come from aggregators, which is below §2's bar.
- **English search phrase for travelers:** "Oilje Samgakji miyeokguk" / "perilla
  seaweed soup Seoul Michelin Bib Gourmand".
- **Sources read this run:** Korea JoongAng Daily, "Michelin releases 2026 Bib
  Gourmand, adds 8 new Korean restaurants" (koreajoongangdaily.com/.../12491521) —
  **fetched in full**, confirms all eight rookies, the districts, the signature
  dishes and the 71/51/20 counts. The official MICHELIN listing for Oilje exists and
  is indexed (`guide.michelin.com/us/en/seoul-capital-area/kr-seoul/restaurant/oilje`)
  but **could not be fetched** — see below — so current operation rests on the
  JoongAng article plus search snippets of that listing, not on the listing itself.
- **One discrepancy worth resolving:** Korea JoongAng Daily dates the Bib Gourmand
  announcement **2026-02-26**; The Korea Herald, read on the 2026-09-25 run, dates it
  **2026-02-27**. Pin this before it reaches copy.

Other uncovered rookies, if Oilje does not suit: **Andeok** (Jongno-gu, beef
naengguksu and mandutguk), **Sobakeeri Suzu** (Korean-buckwheat soba), **3rd
Samgyetang** (Seocho-gu, 1973 — researched in full on the 2026-09-25 entry).

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-05 Monday, `+%u` → 1 → reel / restaurant (§1); §0
  gates all pass.
- **WebSearch works.** Queried the 2026 Bib Gourmand announcement and Oilje.
- **WebFetch works.** `koreajoongangdaily.com` returned the full article.
  `guide.michelin.com` again returned an **empty body** on both URLs tried (the Bib
  Gourmand article and the Oilje restaurant listing) — unchanged from 2026-09-25 and
  2026-10-02, and still a site-shape problem (client-side rendering), not a tool
  failure. MICHELIN's own pages remain reachable from this runner only via search
  snippets.
- `scripts/cardnews.py` renders **7 slides at 1080×1350, exit 0**, from
  `content/2026-09-09-sosuheon-en.json`. Slide 01 was opened and **visually
  inspected** per the 2026-09-16 note about `fit()` overflowing silently: headline
  and all four body paragraphs sit inside the box, no collision with the
  `@deep_dive_korea` handle or the pagination dot, no run-off at the canvas edge.
- `scripts/reel.py` renders a **1080×1920 (9:16) MP4, 22.200s, h264, exit 0**,
  confirmed with `ffprobe`, after `sudo apt-get install -y ffmpeg` (exit 0, ffmpeg
  6.1.1-3ubuntu5). It warns `! restaurant: tracks.json 에 등록됐지만 파일이 없습니다`
  and synthesizes audio, because `assets/music/*.mp3` is gitignored. Unchanged from
  2026-09-22.
- Nothing was published and `publish.yml` was not invoked (§0).

### Still open for a human

1. **Raise `--max-turns` in `daily-content.yml` — this is now the top item.** See
   the header: it is the sole cause of the 09-30 and 10-03 silent gaps and of the
   red check on the otherwise-successful 09-26 run. One line, and it unblocks the
   only format that can currently ship. An agent cannot push it (no `workflows:
   write`).
2. The media blocker's three fixes are editorial and unchanged: drop original photos
   into `assets/photos/`; restore a stock allowance for Reels in §3; or move
   venue-specific days to Carousel and keep Reels for editorial topics.
3. Unchanged from 2026-09-15: `publish.py`'s `validate_rights()` accepts
   `licensed_stock` regardless of format, so it does not enforce §3's Carousel-only
   restriction; and no ramp flag exists anywhere despite §1 saying to respect one.
   With publishing live again, CONTENT.md's recovery ramp is the binding limit and
   nothing encodes it.
4. While here: `daily-content.yml` could also carry the `sudo apt-get install -y
   ffmpeg` step, saving the per-run install. Same `workflows: write` blocker.

---

## 2026-10-04 (Sun), reel / cafe — SKIPPED

Fifteenth consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. No content JSON, no
rendered output committed, no change to `queue.json`. One blocker survives the
re-check — media — and it alone is decisive. Both render paths were exercised end to
end this run and both work, and §2 research was verified against an official listing.

`TZ=Asia/Seoul date` → Sunday 2026-10-04 12:15 KST, `+%u` → 7 → §1 row 7 → reel /
cafe, Collab **optional**; the run prompt set the same format. No same-day `pending`
or `published` queue item (§0): zero occurrences of `2026-10-04` in `queue.json` and
no item whose `publish_at` starts with that date. Working tree clean at start
(`git status --porcelain --untracked-files=all` empty). `queue.json` unchanged at 44
items — 32 `held`, 12 `published`, **zero** `pending`. No ramp flag (§1): a repo-wide
search of `*.json`/`*.yml`/`*.yaml` for "ramp" still returns nothing, so the only
hits remain prose in CONTENT.md, PIPELINE.md and this file.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked this
run:

- **no owner-supplied original media exists.** Nothing is untracked anywhere in the
  checkout, so no file has been dropped in; `assets/` still holds only `fonts/`,
  `music/` and `photos/`; a `find` for `*inbox*`/`*incoming*`/`*upload*`/`*original*`
  directories and for any `.mp4`/`.mov`/`.heic`/`.dng` outside `.git` returns
  nothing. Provenance was re-derived this run with `git log --diff-filter=A` over all
  46 files in `assets/photos/`: 45 were introduced by `claude[bot]` pipeline commits,
  and the sole human-added one (`cheongildip-en.jpg`, 392aefd, Steve, 2026-08-25)
  predates the policy rewrite and is itself stock. `git log --since=2026-09-14 --
  assets/` returns exactly four commits, all of them the Carousel stock photos of
  09-16, 09-19, 09-23 and 09-26. **Nothing has been added for 8 days;**
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.** The
  constraint binds on format, not only on venue-specificity, so an editorial cafe
  angle does not escape it either. Sunday is a Reel, so option 3 is closed.

Reusing an existing file from `assets/photos/` — including the eleven cafe photos
already in the repo — would violate the same rule twice: stock on a Reel, and stock
standing in for a named venue.

### Research a human can pick up

Done to prove §2 works; **not** written up, because the media gate stops the post
before copy matters. Sunday is cafe/dessert, and 13 cafe items are already queued or
published: Anthracite (Seoul and Hapjeong), Hanyakbang, Terarosa (Seoul and
Gangneung), Momos, Onion Anguk, Hakrim Dabang, Suyeonsanbang, Sungsimdang, Mido
Dabang, plus the two editorial Carousels (cup rules, cafe seat time). Two uncovered
leads, in descending order of how well they verify:

**1. Fritz Coffee Company, Dohwa — best verified, and the strongest handoff here.**
Unlike the Michelin problem logged on 2026-10-02, this one verifies against a
genuinely official source. The company's **own store directory** (`fritz.co.kr/store.html?cate_no=125`)
fetches cleanly and lists seven operating branches as of 2026-10-04 KST: 1st Dohwa
(17 Saechang-ro 2-gil, Mapo-gu, Seoul), 2nd Wonseo (83 Yulgok-ro, Jongno-gu), 3rd
Yangjae (24-11 Gangnam-daero 37-gil, Seocho-gu), 4th HYBE Fritz (42 Hangang-daero,
Yongsan-gu), 5th Seongsan (222 Ilchul-ro, Seongsan-eup, Seogwipo-si, Jeju), 6th
Dongnimmun (1F, 24-1 Tongil-ro 12-gil, Jongno-gu), 7th Jangchung (11 Dongho-ro
24-gil, Jung-gu). The site shows no closure notice and lists a staffed line,
02-3275-2047 (Mon–Fri 09:00–17:00). **Caveat for whoever writes it up:** the official
directory gives addresses but **no opening hours**. The widely-repeated Dohwa hours
(Mon–Fri 08:00–22:00, Sat–Sun 10:00–22:00) come only from aggregators — Tripadvisor,
trip.com, brewatlas — which is below §2's bar. Confirm hours on Naver Place or by
phone before any hour reaches copy. The Dohwa branch occupying a hanok is likewise
an aggregator claim, not an official one.

**2. Wi Seung Chan and nuruk — a good story, but stale.** korea.net (articleId
255035, fetches cleanly) reports that Wi Seung Chan won the **World Coffee in Good
Spirits Championship** in Copenhagen, 27–29 June 2024, using **nuruk**, the
traditional Korean fermentation starter for makgeolli and cheongju — distinct from
Japanese koji in that the grain germinates and ferments at once. He has worked at
Ediya Coffee Lab in Seoul since 2017. It is a genuinely good Sunday hook, but it is
a 2024 result, so it needs a current peg before it runs. Two candidates: Korea's
2026 showing at World of Coffee Brussels (Ethan Junseong Park, 5th in the World
Brewers Cup — Korea took no podium) and **Café Show Seoul, 11–14 November 2026**,
which hosts the 2026 Korean Barista Championship and the Korean Brewers Cup. Both of
those are editorial rather than venue-specific, so they suit a **Carousel** — which
is the format that can actually ship.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-04 Sunday, `+%u` → 7 → reel / cafe (§1); §0 gates
  all pass.
- **WebSearch works.** Queried Korea's 2026 specialty-coffee scene, the 2026 World
  Coffee Championships results and Fritz's Dohwa branch.
- **WebFetch works, including on an official source.** `korea.net` and both
  `fritz.co.kr` pages (landing and store directory) returned full content. Noted for
  contrast with 2026-10-02, where all three `guide.michelin.com` URLs returned empty
  because the site is client-side rendered — that remains a site-shape problem, not a
  tool failure.
- `scripts/cardnews.py` renders **7 slides at 1080×1350, exit 0**, from
  `content/2026-09-11-mido-dabang-en.json`. Slide 04 was opened and **visually
  inspected** per the 2026-09-16 note about `fit()` overflowing silently: all four
  body paragraphs sit inside the box, no collision with the `@deep_dive_korea` handle
  or the pagination dots, no run-off at the canvas edge.
- `scripts/reel.py` renders a **1080×1920 (9:16) MP4, 22.200s, h264 video + aac
  audio, exit 0**, after `sudo apt-get install -y ffmpeg` (exit 0, ffmpeg
  6.1.1-3ubuntu5). It warns `! cafe: tracks.json 에 등록됐지만 파일이 없습니다` and
  synthesizes audio, because `assets/music/*.mp3` is gitignored. Unchanged from
  2026-09-22.

### Still open for a human

1. **The silent Carousel gaps are now the priority** — see the header. 2026-09-30
   (Wed) and 2026-10-03 (Sat) both produced nothing, the last publish was
   2026-09-26, and Carousel is the only format that can currently ship. The three
   fixes in item 2 do not matter much if the two days that *can* run keep failing
   silently.
2. The media blocker's three fixes are editorial and unchanged: drop original photos
   into `assets/photos/`; restore a stock allowance for Reels in §3; or move
   venue-specific days to Carousel and keep Reels for editorial topics.
3. Unchanged from 2026-09-15: `publish.py`'s `validate_rights()` accepts
   `licensed_stock` regardless of format, so it does not enforce §3's
   Carousel-only restriction; and no ramp flag exists anywhere despite §1 saying to
   respect one.

---

## 2026-10-02 (Fri), reel / restaurant — SKIPPED

Fourteenth consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. No content JSON, no
rendered output committed, no change to `queue.json`. One blocker survives the
re-check — media — and it alone is decisive. Both the Carousel and the Reel render
paths were exercised end to end this run and both work.

`TZ=Asia/Seoul date` → Friday 2026-10-02 11:59 KST, `+%u` → 5 → §1 row 5 → reel /
restaurant, Collab **candidate**; the run prompt set the same format. No same-day
`pending` or `published` queue item (§0): zero occurrences of `2026-10-02` in
`queue.json` and no item whose `publish_at` starts with that date. Working tree
clean at start. `queue.json` unchanged at 44 items — 32 `held`, 12 `published`,
**zero** `pending`. No ramp flag (§1): a repo-wide search of `*.json`/`*.yml`/
`*.yaml` for "ramp" still returns nothing, so the only hits remain prose in
CONTENT.md, PIPELINE.md and this file.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked this
run:

- **no owner-supplied original media exists.** `git status --porcelain
  --untracked-files=all` returns nothing at all, so no file has been dropped into
  the checkout; `assets/` still holds only `fonts/`, `music/` and `photos/`, and a
  `find` for `*inbox*`/`*incoming*`/`*upload*` directories and for any `.mp4`/
  `.mov`/`.heic` outside `.git` returns nothing. Provenance was re-derived this run
  with `git log --diff-filter=A` over all 46 files in `assets/photos/`: 45 were
  introduced by `claude[bot]` pipeline commits, and the sole human-added one
  (`cheongildip-en.jpg`, 392aefd, Steve, 2026-08-25) predates the policy rewrite
  and is itself stock. Since 8128750 (2026-09-14 10:12 KST) the only additions to
  `assets/` are the four Carousel stock photos of 09-16, 09-19, 09-23 and 09-26;
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.**
  The constraint binds on format, not only on venue-specificity, so an editorial
  restaurant angle (e.g. what a Korean tasting-menu `hanjeongsik` course actually
  consists of, rather than one dining room) does not escape it either. Friday is a
  Reel, so option 3 is closed.

Reusing an existing file from `assets/photos/` — including the eleven restaurant
photos from the pre-policy era — would violate the same rule twice: stock on a
Reel, and stock standing in for a named venue.

One reading was considered and rejected this run, for the record: a CC BY / CC0
photo carries a *written* licence from its creator, which could be argued to
satisfy §3 option 2 ("venue/creator media with written permission"). It does not.
`asset_source` is constrained to `original | partner_licensed | licensed_stock`,
and a Wikimedia photographer is not a partner who authorised this account —
CONTENT.md says "written **partner-authorized** media". The four published
Carousels all classify exactly this kind of media as `licensed_stock`. Loosening a
rights rule is an editorial decision and is not one an unattended run should make.

### Research a human can pick up

Done to prove §2 works; **not** written up, because the media gate stops the post
before copy matters. Unlike Thursday's bar slot (see 2026-10-01, where the ranked
-list well is dry), Friday's restaurant slot has fresh, uncovered supply: the
MICHELIN Guide Seoul & Busan **2026** edition — the 10th-anniversary edition, 233
restaurants, 46 starred, 10 newly awarded Stars — added several Seoul one-stars.
Named by search as new one-stars: **Bicena, Exquisine, Gigas, GiwaKang, JUEUN**,
plus Goryori Ken and SAN. Of those, **GiwaKang is already covered**
(`2026-09-04-giwakang-en.json`), and the eleven restaurant posts to date cover
Onjium (×2), Mingles, Le Doré (×2), Balwoo Gongyang, Gogung Jeonju, Yong Fu Jeju,
Gosari Express and Sosuheon. The rest are uncovered.

Best-verified candidate: **JUEUN (주은 / Restaurant Jueun)**, one star in the 2026
guide, Korean/classic cuisine, chef Park Ju-eun, **8F Gyeonghuidang, 36
Gyeonghuigung-gil, Jongno-gu, Seoul 03175**, behind Gyeonghuigung Palace. Listed as
starred in the current guide as of 2026-10-02 KST. Note it is Jongno-gu, not
Gangnam — an early search framing had that wrong.

**A sourcing caution for whoever writes this up.** `guide.michelin.com` is
client-side rendered: WebFetch against both the "All the Stars" and the
"highlights" articles, and against the individual JUEUN listing, returned an
*empty* document every time — not an error, just nothing. Michelin facts here came
from WebSearch snippets, which is weaker than §2's "official listing". Worse, the
obvious-looking aggregator `seoultourism.org/seoul-michelin-restaurants/` **fetches
fine but is not trustworthy**: it lists "Le Chamber" as a two-star *Modern
French-Korean restaurant*, when Le Chamber is a Cheongdam cocktail bar this account
has already covered as a bar (Asia's 50 Best Bars No. 88). Anything from that page
needs independent confirmation before it reaches copy. A human with a browser
should confirm star level, address and current operation directly on Michelin or
the restaurant's own booking channel.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-02 Friday → reel / restaurant (§1); §0 gates all
  pass.
- **WebSearch works.** Queried the MICHELIN Guide Seoul & Busan 2026 star list and
  JUEUN's listing.
- **WebFetch works, but not everywhere.** `seoultourism.org` returned full content;
  all three `guide.michelin.com` URLs returned empty (JS-rendered). Not a tool
  failure — a site-shape problem worth knowing before relying on Michelin pages.
- `scripts/cardnews.py` renders **7 slides at 1080×1350, exit 0**, from
  `content/2026-09-13-le-dorer-en.json`. Slide 04 was opened and **visually
  inspected** per the 2026-09-16 note about `fit()` overflowing silently: body copy
  sits inside its box, no collision with the handle or the pagination dots, no
  run-off at the canvas edge.
- `scripts/reel.py` renders a **1080×1920 (9:16) MP4, 22.200s, video + audio
  streams, exit 0**, after `sudo apt-get install -y ffmpeg` (exit 0, ffmpeg
  6.1.1-3ubuntu5). It warns `! restaurant: tracks.json 에 등록됐지만 파일이 없습니다`
  and synthesizes audio, because `assets/music/*.mp3` is gitignored. Unchanged from
  2026-09-22.

### Still open for a human

Unchanged from 2026-10-01 and repeated only because nothing has moved: the media
blocker's three possible fixes are editorial (drop original photos into
`assets/photos/`; restore a stock allowance for Reels in §3; or move venue-specific
days to Carousel). The **2026-09-30 (Wed, carousel) silent gap** noted in the
header is still unexplained and still the more urgent of the two — Carousel is the
one format that can ship, and no run has fired on a Carousel day since.

---

## 2026-10-01 (Thu), reel / bar — SKIPPED

Thirteenth consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entries below. No content JSON, no
rendered output committed, no change to `queue.json`. One blocker survives the
re-check — media — and it alone is decisive. The full Carousel **and** Reel render
paths were exercised end to end this run and both work.

`TZ=Asia/Seoul date` → Thursday 2026-10-01 11:56 KST, `+%u` → 4 → §1 row 4 → reel /
bar, Collab optional; the run prompt set the same format. No same-day `pending` or
`published` queue item (§0): zero occurrences of `2026-10-01` in `queue.json` and no
item whose `publish_at` starts with that date. Working tree clean at start.
`queue.json` unchanged at 44 items — 32 `held`, 12 `published`, **zero** `pending`.
No ramp flag (§1): a repo-wide search of `*.json`/`*.yml` for "ramp" still returns
nothing, so the only hits remain prose in CONTENT.md, PIPELINE.md and this file.

### Blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media." Re-checked this
run:

- **no owner-supplied original media exists.** `git status --untracked-files=all`
  reports nothing untracked anywhere in the repo, and `assets/` still holds only
  `fonts/`, `music/` and `photos/` — there is no inbox directory. Every file in
  `assets/photos/` was introduced by a `content: … (daily pipeline…)` commit; the
  sole human-added one, `cheongildip-en.jpg` (392aefd, 2026-08-25), predates the
  policy rewrite and is itself stock. Nothing has been added since 8128750;
- **written venue permission cannot be obtained by an unattended run;**
- **licensed stock is available and legal, but §3 forbids it for this format.**
  The constraint binds on format, not only on venue-specificity, so an editorial
  bar angle (e.g. nogari-and-beer alleys as a drinking custom rather than one bar)
  does not escape it either. Thursday is a Reel, so option 3 is closed.

Reusing an existing file from `assets/photos/` — including the bar photos from the
pre-policy era — would violate the same rule twice: stock on a Reel, and stock
standing in for a named venue.

### Correction to the 2026-09-15 entry: policy-v2 metadata is no longer unimplemented

That entry states "**zero** of the 40 files in `content/` carry `policy_version`,
`asset_source`, `rights_confirmed` or `rights_note`." That is now out of date. Of
44 files, **4** carry all four fields — the Carousels of 09-16, 09-19, 09-23 and
09-26. All four are `format: carousel`, `asset_source: licensed_stock`,
`rights_confirmed: true`, with a `rights_note` that names the file, the licence
(CC0 or CC BY 2.0), the Wikimedia Commons API verification date, and an explicit
"used under PIPELINE.md section 3 option 3 — licensed stock on a non-venue-specific
editorial Carousel" clause. The 40 pre-policy files still carry none of it.

So the v2 path is implemented and proven in production — but only along the one
branch a Carousel can take. No file in the repo demonstrates a compliant Reel,
because none can be produced here.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-10-01 Thursday → reel / bar (§1); §0 gates all pass.
- **WebSearch works.** Queried Asia's 50 Best Bars 2026 for the Seoul entries.
- **WebFetch works.** Fetched the VisitKorea English listing for Euljiro Nogari
  Alley (`english.visitkorea.or.kr`, vcontsId 176867) and got back official name,
  address and transit detail.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0, from
  `content/2026-09-12-gong-gan-en.json`. Slide 04 was opened and **visually
  inspected** per the 2026-09-16 note about `fit()` overflowing silently — text
  sits inside its box, no collision with the CTA, handle present.
- `scripts/reel.py` renders a 1080×1920 (9:16) MP4, 22.2s, video + audio streams,
  exit 0, after `sudo apt-get install -y ffmpeg` (exit 0, ffmpeg 6.1.1). It warns
  `! bar: tracks.json 에 등록됐지만 파일이 없습니다` and synthesizes audio, because
  `assets/music/*.mp3` is gitignored. Unchanged from 2026-09-22.

### Research that a human can pick up

Done to prove §2 works; **not** written up, because the media gate stops the post
before copy matters. Thursday's bar slot has an exhaustion problem worth knowing
about: all eight Seoul bars on Asia's 50 Best Bars 2026 are already covered by this
account — Zest (No. 2), Alice (13), Bar Cham (33), M+MS (42) in the top 50, and
Gong Gan (74), Charles H (87), Le Chamber (88), Soko (89) on the 51–100 extended
list. The obvious ranked-list well is dry; future bar days need either a different
source or an editorial angle.

One verified, uncovered candidate: **Euljiro Nogari Alley (을지로 노가리골목)**,
Eulji-ro 129, Jung-gu, Seoul; Euljiro 3-ga Station (Line 3) Exit 3; a nogari
(dried young pollack) and golbaengi beer alley, hours "varies by store", listed as
operating by VisitKorea as of 2026-10-01 KST. It suits a Thursday bar slot and, as
a public street rather than one business, it is unusually friendly to a compliant
photo. A caution for whoever writes it: an alley is not a venue, so if it is ever
run as a Carousel the stock photo must still not be passed off as that alley.

---

## 2026-09-29 (Tue), reel / local — SKIPPED

Twelfth consecutive Reel-day skip. Every gate re-checked against the runner and the
repo this run rather than inherited from the entry below. No content JSON, no
rendered output, no change to `queue.json`. One blocker survives the re-check —
media — and it alone is decisive. The full Reel render path was exercised
end to end again this run and works.

`TZ=Asia/Seoul date` → Tuesday 2026-09-29 12:09 KST, `+%u` → 2 → §1 row 2 → reel /
local, Collab **candidate**; the run prompt set the same format. No same-day
`pending` or `published` queue item (§0): `grep -c 2026-09-29 queue.json` → 0, and
no item's `publish_at` starts with `2026-09-29`. Working tree clean at start.
`queue.json` unchanged at 44 items — 32 `held`, 12 `published`, **zero** `pending`.
No ramp flag (§1): a repo-wide search of `*.json`/`*.yml` for "ramp" returns
nothing, so the only hits remain prose in CONTENT.md, PIPELINE.md and this file.

### The standing escalation, restated because it is now the whole story

With the action block withdrawn and the render path proven, **media rights are the
only thing keeping this account to two posts a week.** Five of seven slots
(Mon/Tue/Thu/Fri/Sun) are Reels and every one of them has been unreachable since
2026-09-14. The fixes remain the three listed in the 2026-09-15 entry, all
editorial decisions reserved for a human:

- drop owner-original photos into `assets/photos/` for venues to be covered;
- restore a stock allowance for Reels in §3, with a not-the-venue disclaimer;
- move venue-specific days to Carousel and keep Reels for editorial topics.

### Blocking: no compliant media for a Reel (re-verified from scratch)

- **§3 option 1 (owner original) — none.** `git log --diff-filter=A` over
  `assets/photos/` lists 45 files: 44 authored by `claude[bot]` pipeline commits,
  one by a human — `cheongildip-en.jpg` (392aefd, Steve, 2026-08-25 13:02 KST).
  That file predates policy v2 (8128750, 2026-09-14 10:12 KST) and is already
  spent on `content/2026-08-25-cheongildip-en.json`. Tree clean, so no
  un-committed drop either.
- **§3 option 2 (venue/creator media with written permission) — none.** A repo-wide
  file search for `permission|rights|licen|consent` returns no record of any grant,
  and none is obtainable by an unattended run.
- **§3 option 3 (licensed stock) — closed by format.** Permitted only for a
  non-venue-specific editorial *Carousel*. Tuesday is a Reel. The constraint binds
  on **format**, so an editorial local-food angle could not rescue the day either —
  and §2 below found a venue-specific subject in any case.

Stopped under §0. Deliberately did **not** write `asset_source: "licensed_stock"` +
`rights_confirmed: true` for a Reel. Re-read `validate_rights()`
(`scripts/publish.py:78`) this run: it returns early for `policy_version < 2`, then
checks only that `asset_source` is in `{original, partner_licensed, licensed_stock}`
and that a Collab is `accepted`. **There is still no format check**, so a stock Reel
would sail through the publisher while violating §3. Gap first logged 2026-09-15,
still open.

Did not render a typography-only cover as a substitute — the run prompt rules it out
explicitly for this account, and §3 rules out presenting a non-venue image as the
venue. Did not switch Tuesday to Carousel to reach option 3: §1 fixes Tuesday as a
Reel and the run prompt set reel. The CC-licensed-venue-photo reading raised
2026-09-24 and rejected on 09-25, 09-27 and 09-28 stays rejected on the same
grounds — CONTENT.md glosses option 2 as "original or written **partner**-authorized
media", the `asset_source` enum has no slot for a Commons photographer, and
loosening a rights rule on a live account is outward-facing and hard to reverse.
Moot again today, since option 3's format bar applies whatever the licence.

Collab handling (§3) is moot for the same reason: Tuesday is a Collab *candidate*,
but no item was created, so nothing was queued with `collab_status: requested`.

### §2 research passed — a verified, uncovered local-food subject is ready to ship

Media alone stopped this run, so the research is written up for a human. Tuesday's
pillar is local food.

**Ttungbo Halmae Gimbap (뚱보할매김밥)** — Jungang Market, Tongyeong,
Gyeongsangnam-do. New to the account: no file in `content/` names it, and it is
distinct from the ten local-pillar posts already published.

- **The hook:** chungmu gimbap is the one Korean gimbap deliberately built
  *unrolled* — rice-only finger rolls with the filling served beside them, because
  filled rolls spoiled on a fishing boat. This house is Tongyeong's best-known
  chungmu gimbap shop.
- **Naming precision — do not write "the originator" flatly.** KTO's VisitKorea
  page gives the origin as fishermen packing rice and sides separately to keep them
  fresh at sea, and English Wikipedia's `Chungmu-gimbap` gives the same account
  ("a wife prepared a gimbap for her husband, a fisherman who went out to sea from
  Chungmu Port … to prevent the food from spoiling, she packed the rolls and side
  dishes separately"). **Neither source names this shop, and Wikipedia does not
  mention it at all.** The 원조 claim comes from Korean travel/listing write-ups,
  not from an official source. Safe copy: "Tongyeong's best-known chungmu gimbap
  house, in Jungang Market" — attribute any 원조 or generation claim, or drop it.
- Official name 뚱보할매김밥 / Ttungbo Halmae Gimbap. Address 경상남도 통영시
  통영해안로 325 (325 Tongyeonghaean-ro, Tongyeong-si, Gyeongsangnam-do); lot
  address 통영시 중앙동 129-3. Phone 055-645-2619 / +82-55-645-2619. By Jungang
  Market and Gangguan harbour.
- **Hours: 06:00–22:00.** VisitKorea and DiningCode agree exactly, and VisitKorea
  gives closed days as "N/A (Open all year round)" — unusually, no discrepancy to
  resolve, unlike the 09-28 subject. A 06:00 open is itself a usable detail for a
  market post.
- **Price: chungmu gimbap ₩7,000 per portion** (DiningCode menu, checked
  2026-09-29 KST). A portion is commonly described as eight rolls served with
  seokbakji radish kimchi and a squid-and-fishcake muchim.
- **Current operation:** DiningCode shows the listing as 영업 중 with recent
  reviews and visitor photos; the KTO VisitKorea English page is live with the same
  address, phone and hours. Two independent current sources, one official.
- Suggested `search_keyword`: "Tongyeong chungmu gimbap Jungang Market".
- **Caveats for copy:** the ₩7,000 price and the eight-roll portion come from
  listing platforms, not the shop, so date them; the "1인 1주문", prepay-first and
  two-portion takeout minimum rules appear in Korean travel write-ups but were
  **not** corroborated by an official source this run and should be left out or
  attributed; nothing may be written as a visit.
- **Sources, as-of 2026-09-29 KST:** Korea Tourism Organization, VisitKorea English
  (`english.visitkorea.or.kr/svc/contents/contentsView.do?vcontsId=85867`) — name,
  address, phone, 06:00–22:00, open year round, origin account; DiningCode profile
  `0otucYRjw9Q2` — road and lot address, phone, hours, ₩7,000 menu price, 영업 중
  status; English Wikipedia, `Chungmu-gimbap` — dish composition, rice-only rolls,
  kolddugi-muchim and radish kimchi sides, Chungmu/Tongyeong origin account.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-29 Tuesday → reel / local (§1); §0 same-day gate
  clear; tree clean; no ramp flag; zero `pending` items.
- **WebSearch works** (English and Korean queries both returned usable results).
  **WebFetch works** on `english.visitkorea.or.kr`, `diningcode.com` and
  `en.wikipedia.org`. Two failures worth recording for future runs: Tongyeong
  city's own tourism site `utour.go.kr` **refuses the connection**
  (`ECONNREFUSED 27.101.75.57:443`), and `telltrip.com` returns **HTTP 403**. Add
  these to the 09-28 note that `guide.michelin.com` returns an empty body. KTO
  VisitKorea is the most reliable official listing source found so far.
- `scripts/cardnews.py` renders **7 slides, all 1080×1350, exit 0**, verified by
  re-rendering `2026-09-12-dongnae-halmae-pajeon-en` to a scratch dir and checking
  every slide's pixel size with pillow 12.3.0. Per the 2026-09-16 note, exit 0 is
  not proof on its own — the cover was also **opened and looked at**, and composes
  correctly (eyebrow, three-line headline, subline, handle, 7-dot pager, no
  overflow, no collision).
- **The full Reel path is confirmed working this run.** ffmpeg is still absent from
  the runner image and still absent from `.github/workflows/`, but
  `sudo apt-get install -y ffmpeg` succeeded (6.1.1-3ubuntu5) and `scripts/reel.py`
  then produced a **1080×1920, 30fps, 22.20s MP4 with an audio stream, exit 0**
  (ffprobe-verified, 8.4 MB). Only warning is the expected
  `! local: tracks.json 에 등록됐지만 파일이 없습니다` — `assets/music/*.mp3` is
  gitignored, so cloud Reels use ffmpeg-synthesized audio. **Media rights, not
  tooling, is what stops a Reel day.** The one-line `daily-content.yml` ffmpeg fix
  from the 2026-09-15 entry is still unapplied and still unappliable by an agent
  (`contents: write` / `id-token: write` only).
- The Instagram action block stays **withdrawn** (see header). Nothing has been due
  since 2026-09-26, so the publish path was not re-exercised, but no new block
  evidence appeared and no item moved to `held`. Ramp status unchanged: 2026-09-26
  is still post 1 of week 1, since this run adds nothing.

---

## 2026-09-28 (Mon), reel / restaurant — SKIPPED

Eleventh consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entry below. No content JSON, no
rendered output, no change to `queue.json`. One blocker survives the re-check —
media — and it alone is decisive. Everything else in the pipeline was exercised
this run and works, including the full Reel render path.

`TZ=Asia/Seoul date` → Monday 2026-09-28 11:24 KST, `+%u` → 1 → §1 row 1 → reel /
restaurant, Collab **optional**; the run prompt set the same format. No same-day
`pending` or `published` queue item (§0): `grep -c 2026-09-28 queue.json` → 0, and
no item's `publish_at` starts with `2026-09-28`. Working tree clean at start.
`queue.json` unchanged at 44 items — 32 `held`, 12 `published`, **zero** `pending`.
No ramp flag in `queue.json`, `.github/` or any repo note (§1); a repo-wide search
of `*.json`/`*.yml` for "ramp" returns nothing, so the only hits remain prose in
CONTENT.md, PIPELINE.md and this file.

### Blocking: no compliant media for a Reel (re-verified from scratch)

- **§3 option 1 (owner original) — none.** `git log --diff-filter=A` over
  `assets/photos/` attributes 44 of the 45 files to `claude[bot]` pipeline commits.
  The single human-added file is still `cheongildip-en.jpg` (392aefd, Steve,
  2026-08-25, "content: English + photo-required pivot"), which predates policy v2.
  Nothing human-added since; tree clean, so no un-committed drop either.
- **§3 option 2 (venue/creator media with written permission) — none.** No
  permission record exists anywhere in the repo, and none is obtainable unattended.
- **§3 option 3 (licensed stock) — closed by format.** Permitted only for a
  non-venue-specific editorial *Carousel*. Monday is a Reel. The constraint binds on
  **format**, so an editorial angle (tacos/mole in Korea, say) could not rescue the
  day either — and §2 below found a venue-specific subject in any case.

Stopped under §0. Deliberately did **not** write `asset_source: "licensed_stock"` +
`rights_confirmed: true` for a Reel — re-read `validate_rights()` in
`scripts/publish.py` this run and it still has no format check, so such an item
would pass the publisher while violating §3. That gap was first logged 2026-09-15
and is still open. Policy-v2 metadata still exists in exactly four content files,
all Carousels: 09-16, 09-19, 09-23, 09-26, each `licensed_stock` /
`rights_confirmed: true`.

Also did not render a typography-only cover as a substitute. The run prompt rules
it out explicitly for this account, and §3 rules out presenting a non-venue image
as the venue.

The CC-licensed-venue-photo reading raised 2026-09-24 and rejected on 09-25 and
09-27 stays rejected, unchanged reasoning: CONTENT.md glosses §3 option 2 as
"original or written **partner**-authorized media", the `asset_source` enum has no
slot for a Commons photographer, and loosening a rights rule on a live account is
outward-facing and hard to reverse. Moot again today — option 3's format bar
applies whatever the licence.

Did not switch Monday to Carousel to reach option 3. §1 fixes Monday as a Reel and
the run prompt set reel; "move the venue-specific days to Carousel" is listed in
the 2026-09-15 entry as an editorial fix reserved for a human.

### §2 research passed — a verified, uncovered restaurant is ready to ship

Media alone stopped this run, so the research is written up for a human. Monday's
pillar is restaurant.

**Escondido (에스콘디도)** — Hannam-dong, Seoul. New to the account: no post in
`content/` names it, and none of the MICHELIN Seoul & Busan 2026 starred names
checked (Bicena, Collage, Eatanic Garden, Escondido, Exquisine, GAGGEN) appear
anywhere in `content/`.

- **The hook, stated precisely:** Escondido is **Asia's first Mexican restaurant to
  earn a MICHELIN star**, and it holds 1 star in the MICHELIN Guide South Korea
  2026. **Correction to carry into copy:** the star was awarded in the **Seoul &
  Busan 2025** edition and retained for 2026 — it is *not* a new-for-2026 star. An
  early WebSearch summary this run listed it among 2026's new one-stars; the
  MoneyToday interview contradicts that directly, so copy must say "first
  MICHELIN-starred Mexican restaurant in Asia" and not "new star".
- Chef **Jin Woo-beom (진우범)**, 32 at the time of the interview. Studied
  architecture at UC Berkeley, went to Mexico in 2017 to train, including under
  Enrique Olvera. Escondido had been open under a year when the star landed. He
  also runs El Molino (Seongsu-dong), Pescadería, and La Caye (Sindang-dong, near
  Jungang Market) under the "Molino Project" F&B brand.
- Official name 에스콘디도 / Escondido. Address 서울 용산구 한남대로20길 61-7
  지하 1층 (lot address 용산구 한남동 32-48); the MICHELIN listing renders the same
  address in English as B1, 61-7 Hannam-daero 20-gil, Yongsan-gu, Seoul 04419.
  Phone 02-2038-8994.
- **Hours: 17:15 onward, Tuesday–Saturday, closed Sunday and Monday.** Reservation
  only, by phone. One private room; valet parking; wine/mezcal/tequila pairings;
  corkage permitted.
  **Unresolved discrepancy — do not write a closing time.** DiningCode's profile
  gives 17:15–22:30; a search snippet for the same venue gave 17:15–23:00. Opening
  time and closed days agree across both. A future run should settle this from one
  source before putting a closing time on screen.
- **Price:** dinner course **₩210,000** per person, described as seasonally
  variable. Counter-style service where the chef explains each dish.
- **Current operation:** DiningCode profile shows an active, reservation-only
  listing, and the MICHELIN Guide restaurant page is live — an official listing per
  §2.
- Suggested `search_keyword`: "Seoul Michelin Mexican restaurant Hannam".
- **Caveats for copy:** the ₩210,000 course price is season-dependent; the
  restaurant is closed Mondays and Sundays, which is worth saying plainly to
  travelers; the DiningCode listing also claims a 흑백요리사 (Culinary Class Wars)
  appearance, which was **not** corroborated by a second source this run and should
  be left out; and nothing may be written as a visit.
- **Sources, as-of 2026-09-28 KST:** MoneyToday interview with Jin Woo-beom,
  2026-03-26, mt.co.kr/living/2026/03/26/2026032509135633487 — star edition, "Asia's
  first", chef background, sister restaurants; DiningCode profile `e1nbttyqArIH` —
  both addresses, phone, hours, closed days, course price, reservation-only status,
  1-star listing; MICHELIN Guide restaurant page
  guide.michelin.com/kr/en/seoul-capital-area/kr-seoul/restaurant/escondido — 2026
  1-star status and the English address (via search result; the domain itself is not
  fetchable, see below).

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-28 Monday → reel / restaurant (§1); §0 same-day
  gate clear; tree clean; no ramp flag.
- **WebSearch works** (English and Korean queries both returned usable results).
  **WebFetch works** on mt.co.kr and diningcode.com. **`guide.michelin.com` returns
  empty content to WebFetch** — both an article URL and the ceremony highlights URL
  came back with no body, so Michelin facts had to be triangulated from search
  snippets plus Korean press. Consistent with the 09-25 entry's note that
  `guide.michelin.com` could not be fetched directly. Use DiningCode/Naver/Korean
  press for listing data.
- `scripts/cardnews.py` renders **7 slides, all 1080×1350, exit 0**, verified by
  re-rendering `2026-09-26-korea-market-price-rules-en` to a scratch dir and
  checking every slide's pixel size with pillow (12.3.0). Per the 2026-09-16 note,
  exit 0 alone is not proof — slide sizes were checked, not just the return code.
- **The full Reel path is confirmed working this run.** ffmpeg is still absent from
  the runner image and still absent from every file in `.github/workflows/`, but
  `sudo apt-get install -y ffmpeg` succeeded (6.1.1-3ubuntu5), and
  `scripts/cardnews.py` + `scripts/reel.py` on `2026-09-13-le-dorer-en` then
  produced a **1080×1920, 22.2s MP4, exit 0** (ffprobe-verified). Only warning is
  the expected `! restaurant: tracks.json 에 등록됐지만 파일이 없습니다` —
  `assets/music/*.mp3` is gitignored, so cloud Reels use ffmpeg-synthesized audio.
  So a Reel day is fully renderable today; **media rights, not tooling, is what
  stops it.** The one-line `daily-content.yml` fix from the 2026-09-15 entry is
  still unapplied and still unappliable by an agent (`contents: write` /
  `id-token: write` only).
- The Instagram action block stays **withdrawn** (see header). Nothing was due since
  2026-09-26, so the publish path has not been re-exercised, but no new block
  evidence appeared and no item moved to `held`. Ramp status unchanged: 2026-09-26
  is still post 1 of week 1, since this run adds nothing.

---

## 2026-09-27 (Sun), reel / cafe — SKIPPED

Tenth consecutive Reel-day skip, and the first since the account unblocked. Every
gate re-checked against the runner and the repo this run rather than inherited. No
content JSON, no rendered output, no change to `queue.json`. One blocker survives
the re-check — media — and it alone is decisive. The other standing blocker is
**withdrawn**: see the header, and the section below.

`TZ=Asia/Seoul date` → Sunday 2026-09-27 11:20 KST, `+%u` → 7 → §1 row 7 → reel /
cafe, Collab **optional**. No same-day `pending` or `published` queue item (§0):
`grep -c 2026-09-27 queue.json` → 0. Working tree clean at start. `queue.json` is
at 44 items — 32 `held`, 12 `published`, **zero** `pending`. No ramp flag in
`queue.json`, `.github/` or any repo note (§1); the only "ramp" hits repo-wide are
prose in CONTENT.md, PIPELINE.md and this file.

### New this run: the account is publishing again

`2026-09-26-korea-market-price-rules-en` went out at 2026-09-26 23:18:57 KST with
`media_id` 18144186298582897 (`publish: mark posted`, d3b80bf). That is the first
successful publish since 2026-08-30 and it breaks a run of four straight
`instagram_action_blocked` holds (09-13, 09-16, 09-19, 09-23), so the action block
logged from 2026-09-17 is resolved rather than merely untested. The header is
updated accordingly, and the ramp-flag consequence is recorded there — that is now
the live question for a human, not the block.

This does **not** change today's outcome. The two blockers were always independent:
the account being healthy makes a Reel publishable, not sourceable.

### Blocking: no compliant media for a Reel (re-verified from scratch)

- **§3 option 1 (owner original) — none.** `git log --diff-filter=A` over
  `assets/photos/` lists 45 files. 44 were added by `content: … (daily pipeline…)`
  commits authored by `claude[bot]`; the single human-added file is still
  `cheongildip-en.jpg` (392aefd, Steve, 2026-08-25 13:02 KST), which predates
  policy v2. Nothing human-added since — the newest additions are the bot's
  Carousel covers (0d38369 on 2026-09-26, ffe577d, b1863f5, 853fff6). Tree clean,
  so no un-committed drop either.
- **§3 option 2 (venue/creator media with written permission) — none.** No
  permission record exists anywhere in the repo, and none is obtainable unattended.
- **§3 option 3 (licensed stock) — closed by format.** Permitted only for a
  non-venue-specific editorial *Carousel*. Sunday is a Reel. The constraint binds on
  **format**, so an editorial cafe angle could not rescue the day either — and the
  §2 research below found a venue-specific subject in any case.

Stopped under §0. Deliberately did **not** write `asset_source: "licensed_stock"` +
`rights_confirmed: true` for a Reel — that still passes `validate_rights()`
(`scripts/publish.py`, still no format check; gap first logged 2026-09-15, still
open after re-reading the function this run) while violating §3.

Did not switch Sunday to Carousel to reach option 3. §1 fixes Sunday as a Reel, the
run prompt set the format to reel, and "move the venue-specific days to Carousel" is
listed in the 2026-09-15 entry as one of the editorial fixes reserved for a human.
Picking it unilaterally would be an unattended agent rewriting the content calendar.

The CC-licensed-venue-photo reading raised on 2026-09-24 and rejected again on
2026-09-25 stays rejected, for the recorded reason: CONTENT.md glosses §3 option 2
as "original or written **partner**-authorized media", the `asset_source` enum has
no slot for a Commons photographer, and loosening a rights rule on a live account
is outward-facing and hard to reverse. It is also moot today — see §3 option 3
above, which binds on format regardless of licence.

### §2 research passed — a verified, uncovered cafe is ready to ship

Media alone stopped this run, so the research is written up for a human to use as
soon as media is unblocked. Sunday's pillar is cafe/dessert.

**Ruli Coffee (루리커피)** — No. 51 on The World's 100 Best Coffee Shops 2026, and
the only Seoul entry on that list. The other Korean entry, Momos Coffee (No. 22,
Busan), is already covered (`2026-08-31-momos-coffee-en`), and every previously
covered cafe was checked against `content/` — Ruli is new to the account.

- Official name 루리커피 / RULI COFFEE. Address 서울 중구 퇴계로20길 31 1층
  (lot address 중구 남산동2가 18-9), a few minutes from Myeongdong. Phone
  0507-1420-9976.
- Hours 11:30–18:30, last order 18:15, closed every Wednesday. Basement parking.
- Currently operating — DiningCode listing shows active status, and it is in the
  2026 Blue Ribbon Seoul guide.
- The hook: 100+ Panamanian coffees including 20+ ultrapremium auction lots
  (Best of Panama, Geisha), filter coffee from ₩10,000 to ₩80,000+ a cup, served
  in Riedel wine glasses. Split layout — takeout bar on the right, tasting room on
  the left. Founded by the operator of the Korean community site Ruliweb, so the
  interior carries gachapon machines and anime merchandise against the tasting-room
  format.
- Suggested `search_keyword`: "Seoul geisha coffee tasting room Myeongdong".
- Sources, as-of 2026-09-27 KST: The Korea Herald, 9 Apr 2026, "From craft to
  rarity, two Korean cafes redefining the cup of joe"
  (koreaherald.com/article/10713588) — ranking, prices, format, Ruliweb link;
  DiningCode profile AAqmRY8O5kbK — name, both addresses, phone, hours, last
  order, closed day, operating status, price band, Blue Ribbon listing.
- Caveat to carry into copy: the ₩80,000 figure is the top of the auction-lot
  range, not a typical cup, and nothing here may be written as a visit.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-27 Sunday → reel / cafe (§1); §0 same-day gate
  clear; no ramp flag.
- WebSearch works. WebFetch works on koreaherald.com and diningcode.com;
  tripadvisor.com returns HTTP 403 (use DiningCode or Naver for listing data).
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0, verified by
  re-rendering `2026-09-26-korea-market-price-rules-en` to a scratch dir and
  checking every slide's pixel size. pillow 12.3.0.
- **ffmpeg is still absent from the runner** and still absent from every file in
  `.github/workflows/`. Per the header this is a per-run install, not a blocker,
  but a Reel day must still run `sudo apt-get install -y ffmpeg` first. The
  one-line fix to `daily-content.yml` from the 2026-09-15 entry is still unapplied
  and still unappliable by an agent (`contents: write` / `id-token: write` only).

---

## 2026-09-25 (Fri), reel / restaurant — SKIPPED

Ninth consecutive Reel-day skip. Every gate re-checked against the runner and the
repo this run rather than inherited. No content JSON, no rendered output, no change
to `queue.json`. One blocker survives the re-check — media — and it alone is
decisive.

`TZ=Asia/Seoul date` → Friday 2026-09-25 11:20 KST, `+%u` → 5 → §1 row 5 → reel /
restaurant, Collab **candidate**. No same-day `pending` or `published` queue item
(§0): `grep -c 2026-09-25 queue.json` → 0, and the file is unchanged at 43 items
(32 `held`, 11 `published`, **zero** `pending`). Working tree clean at start. No
ramp flag in `queue.json` or any repo note (§1) — the only "ramp" hits repo-wide are
prose in CONTENT.md, PIPELINE.md and this file.

### §2 research passed; the stop is once more at §3

A verified, previously-uncovered restaurant was available, so media alone stopped
this run. Research written up below so a human can ship it quickly once media is
unblocked.

### Blocking: no compliant media for a Reel (re-verified from scratch)

- **§3 option 1 (owner original) — none.** `git log --diff-filter=A` over
  `assets/photos/` lists 45 files; 44 were added by `content: … (daily pipeline…)`
  commits, and the single human-added file is still `cheongildip-en.jpg` (392aefd,
  Steve, 2026-08-25 13:02 KST), which predates policy v2. Nothing human-added since.
  Tree clean, so no un-committed drop either.
- **§3 option 2 (venue/creator media with written permission) — none.** No
  permission record exists anywhere in the repo, and none is obtainable unattended.
- **§3 option 3 (licensed stock) — closed by format.** Permitted only for a
  non-venue-specific editorial *Carousel*. Friday is a Reel. The constraint binds on
  **format**, so an editorial samgyetang angle could not rescue the day either.

Stopped under §0. Deliberately did **not** write `asset_source: "licensed_stock"` +
`rights_confirmed: true` for a Reel — that still passes `validate_rights()`
(scripts/publish.py has no format check; gap first logged 2026-09-15, still open)
while violating §3.

Also checked, and worth recording: `cheongildip-en.jpg` is the one owner-committed
photo, so it is the closest thing in the repo to §3 option 1. It cannot serve. The
post that ships it, `content/2026-08-25-cheongildip-en.json`, carries **no**
`asset_source`, `rights_confirmed` or `rights_note` — like all 43 files in
`content/`, it has zero policy-v2 metadata — so nothing in the repo actually
evidences that it is owner-original rather than stock fetched under the pre-v2
policy. It is also already published, and depicts a different venue and pillar.

### The CC-licensed-venue-photo reading: still rejected, and moot again today

The 2026-09-24 entry raised and rejected reading §3 option 2 ("venue/creator media
with written permission") to cover a public licence such as CC BY / CC BY-SA /
KOGL Type 1. That rejection stands for the same reason: CONTENT.md glosses the rule
as "original or written **partner**-authorized media", the `asset_source` enum has
no slot for a Commons photographer, and loosening a rights rule on a live account is
outward-facing and hard to reverse — not a call for an unattended run.

Re-tested for today's pillar, and it is moot a second time. Commons has plenty of
*samgyetang* imagery (`incategory:"Samgyetang"` → 81 files, e.g.
`File:Korean soup-Samgyetang-08.jpg`, `File:Samgye-tang 2.jpg`), but every one is a
photo of the dish somewhere else, not of the venue below. Using one on a
venue-specific Reel is precisely what §3 forbids — "Do not use a mood photo as if it
depicts the named place" — so even the permissive reading yields nothing shippable.
Venue-level supply is as thin as it was for bars: `incategory:"Restaurants in
Seoul"` → 78 files, mostly unrelated interiors and dishes, none of them this
restaurant.

### Topic research (not the blocker) — one ready angle

**3rd Generation Samgyetang** (3대삼계탕 / listed by MICHELIN as "3rd Samgyetang"),
Seocho-dong, Seoul. New to the account: `content/` has no samgyetang post, and
`grep -ril samgyetang content/` returns nothing, so this is not a repeat.

- **Hook:** a 1973 family samgyetang shop, now third generation, named a **new Bib
  Gourmand in the MICHELIN Guide Seoul & Busan 2026** — announced 2026-02-27, one of
  eight new Bib Gourmands (five Seoul, three Busan).
- **Dish:** samgyetang whose broth is built from 40+ ingredients, finished with
  finely ground mung bean, pine nuts and mugwort paste; three samgyetang variants
  are the signature.
- **Price frame:** Bib Gourmand means a full meal under ₩45,000 per person. Treat as
  the Bib threshold, **not** as this shop's menu price — the actual price was not
  verified this run.
- **Address (from the MICHELIN listing, via search snippet):** 서초구 반포대로28길
  56-3, Seoul 06646.
- **Current operation:** supported by the active MICHELIN Guide listing (an official
  listing per §2). **Hours were not verified** — no source this run gave them, and
  `guide.michelin.com` could not be fetched directly (see below). A run that
  publishes this must verify hours and price before writing them into copy.
- **English search phrase for travelers:** "samgyetang Seocho Michelin Bib
  Gourmand" / "3rd Generation Samgyetang Seoul".
- **Sources fetched and read this run:** The Korea Herald, "Meet Bib Gourmand
  rookies in Michelin Guide Seoul & Busan 2026" (koreaherald.com/article/10684029)
  — fetched in full, confirms the eight rookies, the 2026-02-27 date, and the 1973 /
  third-generation / 40-ingredient facts. Search-level corroboration only for the
  Bib totals (71 Bib Gourmand: 51 Seoul, 20 Busan) and the address.

**Background context, search-level only, not individually verified:** the MICHELIN
Guide Seoul & Busan 2026 was announced 2026-03-05 at Signiel Busan, its 10th Korean
edition — 233 restaurants (178 Seoul, 55 Busan), 46 starred (1 three-star, 10
two-star, 35 one-star), Mingles holding Korea's only three stars for a second year,
Sosuheon promoted to two. Mingles, Sosuheon and Onjium all already have posts in
`content/`, and `2026-09-07-gosari-express-en.json` already covers another of the
eight Bib rookies — so 3rd Generation Samgyetang is the freshest unused hook from
this cycle.

### Verified working this run

- WebSearch works. WebFetch works on koreaherald.com (full article text returned).
  WebFetch returns an **empty body for every `guide.michelin.com` URL** tried (the
  2026 highlights, Bib Gourmand and restaurant-listing pages) and koreadaily.com
  returned HTTP 410 — so MICHELIN's own pages are reachable only via search
  snippets from this runner.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0 (re-rendered
  `2026-08-25-cheongildip-en` to a scratch dir). Slide 4 was **opened and looked
  at**, not just exit-code checked: text sits inside the canvas, no box collision.
- **The full Reel path works.** `sudo apt-get install -y ffmpeg` succeeded (6.1.1)
  and `scripts/reel.py` then produced a 1080×1920 / 22.2s MP4, exit 0, dimensions
  confirmed with `ffprobe`. Audio is ffmpeg-synthesized because `assets/music/*.mp3`
  is gitignored (`! local: tracks.json 에 등록됐지만 파일이 없습니다`). ffmpeg is
  still absent from the runner image and from every file in `.github/workflows/`;
  `daily-content.yml` still grants only `contents: write` / `id-token: write`, so an
  agent still cannot push the install step.
- The Instagram action block was **not** re-tested — an unattended run must never
  publish (§0). Latest evidence in the repo is unchanged: `2026-09-23-korea-cafe-
  seat-time-en` held 2026-09-23 23:51 KST, code 4 / subcode 2207051.

---

## 2026-09-24 (Thu), reel / bar — SKIPPED

Eighth consecutive Reel-day skip. Every gate re-checked against the runner and the
repo this run rather than inherited. No content JSON, no rendered output, no change
to `queue.json`. One blocker survives the re-check — media — and it alone is
decisive.

`TZ=Asia/Seoul date` → Thursday 2026-09-24 11:02 KST, `+%u` → 4 → §1 row 4 → reel /
bar, Collab optional. No same-day `pending` or `published` queue item (§0): no
`2026-09-24` string in `queue.json`, which is unchanged at 43 items and still has
**zero** `pending`. Working tree clean at start. No ramp flag in `queue.json` or any
repo note (§1) — `grep -rn -i ramp queue.json .github/` returns nothing.

### §2 research passed; the stop is once more at §3

A verified bar topic was available, so media alone stopped this run. See "Topic
research" below — the research is written up in full so a human can ship it quickly
once media is unblocked.

### Blocking: no compliant media for a Reel (re-verified from scratch)

- **§3 option 1 (owner original) — none.** `git log --diff-filter=A --name-only --
  assets/photos/` shows all 45 files were added by `content: … (daily pipeline…)`
  commits; the most recent, `2026-09-23-korea-cafe-seat-time-en.jpg`, came from
  yesterday's Carousel run. The only human-added file, `cheongildip-en.jpg`
  (392aefd), predates policy v2. Nothing human-added since. Tree clean, so no
  un-committed drop either.
- **§3 option 2 (venue/creator media with written permission) — none.** No
  permission record exists anywhere in the repo, and none is obtainable unattended.
- **§3 option 3 (licensed stock) — closed by format.** Permitted only for a
  non-venue-specific editorial *Carousel*. Thursday is a Reel. The constraint binds
  on **format**, not only venue-specificity, so an editorial bar angle (the pub-
  closure story below would make a strong one) cannot rescue the day either.

Stopped under §0. Deliberately did **not** write `asset_source: "licensed_stock"` +
`rights_confirmed: true` for a Reel — that still passes `validate_rights()`
(scripts/publish.py has no format check; gap first logged 2026-09-15, still open)
while violating §3.

### New this run: the CC-licensed-venue-photo reading, considered and rejected

Worth recording because it is the one avenue earlier entries did not test, and a
future run will probably think of it again.

§3 option 2 reads "venue/creator media with written permission." A public licence
(CC BY, CC BY-SA, KOGL Type 1) *is* a written grant from the creator permitting
commercial reuse, and a photo that genuinely depicts the named venue commits
neither harm §3 names — it is not a scraped social photo, and it is not a mood
photo passed off as the place. On that reading a CC-licensed photo of a real Seoul
bar would qualify for a Reel.

**Not acted on, for two reasons.**

1. *The text does not clearly support it.* CONTENT.md glosses the same rule as
   "original or written **partner**-authorized media", and the `asset_source` enum
   offers only `original` / `partner_licensed` / `licensed_stock`. A Commons
   photographer is not a partner and has authorized nobody in particular. The
   reading is arguable, not plain — and loosening a rights rule on a live account
   is outward-facing and hard to reverse. Seven prior runs read §3 strictly and
   escalated it as an editorial decision; an unattended run should not quietly
   settle it the other way.
2. *It is moot today anyway.* Commons has essentially no usable Korean bar imagery.
   `incategory:"Bars in South Korea"`, `"Bars in Seoul"`, `"Pubs in South Korea"`
   and `"Cocktails in South Korea"` all return **0** files. `"Drinking
   establishments in South Korea"` returns 2: `File:Suwon Gamaekjip - Outside.jpg`
   (CC BY-SA 3.0, shot 2011 — 15 years stale, cannot evidence current operation)
   and `File:Jeju cute bar sign woljeongri jeju korea.jpg` (CC BY-SA 4.0, a sign,
   not a venue). Neither is publishable even under the permissive reading.

So the question is live for a human to settle, but settling it would not have
unblocked today.

### Verified working this run

- WebSearch works. WebFetch works (koreaherald.com returned full article text).
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0 (re-rendered
  `2026-09-23-korea-cafe-seat-time-en` to a scratch dir).
- **The full Reel path works.** `sudo apt-get install -y ffmpeg` succeeded (6.1.1),
  and `scripts/reel.py` then produced a valid 1080×1920 / 22.2s MP4 with
  synthesized audio, exit 0 — confirming the 2026-09-22 withdrawal of the ffmpeg
  blocker. Still absent from the runner image and from every file in
  `.github/workflows/`; `daily-content.yml` still grants only `contents: write` /
  `id-token: write`, so an agent still cannot push the install step.

### Topic research (not the blocker) — two ready angles

**Angle A — venue-specific, needs option-1/2 media.** Asia's 50 Best Bars 2026 was
announced 2026-07-29 at Wynn Palace, Macao. Four Seoul bars on the main list: Zest
No. 2 (Gangnam-gu; Best Bar in Korea for a fourth straight year; zero-waste, makes
sodas and spirits in-house; Jeju Garibaldi uses freshly squeezed hallabong juice
with the peels repurposed to infuse the house gin), Alice No. 13 (Cheongdam-dong),
Bar Cham No. 33 (Seochon, Jongno-gu; hanok; Korean spirits, soju-forward), M+MS
No. 42 (Gangnam-gu; **first-time entry**; cafe by day, cocktails by night, in-house
brewery and fermentation; the Yama is made with sour kimchi and tuna). Extended
51–100: Gong Gan No. 74, Charles H No. 87, Le Chamber No. 88, Soko No. 89.
Source: The Korea Herald, 29 Jul 2026 (koreaherald.com/article/10824797), fetched
and read in full this run. **Caveat: all eight already have posts in `content/`** —
M+MS's first-time entry is the freshest hook, but `2026-09-01-mms-bar-en.json`
exists, so a genuinely new bar needs sourcing beyond this list.

**Angle B — editorial, non-venue-specific; would fit a Carousel day.** Korea's
neighbourhood drinking scene is contracting hard, which is a better story than
another ranking. Casual pubs and beer houses fell to 28,178 in March 2026 from
52,302 in 2018, a ~46% contraction; the year to March 2026 alone lost 2,998 pubs
(−9.6%, ~8 closures a day), split into ganee jujeom −10.2% (8,894 → 7,985) and hof
pubs −9.4% (22,282 → 20,193). Alcohol consumption fell at its fastest pace in seven
years in early 2026. Reported by Seoul Economic Daily (24 May, 13 Apr and 14 Aug
2026) and The Drinks Business (Jun 2026). **These figures are from search-result
summaries only and were not individually fetched and verified this run** — a run
that uses them must re-verify each against the primary article before publishing.
Saved as a lead, not as checked copy.

---

## 2026-09-22 (Tue), reel / local — SKIPPED

Seventh consecutive Reel-day skip. Every gate re-checked against the runner and
the repo this run rather than inherited from the entry below. No content JSON, no
rendered output, no change to `queue.json`. One blocker survives the re-check —
media — and it alone is decisive.

`TZ=Asia/Seoul date` → Tuesday 2026-09-22 11:15 KST, `+%u` → 2 → §1 row 2 → reel /
local, Collab **candidate**. No same-day `pending` or `published` queue item (§0):
no `2026-09-22` string in `queue.json`, which is unchanged at 42 items — 31 `held`,
11 `published`, **zero** `pending`. Working tree clean at start. No ramp flag is
set in `queue.json` or repo notes (§1); the only "ramp" mentions are the prose in
CONTENT.md, PIPELINE.md and this file.

### §2 research passed; the stop is once more at §3

The candidate was **Jeonju Waengi Kongmulgukbap Specialty Restaurant**
(전주 왱이콩나물국밥전문점), a Jeonju house that serves one dish only — kongnamul
gukbap, bean-sprout rice soup. Verified this run against the Korea Tourism
Organization's official English site (`english.visitkorea.or.kr/svc/contents/
contentsView.do?vcontsId=228776`, fetched this run): currently listed at **88
Dongmun-gil, Wansan-gu, Jeonju-si, Jeonbuk-do**, phone **+82-63-287-6980**, hours
**07:00–21:00** (last order 20:30), **open all year round**, next to Dongmun Art
Street, broth described as anchovy and seafood. Not previously covered by this
account — the only Jeonju item so far is `2026-09-02-gogung-jeonju-en`
(bibimbap, `held`).

Two gaps that would have shaped the copy under §2, had it got that far: the
official page lists **no prices**, so no price claim could have been made from it
without a second source; and "open all year round" needs a listing-platform
cross-check before being printed as fact about a small family house. Neither was
pursued, because §3 stops the run regardless.

### Blocking: no compliant media for a venue-specific Reel

All three §3 options re-tested this run:

- **§3 option 1 (owner original) — none.** `assets/photos/` still holds 43 tracked
  files, unchanged since 2026-09-19. `git log --format=%an -- assets/photos` over
  *all* commits returns 41 by `claude[bot]` and exactly 1 by a human; per-file
  attribution confirms the single human file is `cheongildip-en.jpg` (Steve), which
  depicts a different, already-published venue — reusing it for a Jeonju gukbap
  house would itself breach §3's "do not use a mood photo as if it depicts the
  named place". There are **no video or footage assets in the repo at all**
  (`git ls-files` matches zero `.mp4/.mov/.m4v/.webm`), so even option 1 could only
  ever have supplied a still. `git status --porcelain --ignored` shows no untracked
  drop either.
- **§3 option 2 (partner media with written permission) — none.** No permission
  record exists anywhere in `assets/` or `content/`. The strings that match a
  `licen|permission|authoriz` grep are sources-slide prose, not rights metadata —
  e.g. "Used under PIPELINE.md section 3 option 3 — licensed stock on a
  non-venue-specific editorial Carousel." Only two of the 30 files in `content/`
  carry rights fields at all (`2026-09-16`, `2026-09-19`), both Carousels, both
  `licensed_stock`. No channel exists to obtain permission unattended.
- **§3 option 3 (licensed stock) — not available on a Reel.** §3 scopes option 3 to
  "a non-venue-specific editorial **Carousel**", and CONTENT.md § Media and rights
  states "Venue-specific Reels and Collabs must use original or written
  partner-authorized media." The constraint binds on **format**, so even a
  dish-level editorial angle (kongnamul gukbap as a dish) cannot use stock today.

The free-licensed-photo-of-the-actual-venue question, open since 2026-09-20, was
re-tested and is again moot for this candidate: Wikimedia Commons MediaSearch for
`왱이콩나물국밥` / `Waengi Kongnamul Gukbap Jeonju` returns **zero** results. The
underlying policy question still stands for a future candidate: a CC BY photo of
the named venue by an unrelated photographer is a written license from the
photographer but is neither owner-original nor venue/partner-authorized, so §3 as
written does not clearly admit it. An unattended run will not stretch §3 to cover
it.

Today was additionally a **Collab candidate** day (§1 row 2). That path is no
escape hatch: §3 requires `collab_status: requested` and forbids queueing as
pending until the partner accepts, and CONTENT.md notes the current Instagram
Login integration cannot invite collaborators at all without a human operator.

### Not re-testable this run: the account block

No Instagram credential is present in this environment — only GitHub tokens
(`GH_TOKEN`, `GITHUB_TOKEN`) are set — so `scripts/status.py` could not be run
against the Graph API. The last direct evidence remains
`2026-09-19-chuseok-2026-guide-en`, held at 22:50 KST on 2026-09-19 with
OAuthException code 4 / subcode 2207051, matching 2026-09-16 and 2026-09-13.
Everything from 2026-08-30 onward is `held`; the last successful publish was
`2026-08-30-le-dorer-en` at 12:54 KST on 2026-08-30 — now 23 days ago.

### Verified working this run

- `TZ=Asia/Seoul date` → Tuesday 2026-09-22; `+%u` → 2 → reel / local (§1).
- §0 gates: no same-day queue item, clean working tree, zero `pending`.
- **WebSearch works.** **WebFetch works** on `english.visitkorea.or.kr` and
  `commons.wikimedia.org`.
- `scripts/cardnews.py` renders **7 slides, exit 0** (1080×1350).
- `sudo apt-get install -y ffmpeg` **succeeds** (6.1.1); `scripts/reel.py` then
  renders a **1080×1920, 22.2s** MP4, exit 0. Licensed music falls back to
  synthesized audio as documented (`! local: tracks.json 에 등록됐지만 파일이
  없습니다`) because `assets/music/*.mp3` is gitignored.

So the whole toolchain is healthy end to end. The pipeline is blocked on an
editorial input — rights-cleared media for the named venue — not on code.

### To unblock Reel days, a human needs to pick one

1. drop owner-original photos (or footage) into `assets/photos/` for the venues to
   be covered, and record `asset_source: original` / `rights_confirmed: true`;
2. restore a stock allowance for Reels in PIPELINE.md §3, with the "never
   presented as the actual venue" disclaimer the pre-8128750 posts used;
3. move venue-specific days to Carousel and keep Reels for editorial topics;
4. or decide explicitly whether a CC BY photo of the named venue satisfies §3, and
   write that into §3 either way.

Note that unblocking media alone does not restore publishing — the account block
is separate and still unresolved. See the 2026-09-17 entry.

---

## 2026-09-21 (Mon), reel / restaurant — SKIPPED

Sixth consecutive Reel-day skip. All three blockers re-checked against the runner
and the repo this run rather than inherited from the entry below. No content JSON,
no rendered output, no change to `queue.json`.

`TZ=Asia/Seoul date` → Monday 2026-09-21 11:10 KST → §1 row 1 → reel / restaurant,
Collab optional. No same-day `pending` or `published` queue item (§0): `grep
2026-09-21 queue.json` returns nothing, the queue is unchanged at 42 items — 31
`held`, 11 `published`, **zero** `pending` — and the working tree was clean at
start.

### §2 research passed again; the stop is once more at §3

The candidate was **Hwangsaengga Kalguksu** (황생가칼국수) in Samcheong-dong, a
kalguksu house serving hand-cut noodles and nine-vegetable dumplings in beef
broth. Verified this run against the Seoul Metropolitan Government's official
English tourism site (`english.visitseoul.net/restaurants/Hwangsaengga-Kalguksu/
ENP003496`, fetched this run): currently listed and operating at **78 Bukchon-ro
5-gil, Jongno-gu, Seoul 03053**, phone **+82-2-739-6339**, hours **11:00–21:30**
(last order 20:30), **open 365 days a year**, price range around **₩10,000**. Not
previously covered by this account. So §2's venue existence, address, current
operation and price checks were all satisfiable from an official listing.

One claim was deliberately **not** carried forward: the restaurant's Bib Gourmand
status appeared only in search-result summaries. `guide.michelin.com` returned an
empty body to WebFetch on both the `/us/en/` and `/en/` paths this run, so the
distinction and its guide year were never confirmed at source and would have been
left out of the copy under §2.

### Blocking 1: no compliant media for a venue-specific Reel (unchanged)

- **§3 option 1 (owner original) — none.** `assets/photos/` still holds 43 tracked
  files, unchanged since 2026-09-19. `git log --format=%an -- assets/photos` over
  *all* commits, not just additions, returns 41 by `claude[bot]` and exactly 1 by a
  human: `cheongildip-en.jpg` (392aefd, Steve, 2026-08-25 13:02 KST), which predates
  the policy-v2 rewrite 8128750 (2026-09-14 10:12 KST) and depicts a different,
  already-posted venue. Reusing it for a kalguksu house would itself breach §3's
  "do not use a mood photo as if it depicts the named place". Working tree clean, so
  no un-committed drop either.
- **§3 option 2 (partner media with written permission) — none.** `grep -ril` over
  `assets/` and `content/` finds no permission record; the only two files carrying
  rights fields at all are the 2026-09-16 and 2026-09-19 Carousels, both
  `licensed_stock`. No channel exists to obtain permission unattended.
- **§3 option 3 (licensed stock) — not available on a Reel.** §3 scopes option 3 to
  "a non-venue-specific editorial **Carousel**", and CONTENT.md § Media and rights
  states that "Venue-specific Reels and Collabs must use original or written
  partner-authorized media."

The free-licensed-photo-of-the-actual-venue question raised on 2026-09-20 was
re-tested and is moot for this candidate in any case: Wikimedia Commons MediaSearch
for `Hwangsaengga Kalguksu` / `황생가칼국수` returns **zero** results this run. The
policy question itself still stands unchanged for a future candidate.

### Blocking 2: the account is still action-blocked (not re-testable this run)

Stated more narrowly than the entry below, because this run could not verify it
directly. No Instagram credential is present in this environment — only GitHub
tokens are set — so `scripts/status.py` could not be run against the Graph API. The
last direct evidence remains `2026-09-19-chuseok-2026-guide-en`, held at 22:50 KST
on 2026-09-19 with OAuthException code 4 / subcode 2207051, matching 2026-09-16 and
2026-09-13. No publish has been attempted since, so there is no newer signal either
way. Everything from 2026-08-30 onward is `held`; the last successful publish
remains **2026-08-30**. Per §6 these are never retried automatically. No ramp flag
is set in `queue.json` or any repo note, so §1's ramp imposed no constraint.

### Blocking 3 (Reel days only): ffmpeg is still missing

Re-confirmed, not assumed. `which ffmpeg` → not found.
`python3 scripts/reel.py content/2026-09-19-chuseok-2026-guide-en.json /tmp/...`
exits 1 with `FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'`.
`grep -rn ffmpeg .github/workflows/` returns nothing, and `daily-content.yml` still
grants only `permissions: contents: write` / `id-token: write`, so this agent still
cannot add the install step itself. The fix is unchanged from the 2026-09-15 entry:
add `workflows: write`, or commit the `sudo apt-get install -y ffmpeg` step by hand
after the pillow install. §4 requires a 1080×1920 MP4 for a Reel, so even with
compliant media this run could not have produced one.

### Verified working this run

- WebSearch works. WebFetch works on `english.visitseoul.net` and
  `commons.wikimedia.org`; `guide.michelin.com` returns an empty body on both
  locale paths and is unusable as a source from this runner.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0, verified this run
  against the 2026-09-19 content file into a scratch directory outside the repo.
  Nothing was written to `out/`.
- `scripts/reel.py` remains the only broken link in the toolchain, and only for
  want of ffmpeg — see Blocking 3.

---

## 2026-09-20 (Sun), reel / cafe — SKIPPED

Fifth consecutive Reel-day skip. Both standing blockers re-verified from source
this run rather than inherited, plus a third that is specific to Reel days. No
content JSON, no rendered output, no change to `queue.json`.

`TZ=Asia/Seoul date` → Sunday 2026-09-20 → §1 row 7 → reel / cafe. No same-day
`pending` or `published` queue item (§0): `grep 2026-09-20 queue.json` returns
nothing, and the queue now holds 42 items, 31 `held` and 11 `published`, with
**zero** `pending`. Working tree clean.

### The §2 research actually passed — this is a pure §3 stop

Worth recording, because it isolates the blocker. The candidate was **Fritz
Coffee Company, Wonseo branch**, a hanok-set cafe next to the Arario Museum in
Space. Verified against the company's own English site
(`en.fritz.co.kr/contact.html`, fetched this run): the branch is listed as
currently operating at **83 Yulgok-ro, Jongno-gu, Seoul**, hours **9:00–19:30**,
one of seven branches. Not previously covered by this account. So venue
existence, address and current operation under §2 were all satisfiable from an
official source. The run stopped one step later, at §3, for want of a photo.

### Blocking 1: no compliant media for a venue-specific Reel (unchanged)

- **§3 option 1 (owner original) — none.** `assets/photos/` now holds 43 tracked
  files. `git log --diff-filter=A` attributes exactly one to a human —
  `cheongildip-en.jpg` (392aefd, Steve, 2026-08-25) — and that commit predates the
  policy-v2 rewrite in 8128750 (2026-09-14 10:12 KST). The other 42 were fetched
  by `content: … (daily pipeline)` commits. Count rose 42 → 43 only because
  2026-09-19 added its own. Working tree is clean, so no un-committed drop either.
  The one human-supplied file also depicts a different, already-posted venue, so
  reusing it for Fritz would itself violate §3's "do not use a mood photo as if it
  depicts the named place".
- **§3 option 2 (partner media with written permission) — none.** No permission
  record anywhere in the repo, and no channel exists to obtain one unattended.
- **§3 option 3 (licensed stock) — not available on a Reel.** This is the letter of
  both documents, not an inference: §3 scopes option 3 to "a non-venue-specific
  editorial **Carousel**", and CONTENT.md § Media and rights is explicit that
  "Venue-specific Reels and Collabs must use original or written partner-authorized
  media."

**A question for the human, surfaced by this run's search.** I checked whether a
genuinely free-licensed photo *of the actual venue* exists, which would be a
different case from the mood-photo problem §3 is written against. It does not, for
Fritz — the nearest Commons hit, `File:Cafe CNow interior.jpg`, is CC BY 4.0 and
depicts a cafe at Budi Luhur University in **Indonesia**, verified through the
Commons API this run. But the general question stands: if a CC0/CC-BY photo that
truthfully depicts the named cafe were found, current policy would still bar it
from a Reel, because option 3 is scoped by *format* rather than by whether the
image honestly depicts the subject. That may be intended. If it is not, the fix is
a §3 wording change, and it would unblock five days a week.

### Blocking 2: the account is still action-blocked (unchanged)

`2026-09-19-chuseok-2026-guide-en` was queued `pending` for 18:30 KST by the
previous run. Last night's publisher attempted it and **held** it at 22:50 KST with
`instagram_action_blocked`, OAuthException code 4 / subcode 2207051 — the same
signature as 2026-09-16 and 2026-09-13. So the Wed/Sat escape hatch still produces
a publishable artifact and still does not produce a published post. Everything from
2026-08-30 onward is `held`; the last successful publish remains **2026-08-30**.
This is §6's designed behaviour, not a new fault, and it needs a human. No ramp
flag is set in `queue.json` or any repo note, so §1's ramp imposed no constraint.

### Blocking 3 (Reel days only): ffmpeg is still missing from the runner

Re-confirmed, not assumed: `which ffmpeg` → not found, and
`python3 scripts/reel.py content/2026-09-19-chuseok-2026-guide-en.json /tmp/...`
exits 1 with `FileNotFoundError: [Errno 2] No such file or directory: 'ffmpeg'`.
§4 requires a Reel to render a 1080×1920 MP4, so even with compliant media today's
run could not have produced one. `.github/workflows/daily-content.yml` still has no
ffmpeg install step and still grants only `permissions: contents: write`, so this
agent cannot add the step itself — it needs `workflows: write` added, or the step
committed by hand after the pillow install, as the 2026-09-15 entry sets out.

### Verified working this run

- WebSearch works. WebFetch works — `en.fritz.co.kr` returned all seven branches
  with addresses and hours, and the Wikimedia Commons API returned full
  `extmetadata` (`LicenseShortName: CC BY 4.0`, `AttributionRequired: true`) for
  programmatic licence checking.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0, verified this run
  against the 2026-09-19 content file into a scratch directory. Nothing was written
  to `out/`.
- `scripts/reel.py` is the only broken link in the toolchain, and only for want of
  ffmpeg — see Blocking 3.

---

## 2026-09-19 (Sat), carousel / local — QUEUED, not skipped

Second run to take the Wed/Sat escape hatch. Queued
`2026-09-19-chuseok-2026-guide-en`, a non-venue-specific editorial Carousel on the
Chuseok 2026 holiday (Thu 24 – Sat 26 Sep) — what opens, what closes, and how the
travel week actually works. Names no venue as its subject, so §2's venue checks do
not apply and §3 option 3 is available.

Photo is `File:Songpyeon.jpg` from Wikimedia Commons, CC0 1.0, verified through the
Commons API this run (`LicenseShortName: CC0`, `AttributionRequired: false`,
`Restrictions:` empty, `Categories` includes CC-Zero) rather than assumed — same
method as 2026-09-16. It depicts the dish the post is actually about, so §3's "do
not use a mood photo as if it depicts the named place" rule is satisfied on the
merits, not just by the absence of a named venue.

### Two source conflicts, both disclosed on the quote slide rather than resolved

- **Palace free-entry window.** The Korea Times (18 Sep 2026) says Thursday through
  *Sunday*; VisitKorea frames the holiday itself as Thursday to *Saturday*. Slide 6
  says to treat Sunday the 27th as likely but worth checking.
- **28 Sep.** Not a temporary holiday, and not under official review, as of
  Seoul Economic Daily 13 Sep 2026. Stated with its as-of date so it ages honestly.

**Rejected during research:** Korea Herald article 10575897 turned up in search as a
Chuseok toll-waiver source. It is about Chuseok **2025** (tolls 4–7 Oct, published
15 Sep 2025). Likewise `korea.net` articleId 258260, which search surfaced for 2026
palace free entry, is a 2024 article. Neither was used. Aggregator blogs asserting
2026 KTX booking windows (3–11 Sep) were also dropped — no primary source found, so
slide 5 gives the tourism office's generic sell-out warning instead of dates.

**Still open for a human — unchanged and still blocking publication:** the account
remains action-blocked. Everything from 2026-08-30 on is `held`; last successful
publish 2026-08-30; 2026-09-16 was held at 23:46 KST with code 4 / subcode 2207051.
This item is `pending` for 18:30 KST, so tonight's 19:00 publisher will attempt it
and, if the block is still live, will hold it — §6's designed behaviour, not a new
fault. No ramp flag is set in `queue.json` or any repo note, so §1's ramp imposed no
constraint. The Reel-day media blocker (Mon/Tue/Thu/Fri/Sun) is also unchanged.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-19 Saturday → carousel / local (§1). No same-day
  `pending`/`published` queue item (§0).
- WebSearch works. WebFetch works (koreatimes.co.kr, en.sedaily.com,
  english.visitkorea.or.kr all returned usable text). WebFetch correctly flagged
  both the 2025 and 2024 articles above as off-year — worth trusting on dates.
- Wikimedia Commons API reachable for programmatic licence verification.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0. **All seven were
  opened and inspected**, per the 2026-09-16 note that `fit()` overflows silently —
  no overflow or CTA collision this time.

---

## 2026-09-18 (Fri), reel / restaurant — SKIPPED

Fourth consecutive Reel-day skip. Same two blockers, both re-verified from source
this run rather than inherited. No content JSON, no rendered output, no change to
`queue.json`.

### Blocking 1: no compliant media for a venue-specific Reel

- **§3 option 1 (owner original) — none.** `assets/photos/` now holds 42 files.
  `git log --diff-filter=A` attributes exactly one to a human — `cheongildip-en.jpg`
  (392aefd, Steve, 2026-08-25) — and that commit *predates* the policy-v2 rewrite
  in 8128750. Every other file was fetched by a `content: … (daily pipeline)` commit.
  (The count rose 40 → 42 only because 2026-09-16 added its own two.) Working tree
  is clean, so there is no un-committed drop either.
- **§3 option 2 (written venue permission) — unobtainable unattended.** Grepped the
  whole repo for permission records: the only `rights_note` in `content/` is the one
  on 2026-09-16, and it documents a stock licence, not a venue grant.
- **§3 option 3 (licensed stock) — closed by format.** Stock is permitted only for a
  non-venue-specific editorial *Carousel*. Friday is a Reel.

**Checked this run and rejected: an openly-licensed photo that really does depict the
venue.** A Wikimedia Commons CC0/CC-BY shot of the actual restaurant would satisfy
§3's accuracy rule ("do not use a mood photo as if it depicts the named place") — but
accuracy is not the binding constraint. The repo already has a precedent for how such
a photo classifies: 2026-09-16 used a Commons CC0 image and recorded
`asset_source: "licensed_stock"`. `licensed_stock` on a Reel violates §3, and
CONTENT.md is independently explicit — "Venue-specific Reels and Collabs must use
original or written partner-authorized media." So this path is closed too.

Note the constraint binds on **format**, not only venue-specificity: §3 option 3 names
Carousel, so even a dish-level or editorial Reel angle cannot use stock.

Stopped under §0. Deliberately did **not** write `asset_source: "licensed_stock"` +
`rights_confirmed: true` for a Reel — that still passes `validate_rights()`
(scripts/publish.py has no format check; the gap logged on 2026-09-15 is still open)
while violating §3. The policy remains enforced only here.

### Blocking 2: Instagram account still action-blocked

Unchanged. Every item from 2026-08-30 onward is `held` — 2026-09-16, the post
designed to be publishable via the Wed/Sat hatch, was held at 2026-09-16 23:46 KST
with code 4 / subcode 2207051. Last successful publish is still 2026-08-30. No ramp
flag is set in `queue.json` or any repo note, and CONTENT.md says the workflow "stays
disabled until a human confirms that Account Status is clear."

### ffmpeg: still missing, still not fixable from here

`which ffmpeg` → not found on this runner, and `grep -rn ffmpeg .github/workflows/`
returns nothing, so the install step recommended on 2026-09-15 has still not been
applied. This run cannot apply it either: `daily-content.yml` grants only
`contents: write` / `id-token: write`, so pushing a workflow change is rejected.
Secondary to the media blocker — without media there is nothing to encode — but any
future Reel day needs a human to add it.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-18 Friday → reel / restaurant, Collab candidate (§1).
- No same-day `pending`/`published` queue item (§0). No ramp flag set.
- WebSearch works. WebFetch works (koreatimes.co.kr returned full article text).
  `guide.michelin.com` fetches 200 but renders empty — client-side content; use a
  news mirror for that source.
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0 (re-rendered
  2026-09-16-korea-cup-rules-en to a scratch dir).
- `scripts/reel.py` not exercised — no ffmpeg and no compliant media.

### Topic research (not the blocker)

A verified restaurant topic was available, so media alone stopped this run. The
MICHELIN Guide Seoul & Busan **2027** pre-release (announced ~Aug 2026, full reveal
spring 2027) added six restaurants, featuring regional Italian cooking in Seoul and
local flavours in Busan; entries are flagged "New" in the Guide's Korea app and site.
Worth noting for reuse: the 2026 edition's six pre-release additions — Doori, Bium,
GiwaKang, Gosari Express, Onyva, Sobakeeri Suzu — are a year old now, and GiwaKang
and Gosari Express already have posts in `content/`.

---

## 2026-09-17 (Thu), reel / bar — SKIPPED

Third consecutive Reel-day skip, same decisive blocker. No content JSON, no
rendered output, no change to `queue.json`.

### Blocking: no compliant media for a venue-specific Reel (unchanged)

Re-verified from scratch this run rather than inherited from the entries below:

- **§3 option 1 (owner original) — none.** `git log --diff-filter=A --name-only
  -- assets/photos/` shows every one of the 40 files was added by a `content: …
  (daily pipeline…)` commit. Nothing has been human-added since policy v2 landed
  in 8128750. Working tree is clean, so no un-committed drop either.
- **§3 option 2 (written venue permission) — unobtainable unattended.** No
  permission record exists anywhere in the repo.
- **§3 option 3 (licensed stock) — closed by format.** Permitted only for a
  non-venue-specific editorial *Carousel*. Thursday is a Reel, so no editorial
  angle rescues it.

Stopped under §0. Deliberately did **not** write `asset_source:
"licensed_stock"` + `rights_confirmed: true` for a Reel: that combination passes
`validate_rights()` (scripts/publish.py:78 has no format check — see the open gap
noted on 2026-09-15) while violating §3. The policy is only enforced here.

### New this run: the Wed/Sat escape hatch also failed to reach Instagram

The header of this file says the blocker "does not stop Wed/Sat." That is still
true of the *media* rule, but it no longer means a Wed/Sat post publishes.
`2026-09-16-korea-cup-rules-en` — the first post to take that hatch — was held at
2026-09-16 23:46 KST with the same `instagram_action_blocked` (code 4, subcode
2207051, "Application request limit reached").

So **every** item since 2026-08-30 is now `held`, including the one designed to be
publishable. The last successful publish remains 2026-08-30. Queuing anything
today would only have added a 41st held item.

### Escalation for a human — the pipeline is now blocked end to end

Two independent faults, neither fixable by an unattended run:

1. **Media rights (blocks 5 of 7 days).** Mon/Tue/Thu/Fri/Sun are Reels and have
   had no legal media source since 8128750. Unblock by one of: dropping original
   photos into `assets/photos/`; restoring a stock allowance for Reels in §3;
   or moving venue-specific days to Carousel. This is an editorial decision.
2. **Instagram account status (blocks all 7 days).** The account is still
   action-blocked. CONTENT.md says the workflow "stays disabled until a human
   confirms that Account Status is clear," and §1 expects a manual ramp flag on
   recovery — no ramp flag is set in `queue.json` or any repo note.

Until at least one of these is cleared, further runs will keep skipping (Reel
days) or queueing items that fail at 19:00 KST (Carousel days).

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-17 Thursday → reel / bar (§1). No same-day
  `pending`/`published` queue item (§0). No ramp flag set.
- WebSearch works. WebFetch works (koreaherald.com; theworlds50best.com 301s to
  the50.com and succeeds on retry at the redirect URL).
- `scripts/cardnews.py` renders 7 slides at 1080×1350, exit 0.
- **ffmpeg is still missing from the runner** and still absent from every file in
  `.github/workflows/`. `sudo apt-get install -y ffmpeg` succeeds ad hoc (6.1.1),
  but the fix from the 2026-09-15 entry was never applied, and this run still
  cannot apply it: `daily-content.yml` grants only `contents: write` /
  `id-token: write`, so pushing a workflow change is rejected. Any future Reel
  day needs a human to add the install step.

### Topic research (not the blocker)

A verified topic was available, so media alone stopped this run. Asia's 50 Best
Bars 2026 (announced 2026-07-28, Macau) lists eight Seoul bars — Zest No. 2,
Alice No. 13, Bar Cham No. 33, M+MS No. 42, Gong Gan No. 74, Charles H No. 87,
Le Chamber No. 88, Soko No. 89. All eight already have posts in `content/`, so a
fresh bar would need sourcing beyond that list next time.

---

## 2026-09-16 (Wed), carousel / cafe — PUBLISHED TO QUEUE, not skipped

First run to take the Wed/Sat escape hatch the 2026-09-15 entry identified. Queued
`2026-09-16-korea-cup-rules-en`, a non-venue-specific editorial Carousel on Korea's
September 2026 reusable-cup pact. Names no venue as its subject, so §2's venue
checks do not apply and §3 option 3 is available.

Cover photo is CC0 1.0 (public domain) from Wikimedia Commons, licence verified
programmatically via the Commons API (`LicenseShortName: CC0`, `Restrictions:`
empty) rather than assumed — see `rights_note` in the content JSON. This is the
first file in `content/` to actually carry policy-v2 metadata
(`policy_version`/`asset_source`/`rights_confirmed`/`rights_note`), so it is also
the first that `publish.py:validate_rights()` checks rather than waves through.

**Still open for a human:** the account remains action-blocked. Everything from
2026-08-30 on is `held`; the last successful publish was 2026-08-30, and
2026-09-13 was held with subcode 2207051. This item is queued `pending` for 18:30
KST, so tonight's 19:00 publisher will attempt it. If the block is still live it
will fail and be set to `held` — that is PIPELINE.md §6's designed behaviour, not
a new fault. No ramp flag is set anywhere in `queue.json` or repo notes, so §1's
ramp imposed no constraint on this run.

**Rendering note for future runs:** `cardnews.py`'s `fit()` silently overflows
when text exceeds a box at its minimum font size — it does not raise. The first
render of this post ran off the canvas on the `point` slide and collided the
`source` list with the CTA box, and exited 0 both times. Renders must be looked
at, not just exit-code checked.

---

## 2026-09-15 (Tue), reel / local — SKIPPED

Second consecutive skip. No content JSON, no rendered output, no change to
`queue.json`.

The media blocker from 2026-09-14 is unchanged and remains decisive. The ffmpeg
blocker is **resolved** — see below.

### Still blocking: no compliant media for a venue-specific Reel

PIPELINE.md §3 allows, in order: (1) original media from the account owner,
(2) venue/creator media with written permission, (3) licensed stock **only for a
non-venue-specific editorial Carousel**. CONTENT.md agrees: "Venue-specific Reels
and Collabs must use original or written partner-authorized media."

Tuesday is reel + local food + Collab candidate. In this environment:

- no owner-supplied original media exists. Every file in `assets/photos/` was
  fetched by a previous pipeline run; the only human-added one
  (`cheongildip-en.jpg`, 392aefd) predates the new policy. Nothing has been added
  since the policy change;
- written venue permission cannot be obtained by an unattended run;
- licensed stock is available and legal, but §3 forbids it for this format.

Note the constraint binds on **format**, not only on venue-specificity. Even a
dish-focused editorial angle (e.g. chungmu gimbap as a dish rather than one
restaurant) cannot use stock, because §3 option 3 permits stock only for a
Carousel. Tuesday is a Reel, so that escape hatch is closed.

**This blocks every future run except Wed/Sat.** Mon/Tue/Thu/Fri/Sun are all
Reels. Only Wed/Sat (Carousel) can proceed, and only on a non-venue-specific
editorial topic.

To unblock, one of:

- drop original photos into `assets/photos/` for the venues to be covered;
- restore a stock allowance for Reels in PIPELINE.md §3 (with the "never presented
  as the actual venue" disclaimer the old posts used);
- move the venue-specific days to Carousel and keep Reels for editorial topics.

This is an editorial/policy decision, so an unattended run will not make it.

### Two corrections to the 2026-09-14 entry

1. **ffmpeg is installable and the Reel path works.** `sudo apt-get install -y
   ffmpeg` succeeds on the runner. With it installed, `scripts/reel.py` produced a
   valid 1080×1920, 22.2s MP4 from existing content with no errors. So this is a
   missing dependency, not a broken script.

   **A human must apply the fix** — this run could not. Pushing a change to
   `.github/workflows/` is rejected: `refusing to allow a GitHub App to create or
   update workflow .github/workflows/daily-content.yml without 'workflows'
   permission`. `daily-content.yml` grants only `contents: write` and
   `id-token: write`. Either add `workflows: write` to that block, or commit this
   step by hand after `pillow 설치`:

   ```yaml
   - name: ffmpeg 설치
     run: sudo apt-get update && sudo apt-get install -y ffmpeg
   ```

   As documented, cloud-built Reels use ffmpeg-synthesized audio, because
   `assets/music/*.mp3` is gitignored (`! local: tracks.json 에 등록됐지만 파일이
   없습니다`).

2. **No content file has `rights_note`.** The previous entry said `rights_note`
   values in `content/` read "licensed free-use stock, not <venue> itself". Those
   strings are real but they live in the **sources slide** text, not in a rights
   field. In fact **zero** of the 40 files in `content/` carry `policy_version`,
   `asset_source`, `rights_confirmed` or `rights_note` — policy v2 metadata is
   entirely unimplemented in existing content, and `cardnews.py` does not read it.

### Related gap: publish.py is more permissive than PIPELINE.md

`validate_rights()` (scripts/publish.py:78) skips all rights checks when
`policy_version < 2`, which is every existing file. For v2 content it accepts
`asset_source` in `{original, partner_licensed, licensed_stock}` **regardless of
format** — it does not encode §3's "stock only for a non-venue-specific editorial
Carousel" rule. A stock-photo Reel would therefore pass the publisher while
violating PIPELINE.md. Worth closing if §3 is meant to be enforced in code.

### Also worth a human decision: the account is still action-blocked

`2026-09-13-terarosa-gangneung-en` was held on 2026-09-14 with
`instagram_action_blocked` (OAuthException code 4, subcode 2207051). Everything
from 2026-08-30 onward is `held`; the last successful publish was 2026-08-30.

CONTENT.md says the workflow "stays disabled until a human confirms that Account
Status is clear" and that recovery ramps 3 posts in week 1, 4 in week 2. No ramp
flag is set anywhere in `queue.json` or repo notes, though PIPELINE.md §1 says to
respect one. Queuing new items now would feed the 19:00 KST publisher into an
actively blocked account.

### Verified working this run

- `TZ=Asia/Seoul date` → 2026-09-15 Tuesday → reel / local (§1).
- No same-day `pending`/`published` queue item (§0).
- WebSearch works. WebFetch works on koreaherald.com; namu.wiki returns HTTP 403.
- `scripts/cardnews.py` renders 7 slides at 1080×1350 with no errors.
- `scripts/reel.py` renders 1080×1920 MP4 once ffmpeg is present.

---

## 2026-09-14 (Mon), reel / restaurant — SKIPPED

First run to execute the policy rewrite in 8128750 (2026-09-14 10:12 KST).
Stopped for two reasons: no compliant media for a venue-specific Reel (unchanged,
see above), and `ffmpeg` missing from the runner (since fixed).

The previous PIPELINE.md §4 explicitly permitted mood-matched Unsplash stock and
said the photo "does not need to be the literal venue's own interior". 8128750
removed that allowance. Every existing post relies on it — under the new rules
none of them would be publishable as Reels.
