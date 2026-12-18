# TMD YAML Format

## Attributes

### `canonicalName`

#### Semantics

If possible, name directly derived from the license text.

If not possible, try to find official name by searching for original website (or github, etc.) of the project/license

#### Basic Conventions

Currently, the following special characters are not allowed:
* \+ (is reserved for expressions)
* , (is reserved for expressions)
* mutated vowel (these will be supported in the future)

The canonicalName can contain multiple attributes like the variant, a special condition or the company name. 2 or more attributes are separated by a "**;**" in the canonicalName :
```
canonicalName: BSD 3-Clause License (Lawrence Berkeley National Labs; copyright holder variant)

canonicalName: BSD 3-Clause License (without binary clause; variant 002)

canonicalName: Linking Exception (GPL; variant 002)
```

#### Examples

INTERBASE PUBLIC LICENSE Version 1.0:
```
canonicalName: Interbase Public License 1.0
```
#### Hints

An "and" in the title of the license should be replaced with a "&".

#### Expressions - naming conventions
##### either/or expression:

* canonicalName: use "+" to connect license options

shortName:
* use "-OR-" between licenses

#### Exceptions / Modifier - naming conventions
* canonicalName: if the Exception or Modifier refers to a specific license or license group that license's 
  shortName is mentioned in brackets. Exceptions referring to the GPL are
 distinguished from exceptions being combined with a specific license version (only) or any later version.
  This supports precise license / exception identification and allows more precise expression conclusion and the
  identification of combinatoric issues.

* shortName: The shortName of the license contains the name that the Exception or Modifier refers to at the end (ex.: `-GPL-2.0`)

#### Example

    canonicalName: Dify Modifier (Apache-2.0)
    category: Dify Modifier
    shortName: Dify-Modifier-Apache-2.0
or

    canonicalName: Akka Exception (BSL-1.1)
    category: Akka Exception
    shortName: Akka-Exception-BSL-1.1

<br>

---

### `category`

#### Semantics

Licenses can be grouped in categories. This attribute names the category for the given license.

#### Basic Conventions

* Categories do not contain versions
* Is aligned with canonical name concerning notation
* contains terms defining the type (such as Exception, Modifier)
  * Except for Markers: the "`Marker`" is dropped from naming
* generally does not contain document descriptors such as ``` License, Agreement, Notice ``` or similar
  * exception: is kept if needed for differentiation between 2 or more similarly named documents (e.x.: ABC License / ABC Notice / ABC Exception)

#### Abbreviations

If a keyword is already abbreviated in the canonicalName/shortName it is kept like that or further shortened.

#### Example

shortName: GPL-3.0 ->  

    category: GPL

#### Hints

The category is normally the short name without version; nevertheless, the category must be unique. Mixing two categories of different licenses by using the same category name may produce wrong results.

<br>

---

### `spdxIdentifier`

#### Semantics

SPDX Indentifier

#### Example

    spdxIdentifier: [ID]

#### Hints

See https://spdx.org/licenses/

Makes accurate representation and linking of {metæffekt} database with licenses contained in SPDX's database possible.

<br>

---

### `shortName`

#### Semantics

Acronym of the license name. Uniquely describes the documents name, while being as short and possible and still recognizable.

A shortName is used in case:

1. no spdxIdentifier is provided,
2. spdx uses '-only', '-or-later', 'exception' suffixes,
3. if spdx is too unspecific (for example by dropping the version),
4. if the spdxIdentifier deviates from {metæffekt}'s naming conventions in any other way.

#### Example

    spdxIdentifier: GPL-1.0-only  
    shortName: GPL-1.0  
    
    spdxIdentifier: GPL-2.0-or-later  
    shortName: GPL-2.0+
    
    spdxIdentifier: Classpath-exception-2.0  
    shortName: Classpath-Exception-2.0

    spdxIdentifier: openvpn-openssl-exception
    shortName: Linking-Exception-GPL-023

    spdxIdentifier: Texinfo-exception    
    shortName: TeX-Exception-GPL

    spdxIdentifier: MS-RL    
    shortName: MS-Reciprocal

    spdxIdentifier: HPND-UC-export-US
    shortName: PT-Var141

#### Hints

A short name must is not provided if is redundant to the spdxIdentifier. The shortName compensates notation issues we see with the SPDX conventions. E.g.:

