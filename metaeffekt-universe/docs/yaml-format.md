# TMD YAML Format

## Attributes

### `canonicalName`

#### Semantics

If possible, name directly derived from the license text.

If not possible, try to find official name by searching for original website (or github, etc.) of the project/license

### *IMPORTANT:* 
-  After changing / adding a new canonicalName add them to the canonical name list. (currently located at: "src/main/resources/ae-terms-metadata/_external/history/all-canonical-names.txt")
- If you are choosing to delete a yaml and it has been already pushed to a repository before, make sure to add the canonicalName of the deleted item to the excluded canonical names list located at "src/main/resources/ae-terms-metadata/_external/history" and additionally give reasoning for the deletion in the dedicated documentation file
  - this is not required if the yaml is only ignored

- ##### After changing a canonicalName make sure that everything dependent on that name is adjusted as well:
  - spdxExpression
  - expectedMatches
  - expectedSpdxMatches
  - (...)


#### Basic Conventions

Currently, the following special characters are not allowed:
* \+ (is reserved for expressions)
* , (is reserved for expressions)
* mutated vowel (these will be supported in the future)

#### Naming Conventions

* always rename: "Licen**c**e" --> "Licen**s**e"
    * Names containing "Licence" with a "c" should always be renamed to "License", even if it is written with a "c" in the license text itself!
    * Exception: License name is in a different language than English, where the word is written with a "c".

    * Dates with year and month (and optionally with day) should be handled in the date and time notation of ISO 8601 (international standard), in brackets (YEAR-MONTH-DAY):

```
Info-ZIP License (1997-10-05)
```

```
Info-ZIP License (2001-01-27)
```

Variants of a license include (<modifier>) in the canonical name:
```
canonicalName: BSD 3-Clause License (copyright holder variant)
```

If **no specific name** is found in the license text (or source) it will be named generically:
```
canonicalName: BSD 3-Clause License (variant 001)
```

If a license variant **does contain a specific name** that should be mentioned in brackets:
```    
BSD 3-Clause License (Open MPI)
```

The canonicalName can contain multiple attributes like the variant, a special condition or the company name. 2 or more attributes are separated by a "**;**" in the canonicalName :
```
canonicalName: BSD 3-Clause License (Lawrence Berkeley National Labs; copyright holder variant)

canonicalName: BSD 3-Clause License (without binary clause; variant 002)

canonicalName: Linking Exception (GPL; variant 002)
```

#### Abbreviations

Make sure to use abbreviations for the following terms:
```
End User License Agreement --> EULA
Terms of Service --> TOS
Terms of Use --> TOU
Software Development Kit --> SDK
Acceptable Use Policy --> AUP
Non-Disclosure Agreement --> NDA
Intellectual Property Rights --> IPR
Software License Agreement --> SLA
Free and Open-Source Software --> FOSS
Digital Millennium Copyright Act --> DMCA
Application Programming Interface --> API
Terms and Conditions --> T&C
...
```

Some license names might be very long. If there is an official abbreviation, consider using that as canonicalName.

#### Examples

INTERBASE PUBLIC LICENSE Version 1.0:
```
canonicalName: Interbase Public License 1.0
```
#### Hints

Normal case. Keyword 'version' or abbreviations like v1.0 are omitted.

Furthermore, the canonical name should not include the following keywords / expressions:
* license (use License with capital case)
* exception (use Exception with capital case)
* modifier (use Modifier with capital case)
* conditions (use Conditions with capital case)
* plus (often used in other schemes to express or any later version; use (or any later version) instead)

An "and" in the title of the license should be replaced with a "&".

#### Expressions - naming conventions
##### either/or expression:

* canonicalName: use "+" to connect license options

shortName:
* use "-OR-" between licenses

