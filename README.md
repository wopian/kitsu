<h1 align=center>Kitsu</h1>

<p align="center">
  <a href="https://github.com/wopian/kitsu/actions"><img alt="GitHub checks" src="https://flat.badgen.net/github/checks/wopian/kitsu/master"></a>
  <a href="https://github.com/wopian/kitsu/blob/master/LICENSE.md"><img alt="MIT license" src="https://flat.badgen.net/github/license/wopian/kitsu"></a>
  <a href="https://github.com/wopian/kitsu/network/dependents"><img alt="Dependent repositories" src="https://flat.badgen.net/github/dependents-repo/wopian/kitsu"></a>
  <a href="https://github.com/wopian/kitsu/graphs/contributors"><img alt="Contributors" src="https://flat.badgen.net/github/contributors/wopian/kitsu"></a>
  <a href="https://github.com/sponsors/wopian"><img alt="Sponsor this project" src="https://flat.badgen.net/static/sponsor/%E2%9D%A4/pink?icon=github"></a>
</p>

<p align="center">
  <a href="https://jsonapi.org/format/1.1/"><img alt="JSON:API 1.1 client support" src="https://flat.badgen.net/static/JSON%3AAPI/1.1/blue"></a>
  <a href="package.json"><img alt="Node.js 22, 24, and 26 or newer" src="https://flat.badgen.net/static/node/22%20%7C%2024%20%7C%2026%2B/green"></a>
  <a href=".github/workflows/ci.yml"><img alt="Tested with Bun" src="https://flat.badgen.net/static/Bun/tested/blue?icon=bun"></a>
  <a href="packages/kitsu-core/src/types.ts"><img alt="TypeScript declarations included" src="https://flat.badgen.net/static/types/included/blue?icon=typescript"></a>
  <a href="package.json"><img alt="ECMAScript modules" src="https://flat.badgen.net/static/module/ESM/blue"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/kitsu-core"><img alt="kitsu-core on npm" src="https://flat.badgen.net/npm/v/kitsu-core?label=kitsu-core"></a>
  <a href="https://www.npmjs.com/package/kitsu-core"><img alt="kitsu-core monthly downloads" src="https://flat.badgen.net/npm/dm/kitsu-core"></a>
  <a href="https://bundlejs.com/?q=kitsu-core"><img alt="Published kitsu-core minified and gzipped bundle size" src="https://flat.badgen.net/bundlejs/minzip/kitsu-core?label=gzip%20size"></a>
  <a href="packages/kitsu-core/package.json"><img alt="kitsu-core has no runtime dependencies" src="https://flat.badgen.net/static/dependencies/0/green"></a>

<p align="center">
  <a href="https://www.npmjs.com/package/kitsu-native"><img alt="kitsu-native on npm" src="https://flat.badgen.net/npm/v/kitsu-native?label=kitsu-native"></a>
  <a href="https://www.npmjs.com/package/kitsu-native"><img alt="kitsu-native monthly downloads" src="https://flat.badgen.net/npm/dm/kitsu-native"></a>
  <a href="https://packagephobia.com/result?p=kitsu-native"><img alt="Published kitsu-native installed size including dependencies" src="https://flat.badgen.net/packagephobia/install/kitsu-native"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/kitsu"><img alt="kitsu on npm" src="https://flat.badgen.net/npm/v/kitsu?label=kitsu"></a>
  <a href="https://www.npmjs.com/package/kitsu"><img alt="kitsu monthly downloads" src="https://flat.badgen.net/npm/dm/kitsu"></a>
  <a href="https://packagephobia.com/result?p=kitsu"><img alt="Published kitsu installed size including dependencies" src="https://flat.badgen.net/packagephobia/install/kitsu"></a>
</p>

</p>

<p align=center>A simple, lightweight & framework agnostic <a href=http://jsonapi.org>JSON:API</a> client for <a href=https://kitsu.app>kitsu.app</a> & other APIs</p>

#

This is a monorepo containing the following packages:

- [kitsu]—Framework agnostic client using Axios
- [kitsu-native]—JSON:API client using native fetch, with kitsu resource methods and aliases.
- [kitsu-core]—Framework agnostic (de)serialisation components. Works with all HTTP libraries.

## Features