* '-only' is omitted; such cases require a shortName
* '-or-later'; requires a shortName extended by '+'
* '... exception'; requires a shortName with capital `-Exception`
* '... modifier'; requires a shortName with capital `-Modifier`

<br>

---

### `type`

#### Semantics

Specifies the type of the metadata.

#### Basic Conventions

One of the following:

* \<empty> or 'terms': specific license terms or condition.
* 'restriction': when the metadata is adding further restrictions to the licensing
* 'exception': when the metadata specifies an exception to already existing terms; exceptions are sorted into the _exceptions folder
* 'expression': then the metadata models an expression
* 'marker': when the metadata is rather a marker than a license; markers are sorted into the _markers folder
* 'modifier': when the text modifies the terms under which a license is valid; modifiers are sorted into the _modifiers folder
* 'reference': when the metadata is just referencing metadata.
* 'structural': when the metadata is only about mappings, masks and segmentation.

#### Example

    type: exception

<br>

---

### `otherIds`

#### Semantics

Additional ids for the license from other tools and databases.

#### Example

    otherIds:
     - "scancode:atmel-firmware"

<br>

---

### `alternativeNames`

#### Semantics

Alternative names of the license.

#### Example

    alternativeNames:
    - "GPL-3.0+"
    - "GPL-3+"
    - "GPL v3+"
    - "GPL 3 or later"

#### Hints

Used for identification of terms. To match a license one alternativeName is generally enough. Please note, that alternative names are case-sensitive.

<br>

---

### `unspecific`

#### Semantics

Marks license metadata as unspecific (no version information)

#### Example

    unspecific: true

#### Hints

If multiple versions of a license exists each version will be uniquely modeled. In addition, an undefined license meta data file is to created in the same category as fallback, when the version is available.

<br>

---

### `ignore`

#### Semantics

Marks metadata that is to be ignored when matching.

#### Example

    ignore: true

#### Hints

General use for references to licenses that do not count as associated licenses. The reference is then matched, but omitted as resolved license.


<br>

---

### `ignoreMatches`

#### Semantics

Lists matches of terms that can be ignored during validation of unique identification. The ignored terms can then be matched in normal matching mode (workbench).

#### Example

    ignoreMatches:
    - "GNU General Public License (undefined)"

#### Hints

Used only if multiple licenses need to be matched and our other methods (`expectedMatches`...) are not appropriate. The flag enables to keep up the validation rule that given terms are uniquely matched.

<br>

---

### `evidence`

#### Semantics

The in "matches" defined text fragments need to be matched. The `excludes` fragments must not be matched when identifying a license.

#### Example

    evidence:
        matches:
        - "ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING,
           BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
           MERCHANTABILITY AND FITNESS FOR A PARTICULAR
           PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL"
        oneOf:
        - matches:
          - "At least this line must be identified"
        excludes:
        - "Neither the name of"

#### Hints

Matches may include regular expressions.

To match a license all evidence matches must match (except for `oneOf` matches: see below).

One exclude is enough to not match.

Usually (if possible) at least 3 matches (or grants; see below) are provided in case a license text is available.

While `evidence` matches require all listed items to be matched, the `oneOf` 
matches enable to build groups of matches. In a group all need to match;
Only one `oneOf` group (of many potential groups) is required to complete a license match.

OneOf is usually not applied for license texts (but can be if really needed), but to match markers or
license concepts such as Public Domain. Before `oneOf` was supported
alternativeNames`` (with all included limitations) have been applied for this use case.

<br>

---

### `references`

#### Semantics

List references to other licenses. This is especially useful to archive unique license matches. Effectively the license match (only name matches - meaning only `alternativeNames`) of a referenced license is ignored.

#### Example

    references:
        "<CATEGORY-1>":
        matches:
        - "<REFERENCE TEXT>"
        "<CATEGORY-1>":
        matches:
          - "<REFERENCE TEXT>"

#### Hints

The `references` use the `category` to reference other licenses. If the `category` does not match, the reference will not have any effect.

<br>

---

### `masks`

#### Semantics

Masks text included in the license. The text is basically eliminated and not useful anymore for matching.

`Masks` apply globally. They should be managed in the license metadata where they originate from.

