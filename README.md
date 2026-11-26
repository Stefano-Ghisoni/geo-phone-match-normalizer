# GEO & Phone Match Data Normalizer

A **server-side** Google Tag Manager variable that turns raw location and phone data into the format a conversion API expects, for Meta, TikTok, Google Ads, LinkedIn, ChatGPT Ads and Pinterest.

The same customer can reach your server container as `Italia`, `IT`, `IT-25`, `MI` or `333 123 4567`. Each destination wants these written in its own way, and customer-information values are typically hashed before they are sent: after hashing, a formatting difference can no longer be recognised or repaired. This variable does that preparation in one place, **before hashing**, without custom JavaScript and without calling any external service.

## What it does

| Capability | Detail |
|---|---|
| Destination-specific formatting | Casing, spacing, punctuation and diacritics are handled according to the selected platform and location field. |
| Offline ISO 3166-2 decoding | Codes such as `IT-25` or `US-CA` are checked against an embedded snapshot of 237 countries and territories and 3,807 subdivisions, then converted to a name or a short code as the destination requires. |
| Context-aware short region codes | `GE` has no meaning on its own. With country `IT` it resolves to Genova, with `CH` to Genève. |
| Country name recognition | English and Italian country names are converted to ISO 3166-1 alpha-2 codes. |
| Country-aware phone parsing | International numbers are checked against calling codes and general national patterns. National numbers receive a prefix only when you declare the country. |
| Privacy-friendly by design | No permissions, no HTTP requests, no cookies, no storage, no logging. |

## How this differs from a coalesce or fallback variable

