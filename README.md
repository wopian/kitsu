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

[CI run and raw results](https://github.com/wopian/kitsu/actions/runs/51350130892)

### bun 1\.5\.0

Measured commit: `5c10121ffafe28512e018e680cae532210d60406`. Runner: linux x64, Intel\(R\) Xeon\(R\) 6975P-C.

Built package fingerprint: `fd3e517dbf0eca842219e265a7d91def44bedf314bcce5a4ca21076b28768db7`.

Library versions: kitsu-core 12\.0\.0, kitsu 12\.0\.0, kitsu-native 12\.0\.0, fetchja 3\.2\.0, devour 3\.2\.0, @bjornharrtell/json-api 7\.0\.0, yayson 4\.4\.0, jsona 1\.14\.4, ts-japi 1\.12\.8.

<details><summary>Codec operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 2,314,176 | 1x |  |
| **devour** | **3,209,449** | **1.39x faster** |  |
| yayson | 1,529,399 | 1.51x slower |  |
| jsona | 1,357,250 | 1.71x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,787,491 | 1x |  |
| **devour** | **1,885,403** | **1.05x faster** |  |
| yayson | 1,193,616 | 1.5x slower |  |
| jsona | 1,198,889 | 1.49x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **636,014** | **1x** |  |
| devour | 518,670 | 1.23x slower |  |
| yayson | 377,221 | 1.69x slower |  |
| jsona | 244,372 | 2.6x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **815,244** | **1x** |  |
| devour | 639,148 | 1.28x slower |  |
| yayson | 461,720 | 1.77x slower |  |
| jsona | 289,739 | 2.81x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 106,219 | 1x |  |
| devour | 156,227 | 1.47x faster |  |
| yayson | 163,236 | 1.54x faster |  |
| **jsona** | **240,447** | **2.26x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 79,769 | 1x |  |
| devour | 174,697 | 2.19x faster |  |
| **yayson** | **210,901** | **2.64x faster** |  |
| jsona | 111,317 | 1.4x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **4,196,289** | **1x** |  |
| devour | 3,685,954 | 1.14x slower |  |
| yayson | 1,571,366 | 2.67x slower |  |
| jsona | 1,469,519 | 2.86x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,777,075** | **1x** |  |
| devour | 1,481,483 | 1.2x slower |  |
| yayson | 1,212,521 | 1.47x slower |  |
| jsona | 1,032,675 | 1.72x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,230** | **1x** |  |
| devour | 772 | 1.59x slower |  |
| yayson | 938 | 1.31x slower |  |
| jsona | 345 | 3.56x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **639** | **1x** |  |
| devour | 12.29 | 52.03x slower |  |
| yayson | 54.34 | 11.77x slower |  |
| jsona | 127 | 5.05x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **88.48** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.76 | 117x slower |  |
| jsona | 18.01 | 4.91x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **678** | **1x** |  |
| devour | 7.47 | 90.77x slower |  |
| yayson | 31.39 | 21.59x slower |  |
| jsona | 113 | 5.99x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **725,336** | **1x** |  |
| devour | 511,614 | 1.42x slower |  |
| yayson | 422,209 | 1.72x slower |  |
| jsona | 244,417 | 2.97x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **616,091** | **1x** |  |
| devour | 406,370 | 1.52x slower |  |
| yayson | 342,151 | 1.8x slower |  |
| jsona | 186,170 | 3.31x slower |  |
| ts-japi | unsupported | — | no public decoder |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 3,579,596 | 1x |  |
| **devour** | **6,320,234** | **1.77x faster** |  |
| yayson | 4,251,720 | 1.19x faster |  |
| jsona | 3,496,749 | 1.02x slower |  |
| ts-japi | 1,454,083 | 2.46x slower |  |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **3,639,635** | **1x** |  |
| devour | 3,598,534 | 1.01x slower |  |
| yayson | 3,637,296 | <1.01x slower |  |
| jsona | 3,416,344 | 1.07x slower |  |
| ts-japi | 1,474,989 | 2.47x slower |  |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **2,102,970** | **1x** |  |
| devour | 2,083,237 | 1.01x slower |  |
| yayson | 1,969,908 | 1.07x slower |  |
| jsona | 1,741,402 | 1.21x slower |  |
| ts-japi | 698,556 | 3.01x slower |  |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **4,213,886** | **1x** |  |
| devour | 2,726,254 | 1.55x slower |  |
| yayson | 2,079,873 | 2.03x slower |  |
| jsona | 1,923,557 | 2.19x slower |  |
| ts-japi | 705,440 | 5.97x slower |  |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 203,763 | 1x |  |
| devour | 227,527 | 1.12x faster |  |
| yayson | 365,208 | 1.79x faster |  |
| **jsona** | **715,525** | **3.51x faster** |  |
| ts-japi | 492,181 | 2.42x faster |  |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 101,142 | 1x |  |
| devour | 388,371 | 3.84x faster |  |
| **yayson** | **526,373** | **5.2x faster** |  |
| jsona | 496,133 | 4.91x faster |  |
| ts-japi | 298,337 | 2.95x faster |  |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **10,022,969** | **1x** |  |
| devour | 9,309,639 | 1.08x slower |  |
| yayson | 4,683,365 | 2.14x slower |  |
| jsona | 4,690,387 | 2.14x slower |  |
| ts-japi | 1,536,718 | 6.52x slower |  |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 2,506,056 | 1x |  |
| devour | 2,439,620 | 1.03x slower |  |
| yayson | 2,035,109 | 1.23x slower |  |
| **jsona** | **2,560,720** | **1.02x faster** |  |
| ts-japi | 772,687 | 3.24x slower |  |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,547 | 1x |  |
| **devour** | **2,293** | **1.48x faster** |  |
| yayson | 1,336 | 1.16x slower |  |
| jsona | 1,516 | 1.02x slower |  |
| ts-japi | 785 | 1.97x slower |  |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,765 | 1x |  |
| **devour** | **2,235** | **1.27x faster** |  |
| yayson | 1,381 | 1.28x slower |  |
| jsona | 1,561 | 1.13x slower |  |
| ts-japi | 786 | 2.25x slower |  |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 951 | 1x |  |
| **devour** | **1,661** | **1.75x faster** |  |
| yayson | 1,165 | 1.22x faster |  |
| jsona | 691 | 1.38x slower |  |
| ts-japi | 603 | 1.58x slower |  |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 10,790 | 1x |  |
| devour | 20,516 | 1.9x faster |  |
| **yayson** | **24,661** | **2.29x faster** |  |
| jsona | 5,326 | 2.03x slower |  |
| ts-japi | 7,488 | 1.44x slower |  |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **4,371,525** | **1x** |  |
| devour | 2,619,076 | 1.67x slower |  |
| yayson | 2,046,805 | 2.14x slower |  |
| jsona | 1,950,144 | 2.24x slower |  |
| ts-japi | 738,397 | 5.92x slower |  |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **4,570,632** | **1x** |  |
| devour | 2,563,720 | 1.78x slower |  |
| yayson | 2,065,583 | 2.21x slower |  |
| jsona | 1,819,959 | 2.51x slower |  |
| ts-japi | 725,875 | 6.3x slower |  |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,104,481 | 1x |  |
| **devour** | **1,701,628** | **1.54x faster** |  |
| yayson | 886,083 | 1.25x slower |  |
| jsona | 804,780 | 1.37x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 918,422 | 1x |  |
| **devour** | **1,009,578** | **1.1x faster** |  |
| yayson | 689,752 | 1.33x slower |  |
| jsona | 719,639 | 1.28x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 335,418 | 1x |  |
| **devour** | **345,646** | **1.03x faster** |  |
| yayson | 258,925 | 1.3x slower |  |
| jsona | 190,211 | 1.76x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **508,613** | **1x** |  |
| devour | 417,057 | 1.22x slower |  |
| yayson | 307,279 | 1.66x slower |  |
| jsona | 211,267 | 2.41x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 59,544 | 1x |  |
| devour | 76,546 | 1.29x faster |  |
| yayson | 91,533 | 1.54x faster |  |
| **jsona** | **133,997** | **2.25x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 41,437 | 1x |  |
| devour | 103,921 | 2.51x faster |  |
| **yayson** | **115,045** | **2.78x faster** |  |
| jsona | 75,587 | 1.82x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **2,034,273** | **1x** |  |
| devour | 1,987,260 | 1.02x slower |  |
| yayson | 943,559 | 2.16x slower |  |
| jsona | 874,570 | 2.33x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **706,650** | **1x** |  |
| devour | 674,704 | 1.05x slower |  |
| yayson | 535,827 | 1.32x slower |  |
| jsona | 535,746 | 1.32x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **480** | **1x** |  |
| devour | 454 | 1.06x slower |  |
| yayson | 402 | 1.2x slower |  |
| jsona | 241 | 1.99x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **364** | **1x** |  |
| devour | 12.23 | 29.74x slower |  |
| yayson | 50.18 | 7.25x slower |  |
| jsona | 107 | 3.4x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **66.79** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.74 | 89.96x slower |  |
| jsona | 16.57 | 4.03x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **570** | **1x** |  |
| devour | 7.83 | 72.81x slower |  |
| yayson | 31.25 | 18.25x slower |  |
| jsona | 109 | 5.25x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **459,772** | **1x** |  |
| devour | 352,008 | 1.31x slower |  |
| yayson | 286,609 | 1.6x slower |  |
| jsona | 185,374 | 2.48x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **404,884** | **1x** |  |
| devour | 304,317 | 1.33x slower |  |
| yayson | 244,134 | 1.66x slower |  |
| jsona | 149,823 | 2.7x slower |  |
| ts-japi | unsupported | — | no public decoder |

</details>

<details><summary>Mocked client operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 433,615 | 1x | 1 request/operation |
| kitsu | 72,848 | 5.95x slower | 1 request/operation |
| **fetchja** | **438,907** | **1.01x faster** | **1 request/operation** |
| devour | 62,237 | 6.97x slower | 1 request/operation |
| @bjornharrtell/json-api | 424,780 | 1.02x slower | 1 request/operation |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 375,658 | 1x | 1 request/operation |
| kitsu | 70,898 | 5.3x slower | 1 request/operation |
| **fetchja** | **391,867** | **1.04x faster** | **1 request/operation** |
| devour | 66,252 | 5.67x slower | 1 request/operation |
| @bjornharrtell/json-api | 386,069 | 1.03x faster | 1 request/operation |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **220,154** | **1x** | **1 request/operation** |
| kitsu | 60,255 | 3.65x slower | 1 request/operation |
| fetchja | 201,718 | 1.09x slower | 1 request/operation |
| devour | 52,931 | 4.16x slower | 1 request/operation |
| @bjornharrtell/json-api | 210,884 | 1.04x slower | 1 request/operation |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **255,164** | **1x** | **1 request/operation** |
| kitsu | 63,296 | 4.03x slower | 1 request/operation |
| fetchja | 230,214 | 1.11x slower | 1 request/operation |
| devour | 58,825 | 4.34x slower | 1 request/operation |
| @bjornharrtell/json-api | 232,449 | 1.1x slower | 1 request/operation |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 38,582 | 1x | 1 request/operation |
| kitsu | 26,479 | 1.46x slower | 1 request/operation |
| fetchja | 51,205 | 1.33x faster | 1 request/operation |
| devour | 27,427 | 1.41x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **54,670** | **1.42x faster** | **1 request/operation** |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 37,132 | 1x | 1 request/operation |
| kitsu | 24,533 | 1.51x slower | 1 request/operation |
| fetchja | 54,448 | 1.47x faster | 1 request/operation |
| devour | 28,975 | 1.28x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **57,699** | **1.55x faster** | **1 request/operation** |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **530,533** | **1x** | **1 request/operation** |
| kitsu | 74,310 | 7.14x slower | 1 request/operation |
| fetchja | 465,057 | 1.14x slower | 1 request/operation |
| devour | 69,488 | 7.63x slower | 1 request/operation |
| @bjornharrtell/json-api | 456,738 | 1.16x slower | 1 request/operation |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 382,310 | 1x | 1 request/operation |
| kitsu | 71,062 | 5.38x slower | 1 request/operation |
| **fetchja** | **384,312** | **1.01x faster** | **1 request/operation** |
| devour | 61,395 | 6.23x slower | 1 request/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **755** | **1x** | **1 request/operation** |
| kitsu | 745 | 1.01x slower | 1 request/operation |
| fetchja | 695 | 1.09x slower | 1 request/operation |
| devour | 513 | 1.47x slower | 1 request/operation |
| @bjornharrtell/json-api | 679 | 1.11x slower | 1 request/operation |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **317** | **1x** | **1 request/operation** |
| kitsu | 315 | 1.01x slower | 1 request/operation |
| fetchja | 258 | 1.23x slower | 1 request/operation |
| devour | 15.31 | 20.74x slower | 1 request/operation |
| @bjornharrtell/json-api | 263 | 1.21x slower | 1 request/operation |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **47.59** | **1x** | **1 request/operation** |
| kitsu | 47.09 | 1.01x slower | 1 request/operation |
| fetchja | 37.86 | 1.26x slower | 1 request/operation |
| devour | timeout | — | worker exceeds 30-second limit |
| @bjornharrtell/json-api | 37.17 | 1.28x slower | 1 request/operation |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **322** | **1x** | **1 request/operation** |
| kitsu | 321 | <1.01x slower | 1 request/operation |
| fetchja | 237 | 1.36x slower | 1 request/operation |
| devour | 8.86 | 36.37x slower | 1 request/operation |
| @bjornharrtell/json-api | 244 | 1.32x slower | 1 request/operation |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **230,704** | **1x** | **1 request/operation** |
| kitsu | 61,204 | 3.77x slower | 1 request/operation |
| fetchja | 208,107 | 1.11x slower | 1 request/operation |
| devour | 57,093 | 4.04x slower | 1 request/operation |
| @bjornharrtell/json-api | 207,534 | 1.11x slower | 1 request/operation |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **202,367** | **1x** | **1 request/operation** |
| kitsu | 66,160 | 3.06x slower | 1 request/operation |
| fetchja | 181,916 | 1.11x slower | 1 request/operation |
| devour | 54,426 | 3.72x slower | 1 request/operation |
| @bjornharrtell/json-api | 184,293 | 1.1x slower | 1 request/operation |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **542,726** | **1x** | **1 request/operation** |
| kitsu | 64,056 | 8.47x slower | 1 request/operation |
| fetchja | 480,117 | 1.13x slower | 1 request/operation |
| devour | 59,382 | 9.14x slower | 1 request/operation |
| @bjornharrtell/json-api | 209,049 | 2.6x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **557,878** | **1x** | **1 request/operation** |
| kitsu | 64,395 | 8.66x slower | 1 request/operation |
| fetchja | 493,565 | 1.13x slower | 1 request/operation |
| devour | 58,941 | 9.47x slower | 1 request/operation |
| @bjornharrtell/json-api | 199,945 | 2.79x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **387,232** | **1x** | **1 request/operation** |
| kitsu | 57,783 | 6.7x slower | 1 request/operation |
| fetchja | 340,016 | 1.14x slower | 1 request/operation |
| devour | 51,548 | 7.51x slower | 1 request/operation |
| @bjornharrtell/json-api | 138,555 | 2.79x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **512,939** | **1x** | **1 request/operation** |
| kitsu | 63,198 | 8.12x slower | 1 request/operation |
| fetchja | 409,481 | 1.25x slower | 1 request/operation |
| devour | 54,894 | 9.34x slower | 1 request/operation |
| @bjornharrtell/json-api | 153,986 | 3.33x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **61,982** | **1x** | **1 request/operation** |
| kitsu | 32,236 | 1.92x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **31,915** | **1x** | **1 request/operation** |
| kitsu | 20,616 | 1.55x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **791,408** | **1x** | **1 request/operation** |
| kitsu | 71,835 | 11.02x slower | 1 request/operation |
| fetchja | 515,143 | 1.54x slower | 1 request/operation |
| devour | 59,498 | 13.3x slower | 1 request/operation |
| @bjornharrtell/json-api | 227,204 | 3.48x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **453,867** | **1x** | **1 request/operation** |
| kitsu | 61,100 | 7.43x slower | 1 request/operation |
| fetchja | 412,875 | 1.1x slower | 1 request/operation |
| devour | 54,168 | 8.38x slower | 1 request/operation |
| @bjornharrtell/json-api | 185,076 | 2.45x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **777** | **1x** | **1 request/operation** |
| kitsu | 764 | 1.02x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **637** | **1x** | **1 request/operation** |
| kitsu | 605 | 1.05x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **223** | **1x** | **1 request/operation** |
| kitsu | 205 | 1.09x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **1,448** | **1x** | **1 request/operation** |
| kitsu | 1,308 | 1.11x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **508,993** | **1x** | **1 request/operation** |
| kitsu | 61,895 | 8.22x slower | 1 request/operation |
| fetchja | 417,223 | 1.22x slower | 1 request/operation |
| devour | 53,613 | 9.49x slower | 1 request/operation |
| @bjornharrtell/json-api | 147,790 | 3.44x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **505,943** | **1x** | **1 request/operation** |
| kitsu | 63,382 | 7.98x slower | 1 request/operation |
| fetchja | 406,093 | 1.25x slower | 1 request/operation |
| devour | 54,692 | 9.25x slower | 1 request/operation |
| @bjornharrtell/json-api | 138,537 | 3.65x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **227,900** | **1x** | **2 requests/operation** |
| kitsu | 34,002 | 6.7x slower | 2 requests/operation |
| fetchja | 210,553 | 1.08x slower | 2 requests/operation |
| devour | 30,323 | 7.52x slower | 2 requests/operation |
| @bjornharrtell/json-api | 133,253 | 1.71x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **200,376** | **1x** | **2 requests/operation** |
| kitsu | 34,926 | 5.74x slower | 2 requests/operation |
| fetchja | 195,857 | 1.02x slower | 2 requests/operation |
| devour | 30,175 | 6.64x slower | 2 requests/operation |
| @bjornharrtell/json-api | 123,245 | 1.63x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **121,491** | **1x** | **2 requests/operation** |
| kitsu | 27,811 | 4.37x slower | 2 requests/operation |
| fetchja | 116,240 | 1.05x slower | 2 requests/operation |
| devour | 26,265 | 4.63x slower | 2 requests/operation |
| @bjornharrtell/json-api | 78,760 | 1.54x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **151,106** | **1x** | **2 requests/operation** |
| kitsu | 29,269 | 5.16x slower | 2 requests/operation |
| fetchja | 132,370 | 1.14x slower | 2 requests/operation |
| devour | 27,303 | 5.53x slower | 2 requests/operation |
| @bjornharrtell/json-api | 88,771 | 1.7x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **21,920** | **1x** | **2 requests/operation** |
| kitsu | 13,393 | 1.64x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **16,638** | **1x** | **2 requests/operation** |
| kitsu | 10,541 | 1.58x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **277,826** | **1x** | **2 requests/operation** |
| kitsu | 34,601 | 8.03x slower | 2 requests/operation |
| fetchja | 210,816 | 1.32x slower | 2 requests/operation |
| devour | 29,624 | 9.38x slower | 2 requests/operation |
| @bjornharrtell/json-api | 143,523 | 1.94x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **184,460** | **1x** | **2 requests/operation** |
| kitsu | 31,015 | 5.95x slower | 2 requests/operation |
| fetchja | 173,601 | 1.06x slower | 2 requests/operation |
| devour | 28,496 | 6.47x slower | 2 requests/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **303** | **1x** | **2 requests/operation** |
| kitsu | 300 | 1.01x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **189** | **1x** | **2 requests/operation** |
| kitsu | 188 | 1.01x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 36.45 | 1x | 2 requests/operation |
| **kitsu** | **37.5** | **1.03x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 247 | 1x | 2 requests/operation |
| **kitsu** | **251** | **1.02x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **140,077** | **1x** | **2 requests/operation** |
| kitsu | 29,901 | 4.68x slower | 2 requests/operation |
| fetchja | 123,780 | 1.13x slower | 2 requests/operation |
| devour | 25,709 | 5.45x slower | 2 requests/operation |
| @bjornharrtell/json-api | 81,344 | 1.72x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **134,836** | **1x** | **2 requests/operation** |
| kitsu | 28,848 | 4.67x slower | 2 requests/operation |
| fetchja | 115,041 | 1.17x slower | 2 requests/operation |
| devour | 24,566 | 5.49x slower | 2 requests/operation |
| @bjornharrtell/json-api | 76,129 | 1.77x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

</details>

### node v26\.15\.0

Measured commit: `5c10121ffafe28512e018e680cae532210d60406`. Runner: linux x64, AMD EPYC 7763 64-Core Processor.

Built package fingerprint: `51a1fa96460f046f74bbc6ee10dbcba37e2c775267fcf28af571c4a8d8b8e0cb`.

Library versions: kitsu-core 12\.0\.0, kitsu 12\.0\.0, kitsu-native 12\.0\.0, fetchja 3\.2\.0, devour 3\.2\.0, @bjornharrtell/json-api 7\.0\.0, yayson 4\.4\.0, jsona 1\.14\.4, ts-japi 1\.12\.8.

<details><summary>Codec operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 912,357 | 1x |  |
| **devour** | **1,194,775** | **1.31x faster** |  |
| yayson | 577,068 | 1.58x slower |  |
| jsona | 392,317 | 2.33x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **719,678** | **1x** |  |
| devour | 627,531 | 1.15x slower |  |
| yayson | 439,500 | 1.64x slower |  |
| jsona | 391,518 | 1.84x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **233,037** | **1x** |  |
| devour | 173,884 | 1.34x slower |  |
| yayson | 128,627 | 1.81x slower |  |
| jsona | 110,530 | 2.11x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **276,226** | **1x** |  |
| devour | 206,687 | 1.34x slower |  |
| yayson | 154,685 | 1.79x slower |  |
| jsona | 142,790 | 1.93x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 66,605 | 1x |  |
| devour | 50,454 | 1.32x slower |  |
| yayson | 77,539 | 1.16x faster |  |
| **jsona** | **113,303** | **1.7x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 42,646 | 1x |  |
| devour | 59,356 | 1.39x faster |  |
| **yayson** | **67,753** | **1.59x faster** |  |
| jsona | 41,766 | 1.02x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,602,228** | **1x** |  |
| devour | 1,427,147 | 1.12x slower |  |
| yayson | 572,672 | 2.8x slower |  |
| jsona | 472,503 | 3.39x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **739,126** | **1x** |  |
| devour | 433,063 | 1.71x slower |  |
| yayson | 428,664 | 1.72x slower |  |
| jsona | 338,740 | 2.18x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **401** | **1x** |  |
| devour | 241 | 1.66x slower |  |
| yayson | 275 | 1.46x slower |  |
| jsona | 130 | 3.09x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **163** | **1x** |  |
| devour | 2.37 | 68.92x slower |  |
| yayson | 11.95 | 13.68x slower |  |
| jsona | 48.94 | 3.34x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **19.98** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.36 | 55.44x slower |  |
| jsona | 6.26 | 3.19x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **162** | **1x** |  |
| devour | 2.02 | 80.39x slower |  |
| yayson | 7.54 | 21.52x slower |  |
| jsona | 42.74 | 3.8x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **256,472** | **1x** |  |
| devour | 168,011 | 1.53x slower |  |
| yayson | 144,579 | 1.77x slower |  |
| jsona | 113,661 | 2.26x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **213,465** | **1x** |  |
| devour | 126,514 | 1.69x slower |  |
| yayson | 120,534 | 1.77x slower |  |
| jsona | 79,185 | 2.7x slower |  |
| ts-japi | unsupported | — | no public decoder |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,168,907 | 1x |  |
| **devour** | **2,096,393** | **1.79x faster** |  |
| yayson | 1,153,242 | 1.01x slower |  |
| jsona | 1,748,328 | 1.5x faster |  |
| ts-japi | 455,916 | 2.56x slower |  |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 1,126,787 | 1x |  |
| devour | 984,425 | 1.14x slower |  |
| yayson | 872,000 | 1.29x slower |  |
| **jsona** | **1,622,951** | **1.44x faster** |  |
| ts-japi | 441,493 | 2.55x slower |  |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 609,030 | 1x |  |
| devour | 623,976 | 1.02x faster |  |
| yayson | 521,260 | 1.17x slower |  |
| **jsona** | **783,730** | **1.29x faster** |  |
| ts-japi | 269,387 | 2.26x slower |  |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,019,358** | **1x** |  |
| devour | 779,574 | 1.31x slower |  |
| yayson | 562,684 | 1.81x slower |  |
| jsona | 833,619 | 1.22x slower |  |
| ts-japi | 313,903 | 3.25x slower |  |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 129,105 | 1x |  |
| devour | 61,703 | 2.09x slower |  |
| yayson | 141,466 | 1.1x faster |  |
| **jsona** | **350,032** | **2.71x faster** |  |
| ts-japi | 161,455 | 1.25x faster |  |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 51,290 | 1x |  |
| devour | 125,661 | 2.45x faster |  |
| yayson | 157,471 | 3.07x faster |  |
| **jsona** | **199,637** | **3.89x faster** |  |
| ts-japi | 95,070 | 1.85x faster |  |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 3,000,893 | 1x |  |
| **devour** | **4,207,330** | **1.4x faster** |  |
| yayson | 1,403,618 | 2.14x slower |  |
| jsona | 2,196,328 | 1.37x slower |  |
| ts-japi | 476,023 | 6.3x slower |  |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 846,554 | 1x |  |
| devour | 655,406 | 1.29x slower |  |
| yayson | 551,207 | 1.54x slower |  |
| **jsona** | **912,789** | **1.08x faster** |  |
| ts-japi | 310,672 | 2.72x slower |  |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 422 | 1x |  |
| **devour** | **712** | **1.69x faster** |  |
| yayson | 453 | 1.07x faster |  |
| jsona | 657 | 1.56x faster |  |
| ts-japi | 238 | 1.77x slower |  |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 429 | 1x |  |
| devour | 585 | 1.36x faster |  |
| yayson | 430 | <1.01x faster |  |
| **jsona** | **763** | **1.78x faster** |  |
| ts-japi | 177 | 2.42x slower |  |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 148 | 1x |  |
| **devour** | **296** | **2x faster** |  |
| yayson | 163 | 1.1x faster |  |
| jsona | 165 | 1.12x faster |  |
| ts-japi | 114 | 1.3x slower |  |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 2,232 | 1x |  |
| devour | 3,843 | 1.72x faster |  |
| yayson | 3,297 | 1.48x faster |  |
| jsona | 2,639 | 1.18x faster |  |
| **ts-japi** | **6,365** | **2.85x faster** |  |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,010,344** | **1x** |  |
| devour | 730,274 | 1.38x slower |  |
| yayson | 560,051 | 1.8x slower |  |
| jsona | 880,831 | 1.15x slower |  |
| ts-japi | 306,170 | 3.3x slower |  |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **1,014,133** | **1x** |  |
| devour | 735,008 | 1.38x slower |  |
| yayson | 566,978 | 1.79x slower |  |
| jsona | 880,361 | 1.15x slower |  |
| ts-japi | 298,913 | 3.39x slower |  |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 471,853 | 1x |  |
| **devour** | **663,097** | **1.41x faster** |  |
| yayson | 327,340 | 1.44x slower |  |
| jsona | 305,744 | 1.54x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-links-only

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **395,884** | **1x** |  |
| devour | 356,542 | 1.11x slower |  |
| yayson | 272,292 | 1.45x slower |  |
| jsona | 286,026 | 1.38x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### small-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **145,426** | **1x** |  |
| devour | 121,735 | 1.19x slower |  |
| yayson | 86,124 | 1.69x slower |  |
| jsona | 89,506 | 1.62x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### nested-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **208,565** | **1x** |  |
| devour | 146,710 | 1.42x slower |  |
| yayson | 113,433 | 1.84x slower |  |
| jsona | 108,139 | 1.93x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### collection

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 39,116 | 1x |  |
| devour | 26,064 | 1.5x slower |  |
| yayson | 48,617 | 1.24x faster |  |
| **jsona** | **72,416** | **1.85x faster** |  |
| ts-japi | unsupported | — | no public decoder |

##### collection-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| kitsu-core | 20,115 | 1x |  |
| devour | 35,793 | 1.78x faster |  |
| **yayson** | **41,317** | **2.05x faster** |  |
| jsona | 30,373 | 1.51x faster |  |
| ts-japi | unsupported | — | no public decoder |

##### patch-single

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **980,010** | **1x** |  |
| devour | 974,075 | 1.01x slower |  |
| yayson | 376,521 | 2.6x slower |  |
| jsona | 368,000 | 2.66x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### empty-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **324,329** | **1x** |  |
| devour | 229,668 | 1.41x slower |  |
| yayson | 204,413 | 1.59x slower |  |
| jsona | 204,778 | 1.58x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### few-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **160** | **1x** |  |
| devour | 150 | 1.07x slower |  |
| yayson | 143 | 1.12x slower |  |
| jsona | 100 | 1.6x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### many-includes

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **112** | **1x** |  |
| devour | 2.3 | 48.93x slower |  |
| yayson | 10.19 | 11.02x slower |  |
| jsona | 41.63 | 2.7x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### complex-relationships

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **18.46** | **1x** |  |
| devour | timeout | — | worker exceeds 30-second limit |
| yayson | 0.35 | 52.13x slower |  |
| jsona | 6.32 | 2.92x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### wide-relationship

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **139** | **1x** |  |
| devour | 2.03 | 68.64x slower |  |
| yayson | 7.27 | 19.19x slower |  |
| jsona | 41.31 | 3.38x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### self-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **175,666** | **1x** |  |
| devour | 123,349 | 1.42x slower |  |
| yayson | 102,695 | 1.71x slower |  |
| jsona | 91,794 | 1.91x slower |  |
| ts-japi | unsupported | — | no public decoder |

##### mutual-cycle

| Library | Operations/s | vs kitsu-core | Detail |
| --- | ---: | ---: | --- |
| **kitsu-core** | **161,381** | **1x** |  |
| devour | 103,919 | 1.55x slower |  |
| yayson | 82,924 | 1.95x slower |  |
| jsona | 64,538 | 2.5x slower |  |
| ts-japi | unsupported | — | no public decoder |

</details>

<details><summary>Mocked client operations/s</summary>

#### decode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 46,556 | 1x | 1 request/operation |
| kitsu | 23,907 | 1.95x slower | 1 request/operation |
| fetchja | 44,203 | 1.05x slower | 1 request/operation |
| devour | 21,005 | 2.22x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **48,971** | **1.05x faster** | **1 request/operation** |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 44,564 | 1x | 1 request/operation |
| kitsu | 22,979 | 1.94x slower | 1 request/operation |
| **fetchja** | **47,286** | **1.06x faster** | **1 request/operation** |
| devour | 19,019 | 2.34x slower | 1 request/operation |
| @bjornharrtell/json-api | 46,154 | 1.04x faster | 1 request/operation |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 28,574 | 1x | 1 request/operation |
| kitsu | 19,394 | 1.47x slower | 1 request/operation |
| fetchja | 26,684 | 1.07x slower | 1 request/operation |
| devour | 15,362 | 1.86x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **30,341** | **1.06x faster** | **1 request/operation** |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **32,428** | **1x** | **1 request/operation** |
| kitsu | 19,810 | 1.64x slower | 1 request/operation |
| fetchja | 28,969 | 1.12x slower | 1 request/operation |
| devour | 16,292 | 1.99x slower | 1 request/operation |
| @bjornharrtell/json-api | 31,484 | 1.03x slower | 1 request/operation |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 10,179 | 1x | 1 request/operation |
| kitsu | 9,765 | 1.04x slower | 1 request/operation |
| fetchja | 10,968 | 1.08x faster | 1 request/operation |
| devour | 8,705 | 1.17x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **12,689** | **1.25x faster** | **1 request/operation** |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 9,364 | 1x | 1 request/operation |
| kitsu | 8,942 | 1.05x slower | 1 request/operation |
| fetchja | 9,826 | 1.05x faster | 1 request/operation |
| devour | 8,822 | 1.06x slower | 1 request/operation |
| **@bjornharrtell/json-api** | **11,291** | **1.21x faster** | **1 request/operation** |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **69,134** | **1x** | **1 request/operation** |
| kitsu | 26,535 | 2.61x slower | 1 request/operation |
| fetchja | 54,325 | 1.27x slower | 1 request/operation |
| devour | 20,848 | 3.32x slower | 1 request/operation |
| @bjornharrtell/json-api | 65,649 | 1.05x slower | 1 request/operation |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **48,975** | **1x** | **1 request/operation** |
| kitsu | 23,502 | 2.08x slower | 1 request/operation |
| fetchja | 41,449 | 1.18x slower | 1 request/operation |
| devour | 18,773 | 2.61x slower | 1 request/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 224 | 1x | 1 request/operation |
| **kitsu** | **240** | **1.07x faster** | **1 request/operation** |
| fetchja | 210 | 1.07x slower | 1 request/operation |
| devour | 164 | 1.37x slower | 1 request/operation |
| @bjornharrtell/json-api | 214 | 1.05x slower | 1 request/operation |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 103 | 1x | 1 request/operation |
| **kitsu** | **106** | **1.03x faster** | **1 request/operation** |
| fetchja | 87.82 | 1.18x slower | 1 request/operation |
| devour | 4.03 | 25.65x slower | 1 request/operation |
| @bjornharrtell/json-api | 82.74 | 1.25x slower | 1 request/operation |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 15.06 | 1x | 1 request/operation |
| **kitsu** | **15.7** | **1.04x faster** | **1 request/operation** |
| fetchja | 11.16 | 1.35x slower | 1 request/operation |
| devour | timeout | — | worker exceeds 30-second limit |
| @bjornharrtell/json-api | 10.78 | 1.4x slower | 1 request/operation |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 104 | 1x | 1 request/operation |
| **kitsu** | **108** | **1.04x faster** | **1 request/operation** |
| fetchja | 87.81 | 1.19x slower | 1 request/operation |
| devour | 2.38 | 43.91x slower | 1 request/operation |
| @bjornharrtell/json-api | 82.76 | 1.26x slower | 1 request/operation |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **30,625** | **1x** | **1 request/operation** |
| kitsu | 19,236 | 1.59x slower | 1 request/operation |
| fetchja | 29,099 | 1.05x slower | 1 request/operation |
| devour | 15,445 | 1.98x slower | 1 request/operation |
| @bjornharrtell/json-api | 29,179 | 1.05x slower | 1 request/operation |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **27,944** | **1x** | **1 request/operation** |
| kitsu | 17,433 | 1.6x slower | 1 request/operation |
| fetchja | 24,910 | 1.12x slower | 1 request/operation |
| devour | 14,841 | 1.88x slower | 1 request/operation |
| @bjornharrtell/json-api | 26,077 | 1.07x slower | 1 request/operation |

#### encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **164,791** | **1x** | **1 request/operation** |
| kitsu | 23,023 | 7.16x slower | 1 request/operation |
| fetchja | 124,284 | 1.33x slower | 1 request/operation |
| devour | 20,359 | 8.09x slower | 1 request/operation |
| @bjornharrtell/json-api | 19,790 | 8.33x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **168,233** | **1x** | **1 request/operation** |
| kitsu | 21,666 | 7.76x slower | 1 request/operation |
| fetchja | 127,531 | 1.32x slower | 1 request/operation |
| devour | 18,967 | 8.87x slower | 1 request/operation |
| @bjornharrtell/json-api | 18,761 | 8.97x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **101,792** | **1x** | **1 request/operation** |
| kitsu | 17,947 | 5.67x slower | 1 request/operation |
| fetchja | 95,029 | 1.07x slower | 1 request/operation |
| devour | 16,496 | 6.17x slower | 1 request/operation |
| @bjornharrtell/json-api | 13,418 | 7.59x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **137,062** | **1x** | **1 request/operation** |
| kitsu | 20,839 | 6.58x slower | 1 request/operation |
| fetchja | 108,809 | 1.26x slower | 1 request/operation |
| devour | 17,308 | 7.92x slower | 1 request/operation |
| @bjornharrtell/json-api | 14,177 | 9.67x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **24,248** | **1x** | **1 request/operation** |
| kitsu | 11,795 | 2.06x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **12,396** | **1x** | **1 request/operation** |
| kitsu | 7,575 | 1.64x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **225,721** | **1x** | **1 request/operation** |
| kitsu | 24,954 | 9.05x slower | 1 request/operation |
| fetchja | 159,061 | 1.42x slower | 1 request/operation |
| devour | 21,630 | 10.44x slower | 1 request/operation |
| @bjornharrtell/json-api | 23,264 | 9.7x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **135,100** | **1x** | **1 request/operation** |
| kitsu | 19,846 | 6.81x slower | 1 request/operation |
| fetchja | 116,568 | 1.16x slower | 1 request/operation |
| devour | 18,056 | 7.48x slower | 1 request/operation |
| @bjornharrtell/json-api | 18,770 | 7.2x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **201** | **1x** | **1 request/operation** |
| kitsu | 193 | 1.04x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **181** | **1x** | **1 request/operation** |
| kitsu | 175 | 1.03x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 63.35 | 1x | 1 request/operation |
| **kitsu** | **78.01** | **1.23x faster** | **1 request/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **635** | **1x** | **1 request/operation** |
| kitsu | 563 | 1.13x slower | 1 request/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **145,254** | **1x** | **1 request/operation** |
| kitsu | 20,709 | 7.01x slower | 1 request/operation |
| fetchja | 113,569 | 1.28x slower | 1 request/operation |
| devour | 18,136 | 8.01x slower | 1 request/operation |
| @bjornharrtell/json-api | 13,798 | 10.53x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **131,583** | **1x** | **1 request/operation** |
| kitsu | 20,457 | 6.43x slower | 1 request/operation |
| fetchja | 106,567 | 1.23x slower | 1 request/operation |
| devour | 17,304 | 7.6x slower | 1 request/operation |
| @bjornharrtell/json-api | 13,706 | 9.6x slower | 2 requests/operation \(automatic GET after HTTP 204 PATCH\) |

#### decode-encode

##### small-no-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **34,574** | **1x** | **2 requests/operation** |
| kitsu | 11,641 | 2.97x slower | 2 requests/operation |
| fetchja | 32,305 | 1.07x slower | 2 requests/operation |
| devour | 10,019 | 3.45x slower | 2 requests/operation |
| @bjornharrtell/json-api | 13,549 | 2.55x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-links-only

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **32,588** | **1x** | **2 requests/operation** |
| kitsu | 11,089 | 2.94x slower | 2 requests/operation |
| fetchja | 26,756 | 1.22x slower | 2 requests/operation |
| devour | 9,020 | 3.61x slower | 2 requests/operation |
| @bjornharrtell/json-api | 12,742 | 2.56x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### small-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **18,702** | **1x** | **2 requests/operation** |
| kitsu | 9,340 | 2x slower | 2 requests/operation |
| fetchja | 16,655 | 1.12x slower | 2 requests/operation |
| devour | 7,778 | 2.4x slower | 2 requests/operation |
| @bjornharrtell/json-api | 9,120 | 2.05x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### nested-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **24,015** | **1x** | **2 requests/operation** |
| kitsu | 9,779 | 2.46x slower | 2 requests/operation |
| fetchja | 21,355 | 1.12x slower | 2 requests/operation |
| devour | 8,213 | 2.92x slower | 2 requests/operation |
| @bjornharrtell/json-api | 10,049 | 2.39x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### collection

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **6,268** | **1x** | **2 requests/operation** |
| kitsu | 4,973 | 1.26x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### collection-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **4,724** | **1x** | **2 requests/operation** |
| kitsu | 4,002 | 1.18x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### patch-single

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **40,681** | **1x** | **2 requests/operation** |
| kitsu | 12,688 | 3.21x slower | 2 requests/operation |
| fetchja | 34,112 | 1.19x slower | 2 requests/operation |
| devour | 10,383 | 3.92x slower | 2 requests/operation |
| @bjornharrtell/json-api | 15,000 | 2.71x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### empty-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **28,318** | **1x** | **2 requests/operation** |
| kitsu | 10,643 | 2.66x slower | 2 requests/operation |
| fetchja | 26,498 | 1.07x slower | 2 requests/operation |
| devour | 8,883 | 3.19x slower | 2 requests/operation |
| @bjornharrtell/json-api | incorrect | — | decoded relationship cardinality differs: comments |

##### few-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **109** | **1x** | **2 requests/operation** |
| kitsu | 106 | 1.04x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### many-includes

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **64.97** | **1x** | **2 requests/operation** |
| kitsu | 59.27 | 1.1x slower | 2 requests/operation |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### complex-relationships

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 11.02 | 1x | 2 requests/operation |
| **kitsu** | **11.25** | **1.02x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### wide-relationship

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| kitsu-native | 83.5 | 1x | 2 requests/operation |
| **kitsu** | **88.47** | **1.06x faster** | **2 requests/operation** |
| fetchja | unsupported | — | public client writes single resources only |
| devour | unsupported | — | public client writes single resources only |
| @bjornharrtell/json-api | unsupported | — | public client writes single resources only |

##### self-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **21,518** | **1x** | **2 requests/operation** |
| kitsu | 9,565 | 2.25x slower | 2 requests/operation |
| fetchja | 18,896 | 1.14x slower | 2 requests/operation |
| devour | 8,072 | 2.67x slower | 2 requests/operation |
| @bjornharrtell/json-api | 9,014 | 2.39x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

##### mutual-cycle

| Library | Operations/s | vs kitsu-native | Detail |
| --- | ---: | ---: | --- |
| **kitsu-native** | **18,548** | **1x** | **2 requests/operation** |
| kitsu | 9,248 | 2.01x slower | 2 requests/operation |
| fetchja | 16,000 | 1.16x slower | 2 requests/operation |
| devour | 7,425 | 2.5x slower | 2 requests/operation |
| @bjornharrtell/json-api | 9,364 | 1.98x slower | 3 requests/operation \(automatic GET after HTTP 204 PATCH\) |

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