#### Example

    masks:  
        matches:    
        - "CUPS(tm) is provided under the GNU General Public License (\"GPL\") 
           and GNU Library General Public License (\"LGPL\"), Version 2, with 
           exceptions for Apple operating systems and the OpenSSL toolkit. 
           A copy of the exceptions and licenses follow this introduction."

#### Hints

Previously modeled and in particular duplicate references can also be masked if applicable.

<br>

---

### `combinedWith`

#### Semantics

Combines two licenses to a new one.

#### Example

In "Linking exception (GPL; variant 025)":

    combinedWith:
        "GNU General Public License 3.0":
        "GNU General Public License 3.0 (with Linking exception (GPL; variant 025))"

#### Hints

- If we detect the "Linking exception (GPL; variant 025)" and the "GNU General Public License 3.0" in one segment, then the 
resolved license would be the "GNU General Public License 3.0 (with Linking exception (GPL; variant 025)).

#### Conventions
- Combiners are always defined with the exception or expression
- combinedWiths are used in combination with multi-licenses (an expression) in cases where a "standalone license" is not legally relevant and only a notice that lists or reproduces other licenses.

<br>

---

### `representedAs`

#### Semantics

Builds cluster of related licenses

#### Example

    representedAs: "BSD 2-Clause License"

#### Hints

This is used when dealing with license variants e.g.
"(copyright holder variant)" or "(variant 001)" and also groups like
"Permission Terms", "BSD 3-Clause License"...

<br>

---

### `displayName`

#### Semantics

Used if the canonicalName differs from the license name, to be shown in the documentation.

#### Example

canonicalName: Disclaimer (variant 001) ->

    displayName: "Disclaimer (no liability; no warranty)"


canonicalName: BSD 2-Clause License (with advertizing clause; variant 001) ->

    displayName: "BSD 2-Clause License (with advertizing clause)"

#### Hints

Mostly used to cut variant tags or give further information on the license.

<br>

---

### `mappings`

#### Semantics

Maps texts. Can be applied to fix common typos or to prevent segmentation within a license file.

#### Example

    mappings:
        "As used in this License:" : "As used in this License;"

#### Hints

The mapping key and values are arguments for a regular expression replacement. This means that the key is regular expression and the mapped value can use $1 to reference groups.

The mapping is applied to all texts.

<br>

---

### `segmentation`

#### Semantics

The license scan uses several default rules to segment a file into several parts. 
Primarily this was introduced to support segmentation of Copyright files (Debian) or "Copying" files.

Segmentation is modified by inserting certain markers via mappings and be reverted with the revert 
functionality.

#### Example

Insert a segment:
```yaml
    mappings:
        "SEGMENT A SEGMENT B": "SEGMENT A LICENSE-SEGMENT-MARKER SEGMENT B"
```
OR
```yaml
    mappings:
        "BEGINNING OF SEGMENT B": "LICENSE-SEGMENT-MARKER BEGINNING OF SEGMENT B"
```

Revert a segment:
```yaml
segmentation:
  revert: [
    { 
      matchNext:
        "Redistribution and use in source and binary forms, with or
        without modification, are permitted provided that the
        following conditions are met:"
    }
  ]
```

```yaml
segmentation:
  revert: [
    { 
      match:
        "2. Redistribution",
      matchNext:
        "This license grants a worldwide, royalty-free, perpetual and         
        irrevocable right and license to use, execute, perform,
        compile, display, copy, create derivative works of,
        distribute and sublicense the FreeType Project"
    }
  ]
```

#### Hints
- The segments are re-combined on successful match.

- The matches support regular expression when in our own bracketing format.

<br>

---

### `requiresCopyright`

#### Semantics

Indicates whether the license requires copyrights in the notice. In case the property is not set, the value is handled
as implicit false.

#### Example

    requiresCopyright: false/true

#### Hints

DEFAULT: `false`

If the license text states, that the copyright notice is required to be reproduced, included or published in the 
documentation, this is set to true and if not to false.

<br>

---

### `defaultSourceCategory`

#### Semantics

States the sourceCategory, used as a default.

#### Example

    defaultSourceCategory: annex

<br>

---

### `requiresAnnexNotice`

#### Semantics

Indicates whether a license notice is required for the given terms.

#### Example

    requiresAnnexNotice: false

#### Hints

DEFAULT: `true`

<br>

---

### `requiresSourceCodeProvision`

#### Semantics

Indicates whether the license requires source code provisioning.

#### Example

    requiresSourceCodeProvision: true

#### Hints

DEFAULT: `false`

<br>

---

### `requiresLicenseText`

#### Semantics

Indicates whether the license requires a licenseTemplate (provision of the license text in the notice)

#### Example

    requiresLicenseText: false/true

#### Hints

DEFAULT: `null`

If the license text states, that any text is required to be reproduced, included or published in the notice, this should be set to true and if not to false.

<br>

---

### `standardVariableSet`

#### Semantics

Needs to be specified if `requiresLicenseText: true` and placeholders are used in the license template.

<br>

---

### `requiresNote`

#### Semantics

Indicates whether the license requires a note in the notice, used in connection with 'noteChecklist:'

#### Example

    requiresNote: true

#### Hints

DEFAULT: `false`

<br>

---

### `noteChecklist`

#### Semantics

Used if requiresNote is set to true to define what should be included in the note.

#### Example

    requiresNote: true
    noteChecklist:
    - "credit the Licensor / Original Author"

#### Hints

DEFAULT: `false`

<br>

---

### `articleRequired`

#### Semantics

Indicates whether the license name requires an article in order to be grammatically correct in English.

#### Example

    articleRequired: false

#### Hints

DEFAULT: `true`

Concerns only English.

<br>

---

### `licenseTemplate`

#### Semantics

The licenseTemplate contains the license specific noticeText, used in the documentation.

#### Example

    licenseTemplate: "CONTENT"

#### Hints

If the license requires provision of the licenseText in the notice `requiresLicenseText: true`, then a licenseTemplate must be added.

The content is specified in the license text.

<br>

---

### `status`

#### Semantics

Shows the revision status of a license.

#### Example

    status:
    - "initial: 25.10.21"
    - "reviewed: 25.10.21"

#### Hints

The status contains the task and the date.

<br>

---

### `canonicalNameHistory`

#### Semantics

Previous canonicalNames of the license that have been replaced by a new one.

#### Example

    canonicalNameHistory:
    - "Apache License 2"
    - "Apache 2.0"

#### Hints

If a license is renamed, the old canonicalName is added to the history.

If two licenses are merged, the canonicalName of the deprecated license is added.

<br>

---

### `deprecated`

#### Semantics

Indicates that a license is no longer in use.

#### Example

    deprecated: true

#### Hints

Allows unused, old licenses to still verify external IDs.

<br>

---

### `namedEquivalence`

#### Semantics

The license represented is just a renamed copy of the referenced license.

#### Example

    namedEquivalence: MIT License

#### Hints

Used for licenses that have "only" and "any later version" iterations (that have the same license texts).

<br>

---

### `allowsLaterVersions`

#### Semantics

Indicates whether the license association with this license allows for later versions of the referenced license.

#### Example

    allowsLaterVersions: true

#### Hints

Relevant/Used for licenses containing  "(or any later version)".

<br>

---

### `grants`

#### Semantics

A more detailed level of evidences.

<br>

---

### `expressiveEvidence`

#### Semantics

Indicates whether the evidence of a license is expressive. This means that shorter strings suffice for unique matching.

#### Example

    expressiveEvidence: true

#### Hints

Normally an evidence should contain at least 3 words. Some evidences however contain technical terms, links or foreign languages. In case the evidence has less than 3 words, due to those circumstances, expressiveEvidence can be used to confirm that the evidence is supposed to be that short.

<br>

---

### `classification`

#### Semantics

Indicates the license classification.

#### Example

    classification: permissive

#### Hints

We use the following classification:

* "commercial"
* "copyleft"
* "limited copyleft"
* "non-commercial"
* "permissive" - matches scancodes category 'permissive'
* "proprietary free"
* "public domain"
* "restriction"
* "source-available"
* "weak copyleft"

<br>

---

### `baseTerms`

#### Semantics

Points to the original license.

#### Example

    baseTerms: GNU General Public License 2.0

#### Hints

Used for constructs that enable license clustering.

<br>

---

### `alternativeShortNames`

#### Semantics

Alternative shortNames of the license.

#### Example

    alternativeShortNames:
    - "nova ratio AG"
    - "nova ratio"

<br>

---

### `spdxExpression`

#### Semantics

Adds an Spdx Expression in our own custom format.

This will be parsed and produce an SPDX Expression as defined by SPDX for use in exported documentation and such.

<br>

---

### `oneOf`

#### Semantics

Type of evidence which enables one-of matching.

Requires only one string or string group to be matched to completely match a marker (instead of every string listed).


#### Example

    evidence:
    oneOf:
    - matches:
        - "Display Obligation"
    - matches:
        - "distributions including binaries display the following acknowledgement"
    - matches:
        - "must display the following acknowledgement"
        - "including the acknowledgement"

#### Hints

- Evidences are grouped after each "matches:".
- Mainly used for markers, sometimes for exceptions or modifiers.

<br>

---

### `expectedSpdxMatches`

#### Semantics

Defines which term are expected when the SPDX licenses are scanned with MetaScan. MetaScan may match multiple terms.
Specifically, when templates are used in the given context. The configuration prevents the SPDX synchronization tests
to report known cases.

#### Example

    expectedSpdxMatches:
    - "Cryptographic Autonomy License 1.0 (combined work)"
    - "Cryptographic Autonomy License 1.0"

#### Hints

Its purpose is only to support the SPDX license list
synchronization.

<br>

---

### `expectedMatches`

#### Semantics

Supports to define the expected match outcome for multi-licenses or documents that contain more than one identified license/exception/notice etc. . 
Per default the terms itself is the only expected match. This default can be overridden by `expectedMatches`.

#### Example

    canonicalName: Node License
    [...]
    expectedMatches:
        - "Apache License 2.0"
        - "Artistic License 2.0"
        - "BSD 2-Clause License (copyright holder variant)"
        - "BSD 3-Clause License (copyright holder variant)"
        - "ISC License"
        - "MIT License"
        - "OpenSSL License"
        - "Permission Terms (variant 077)"
        - "zlib License"

<br>

---

### `modifiers` (WORK IN PROGRESS)

#### Semantics

Instead of exceptions that grant additional rights to an already existing license, modifiers may add more restrictions to the existing license or modify existing terms. 
One could say that exceptions are a type of modifier. We differentiate different modifier types:

* exceptions (specific modification)
* restrictions
* addon permissions
* not further specified / determined modifiers

#### Example

    canonicalName: AC3Filter Modifier
    category: AC3Filter Modifier
    shortName: AC3Filter

    type: modifier

<br>

---

### `secondaryLicenses`

#### Semantics

Provide a list of secondary licenses under which a combined work can be alternatively distributed without license 
conflicts. Effectively, the primary license can be replaced by one (or more) of the secondary licenses. This is also used for cases where licenses can be used after a certain time period has passed (ex: after 5 years).

#### Example

    secondaryLicenses:
      - "GNU General Public License 2.0"
      - "GNU General Public License 3.0"
      - "GNU Affero General Public License 3.0"
      - "Open Software License 2.1"
      - "Open Software License 3.0"
      - "Eclipse Public License 1.0"
      - "CeCILL Free Software License Agreement 2.0"
      - "CeCILL Free Software License Agreement 2.1"
      - "Mozilla Public License 2.0"
      - "GNU Lesser General Public License 2.1"
      - "GNU Lesser General Public License 3.0"
      - "Creative Commons BY-SA 3.0"
      - "European Union Public License 1.1"
      - "LiLiQ R License 1.1"
      - "LiLiQ R+ License 1.1"

<br>

---

### `subcategories`

#### Semantics

Categories allow to validate the coverage of a undefined license version. E.g. 

    Apache License (undefined), Apache License 2.0 
  
resolves to

    Apache License 2.0

A group licenses may require several categories to differentiate concepts of the licenses. To yet facilitate appropriate 
resolving, subcategories allow to model relationships between equivalent groups.

    Creative Commons (undefined), Creative Commons BY-SA 3.0

resolves to

    Creative Commons BY-SA 3.0

but 

    Creative Commons BY-SA (undefined), Creative Commons BY 3.0

remains intact, since the characteristics of the reference groups are different.

#### Example

Creative Commons (undefined) is defined as

    canonicalName: "Creative Commons (undefined)"
    category: CC

    unspecific: true
    
    subcategories:
      - CC-BY
      - CC-BY-SA
      - CC-BY-NC
      - CC-BY-NC-ND
      - CC-BY-NC-SA
      - CC-BY-ND
      - CC-NC
      - CC-ND
      - CC-SA

while Creative Commons BY (undefined) defines

    canonicalName: Creative Commons BY (undefined)
    category: CC-BY
    shortName: CC-BY-?
    
    unspecific: true

<br>

---