#### Exceptions / Modifier - naming conventions
* canonicalName: if the Exception or Modifier refers to a specific license or license group mention that license's 
  shortName in brackets. The license short name should be as precise as possible. Exceptions referring to the GPL must
  be distinguished from exceptions being combined with a specific license version (only) or any later version.
  This supports precise license / exception identification and allows more precise expression conclusion and the ^
  identification of combinatoric issues.

* shortName: add the shortName of the license that the Exception or Modifier refers to at the end (ex.: `-GPL-2.0`)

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

##### *IMPORTANT:* After changing a category make sure that everything dependent on it is adjusted as well:
- references (if reference was referring to the changed yaml or the category was unique)

#### Basic Conventions

* Category should not contain version
* Align with canonical name concerning notation
* should contain terms defining the type (such as Exception, Modifier)
  * Except for Markers: the "`Marker`" is dropped from naming
* should generally not contain document descriptors such as ``` License, Agreement, Notice ``` or similar
  * exception: keep if needed for differentiation between 2 or more similarly named documents (e.x.: ABC License / ABC Notice / ABC Exception)

#### Abbreviations

Compare with abbreviations for canonicalName: if a keyword is already abbreviated keep it like that or consider further shortening.

Make sure to use abbreviations for the following terms:

```
Public Source License --> PSL
Non-Commercial --> NC
```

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

<br>

---

### `shortName`

#### Semantics

Acronym of the license name. Uniquely describes the documents name, while being as short and possible and still recognisable.

A shortName is required in case:

1. no spdxIdentifier is provided,
2. spdx uses '-only', '-or-later', 'exception' suffixes,
3. if spdx is too unspecific (for example by dropping the version),
4. if the spdxIdentifier deviates from our naming conventions.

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


#### Abbreviations

Make sure to use abbreviations for the following terms:
```
Microsoft --> MS
Windows --> Win
Operating System --> OS
Open Source Software --> OSS
Limited Public License --> LPL
Visual Studio --> VS
Trademark --> TM
Artificial Intelligence --> AI
...
```

&rarr; Consider to further abbreviate the shortName, if still as long as canonicalName, or if the shortName is long in general.

#### Hints

⚠️ *EXPERIMENTAL*: Variants are noted with an additional `-var-001` at the end of the shortName.

A short name must not be provided if is redundant to the spdxIdentifier. Nevertheless, the shortName must compensate notation issues we see with the SPDX conventions. E.g.:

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
* 'exception': when the metadata specifies an exception to already existing terms; exceptions are also sorted into the _exceptions folder
* 'expression': then the metadata models an expression
* 'marker': when the metadata is rather a marker than a license
* 'modifier': when the text modifies the terms under which a license is valid
* 'reference': when the metadata is just referencing metadata.
* 'structural': when the metadata is only about mappings, masks and segmentation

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

To match a license one alternativeName is generally enough. Add further variants.

Please note, that alternative names are case-sensitive. This means that variants in case must be included in a balanced extend.

<br>

---

### `unspecific`

#### Semantics

Marks license metadata as unspecific (no version information)

#### Example

    unspecific: true

#### Hints

If multiple versions of a license exists each version has to be modelled. In addition, a undefined license meta data file need to created in the same category as fallback, when the version is available.

<br>

---

### `ignore`

#### Semantics

Marks metadata that is to be ignored when matching

#### Example

    ignore: true

#### Hints

General use for references to licenses that do not  count as associated licenses is allowed. The reference is then matched, but omitted as resolved license.

Temporary use for unresolved modelling and validation issues is allowed. In this case a verbose #FIXME: <cause> must be added to enable identification of such cases.

<br>

---

### `ignoreMatches`

#### Semantics

Lists matches of terms that can be ignored during validation of unique identification. The ignored terms can then be matched in normal matching mode (workbench).

#### Example

    ignoreMatches:
    - "GNU General Public License (undefined)"

#### Hints

Use only if multiple licenses need to be matched and our other methods (`expectedMatches`...) are not appropriate. The flag enables to keep up the validation rule that given terms are uniquely matched.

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