A coalesce variable, such as the open-source [Variable Coalesce](https://github.com/Jude-Nwachukwu/sgtm-coalesce-function-variable), answers one question: *which item in this list is the first non-empty one?* It then returns that item as a string, without transforming it.

This template answers a different one: *what is the correct representation of this customer's location or phone number for this destination?* Reading several sources is only the input stage of that job. It has **no general-purpose mode**: it only works on location and phone data.

| | Coalesce variable | This template |
|---|---|---|
| Purpose | Select a value | Validate, decode and format location and phone data |
| What makes a source acceptable | Not empty and not in a user-typed skip list | It can produce a valid output for the chosen field and destination |
| Output | The selected value, unchanged | A destination-specific representation, which may not appear in any source |
| Example input `IT-25`, Meta region | `IT-25` | `lombardia` |
| Example input `US-CA`, Google Ads region | `US-CA` | `california` |
| Example input `333 123 4567`, E.164, country `IT` | `333 123 4567` | `+393331234567` |
| Reference data | None | ISO subdivisions, country names, phone calling codes and patterns |
| Domain configuration | None | Data family, location field, destination, region and phone country context |

For example, with a Pinterest postal code, `SW1A 1AA` is not empty, but the numeric Pinterest profile of this template cannot represent it, so the next source is evaluated. The decision depends on the rules of the selected field and destination, not on emptiness.

If you only need to pick the first non-empty value of any kind, use a coalesce variable. This template is not designed for that.

## How this differs from Stape's Phone Number Formatter

[Phone Number Formatter](https://github.com/stape-io/phone-number-formatter-variable) by Stape is a focused server-side variable: it takes a phone number and an optional country code and returns an E.164 value. If that is all you need, it is a simpler choice. This template solves a broader problem, preparing location and phone data for a specific destination.

| Aspect | Stape Phone Number Formatter | This template |
|---|---|---|
| Scope | Phone numbers | Phone numbers and five location fields |
| Inputs | One number and a country code | A preferred source plus any number of additional sources, and a default country |
| Phone output | E.164 with `+` | Digits only or E.164, according to the destination, or original input |
| National numbers | Removes spaces, hyphens and parentheses, removes the trunk prefix for listed countries, adds the calling code | Completes the number only when the result matches the general pattern of the default country |
| Existing prefix | Recognises `+` or `00` followed by the calling code of the supplied country | Also recognises other international numbers marked with `+` or `00`, and unambiguous unmarked digits starting with the default country's calling code |
| Unusable input | Little validation: text can be returned with a prefix | No value from that source, and the next one is evaluated |
| No country supplied | Adds `+` to the number if missing | Accepts recognisable international numbers; national numbers produce no value |

Both cover the basic case in the same way: `333 123 4567` with country `IT` becomes `+393331234567`. The differences appear with other inputs (see *Edge cases*).

This comparison is based on the [public source code](https://github.com/stape-io/phone-number-formatter-variable/blob/main/template.tpl) of Stape's template as read on 26 November 2026. It may change in later versions.

### Phone handling in this template

| Aspect | What this template does |
|---|---|
| Ambiguous digits | With default country `IT`, `3931234567` is a national mobile number that happens to start with `39`: it becomes `393931234567`. |
| Foreign numbers | An explicit international prefix is kept, whatever the default country. |
| Multiple sources | An invalid number yields to the next source. An explicit international number in any source takes precedence over national ones. |

| Input (default country `IT`) | Digits only | E.164 |
|---|---|---|
| `333 123 4567` | `393331234567` | `+393331234567` |
| `+39 333 123 4567` | `393331234567` | `+393331234567` |
| `0039 333 123 4567` | `393331234567` | `+393331234567` |
| `393331234567` | `393331234567` | `+393331234567` |
| `3931234567` | `393931234567` | `+393931234567` |
| `+1 (415) 555-2671` | `14155552671` | `+14155552671` |

## Five location fields, with source priority

Source priority applies to country, region, city, postal code and street, on every profile that supports the field:

| Field | Meta | TikTok | Google Ads | ChatGPT Ads | Pinterest | LinkedIn | No platform formatting |
|---|---|---|---|---|---|---|---|
| Country | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Region | Yes | Yes | Yes | Yes | Two-letter codes only | No | Yes |
| City | Yes | Yes | Yes | Yes | Yes | No | Yes |
| Postal code | Yes | Yes | Yes | Yes | Numeric only | No | Yes |
| Street | Yes | Yes | Yes | No | No | No | Yes |

What makes a source unusable depends on the field and profile. See *Scope and limitations*: for example, the Meta and TikTok profiles do not reject unrecognised country text.

## Output examples

All examples are actual outputs of the template.

### Location

| Input | Field | Meta | TikTok | Google Ads | ChatGPT Ads | Pinterest | LinkedIn |
|---|---|---|---|---|---|---|---|
| `Italia` | Country | `it` | `it` | `IT` | `IT` | `it` | `IT` |
| `IT-25` | Region | `lombardia` | `lombardia` | `lombardia` | `lombardia` | undefined | undefined |
| `US-CA` | Region | `ca` | `ca` | `california` | `california` | `ca` | undefined |
| `Reggio nell'Emilia` | City | `reggionellemilia` | `reggionell'emilia` | `reggio nell'emilia` | `reggio nell'emilia` | `reggionellemilia` | undefined |
| `Via Roma, 1` | Street | `viaroma1` | `via roma, 1` | `via roma, 1` | undefined | undefined | undefined |

`undefined` means the profile of this template does not produce that field for that destination. It is deliberate: the variable does not invent a code or pass through a value it cannot represent.

### Phone, input `333 123 4567`, default country `IT`

| Destination phone format | Output |
|---|---|
| Meta / ChatGPT Ads / Pinterest Ads | `393331234567` |
| TikTok / Google Ads (E.164) | `+393331234567` |
| Original input format | `333 123 4567` |

### Edge cases

E.164 output of both templates. The Stape column is derived from reading its source code, not from running it; the results of this template were obtained by running it.

| Input | Country | Stape Phone Number Formatter | This template |
|---|---|---|---|
| `+44 7911 123456` | `IT` | `+39+447911123456` | `+447911123456` |
| `393331234567` | `IT` | `+39393331234567` | `+393331234567` |
| `333.123.4567` | `IT` | `+39333.123.4567` | `+393331234567` |
| `abc` | `IT` | `+39abc` | No value from this source: the next one is evaluated |
| `333 123 4567` | Not set | `+3331234567` | No value: a country is never guessed |

## Configuration

| Field | Shown when | Description |
|---|---|---|
| Matching data family | Always | Location (GEO) or Phone number. |
| Location field | GEO | Country, region, city, postal code or street. |
| Country for short region codes | Region | Gives meaning to codes such as `GE`, `CA` or `25`. |
| Country–Region Input | Region | A reference such as `IT-25`, for instance from a geolocation header. Used only when no other source produces a result. |
| Destination platform format | GEO | The target platform, or *No platform formatting*. |
| Destination phone format | Phone | Digits only, E.164 or original input. |
| Default country for national numbers | Phone | Two-letter code, for example `IT`. `UK` is accepted as `GB`. |
| Preferred data source | Always | Your most trusted raw value. |
| Additional data sources | Always | Optional further sources of the same field, evaluated top to bottom. |

## How values are resolved

### Location

1. The preferred source, then each additional source, is cleaned and formatted for the selected field and destination.
2. Empty values, non-text values (except finite numbers) and the unknown-country placeholder `ZZ` are discarded.
3. A value that cannot be formatted for the destination is discarded and the next source is evaluated.
4. ISO pairs (`IT-25`) are decoded in any source. An unknown pair is rejected, not returned as raw text.
5. For regions only, the Country–Region Input is the last resort. It never overrides your own data. If the short-code country is empty, the *country part* of a valid reference can provide context for short codes.

### Phone

1. Numbers with an explicit international marker (`+` or `00`) in any source take precedence over national numbers.
2. Digits that already include the calling code of the default country are recognised when they are unambiguous.
3. National numbers are completed using the default country. National trunk prefixes are removed only when the result matches the country pattern; Italy's significant fixed-line zero is preserved.
4. Letters, extensions, malformed punctuation, unknown calling codes and results outside 8–15 digits are rejected. A country is never guessed.

*Original input format* returns the first non-empty source as text, without validation or changes.

## Typical use

1. Create event data or lookup variables for each raw source, for example country from your data layer and country from a geolocation header added by your server infrastructure.
2. Create one **GEO & Phone Match Data Normalizer** variable per field and destination format.
3. Use it in the matching customer-information field of your server tag.
4. Let the tag hash the result. **This variable does not hash data.**

## Scope and limitations

- Platform profiles reflect public documentation reviewed in October 2026. Platforms can change their requirements: check the current documentation of your destination.
- Country values are validated as two-letter codes or recognised names for Google Ads, LinkedIn, ChatGPT Ads and Pinterest. They are not checked against a list of assigned codes, and the Meta, TikTok and *No platform formatting* profiles pass unrecognised country text through.
- Recognised country names are converted to codes also with *No platform formatting*.
- Postal codes are not validated against national rules, and are not truncated for any platform.
- The subdivision data is a static snapshot. Some administrative names or codes may be outdated.
- Phone checks use general format patterns. They are not the full libphonenumber library and do not verify that a number exists or is assigned.
- Using this variable does not guarantee any specific match rate or campaign result.
- You remain responsible for consent and for the lawful processing of customer data.

## Installation

Import from the Community Template Gallery (**Templates → Variable Templates → Search Gallery**), or download `template.tpl` and use **Templates → Variable Templates → New → Import**. A server container is required, running server image **2.0.0 or newer**.

## Tests

The template includes scenario tests covering platform formats, ISO decoding, short region codes, source priority, phone parsing and invalid input. Run them from the **Tests** tab of the Template Editor.

## Third-party data

The ISO 3166-2 subdivision snapshot comes from [iso-3166-2.json](https://github.com/olahol/iso-3166-2.json) by Ola Holmström, which its author derived from eQuest country and state codes. The source package declares the ISC license. Changes made here: compact layout, and the keys `LY-Wu` and `LY-Ju` changed to uppercase.

<details>
<summary>ISC license notice</summary>

```text
Copyright (c) Ola Holmström

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR
OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE.
```

</details>

Phone calling codes and general national patterns are a reduced snapshot (23 October 2026) derived from [Google libphonenumber](https://github.com/google/libphonenumber) `PhoneNumberMetadata.xml`. Copyright (C) 2009 The Libphonenumber Authors, licensed under the Apache License 2.0.

Platform and product names, including Stape, are the property of their respective owners. This template is independent and is not affiliated with or endorsed by them.

## Support

Open an [issue](https://github.com/Stefano-Ghisoni/geo-phone-match-normalizer/issues). Author: [Stefano Ghisoni](https://stefanoghisoni.it).

## License

Apache License 2.0. See [LICENSE](LICENSE).