- **Fast JSON:API decoding for JavaScript and TypeScript**: [kitsu-core] is fastest in **15 of 28** measured Node.js/Bun decode scenarios. [See benchmarks](#benchmarks).
- **Fastest JSON:API client in most shared benchmarks**: [kitsu-native] leads **44 of 60** Node.js/Bun client scenarios, including **all 16 shared write cases**. [See benchmarks](#benchmarks).
- JSON:API 1.1 client support
- Automatically links relationships to data
- Works in Node & browsers

Node support: 22, 24 and 26 or newer.

<!-- benchmark:start -->
## Benchmarks

JSON:API codec and mocked client operations/s. Higher is faster. No network traffic.

Median of five samples after warmup. Codec timings exclude JSON text parsing/stringification. Client timings include native client conversion and mocked transport overhead.

One operation is one decode, one encode, or one complete decode-encode round trip. Client operations include all transport requests, including any automatic GET after HTTP 204 PATCH. Extra requests do not increase the reported rate.

Each scenario has its own table. Bold rows mark the fastest library per runtime, suite, mode, and scenario, including ties. Multipliers compare codecs with kitsu-core and clients with kitsu-native (1x). A 3x slower library runs at one third the reference rate. Missing reference scores show —.

Reproduce: `bun run build && bun run benchmark`. Quick check: `bun run benchmark:smoke`.

[CI run and raw results](https://github.com/wopian/kitsu/actions/runs/51071900231)

### bun 1\.4\.5

Measured commit: `c1e0d51265f520782652db26b63d07383314704d`. Runner: linux x64, AMD EPYC 9V74 80-Core Processor.

Built package fingerprint: `db4230bcf5a27f7fd8b9b04f236ae2fcbf985baf56640bbd3d3046360d007e12`.

Library versions: kitsu-core 12\.0\.0, kitsu 12\.0\.0, kitsu-native 12\.0\.0, fetchja 3\.2\.0, devour 3\.2\.0, @bjornharrtell/json-api 7\.0\.0, yayson 4\.4\.0, jsona 1\.14\.4, ts-japi 1\.12\.8.

<details><summary>Codec operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,187,499 | 1x |  |
| **devour** | **1,499,513** | **1.26x faster** |  |
| yayson | 775,747 | 1.53x slower |  |
| jsona | 841,165 | 1.41x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 866,254 | 1x |  |
| **devour** | **913,585** | **1.05x faster** |  |
| yayson | 525,703 | 1.65x slower |  |
| jsona | 535,668 | 1.62x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **325,760** | **1x** |  |
| devour | 291,854 | 1.12x slower |  |
| yayson | 238,817 | 1.36x slower |  |
| jsona | 144,823 | 2.25x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **502,456** | **1x** |  |
| devour | 352,019 | 1.43x slower |  |
| yayson | 267,977 | 1.87x slower |  |
| jsona | 150,315 | 3.34x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 94,722 | 1x |  |
| devour | 102,774 | 1.09x faster |  |
| yayson | 82,786 | 1.14x slower |  |
| **jsona** | **160,826** | **1.7x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 65,072 | 1x |  |
| **devour** | **116,812** | **1.8x faster** |  |
| yayson | 109,131 | 1.68x faster |  |
| jsona | 70,166 | 1.08x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,988,708** | **1x** |  |
| devour | 1,609,990 | 1.24x slower |  |
| yayson | 793,090 | 2.51x slower |  |
| jsona | 746,047 | 2.67x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **892,946** | **1x** |  |
| devour | 702,397 | 1.27x slower |  |
| yayson | 623,375 | 1.43x slower |  |
| jsona | 506,671 | 1.76x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,010** | **1x** |  |
| devour | 630 | 1.6x slower |  |
| yayson | 827 | 1.22x slower |  |
| jsona | 288 | 3.5x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **532** | **1x** |  |
| devour | 8.16 | 65.1x slower |  |
| yayson | 43.18 | 12.31x slower |  |
| jsona | 98.62 | 5.39x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **73.84** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.84 | 87.75x slower |  |
| jsona | 12.28 | 6.02x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **521** | **1x** |  |
| devour | 5.17 | 101x slower |  |
| yayson | 23.74 | 21.92x slower |  |
| jsona | 86.47 | 6.02x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **524,520** | **1x** |  |
| devour | 387,833 | 1.35x slower |  |
| yayson | 321,098 | 1.63x slower |  |
| jsona | 130,314 | 4.03x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **329,207** | **1x** |  |
| devour | 221,102 | 1.49x slower |  |
| yayson | 199,736 | 1.65x slower |  |
| jsona | 101,171 | 3.25x slower |  |
| ts-japi | unsupported | — | no public decoder |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 2,013,476 | 1x |  |
| **devour** | **3,734,867** | **1.85x faster** |  |
| yayson | 2,119,480 | 1.05x faster |  |
| jsona | 2,295,049 | 1.14x faster |  |
| ts-japi | 777,930 | 2.59x slower |  |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 2,021,090 | 1x |  |
| **devour** | **2,206,355** | **1.09x faster** |  |
| yayson | 1,568,753 | 1.29x slower |  |
| jsona | 1,940,492 | 1.04x slower |  |
| ts-japi | 656,355 | 3.08x slower |  |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,121,483 | 1x |  |
| **devour** | **1,307,461** | **1.17x faster** |  |
| yayson | 1,035,703 | 1.08x slower |  |
| jsona | 1,172,011 | 1.05x faster |  |
| ts-japi | 428,506 | 2.62x slower |  |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **2,248,864** | **1x** |  |
| devour | 1,427,428 | 1.58x slower |  |
| yayson | 1,098,079 | 2.05x slower |  |
| jsona | 1,099,797 | 2.04x slower |  |
| ts-japi | 356,001 | 6.32x slower |  |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 163,234 | 1x |  |
| devour | 163,217 | <1.01x slower |  |
| yayson | 242,130 | 1.48x faster |  |
| **jsona** | **472,196** | **2.89x faster** |  |
| ts-japi | 313,657 | 1.92x faster |  |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 88,106 | 1x |  |
| devour | 290,206 | 3.29x faster |  |
| **yayson** | **332,484** | **3.77x faster** |  |
| jsona | 273,618 | 3.11x faster |  |
| ts-japi | 178,627 | 2.03x faster |  |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **5,439,931** | **1x** |  |
| devour | 5,298,226 | 1.03x slower |  |
| yayson | 2,269,454 | 2.4x slower |  |
| jsona | 2,551,099 | 2.13x slower |  |
| ts-japi | 774,905 | 7.02x slower |  |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,503,709 | 1x |  |
| **devour** | **1,506,708** | **<1.01x faster** |  |
| yayson | 1,115,969 | 1.35x slower |  |
| jsona | 1,328,042 | 1.13x slower |  |
| ts-japi | 512,192 | 2.94x slower |  |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,308 | 1x |  |
| **devour** | **2,141** | **1.64x faster** |  |
| yayson | 1,248 | 1.05x slower |  |
| jsona | 1,130 | 1.16x slower |  |
| ts-japi | 636 | 2.06x slower |  |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,085 | 1x |  |
| **devour** | **1,484** | **1.37x faster** |  |
| yayson | 1,309 | 1.21x faster |  |
| jsona | 1,230 | 1.13x faster |  |
| ts-japi | 635 | 1.71x slower |  |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 523 | 1x |  |
| devour | 992 | 1.9x faster |  |
| **yayson** | **1,090** | **2.08x faster** |  |
| jsona | 539 | 1.03x faster |  |
| ts-japi | 519 | 1.01x slower |  |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 6,034 | 1x |  |
| **devour** | **16,460** | **2.73x faster** |  |
| yayson | 14,654 | 2.43x faster |  |
| jsona | 5,127 | 1.18x slower |  |
| ts-japi | 7,217 | 1.2x faster |  |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **2,632,730** | **1x** |  |
| devour | 1,745,910 | 1.51x slower |  |
| yayson | 1,041,262 | 2.53x slower |  |
| jsona | 1,161,216 | 2.27x slower |  |
| ts-japi | 369,782 | 7.12x slower |  |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **2,201,054** | **1x** |  |
| devour | 1,446,171 | 1.52x slower |  |
| yayson | 1,148,755 | 1.92x slower |  |
| jsona | 1,180,926 | 1.86x slower |  |
| ts-japi | 501,496 | 4.39x slower |  |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 611,800 | 1x |  |
| **devour** | **868,812** | **1.42x faster** |  |
| yayson | 634,459 | 1.04x faster |  |
| jsona | 488,593 | 1.25x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 493,622 | 1x |  |
| **devour** | **517,857** | **1.05x faster** |  |
| yayson | 358,474 | 1.38x slower |  |
| jsona | 376,409 | 1.31x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 203,179 | 1x |  |
| **devour** | **211,184** | **1.04x faster** |  |
| yayson | 169,364 | 1.2x slower |  |
| jsona | 130,517 | 1.56x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **296,525** | **1x** |  |
| devour | 250,753 | 1.18x slower |  |
| yayson | 197,576 | 1.5x slower |  |
| jsona | 135,309 | 2.19x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 50,601 | 1x |  |
| devour | 57,841 | 1.14x faster |  |
| yayson | 56,905 | 1.12x faster |  |
| **jsona** | **87,056** | **1.72x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 34,542 | 1x |  |
| devour | 70,345 | 2.04x faster |  |
| **yayson** | **74,812** | **2.17x faster** |  |
| jsona | 51,315 | 1.49x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,075,693** | **1x** |  |
| devour | 952,754 | 1.13x slower |  |
| yayson | 577,367 | 1.86x slower |  |
| jsona | 524,921 | 2.05x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **414,442** | **1x** |  |
| devour | 379,461 | 1.09x slower |  |
| yayson | 377,149 | 1.1x slower |  |
| jsona | 341,562 | 1.21x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **412** | **1x** |  |
| devour | 396 | 1.04x slower |  |
| yayson | 309 | 1.33x slower |  |
| jsona | 199 | 2.07x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **312** | **1x** |  |
| devour | 7.89 | 39.59x slower |  |
| yayson | 39.49 | 7.91x slower |  |
| jsona | 69.75 | 4.48x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **53.89** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.83 | 64.7x slower |  |
| jsona | 11.91 | 4.52x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **443** | **1x** |  |
| devour | 5.11 | 86.75x slower |  |
| yayson | 23.88 | 18.55x slower |  |
| jsona | 80.59 | 5.5x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **354,511** | **1x** |  |
| devour | 278,094 | 1.27x slower |  |
| yayson | 180,149 | 1.97x slower |  |
| jsona | 107,906 | 3.29x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **242,017** | **1x** |  |
| devour | 179,343 | 1.35x slower |  |
| yayson | 156,363 | 1.55x slower |  |
| jsona | 129,633 | 1.87x slower |  |
| ts-japi | unsupported | — | no public decoder |

</details>

<details><summary>Mocked client operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 248,337 | 1x | 1 request/operation |
| kitsu | 70,101 | 3.54x slower | 1 request/operation |
| **fetchja** | **257,135** | **1.04x faster** | **1 request/operation** |
| devour | 54,204 | 4.58x slower | 1 request/operation |
| @bjornharrtell/json-api | 219,378 | 1.13x slower | 1 request/operation |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 218,114 | 1x | 1 request/operation |
| kitsu | 59,164 | 3.69x slower | 1 request/operation |
| **fetchja** | **234,293** | **1.07x faster** | **1 request/operation** |
| devour | 53,756 | 4.06x slower | 1 request/operation |
| @bjornharrtell/json-api | 198,914 | 1.1x slower | 1 request/operation |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 134,390 | 1x | 1 request/operation |
| kitsu | 45,104 | 2.98x slower | 1 request/operation |
| fetchja | 134,717 | <1.01x faster | 1 request/operation |
| devour | 39,547 | 3.4x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **139,190** | **1.04x faster** | **1 request/operation** |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **197,385** | **1x** | **1 request/operation** |
| kitsu | 51,276 | 3.85x slower | 1 request/operation |
| fetchja | 179,322 | 1.1x slower | 1 request/operation |
| devour | 45,669 | 4.32x slower | 1 request/operation |
| @bjornharrtell/json-api | 143,353 | 1.38x slower | 1 request/operation |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 20,248 | 1x | 1 request/operation |
| kitsu | 17,659 | 1.15x slower | 1 request/operation |
| fetchja | 33,212 | 1.64x faster | 1 request/operation |
| devour | 15,424 | 1.31x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **36,363** | **1.8x faster** | **1 request/operation** |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 21,760 | 1x | 1 request/operation |
| kitsu | 16,930 | 1.29x slower | 1 request/operation |
| fetchja | 37,984 | 1.75x faster | 1 request/operation |
| devour | 16,812 | 1.29x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **40,269** | **1.85x faster** | **1 request/operation** |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **286,883** | **1x** | **1 request/operation** |
| kitsu | 62,886 | 4.56x slower | 1 request/operation |
| fetchja | 266,834 | 1.08x slower | 1 request/operation |
| devour | 52,958 | 5.42x slower | 1 request/operation |
| @bjornharrtell/json-api | 250,769 | 1.14x slower | 1 request/operation |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 210,478 | 1x | 1 request/operation |
| kitsu | 56,654 | 3.72x slower | 1 request/operation |
| **fetchja** | **223,334** | **1.06x faster** | **1 request/operation** |
| devour | 47,470 | 4.43x slower | 1 request/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **601** | **1x** | **1 request/operation** |
| kitsu | 578 | 1.04x slower | 1 request/operation |
| fetchja | 534 | 1.13x slower | 1 request/operation |
| devour | 417 | 1.44x slower | 1 request/operation |
| @bjornharrtell/json-api | 531 | 1.13x slower | 1 request/operation |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 243 | 1x | 1 request/operation |
| **kitsu** | **244** | **<1.01x faster** | **1 request/operation** |
| fetchja | 211 | 1.15x slower | 1 request/operation |
| devour | 11.2 | 21.68x slower | 1 request/operation |
| @bjornharrtell/json-api | 216 | 1.12x slower | 1 request/operation |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **38.03** | **1x** | **1 request/operation** |
| kitsu | 38 | <1.01x slower | 1 request/operation |
| fetchja | 28.79 | 1.32x slower | 1 request/operation |
| devour | timeout | — | worker exceeds 30-second limit |
| @bjornharrtell/json-api | 29.62 | 1.28x slower | 1 request/operation |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **274** | **1x** | **1 request/operation** |
| kitsu | 262 | 1.04x slower | 1 request/operation |
| fetchja | 202 | 1.36x slower | 1 request/operation |
| devour | 6.8 | 40.23x slower | 1 request/operation |
| @bjornharrtell/json-api | 197 | 1.39x slower | 1 request/operation |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **196,059** | **1x** | **1 request/operation** |
| kitsu | 57,720 | 3.4x slower | 1 request/operation |
| fetchja | 176,227 | 1.11x slower | 1 request/operation |
| devour | 39,929 | 4.91x slower | 1 request/operation |
| @bjornharrtell/json-api | 153,421 | 1.28x slower | 1 request/operation |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **130,440** | **1x** | **1 request/operation** |
| kitsu | 44,859 | 2.91x slower | 1 request/operation |
| fetchja | 115,684 | 1.13x slower | 1 request/operation |
| devour | 36,063 | 3.62x slower | 1 request/operation |
| @bjornharrtell/json-api | 116,759 | 1.12x slower | 1 request/operation |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **306,418** | **1x** | **1 request/operation** |
| kitsu | 54,939 | 5.58x slower | 1 request/operation |
| fetchja | 270,919 | 1.13x slower | 1 request/operation |
| devour | 48,270 | 6.35x slower | 1 request/operation |
| @bjornharrtell/json-api | 125,051 | 2.45x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **290,479** | **1x** | **1 request/operation** |
| kitsu | 56,008 | 5.19x slower | 1 request/operation |
| fetchja | 272,975 | 1.06x slower | 1 request/operation |
| devour | 48,891 | 5.94x slower | 1 request/operation |
| @bjornharrtell/json-api | 114,313 | 2.54x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **224,023** | **1x** | **1 request/operation** |
| kitsu | 44,747 | 5.01x slower | 1 request/operation |
| fetchja | 219,343 | 1.02x slower | 1 request/operation |
| devour | 38,599 | 5.8x slower | 1 request/operation |
| @bjornharrtell/json-api | 95,891 | 2.34x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **319,945** | **1x** | **1 request/operation** |
| kitsu | 51,238 | 6.24x slower | 1 request/operation |
| fetchja | 253,936 | 1.26x slower | 1 request/operation |
| devour | 44,743 | 7.15x slower | 1 request/operation |
| @bjornharrtell/json-api | 94,493 | 3.39x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **45,040** | **1x** | **1 request/operation** |
| kitsu | 22,022 | 2.05x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **24,430** | **1x** | **1 request/operation** |
| kitsu | 14,449 | 1.69x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **382,338** | **1x** | **1 request/operation** |
| kitsu | 58,440 | 6.54x slower | 1 request/operation |
| fetchja | 305,925 | 1.25x slower | 1 request/operation |
| devour | 46,144 | 8.29x slower | 1 request/operation |
| @bjornharrtell/json-api | 130,567 | 2.93x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **257,547** | **1x** | **1 request/operation** |
| kitsu | 48,520 | 5.31x slower | 1 request/operation |
| fetchja | 248,380 | 1.04x slower | 1 request/operation |
| devour | 43,241 | 5.96x slower | 1 request/operation |
| @bjornharrtell/json-api | 112,671 | 2.29x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **576** | **1x** | **1 request/operation** |
| kitsu | 523 | 1.1x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **439** | **1x** | **1 request/operation** |
| kitsu | 386 | 1.14x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **160** | **1x** | **1 request/operation** |
| kitsu | 152 | 1.05x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **1,013** | **1x** | **1 request/operation** |
| kitsu | 1,008 | <1.01x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **377,609** | **1x** | **1 request/operation** |
| kitsu | 58,413 | 6.46x slower | 1 request/operation |
| fetchja | 306,629 | 1.23x slower | 1 request/operation |
| devour | 47,733 | 7.91x slower | 1 request/operation |
| @bjornharrtell/json-api | 111,368 | 3.39x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **255,794** | **1x** | **1 request/operation** |
| kitsu | 48,140 | 5.31x slower | 1 request/operation |
| fetchja | 236,391 | 1.08x slower | 1 request/operation |
| devour | 41,070 | 6.23x slower | 1 request/operation |
| @bjornharrtell/json-api | 87,344 | 2.93x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **122,654** | **1x** | **2 requests/operation** |
| kitsu | 28,373 | 4.32x slower | 2 requests/operation |
| fetchja | 121,636 | 1.01x slower | 2 requests/operation |
| devour | 22,734 | 5.4x slower | 2 requests/operation |
| @bjornharrtell/json-api | 78,787 | 1.56x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 116,712 | 1x | 2 requests/operation |
| kitsu | 26,874 | 4.34x slower | 2 requests/operation |
| **fetchja** | **123,266** | **1.06x faster** | **2 requests/operation** |
| devour | 23,627 | 4.94x slower | 2 requests/operation |
| @bjornharrtell/json-api | 71,500 | 1.63x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 79,122 | 1x | 2 requests/operation |
| kitsu | 21,914 | 3.61x slower | 2 requests/operation |
| **fetchja** | **79,317** | **<1.01x faster** | **2 requests/operation** |
| devour | 19,883 | 3.98x slower | 2 requests/operation |
| @bjornharrtell/json-api | 52,531 | 1.51x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **115,101** | **1x** | **2 requests/operation** |
| kitsu | 24,577 | 4.68x slower | 2 requests/operation |
| fetchja | 90,589 | 1.27x slower | 2 requests/operation |
| devour | 21,751 | 5.29x slower | 2 requests/operation |
| @bjornharrtell/json-api | 56,978 | 2.02x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **13,178** | **1x** | **2 requests/operation** |
| kitsu | 9,046 | 1.46x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **10,897** | **1x** | **2 requests/operation** |
| kitsu | 7,826 | 1.39x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **153,090** | **1x** | **2 requests/operation** |
| kitsu | 28,968 | 5.28x slower | 2 requests/operation |
| fetchja | 132,411 | 1.16x slower | 2 requests/operation |
| devour | 23,871 | 6.41x slower | 2 requests/operation |
| @bjornharrtell/json-api | 80,773 | 1.9x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 108,735 | 1x | 2 requests/operation |
| kitsu | 25,111 | 4.33x slower | 2 requests/operation |
| **fetchja** | **110,429** | **1.02x faster** | **2 requests/operation** |
| devour | 21,942 | 4.96x slower | 2 requests/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **246** | **1x** | **2 requests/operation** |
| kitsu | 237 | 1.04x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **151** | **1x** | **2 requests/operation** |
| kitsu | 148 | 1.02x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 26.43 | 1x | 2 requests/operation |
| **kitsu** | **26.73** | **1.01x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 203 | 1x | 2 requests/operation |
| **kitsu** | **204** | **<1.01x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **113,524** | **1x** | **2 requests/operation** |
| kitsu | 27,594 | 4.11x slower | 2 requests/operation |
| fetchja | 104,258 | 1.09x slower | 2 requests/operation |
| devour | 21,989 | 5.16x slower | 2 requests/operation |
| @bjornharrtell/json-api | 62,845 | 1.81x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **82,367** | **1x** | **2 requests/operation** |
| kitsu | 21,340 | 3.86x slower | 2 requests/operation |
| fetchja | 72,885 | 1.13x slower | 2 requests/operation |
| devour | 19,884 | 4.14x slower | 2 requests/operation |
| @bjornharrtell/json-api | 50,488 | 1.63x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

</details>

### node v26\.15\.0

Measured commit: `c1e0d51265f520782652db26b63d07383314704d`. Runner: linux x64, AMD EPYC 7763 64-Core Processor.

Built package fingerprint: `db4230bcf5a27f7fd8b9b04f236ae2fcbf985baf56640bbd3d3046360d007e12`.

Library versions: kitsu-core 12\.0\.0, kitsu 12\.0\.0, kitsu-native 12\.0\.0, fetchja 3\.2\.0, devour 3\.2\.0, @bjornharrtell/json-api 7\.0\.0, yayson 4\.4\.0, jsona 1\.14\.4, ts-japi 1\.12\.8.

<details><summary>Codec operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 954,897 | 1x |  |
| **devour** | **1,185,722** | **1.24x faster** |  |
| yayson | 576,789 | 1.66x slower |  |
| jsona | 421,495 | 2.27x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **725,984** | **1x** |  |
| devour | 611,794 | 1.19x slower |  |
| yayson | 420,361 | 1.73x slower |  |
| jsona | 403,147 | 1.8x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **240,614** | **1x** |  |
| devour | 178,846 | 1.35x slower |  |
| yayson | 137,278 | 1.75x slower |  |
| jsona | 120,424 | 2x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **291,295** | **1x** |  |
| devour | 204,698 | 1.42x slower |  |
| yayson | 169,488 | 1.72x slower |  |
| jsona | 147,405 | 1.98x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 67,631 | 1x |  |
| devour | 52,710 | 1.28x slower |  |
| yayson | 78,704 | 1.16x faster |  |
| **jsona** | **118,639** | **1.75x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 44,108 | 1x |  |
| devour | 64,406 | 1.46x faster |  |
| **yayson** | **68,687** | **1.56x faster** |  |
| jsona | 44,111 | <1.01x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,612,665** | **1x** |  |
| devour | 1,448,811 | 1.11x slower |  |
| yayson | 597,250 | 2.7x slower |  |
| jsona | 506,150 | 3.19x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **736,944** | **1x** |  |
| devour | 435,273 | 1.69x slower |  |
| yayson | 459,086 | 1.61x slower |  |
| jsona | 356,741 | 2.07x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **480** | **1x** |  |
| devour | 269 | 1.79x slower |  |
| yayson | 325 | 1.48x slower |  |
| jsona | 144 | 3.34x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **203** | **1x** |  |
| devour | 2.38 | 85.23x slower |  |
| yayson | 12.37 | 16.39x slower |  |
| jsona | 62.17 | 3.26x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **25.97** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.36 | 71.8x slower |  |
| jsona | 7.69 | 3.38x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **183** | **1x** |  |
| devour | 2.02 | 90.93x slower |  |
| yayson | 7.74 | 23.68x slower |  |
| jsona | 49.12 | 3.73x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **252,206** | **1x** |  |
| devour | 168,249 | 1.5x slower |  |
| yayson | 149,243 | 1.69x slower |  |
| jsona | 114,594 | 2.2x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **220,032** | **1x** |  |
| devour | 131,609 | 1.67x slower |  |
| yayson | 122,248 | 1.8x slower |  |
| jsona | 81,375 | 2.7x slower |  |
| ts-japi | unsupported | — | no public decoder |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,219,748 | 1x |  |
| **devour** | **2,254,382** | **1.85x faster** |  |
| yayson | 1,183,005 | 1.03x slower |  |
| jsona | 1,893,472 | 1.55x faster |  |
| ts-japi | 477,359 | 2.56x slower |  |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,191,420 | 1x |  |
| devour | 1,042,040 | 1.14x slower |  |
| yayson | 887,434 | 1.34x slower |  |
| **jsona** | **1,805,205** | **1.52x faster** |  |
| ts-japi | 465,358 | 2.56x slower |  |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 628,444 | 1x |  |
| devour | 630,731 | <1.01x faster |  |
| yayson | 538,110 | 1.17x slower |  |
| **jsona** | **762,614** | **1.21x faster** |  |
| ts-japi | 301,487 | 2.08x slower |  |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,063,782** | **1x** |  |
| devour | 782,140 | 1.36x slower |  |
| yayson | 649,149 | 1.64x slower |  |
| jsona | 917,356 | 1.16x slower |  |
| ts-japi | 345,595 | 3.08x slower |  |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 132,838 | 1x |  |
| devour | 63,054 | 2.11x slower |  |
| yayson | 152,798 | 1.15x faster |  |
| **jsona** | **395,122** | **2.97x faster** |  |
| ts-japi | 170,726 | 1.29x faster |  |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 50,630 | 1x |  |
| devour | 124,569 | 2.46x faster |  |
| yayson | 167,088 | 3.3x faster |  |
| **jsona** | **213,934** | **4.23x faster** |  |
| ts-japi | 99,931 | 1.97x faster |  |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 3,062,227 | 1x |  |
| **devour** | **4,369,899** | **1.43x faster** |  |
| yayson | 1,515,940 | 2.02x slower |  |
| jsona | 2,430,859 | 1.26x slower |  |
| ts-japi | 535,887 | 5.71x slower |  |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 889,946 | 1x |  |
| devour | 673,741 | 1.32x slower |  |
| yayson | 596,171 | 1.49x slower |  |
| **jsona** | **902,531** | **1.01x faster** |  |
| ts-japi | 335,175 | 2.66x slower |  |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 519 | 1x |  |
| **devour** | **660** | **1.27x faster** |  |
| yayson | 489 | 1.06x slower |  |
| jsona | 616 | 1.19x faster |  |
| ts-japi | 304 | 1.71x slower |  |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 424 | 1x |  |
| devour | 721 | 1.7x faster |  |
| yayson | 616 | 1.45x faster |  |
| **jsona** | **764** | **1.8x faster** |  |
| ts-japi | 206 | 2.06x slower |  |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 223 | 1x |  |
| **devour** | **333** | **1.5x faster** |  |
| yayson | 246 | 1.1x faster |  |
| jsona | 193 | 1.16x slower |  |
| ts-japi | 163 | 1.36x slower |  |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 2,414 | 1x |  |
| **devour** | **16,062** | **6.65x faster** |  |
| yayson | 4,287 | 1.78x faster |  |
| jsona | 3,427 | 1.42x faster |  |
| ts-japi | 9,586 | 3.97x faster |  |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,037,607** | **1x** |  |
| devour | 788,236 | 1.32x slower |  |
| yayson | 600,752 | 1.73x slower |  |
| jsona | 937,727 | 1.11x slower |  |
| ts-japi | 336,493 | 3.08x slower |  |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,037,837** | **1x** |  |
| devour | 799,169 | 1.3x slower |  |
| yayson | 619,953 | 1.67x slower |  |
| jsona | 914,166 | 1.14x slower |  |
| ts-japi | 316,303 | 3.28x slower |  |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 481,081 | 1x |  |
| **devour** | **683,608** | **1.42x faster** |  |
| yayson | 331,004 | 1.45x slower |  |
| jsona | 318,073 | 1.51x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **411,060** | **1x** |  |
| devour | 353,431 | 1.16x slower |  |
| yayson | 276,520 | 1.49x slower |  |
| jsona | 298,401 | 1.38x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **158,154** | **1x** |  |
| devour | 125,994 | 1.26x slower |  |
| yayson | 93,335 | 1.69x slower |  |
| jsona | 93,839 | 1.69x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **212,513** | **1x** |  |
| devour | 144,083 | 1.47x slower |  |
| yayson | 119,239 | 1.78x slower |  |
| jsona | 113,434 | 1.87x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 40,234 | 1x |  |
| devour | 26,536 | 1.52x slower |  |
| yayson | 50,120 | 1.25x faster |  |
| **jsona** | **74,458** | **1.85x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 21,252 | 1x |  |
| devour | 35,546 | 1.67x faster |  |
| **yayson** | **42,486** | **2x faster** |  |
| jsona | 31,949 | 1.5x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 939,342 | 1x |  |
| **devour** | **996,693** | **1.06x faster** |  |
| yayson | 395,923 | 2.37x slower |  |
| jsona | 373,653 | 2.51x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **346,354** | **1x** |  |
| devour | 234,401 | 1.48x slower |  |
| yayson | 216,228 | 1.6x slower |  |
| jsona | 207,130 | 1.67x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **231** | **1x** |  |
| devour | 175 | 1.32x slower |  |
| yayson | 174 | 1.33x slower |  |
| jsona | 113 | 2.04x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **134** | **1x** |  |
| devour | 2.31 | 57.93x slower |  |
| yayson | 11.15 | 12.01x slower |  |
| jsona | 50.68 | 2.64x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **23.74** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.36 | 66.25x slower |  |
| jsona | 7.12 | 3.33x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **181** | **1x** |  |
| devour | 2.04 | 88.98x slower |  |
| yayson | 7.88 | 23.01x slower |  |
| jsona | 50.44 | 3.6x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **185,664** | **1x** |  |
| devour | 123,052 | 1.51x slower |  |
| yayson | 105,950 | 1.75x slower |  |
| jsona | 94,656 | 1.96x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **166,573** | **1x** |  |
| devour | 107,228 | 1.55x slower |  |
| yayson | 86,703 | 1.92x slower |  |
| jsona | 69,298 | 2.4x slower |  |
| ts-japi | unsupported | — | no public decoder |

</details>

<details><summary>Mocked client operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **58,212** | **1x** | **1 request/operation** |
| kitsu | 24,561 | 2.37x slower | 1 request/operation |
| fetchja | 48,636 | 1.2x slower | 1 request/operation |
| devour | 21,259 | 2.74x slower | 1 request/operation |
| @bjornharrtell/json-api | 52,477 | 1.11x slower | 1 request/operation |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **50,975** | **1x** | **1 request/operation** |
| kitsu | 24,306 | 2.1x slower | 1 request/operation |
| fetchja | 45,646 | 1.12x slower | 1 request/operation |
| devour | 19,853 | 2.57x slower | 1 request/operation |
| @bjornharrtell/json-api | 50,474 | 1.01x slower | 1 request/operation |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 29,561 | 1x | 1 request/operation |
| kitsu | 19,537 | 1.51x slower | 1 request/operation |
| **fetchja** | **29,569** | **<1.01x faster** | **1 request/operation** |
| devour | 16,108 | 1.84x slower | 1 request/operation |
| @bjornharrtell/json-api | 29,382 | 1.01x slower | 1 request/operation |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **35,149** | **1x** | **1 request/operation** |
| kitsu | 20,833 | 1.69x slower | 1 request/operation |
| fetchja | 30,312 | 1.16x slower | 1 request/operation |
| devour | 16,552 | 2.12x slower | 1 request/operation |
| @bjornharrtell/json-api | 34,335 | 1.02x slower | 1 request/operation |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 10,577 | 1x | 1 request/operation |
| kitsu | 9,843 | 1.07x slower | 1 request/operation |
| fetchja | 11,627 | 1.1x faster | 1 request/operation |
| devour | 8,967 | 1.18x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **12,300** | **1.16x faster** | **1 request/operation** |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 9,495 | 1x | 1 request/operation |
| kitsu | 9,100 | 1.04x slower | 1 request/operation |
| fetchja | 10,050 | 1.06x faster | 1 request/operation |
| devour | 9,258 | 1.03x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **11,867** | **1.25x faster** | **1 request/operation** |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **78,789** | **1x** | **1 request/operation** |
| kitsu | 27,288 | 2.89x slower | 1 request/operation |
| fetchja | 58,078 | 1.36x slower | 1 request/operation |
| devour | 23,633 | 3.33x slower | 1 request/operation |
| @bjornharrtell/json-api | 71,130 | 1.11x slower | 1 request/operation |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **48,351** | **1x** | **1 request/operation** |
| kitsu | 24,556 | 1.97x slower | 1 request/operation |
| fetchja | 44,977 | 1.08x slower | 1 request/operation |
| devour | 18,935 | 2.55x slower | 1 request/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 269 | 1x | 1 request/operation |
| **kitsu** | **283** | **1.05x faster** | **1 request/operation** |
| fetchja | 244 | 1.1x slower | 1 request/operation |
| devour | 184 | 1.47x slower | 1 request/operation |
| @bjornharrtell/json-api | 245 | 1.1x slower | 1 request/operation |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 115 | 1x | 1 request/operation |
| **kitsu** | **122** | **1.06x faster** | **1 request/operation** |
| fetchja | 107 | 1.08x slower | 1 request/operation |
| devour | 4.2 | 27.39x slower | 1 request/operation |
| @bjornharrtell/json-api | 101 | 1.14x slower | 1 request/operation |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **17.25** | **1x** | **1 request/operation** |
| kitsu | 17.21 | <1.01x slower | 1 request/operation |
| fetchja | 12.66 | 1.36x slower | 1 request/operation |
| devour | timeout | — | worker exceeds 30-second limit |
| @bjornharrtell/json-api | 12.13 | 1.42x slower | 1 request/operation |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 113 | 1x | 1 request/operation |
| **kitsu** | **116** | **1.03x faster** | **1 request/operation** |
| fetchja | 91.63 | 1.24x slower | 1 request/operation |
| devour | 2.39 | 47.35x slower | 1 request/operation |
| @bjornharrtell/json-api | 96.4 | 1.17x slower | 1 request/operation |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **28,938** | **1x** | **1 request/operation** |
| kitsu | 19,697 | 1.47x slower | 1 request/operation |
| fetchja | 28,653 | 1.01x slower | 1 request/operation |
| devour | 16,155 | 1.79x slower | 1 request/operation |
| @bjornharrtell/json-api | 28,692 | 1.01x slower | 1 request/operation |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **30,232** | **1x** | **1 request/operation** |
| kitsu | 18,570 | 1.63x slower | 1 request/operation |
| fetchja | 26,667 | 1.13x slower | 1 request/operation |
| devour | 15,405 | 1.96x slower | 1 request/operation |
| @bjornharrtell/json-api | 29,139 | 1.04x slower | 1 request/operation |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **170,201** | **1x** | **1 request/operation** |
| kitsu | 20,193 | 8.43x slower | 1 request/operation |
| fetchja | 138,088 | 1.23x slower | 1 request/operation |
| devour | 20,559 | 8.28x slower | 1 request/operation |
| @bjornharrtell/json-api | 20,974 | 8.11x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **163,701** | **1x** | **1 request/operation** |
| kitsu | 22,637 | 7.23x slower | 1 request/operation |
| fetchja | 125,426 | 1.31x slower | 1 request/operation |
| devour | 19,020 | 8.61x slower | 1 request/operation |
| @bjornharrtell/json-api | 19,880 | 8.23x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **106,989** | **1x** | **1 request/operation** |
| kitsu | 19,310 | 5.54x slower | 1 request/operation |
| fetchja | 95,341 | 1.12x slower | 1 request/operation |
| devour | 16,860 | 6.35x slower | 1 request/operation |
| @bjornharrtell/json-api | 14,158 | 7.56x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **143,706** | **1x** | **1 request/operation** |
| kitsu | 21,289 | 6.75x slower | 1 request/operation |
| fetchja | 117,151 | 1.23x slower | 1 request/operation |
| devour | 17,975 | 7.99x slower | 1 request/operation |
| @bjornharrtell/json-api | 15,481 | 9.28x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **25,905** | **1x** | **1 request/operation** |
| kitsu | 11,854 | 2.19x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **12,921** | **1x** | **1 request/operation** |
| kitsu | 7,971 | 1.62x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **249,394** | **1x** | **1 request/operation** |
| kitsu | 25,663 | 9.72x slower | 1 request/operation |
| fetchja | 171,827 | 1.45x slower | 1 request/operation |
| devour | 22,886 | 10.9x slower | 1 request/operation |
| @bjornharrtell/json-api | 23,515 | 10.61x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **141,320** | **1x** | **1 request/operation** |
| kitsu | 20,952 | 6.75x slower | 1 request/operation |
| fetchja | 124,131 | 1.14x slower | 1 request/operation |
| devour | 18,598 | 7.6x slower | 1 request/operation |
| @bjornharrtell/json-api | 19,515 | 7.24x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **226** | **1x** | **1 request/operation** |
| kitsu | 201 | 1.13x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **218** | **1x** | **1 request/operation** |
| kitsu | 198 | 1.1x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 78.4 | 1x | 1 request/operation |
| **kitsu** | **80.46** | **1.03x faster** | **1 request/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **679** | **1x** | **1 request/operation** |
| kitsu | 629 | 1.08x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **147,458** | **1x** | **1 request/operation** |
| kitsu | 20,934 | 7.04x slower | 1 request/operation |
| fetchja | 113,617 | 1.3x slower | 1 request/operation |
| devour | 18,116 | 8.14x slower | 1 request/operation |
| @bjornharrtell/json-api | 15,101 | 9.76x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **144,476** | **1x** | **1 request/operation** |
| kitsu | 21,560 | 6.7x slower | 1 request/operation |
| fetchja | 112,153 | 1.29x slower | 1 request/operation |
| devour | 17,654 | 8.18x slower | 1 request/operation |
| @bjornharrtell/json-api | 14,515 | 9.95x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **37,169** | **1x** | **2 requests/operation** |
| kitsu | 11,395 | 3.26x slower | 2 requests/operation |
| fetchja | 32,186 | 1.15x slower | 2 requests/operation |
| devour | 10,366 | 3.59x slower | 2 requests/operation |
| @bjornharrtell/json-api | 14,063 | 2.64x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **33,591** | **1x** | **2 requests/operation** |
| kitsu | 11,382 | 2.95x slower | 2 requests/operation |
| fetchja | 30,763 | 1.09x slower | 2 requests/operation |
| devour | 9,982 | 3.37x slower | 2 requests/operation |
| @bjornharrtell/json-api | 13,333 | 2.52x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **17,996** | **1x** | **2 requests/operation** |
| kitsu | 9,159 | 1.96x slower | 2 requests/operation |
| fetchja | 16,986 | 1.06x slower | 2 requests/operation |
| devour | 7,782 | 2.31x slower | 2 requests/operation |
| @bjornharrtell/json-api | 9,266 | 1.94x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **25,124** | **1x** | **2 requests/operation** |
| kitsu | 10,129 | 2.48x slower | 2 requests/operation |
| fetchja | 22,643 | 1.11x slower | 2 requests/operation |
| devour | 8,594 | 2.92x slower | 2 requests/operation |
| @bjornharrtell/json-api | 10,638 | 2.36x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **6,769** | **1x** | **2 requests/operation** |
| kitsu | 5,405 | 1.25x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **4,877** | **1x** | **2 requests/operation** |
| kitsu | 4,168 | 1.17x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **45,159** | **1x** | **2 requests/operation** |
| kitsu | 12,762 | 3.54x slower | 2 requests/operation |
| fetchja | 37,478 | 1.2x slower | 2 requests/operation |
| devour | 11,485 | 3.93x slower | 2 requests/operation |
| @bjornharrtell/json-api | 15,485 | 2.92x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **28,822** | **1x** | **2 requests/operation** |
| kitsu | 10,875 | 2.65x slower | 2 requests/operation |
| fetchja | 28,273 | 1.02x slower | 2 requests/operation |
| devour | 9,410 | 3.06x slower | 2 requests/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **123** | **1x** | **2 requests/operation** |
| kitsu | 120 | 1.02x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **72.86** | **1x** | **2 requests/operation** |
| kitsu | 66.09 | 1.1x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 12.55 | 1x | 2 requests/operation |
| **kitsu** | **12.93** | **1.03x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 92.17 | 1x | 2 requests/operation |
| **kitsu** | **95.43** | **1.04x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **23,048** | **1x** | **2 requests/operation** |
| kitsu | 10,072 | 2.29x slower | 2 requests/operation |
| fetchja | 20,167 | 1.14x slower | 2 requests/operation |
| devour | 8,225 | 2.8x slower | 2 requests/operation |
| @bjornharrtell/json-api | 10,072 | 2.29x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **20,193** | **1x** | **2 requests/operation** |
| kitsu | 9,622 | 2.1x slower | 2 requests/operation |
| fetchja | 18,195 | 1.11x slower | 2 requests/operation |
| devour | 7,914 | 2.55x slower | 2 requests/operation |
| @bjornharrtell/json-api | 9,679 | 2.09x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

</details>


- Codec APIs: kitsu-core, devour, yayson, jsona, ts-japi (encode only).
- Client APIs: kitsu-native, kitsu, fetchja, devour, @bjornharrtell/json-api. Public single-resource clients report collection writes as unsupported.

Full fixtures use 1,000 primary resources, 3 shared or 3,000 distinct includes, a complex graph with 21,016 includes and one wide relationship with 4,000 identifiers.
<!-- benchmark:end -->

<!-- compliance:start -->
## JSON:API compatibility

Executable capability checks against [JSON:API 1.0](https://jsonapi.org/format/1.0/) and [JSON:API 1.1](https://jsonapi.org/format/1.1/).

✅ = supported and correct on both Node and Bun. ❌ = unsupported, incorrect, error, or missing result on either runtime. These checks cover the listed public API capabilities, not blanket specification certification. Optional capabilities can also show ❌.

Clients use mocked HTTP and their real request/response pipelines. Codecs use their public conversion APIs. Server behavior, application policy, arbitrary extension semantics, and extension/profile request negotiation are outside these checks. Local identifier and metadata checks use the native representations exposed by each adapter.

Reproduce: `bun run build && bun run benchmark:compliance --readme`. Full results and failure reasons: `.cache/compliance/results-node.json`, `results-bun.json`, and `report.md`.

node v26\.5\.0; checked 2026-10-16T18:44:51\.810Z. Built package fingerprint: `db4230bcf5a27f7fd8b9b04f236ae2fcbf985baf56640bbd3d3046360d007e12`. Library versions: kitsu-core 12\.0\.0, kitsu 12\.0\.0, kitsu-native 12\.0\.0, fetchja 3\.2\.0, devour 3\.2\.0, @bjornharrtell/json-api 7\.0\.0, yayson 4\.4\.0, jsona 1\.14\.0, ts-japi 1\.12\.6.

bun 1\.4\.3; checked 2026-10-16T18:44:55\.714Z. Built package fingerprint: `db4230bcf5a27f7fd8b9b04f236ae2fcbf985baf56640bbd3d3046360d007e12`. Library versions: kitsu-core 12\.0\.0, kitsu 12\.0\.0, kitsu-native 12\.0\.0, fetchja 3\.2\.0, devour 3\.2\.0, @bjornharrtell/json-api 7\.0\.0, yayson 4\.4\.0, jsona 1\.14\.0, ts-japi 1\.12\.6.

### JSON:API 1.0

#### Clients

| Tested behavior | kitsu-native | kitsu | fetchja | devour | @bjornharrtell/json-api |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Read single resource](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read resource collection](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read empty collection](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read null primary data](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ❌ | ✅ | ❌ |
| [Preserve JSON attribute values](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read included relationships](https://jsonapi.org/format/1.0/#document-compound-documents) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read unresolved relationship identifiers](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read null to-one relationship](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read empty to-many relationship](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read document metadata](https://jsonapi.org/format/1.0/#document-meta) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read resource metadata](https://jsonapi.org/format/1.0/#document-meta) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read pagination links](https://jsonapi.org/format/1.0/#fetching-pagination) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Preserve error objects](https://jsonapi.org/format/1.0/#errors) | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Write resource attributes](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write relationship identifiers](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write null to-one relationship](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write empty to-many relationship](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Send JSON:API Accept header](https://jsonapi.org/format/1.0/#content-negotiation-clients) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Send JSON:API Content-Type header](https://jsonapi.org/format/1.0/#content-negotiation-clients) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Handle HTTP 204 update](https://jsonapi.org/format/1.0/#crud-updating-responses-204) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Reject HTTP error status](https://jsonapi.org/format/1.0/#errors) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Ignore response media parameters](https://jsonapi.org/format/1.0/#content-negotiation-clients) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Ignore unrecognized document members](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Codecs

| Tested behavior | kitsu-core | devour | yayson | jsona | ts-japi |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Read single resource](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read resource collection](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read empty collection](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read null primary data](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Preserve JSON attribute values](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read included relationships](https://jsonapi.org/format/1.0/#document-compound-documents) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read unresolved relationship identifiers](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read null to-one relationship](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read empty to-many relationship](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read document metadata](https://jsonapi.org/format/1.0/#document-meta) | ✅ | ❌ | ✅ | ❌ | ❌ |
| [Read resource metadata](https://jsonapi.org/format/1.0/#document-meta) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read pagination links](https://jsonapi.org/format/1.0/#fetching-pagination) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Preserve error objects](https://jsonapi.org/format/1.0/#errors) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Write resource attributes](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write relationship identifiers](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write null to-one relationship](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write empty to-many relationship](https://jsonapi.org/format/1.0/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Ignore unrecognized document members](https://jsonapi.org/format/1.0/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |

### JSON:API 1.1

#### Clients

| Tested behavior | kitsu-native | kitsu | fetchja | devour | @bjornharrtell/json-api |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Read single resource](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read resource collection](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read empty collection](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read null primary data](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ❌ | ✅ | ❌ |
| [Preserve JSON attribute values](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read included relationships](https://jsonapi.org/format/1.1/#document-compound-documents) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read unresolved relationship identifiers](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read null to-one relationship](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read empty to-many relationship](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read document metadata](https://jsonapi.org/format/1.1/#document-meta) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read resource metadata](https://jsonapi.org/format/1.1/#document-meta) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read pagination links](https://jsonapi.org/format/1.1/#fetching-pagination) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Preserve error objects](https://jsonapi.org/format/1.1/#errors) | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Write resource attributes](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write relationship identifiers](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write null to-one relationship](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write empty to-many relationship](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Send JSON:API Accept header](https://jsonapi.org/format/1.1/#content-negotiation-clients) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Send JSON:API Content-Type header](https://jsonapi.org/format/1.1/#content-negotiation-clients) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Handle HTTP 204 update](https://jsonapi.org/format/1.1/#crud-updating-responses-204) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Reject HTTP error status](https://jsonapi.org/format/1.1/#errors) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Ignore response media parameters](https://jsonapi.org/format/1.1/#content-negotiation-clients) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read local identifier linkage](https://jsonapi.org/format/1.1/#document-resource-identifier-objects) | ✅ | ✅ | ❌ | ❌ | ❌ |
| [Write local identifier](https://jsonapi.org/format/1.1/#document-resource-identifier-objects) | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Read extension/profile metadata](https://jsonapi.org/format/1.1/#document-jsonapi-object) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read rich link objects](https://jsonapi.org/format/1.1/#document-links) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read error source.header](https://jsonapi.org/format/1.1/#error-objects) | ✅ | ✅ | ✅ | ❌ | ✅ |
| [Ignore unrecognized document members](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Codecs

| Tested behavior | kitsu-core | devour | yayson | jsona | ts-japi |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Read single resource](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read resource collection](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read empty collection](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read null primary data](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Preserve JSON attribute values](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read included relationships](https://jsonapi.org/format/1.1/#document-compound-documents) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read unresolved relationship identifiers](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read null to-one relationship](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read empty to-many relationship](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read document metadata](https://jsonapi.org/format/1.1/#document-meta) | ✅ | ❌ | ✅ | ❌ | ❌ |
| [Read resource metadata](https://jsonapi.org/format/1.1/#document-meta) | ✅ | ✅ | ✅ | ✅ | ❌ |
| [Read pagination links](https://jsonapi.org/format/1.1/#fetching-pagination) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Preserve error objects](https://jsonapi.org/format/1.1/#errors) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Write resource attributes](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write relationship identifiers](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write null to-one relationship](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Write empty to-many relationship](https://jsonapi.org/format/1.1/#crud-updating-resource-attributes) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Read local identifier linkage](https://jsonapi.org/format/1.1/#document-resource-identifier-objects) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Write local identifier](https://jsonapi.org/format/1.1/#document-resource-identifier-objects) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Read extension/profile metadata](https://jsonapi.org/format/1.1/#document-jsonapi-object) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Read rich link objects](https://jsonapi.org/format/1.1/#document-links) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Read error source.header](https://jsonapi.org/format/1.1/#error-objects) | ✅ | ❌ | ❌ | ❌ | ❌ |
| [Ignore unrecognized document members](https://jsonapi.org/format/1.1/#document-structure) | ✅ | ✅ | ✅ | ✅ | ❌ |

<details><summary>Unsupported or incorrect behavior</summary>

- fetchja / client / 1.0 / Read null primary data (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - null
- fetchja / client / 1.1 / Read null primary data (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - null
- fetchja / client / 1.1 / Read local identifier linkage (node, bun): incorrect; Expected values to be strictly equal:  undefined \!== 'Ada'
- devour / client / 1.0 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- devour / client / 1.1 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- devour / client / 1.1 / Read local identifier linkage (node, bun): incorrect; Expected values to be strictly equal:  undefined \!== 'Ada'
- devour / client / 1.1 / Write local identifier (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'draft'
- devour / client / 1.1 / Read error source\.header (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'Accept'
- devour / codec / 1.0 / Read null primary data (node): error; Cannot read properties of null \(reading 'type'\)
- devour / codec / 1.0 / Read document metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   total: 1 - \}
- devour / codec / 1.0 / Read pagination links (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   next: null, -   self: '/articles/1' - \}
- devour / codec / 1.0 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- devour / codec / 1.1 / Read null primary data (node): error; Cannot read properties of null \(reading 'type'\)
- devour / codec / 1.1 / Read document metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   total: 1 - \}
- devour / codec / 1.1 / Read pagination links (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   next: null, -   self: '/articles/1' - \}
- devour / codec / 1.1 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- devour / codec / 1.1 / Read local identifier linkage (node, bun): incorrect; Expected values to be strictly equal:  undefined \!== 'Ada'
- devour / codec / 1.1 / Write local identifier (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'draft'
- devour / codec / 1.1 / Read extension/profile metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   ext: \[ -     'https://example\.org/version' -   \], -   profile: \[ -     'https://example\.org/profile' -   \], -   version: '1\.1' - \}
- devour / codec / 1.1 / Read rich link objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   describedby: '/schemas/article', -   href: '/articles/1', -   hreflang: \[ -     'en', -     'ja' -   \], -   rel: 'self', -   title: 'Article', -   type: 'ap
- devour / codec / 1.1 / Read error source\.header (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'Accept'
- @bjornharrtell/json-api / client / 1.0 / Read null primary data (node): error; Cannot read properties of null \(reading 'type'\)
- @bjornharrtell/json-api / client / 1.0 / Read unresolved relationship identifiers (node, bun): incorrect; decoded relationship count differs: author
- @bjornharrtell/json-api / client / 1.0 / Read empty to-many relationship (node, bun): incorrect; decoded relationship cardinality differs: comments
- @bjornharrtell/json-api / client / 1.1 / Read null primary data (node): error; Cannot read properties of null \(reading 'type'\)
- @bjornharrtell/json-api / client / 1.1 / Read unresolved relationship identifiers (node, bun): incorrect; decoded relationship count differs: author
- @bjornharrtell/json-api / client / 1.1 / Read empty to-many relationship (node, bun): incorrect; decoded relationship cardinality differs: comments
- @bjornharrtell/json-api / client / 1.1 / Read local identifier linkage (node, bun): error; Resource identifier must have an id
- yayson / codec / 1.0 / Read null primary data (node, bun): incorrect; Expected values to be strictly equal:  \[\] \!== null
- yayson / codec / 1.0 / Read pagination links (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   next: null, -   self: '/articles/1' - \}
- yayson / codec / 1.0 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- yayson / codec / 1.1 / Read null primary data (node, bun): incorrect; Expected values to be strictly equal:  \[\] \!== null
- yayson / codec / 1.1 / Read pagination links (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   next: null, -   self: '/articles/1' - \}
- yayson / codec / 1.1 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- yayson / codec / 1.1 / Read local identifier linkage (node): error; Cannot read properties of null \(reading 'name'\)
- yayson / codec / 1.1 / Write local identifier (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'draft'
- yayson / codec / 1.1 / Read extension/profile metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   ext: \[ -     'https://example\.org/version' -   \], -   profile: \[ -     'https://example\.org/profile' -   \], -   version: '1\.1' - \}
- yayson / codec / 1.1 / Read rich link objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   describedby: '/schemas/article', -   href: '/articles/1', -   hreflang: \[ -     'en', -     'ja' -   \], -   rel: 'self', -   title: 'Article', -   type: 'ap
- yayson / codec / 1.1 / Read error source\.header (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'Accept'
- jsona / codec / 1.0 / Read null primary data (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - null
- jsona / codec / 1.0 / Read document metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   total: 1 - \}
- jsona / codec / 1.0 / Read pagination links (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   next: null, -   self: '/articles/1' - \}
- jsona / codec / 1.0 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- jsona / codec / 1.1 / Read null primary data (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - null
- jsona / codec / 1.1 / Read document metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   total: 1 - \}
- jsona / codec / 1.1 / Read pagination links (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   next: null, -   self: '/articles/1' - \}
- jsona / codec / 1.1 / Preserve error objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \[ -   \{ -     detail: 'Bad title', -     source: \{ -       pointer: '/data/attributes/title' -     \}, -     status: '400', -     title: 'Invalid input' -   \} - \]
- jsona / codec / 1.1 / Read local identifier linkage (node, bun): incorrect; Expected values to be strictly equal:  undefined \!== 'Ada'
- jsona / codec / 1.1 / Write local identifier (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'draft'
- jsona / codec / 1.1 / Read extension/profile metadata (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   ext: \[ -     'https://example\.org/version' -   \], -   profile: \[ -     'https://example\.org/profile' -   \], -   version: '1\.1' - \}
- jsona / codec / 1.1 / Read rich link objects (node, bun): incorrect; Expected values to be strictly deep-equal: \+ actual - expected  \+ undefined - \{ -   describedby: '/schemas/article', -   href: '/articles/1', -   hreflang: \[ -     'en', -     'ja' -   \], -   rel: 'self', -   title: 'Article', -   type: 'ap
- jsona / codec / 1.1 / Read error source\.header (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'Accept'
- ts-japi / codec / 1.0 / Read single resource (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read resource collection (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read empty collection (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read null primary data (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Preserve JSON attribute values (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read included relationships (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read unresolved relationship identifiers (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read null to-one relationship (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read empty to-many relationship (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read document metadata (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read resource metadata (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Read pagination links (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Preserve error objects (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.0 / Ignore unrecognized document members (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read single resource (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read resource collection (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read empty collection (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read null primary data (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Preserve JSON attribute values (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read included relationships (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read unresolved relationship identifiers (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read null to-one relationship (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read empty to-many relationship (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read document metadata (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read resource metadata (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read pagination links (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Preserve error objects (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read local identifier linkage (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Write local identifier (node, bun): incorrect; Expected values to be strictly equal: \+ actual - expected  \+ undefined - 'draft'
- ts-japi / codec / 1.1 / Read extension/profile metadata (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read rich link objects (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Read error source\.header (node, bun): unsupported; no public decoder
- ts-japi / codec / 1.1 / Ignore unrecognized document members (node, bun): unsupported; no public decoder
- devour / codec / 1.0 / Read null primary data (bun): error; null is not an object \(evaluating 'item\.type'\)
- devour / codec / 1.1 / Read null primary data (bun): error; null is not an object \(evaluating 'item\.type'\)
- @bjornharrtell/json-api / client / 1.0 / Read null primary data (bun): error; null is not an object \(evaluating 'e\.type'\)
- @bjornharrtell/json-api / client / 1.1 / Read null primary data (bun): error; null is not an object \(evaluating 'e\.type'\)
- yayson / codec / 1.1 / Read local identifier linkage (bun): error; null is not an object \(evaluating 'resource\[key\]'\)

</details>
<!-- compliance:end -->

## Contributing

See [CONTRIBUTING]

## Releases

See [Github Releases]

## License

All code released under [MIT]

[kitsu]: https://github.com/wopian/kitsu/tree/master/packages/kitsu
[kitsu-core]: https://github.com/wopian/kitsu/tree/master/packages/kitsu-core
[kitsu-native]: https://github.com/wopian/kitsu/tree/master/packages/kitsu-native
[github releases]: https://github.com/wopian/kitsu/releases
[contributing]: https://github.com/wopian/kitsu/blob/master/CONTRIBUTING.md
[mit]: https://github.com/wopian/kitsu/blob/master/LICENSE.md