Matches may include wildcards marked with '\*' or '\*{ regEx }*'

* '*' matches anything regardless the length

* '\*{ regEx }*' → This wildcard  matches only the regular expression.

To match a license all evidence matches must match (except for `oneOf` matches: see below).

One exclude is enough to not match. *Do not use copyrights as excludes*

Usually (if possible) at least 3 matches (or grants; see below) should be provided in case a license text is available - the more specific and unique the better.

Generally we match fragments and no full sentences. E.g. '.' at the end of a match should be omitted.

When a match spans multiple sentences the match should be split. There is an exception to this rule though if the sentence is really vague or short and lacks context (like: Any warranty excluded.). In this case 2 sentences may be combined to give better context and avoid partial matches.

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

Use this mindfully and only add `references` when you are sure that we do not want this license match to be shown.

<br>

---

### `masks`

#### Semantics

Masks text included in the license. The text is basically eliminated and not useful anymore for matching.

`Masks` apply globally. They should be managed in the license metadata where they originate from.

`Masks` are ineffective (do not apply) when the text is segmented. `Masks` only apply in a normalized form within a 
segment.

`Masks` must only be applied on text containing general information. `Masks` must not be used to eliminate license
references from a text. Use `references` instead (if we really do not want them to match.

`Masks` can be used for secondary license elimination (if the information is captured elsewhere). Check EUPL modelling.

#### Example

    masks:  
        matches:    
        - "CUPS(tm) is provided under the GNU General Public License (\"GPL\") 
           and GNU Library General Public License (\"LGPL\"), Version 2, with 
           exceptions for Apple operating systems and the OpenSSL toolkit. 
           A copy of the exceptions and licenses follow this introduction."

#### Hints

Previously modelled and in particular duplicate references can also be masked if applicable.

Only mask non-essential or license specific passages (verify before use).

<br>

---

### `combinedWith`

#### Semantics

Combines two Licenses to a new one

#### Example

In "Linking exception (GPL; variant 025)":

    combinedWith:
        "GNU General Public License 3.0":
        "GNU General Public License 3.0 (with Linking exception (GPL; variant 025))"

#### Hints

- If we detect the "Linking exception (GPL; variant 025)" and the "GNU General Public License 3.0" in one segment, then the 
resolved license would be the "GNU General Public License 3.0 (with Linking exception (GPL; variant 025)).
- Make sure to add quotes around license names containing them (e.g.: "GNU General Public License 3.0") - not including them will cause issues with combiners.

#### Conventions
- Combiners are always defined with the exception or expression. In the license text no combiners should be used to 
  combine with other licenses in an expression or exceptions. Exceptions to this rule exist, but need to be defined.
- Use combinedWiths in combination with multi-licenses (an expression) in cases where a "standalone license" is not legally relevant and only a notice that lists or reproduces other licenses. (see XZ Utils Notice / XZ Utils License)

<br>

---

### `representedAs`

#### Semantics

Builds cluster of related licenses

#### Example

    representedAs: "BSD 2-Clause License"

#### Hints

Use this when dealing with license variants e.g.
"(copyright holder variant)" or "(variant 001)" and also groups like
"Permission Terms", "BSD 3-Clause License"...

<br>

---

### `displayName`

#### Semantics

Used if the canonicalName differs from the license name, to be shown in the documentation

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

The mapping is applied to all texts. This means the mapping should provide enough context to not accidentally map other parts.

Mappings are applied before segmentation and normalisation. This means that the mapping may require to compensate different formattings.

<br>

---

### `segmentation`

#### Semantics

The license scan uses several default rules (currently hardcoded) to segment a file into several parts. 
Primarily this was introduced to support segmentation of Copyright files (Debian) or "Copying" files.

Segmentation can then be modified by inserting certain markers via mappings and be reverted with the revert 
functionality.

#### Example

Add a segment using *LICENSE-SEGMENT-MARKER*. For this, insert the previous text snippet as a mapping key (from: `license-scan-segments_debug`),
and then map it to the very same text but with the `LICENSE-SEGMENT-MARKER` inserted in the wanted position.

Note that:
- both key and value have already had normalization rules (and some mappings may) have been applied.
    Thus, the required text snippets do not match plaintext, but need to match normalized in/output.
- the key is a java regex pattern.
- This mechanism is based on a simple mapping to insert a marker.
  Thus if the key matches, it will be replaced by the value.

For example:

```yaml
    mappings:
        "SEGMENT A SEGMENT B": "SEGMENT A LICENSE-SEGMENT-MARKER SEGMENT B"
```
OR
```yaml
    mappings:
        "BEGINNING OF SEGMENT B": "LICENSE-SEGMENT-MARKER BEGINNING OF SEGMENT B"
```

#### Specific Example (OpenSSH License):
We want to set a new segment before this part:
```
3)
ssh-keyscan was contributed by David Mazieres under a BSD-style
license.
```

We copy text from "input_license-scan-segments_debug" and escape all regex-relevant characters and such - here "`)`":
```yaml
mappings:
  "3\\)NEWLINE-MARKER ssh-keyscan was contributed by David Mazieres under a BSD-style": 
    " LICENSE-SEGMENT-MARKER 3) ssh-keyscan was contributed by David Mazieres under a BSD-style license."
```

#### Revert a segment:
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
- make sure to **add enough context** because the **segmentations get applied globally**
  (not enough context could be fatal!). However, the context should not be too extensive.
- Revert supports "match" and "matchNext". Leaving an attribute out means 'match anything'.
  Match is applied to the end of the current segment, matchNext is applied to the beginning of the following segment.
- The segments are re-combined on successful match.
- newlines are currently not supported - copy the license text from "input_license-scan-segments_debug" to get a
  debugged version which should work for the most part - make sure to double escape characters - one for the yaml layer
  and one for the regex layer
- use regular expressions in the normal format for mappings, not in our format (WARNING: THIS WILL CURRENTLY MAKE THE PART THAT IS BEING REPLACED BY THE REGEX PATTERN TO NOT BE MATCHED):
e.g.:
```yaml
.{0,25}
```

The matches support regular expression when in our own bracketing format.

##### Warnings:
- Make sure to delete wildcards such as "*" from matching string 
- Make sure to escape "\" (backslash character) by adding another "\" for yaml.
- Make sure to escape regex-specific characters, which may lead to funny "quadruple backslashes".

#### Characters which need to be escaped:
```yaml
single escape:
  Mapping Key: * \ "
  Mapped Value: "
```

```yaml
double escape:
  Mapping Key: ( ) { } + /
  Mapped Value:
```
The following characters *DO NOT HAVE TO BE ESCAPED*: @ 

<br>

---

### `requiresCopyright`

#### Semantics

Indicates whether the license requires copyrights in the notice. In case the property is not set, the value is handled
as implicit false.

#### Example

    requiresCopyright: false/true

#### Hints

DEFAULT: false

If the license text states, that the copyright notice is required to be reproduced, included or published in the 
documentation, this should be set to true and if not to false.

<br>

---

### `defaultSourceCategory`

#### Semantics

States the sourceCategory, used as a default

#### Example

    defaultSourceCategory: annex

<br>

---

### `requiresAnnexNotice`

#### Semantics

Indicates whether a license notice is required for the given terms

#### Example

    requiresAnnexNotice: false

#### Hints

DEFAULT: true

<br>

---

### `requiresSourceCodeProvision`

#### Semantics

Indicates whether the license requires source code provisioning

#### Example

    requiresSourceCodeProvision: true

#### Hints

DEFAULT: false

<br>

---

### `requiresLicenseText`

#### Semantics

Indicates whether the license requires a licenseTemplate (provision of the license text in the notice)

#### Example

    requiresLicenseText: false/true

#### Hints

DEFAULT: null

If the license text states, that any text is required to be reproduced, included or published in the notice, this should be set to true and if not to false.

<br>

---

### `standardVariableSet`

#### Semantics

Needs to be specified if `requiresLicenseText=true` and placeholders are used in the license template

#### Example

    requiresCopyright: true
    requiresLicenseText: true
    
    [...]
    
    standardVariableSet:
      copyrightHolderNoLiability: "THE COPYRIGHT HOLDER OR CONTRIBUTORS"
      variable3rdClause: "the name of the copyright holder nor the names of its contributors"
    
    licenseTemplate: "<lq>Redistribution and use in source and binary forms, with or without
                      modification, are permitted provided that the following conditions are met:
                      <ol><li>Redistribution of source code must retain the above copyright notice, this
                      list of conditions and the following disclaimer.</li>
                      <li>Redistribution in binary form must reproduce the above copyright notice,
                      this list of conditions and the following disclaimer in the documentation
                      and/or other materials provided with the distribution.</li>
                      <li>Neither {{variable3rdClause}} may
                      be used to endorse or promote products derived from this software without
                      specific prior written permission.</li></ol>
                      <codeph>This software is provided \"AS IS,\" without a warranty of any kind. ALL
                       EXPRESS OR IMPLIED CONDITIONS, REPRESENTATIONS AND WARRANTIES, INCLUDING
                       ANY IMPLIED WARRANTY OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE
                       OR NON-INFRINGEMENT, ARE HEREBY EXCLUDED. {{copyrightHolderNoLiability}} SHALL
                       NOT BE LIABLE FOR ANY DAMAGES SUFFERED BY LICENSEE
                       AS A RESULT OF USING, MODIFYING OR DISTRIBUTING THIS SOFTWARE OR ITS
                       DERIVATIVES. IN NO EVENT WILL SUN OR ITS LICENSORS BE LIABLE FOR ANY LOST
                       REVENUE, PROFIT OR DATA, OR FOR DIRECT, INDIRECT, SPECIAL, CONSEQUENTIAL,
                       INCIDENTAL OR PUNITIVE DAMAGES, HOWEVER CAUSED AND REGARDLESS OF THE THEORY
                       OF LIABILITY, ARISING OUT OF THE USE OF OR INABILITY TO USE THIS SOFTWARE,
                       EVEN IF SUN HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.</codeph></lq>"

#### Hints

The placeholders are always in double curly brackets such as `{{variable3rdClause}}` or `{{copyrightHolderNoWarranty}}`.

<br>

---

### `requiresNote`

#### Semantics

Indicates whether the license requires a note in the notice, used in connection with 'noteChecklist:'

#### Example

    requiresNote: true

#### Hints

DEFAULT: false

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

DEFAULT: false

<br>

---

### `articleRequired`

#### Semantics

Indicates whether the license name requires an article in order to be grammatically correct in english.

#### Example

    articleRequired: false

#### Hints

DEFAULT: true

Concerns only english.

BSD Alike, Permission Terms and Public Domain are examples for Licenses not requiring an article.

<br>

---

### `licenseTemplate`

#### Semantics

The licenseTemplate contains the license specific noticeText, used in the documentation.

#### Example

    licenseTemplate: "CONTENT"

#### Hints

If the license requires provision of the licenseText in the notice (requiresLicenseText = true), then a licenseTemplate must be added.

The content is specified in the license text.

HTML Tags need to be added:

* Surround text with:
  `<lq> ... </lq>`
  
* disclaimers are surrounded with:
  `<codeph> ... </codeph>`

  * For enumerations use a list:
  
      `<ol> <li> ... </li>`
  `<li> ... </li> </ol>`

* For other paragraphs use
  `<p> ... </p>`

The licenseTemplate may contain variables. The variables must be filled in noticeParameter.

VariableSyntax: 
`licenseTemplate: "CONTENT {{variableName}} CONTENT"`

<br>

---

### `status`

#### Semantics

Shows the revision status of a license

#### Example

    status:
    - "initial: 25.10.21"
    - "reviewed: 25.10.21"

#### Hints

The status should contain the task and the date.

<br>

---

### `canonicalNameHistory`

#### Semantics

Previous canonicalNames of the license

#### Example

    canonicalNameHistory:
    - "Apache License 2"
    - "Apache 2.0"

#### Hints

If a license is renamed, add the old canonicalName to the history.

If two licenses are merged, add the canonicalName of the deprecated license.

canonicalNames and the canonicalNameHistory is being verified by our tests. To check if canonicalNameHistory has been added correctly run "02_IncrementalTest"

<br>

---

### `deprecated`

#### Semantics

Indicates that a license is no longer in use.

#### Example

    deprecated: true

<br>

---

### `namedEquivalence`

#### Semantics

The license represented is just a renamed copy of the referenced license.

#### Example

    namedEquivalence: MIT License

#### Hints

Used for licenses that have "only" and "any later version" iterations (that have the same license texts) - see: GNU Lesser General Public License 3.0

<br>

---

### `allowsLaterVersions`

#### Semantics

Whether the license association with this license allows for later versions of the referenced license.

#### Example

    allowsLaterVersions: true

#### Hints

Relevant/Used for licenses containing  "(or any later version)".

<br>

---

### `grants`

#### Semantics

A more detailed level of evidences.

#### Example

    grants:
        Source code delivery:
            obligations:
                Source code delivery:
                    matches:
    
                    "..."
    
        Binary delivery:
            obligations:
                Binary delivery:
                    matches:
    
                    "..."

<br>

---

### `expressiveEvidence`

#### Semantics

Indicates whether the evidence of a license is expressive (Used to escape Convention Test).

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
* "permissive" - matches scancodes category 'permissive'
* "copyleft"
* "limited copyleft"
* "weak copyleft"

<br>

---

### `baseTerms`

#### Semantics

Points to the original license.

#### Example

    baseTerms: GNU General Public License 2.0

#### Hints

Use this for constructs that enable license clustering.

For Example:

GNU General Public License 2.0 (with exceptions) is not an actual license but enables clustering all GPL 2.0 with 
exceptions. This construct uses baseTerms to point to the GPL 2.0 (required for Notice Engine)

<br>

---

### `alternativeShortNames`

#### Semantics

Alternative shortNames of the license.

#### Example

    alternativeShortNames:
    - "nova ratio AG"
    - "nova ratio"

#### Hints

Can be used to map

<br>

---

### `spdxExpression`

#### Semantics

Adds an Spdx Expression inn our own custom format.

This will be parsed and produce an SPDX Expression as defined by SPDX for use in exported documentation and such.

#### Example

    canonicalName: 
    -> consists of "" and ""
    combine the two canonical names with combiner "OR" and add "[]" around each License:
    spdxExpression: [Apache License 2.0] OR [BSD (undefined)]

#### Hints

Add only if separate licenses have an spdxIdentifier - do not add for undefined licenses

Work in progress

Use canonicalName of the license or exception with the combiner "WITH" in between.

Add square brackets "[]" around the licenses 

Add " " around the expression - otherwise the square brackets will be ercognized as something else!

Warning: spdxIdentifier and spdxExpression should never be in one yaml file at the same time. spdxExpression should be used as substitute if there is no spdxIdentifier!

<br>

---

### `oneOf`

#### Semantics

Type of evidence which enables one-of matching

Requires only one string or string group to be matched to completely match a marker.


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

- Evidences are grouped after each "matches:"
- Mainly used for markers, can be used for exceptions or modifiers
- (At least in the debugging interface) only the first match is shown
#FIXME-CONCEPT: in the debugging interface only the first match of the evidence is shown; terrible for debugging, every match should be shown

---

## Escapes

| Character | Escaping                                                                                                             |
|---|----------------------------------------------------------------------------------------------------------------------|
| " | Double quotes can be escaped using \\". Matches and exlcude can omit double quotes as these are removed for matching |
| | |

## Keyboard shorts for special characters

```
Backslash \: <Alt/Option> + <Shift> + <7>
Pipe |: <Alt> + <7>;
```

<br>

---
### `expectedSpdxMatches`

#### Semantics

Defines which term are expected when the SPDX licenses are scanned with MetaScan. MetaScan may match multiple terms.
Specifically, when templates are used in the given context. The configuration prevents the SPDX synchronization tests
to report known cases. Often, also specific additions to the license text cause such issued.

#### Example

    expectedSpdxMatches:
    - "Cryptographic Autonomy License 1.0 (combined work)"
    - "Cryptographic Autonomy License 1.0"

#### Hints

This has no implication for the internal validation procedure. The purpose is only to support the SPDX license list
synchronization.

### `expectedMatches`

#### Semantics

Supports to define the match outcome for multi-licenses. **The expected licenses that are listed must be matched.**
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

#### Hints

Please use only in consideration of `ignoreMatches` and `references` or multi-license expressions. The instruments must be used appropriately.
In the case of exceptions often `ignoreMatches` are used. This is not problematic, since the match is then compensated 
by a `combinedWith` configuration. Otherwise, `references` would be the best choice for exceptions.
Consider expectedMatches in cases where a separate multi-license (as expression) is not sensible. Use expectedMatches in cases where a license that could be standalone consists of legally relevant clauses and also lists or reproduces other licenses too.


Use the test `ScannerIntegrationTest` to verify the integrity of the `expectedMatches` *(Test can be found in: "src/test/java/org/metaeffekt/terms/metadata/scanner/ScannerIntegrationTest.java")*. After performing changes to fix mismatches, delete the affected files from "/target/scanner/analysis". This will make the test reevaluate those yamls and they shouldn't be shown in the test anymore, if the fixes work correctly.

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


#### Hints

* modifiers should include "Modifier" in their canonicalName, shortName and category. 
* modifiers should be categorised by using `type:modifier` or further specified subcategories.
* make sure to be familiar with the terms of the base license that the modifier refers to, to be able to differentiate between it being an exception or modifier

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

#### Hints

* listing the primary license as secondary license is not recommended (even if the license text makes an explicit statement)
* Only provide the immediate secondary licenses (NOT FUTURE LICENSES). Do not include any transitive information.
* You may complete and extend the list of secondary licenses with translated variants of the original secondary licenses
* Include 'or any later version' to model the secondary licenses precisely.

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

#### Hints

* Regularly review your categories with respect to consistent grouping of licenses.
* Add subcategories to differentiate different groups of licenses (e.g. CC-BY-SA) in an overall category (e.g. CC)

---

# Other Conventions
* If a license variant matches the template (base license) we do not add a separate yaml for it, but rather add the license text into the "variants" folder of the template (base license)
  * exception: if the license variant contains a unique spdx or scancode ID, a separate yaml should be created in our database, so that the unique ID of the variant can be matched separately.
#### Example   
    "BSD 3-Clause License (Protobuf)"
    
    matches base "BSD 3-Clause License"
    but contains unique ID: 
    otherIds:
      - "scancode:bsd-3-clause-open-mpi"

### `exceptions / modifiers`

#### modeling conventions

Ensure license references within exception’s or modifier's own text do not trigger a match for the referenced license (ex: `XXX Exception (GPL-2.0)`) 

→ we do not want the `GPL-2.0` to match, since the license text simply describes the exception. Only match when it contains the complete (or substantial parts of) the base license text. 

---

### `folder naming`

#### modeling conventions

The name of the folder, where the yaml is placed in, should be named after the shortName, but only in lowercase letters.

Replace the following characters when naming folders:

```
? --> undefined
```

---

### `license text naming`

#### modeling conventions

The name of the license files should be the same as the license file. The same conventions apply. See [folder naming](###-folder-naming).


---