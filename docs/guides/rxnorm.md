---
description: How to query RxNorm in Termbox with $lookup and $expand, by example, with a short reference of its term types, properties and filters.
---
# RxNorm Guide

[RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/) is the US National Library of Medicine (NLM) terminology for clinical drugs: ingredients, strengths, dose forms, brand names and packs, and the relationships between them. This guide shows how to query it in Termbox, by example.

|                |                                                        |
| -------------- | ------------------------------------------------------ |
| CodeSystem URL | `http://www.nlm.nih.gov/research/umls/rxnorm`          |
| Version        | The release date as `MMDDYYYY`, for example `12072026` |
| Codes          | RXCUIs, for example `310965`                           |

To load RxNorm into your own Termbox, take it from the [Termbox Gallery](../loading-data/gallery.md). Pin it to an exact version: RxNorm versions are dates written as `MMDDYYYY`, so they don't sort as text.

{% code title="data.yaml" %}
```yaml
sources:
  - type: gallery
    url: http://www.nlm.nih.gov/research/umls/rxnorm
    version: "12072026"
```
{% endcode %}

The examples are HTTP requests you can run as they are in a REST client, such as the VS Code REST Client or the JetBrains HTTP Client. They call [Termbox SaaS](../saas/README.md) at `https://tx.health-samurai.io/fhir`, which has RxNorm and US Core loaded, so you don't need to install anything. To run them against your own Termbox, replace the base URL. The answers shown come from RxNorm `12072026`; other releases return different codes and totals.

## How RxNorm is organized

RxNorm is one of the vocabularies of the Unified Medical Language System (UMLS) Metathesaurus, so it inherits its structure. Its concept identifiers are called RXCUIs (RxNorm Concept Unique Identifiers). Each concept (a drug name, ingredient, brand name, clinical drug and so on) has an RXCUI, a numeric value such as `608680` (*acetaminophen 160 MG [Tylenol]*).

Each concept has a term type (TTY) that reflects its role or specificity, such as ingredient, brand name or dose form (see [Appendix 5](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix5.html)). It can also have attributes (see [Appendix 4](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix4.html)) and relationships to other concepts (see [Appendix 1](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix1.html)).

Each name of a concept is an atom (RXAUI), from one source (SAB) with one term type, so a concept can have several term types.

## Look up a concept

Ask for the clinical drug `310965` with its term types, its component and its dose form:

```http
GET https://tx.health-samurai.io/fhir/CodeSystem/$lookup
    ?system=http://www.nlm.nih.gov/research/umls/rxnorm
    &code=310965
    &property=TTY
    &property=consists_of
    &property=has_dose_form
```

```json
{
  "resourceType": "Parameters",
  "parameter": [
    { "name": "code", "valueCode": "310965" },
    { "name": "display", "valueString": "ibuprofen 200 MG Oral Tablet" },
    { "name": "name", "valueString": "rxnorm" },
    { "name": "system", "valueUri": "http://www.nlm.nih.gov/research/umls/rxnorm" },
    { "name": "version", "valueString": "12072026" },
    { "name": "property", "part": [{ "name": "code", "valueCode": "TTY" }, { "name": "value", "valueString": "PSN" }] },
    { "name": "property", "part": [{ "name": "code", "valueCode": "TTY" }, { "name": "value", "valueString": "SY" }] },
    { "name": "property", "part": [{ "name": "code", "valueCode": "TTY" }, { "name": "value", "valueString": "SCD" }] },
    { "name": "property", "part": [{ "name": "code", "valueCode": "consists_of" }, { "name": "value", "valueCode": "CUI:316074" }] },
    { "name": "property", "part": [{ "name": "code", "valueCode": "has_dose_form" }, { "name": "value", "valueCode": "CUI:317541" }] }
  ]
}
```

- **`TTY`** has three values: the concept is a clinical drug (`SCD`), and it also has a prescribable name (`PSN`) and a synonym (`SY`).
- **Relationships point to other concepts**: `310965` consists of the component `316074` (ibuprofen 200 MG) and has the dose form `317541` (Oral Tablet). Their values carry a `CUI:` prefix. Write them the same way in filters: a value without the prefix matches nothing.
- Use `property=*` to get every property, and every name of the concept as a designation.

{% hint style="info" %}
The display is the concept's prescribable name (`PSN`) when it has one. For branded drugs it puts the brand first, so `209459` shows *Tylenol Extra Strength 500 MG Oral Tablet* rather than *acetaminophen 500 MG Oral Tablet [Tylenol]*. `$validate-code` accepts any of the concept's names as the display.
{% endhint %}

## Use value sets from implementation guides

Implementation guides often define RxNorm value sets with a filter on TTY. For example, the Medication Codes value set of US Core 3.1.1 (`http://hl7.org/fhir/us/core/ValueSet/us-core-medication-codes`) includes the drugs and packs a clinician can order:

```json
{ "property": "TTY", "op": "in", "value": "SCD,SBD,GPCK,BPCK,SCDG,SBDG,SCDF,SBDF" }
```

Later US Core versions bind medications to a value set published in VSAC instead.

Termbox SaaS has US Core loaded. In your own Termbox, load the guide's [package](../loading-data/npm.md) next to RxNorm:

{% code title="data.yaml" %}
```yaml
sources:
  - type: gallery
    url: http://www.nlm.nih.gov/research/umls/rxnorm
    version: "12072026"
  - type: npm
    package: hl7.fhir.us.core
    version: 3.1.1
```
{% endcode %}

Then expand the value set by its URL. `filter` searches its displays and designations, and `activeOnly` leaves out retired drugs, which otherwise appear in expansions:

```http
GET https://tx.health-samurai.io/fhir/ValueSet/$expand
    ?url=http://hl7.org/fhir/us/core/ValueSet/us-core-medication-codes
    &filter=ibuprofen%20200
    &activeOnly=true
    &count=10
```

The answer lists the drugs whose names contain "ibuprofen" and "200", such as `310965` (ibuprofen 200 MG Oral Tablet) and `310964` (ibuprofen 200 MG Oral Capsule).

## Build value sets on the fly

When the filters change from request to request, as on a multi-step order screen, send the value set in the `$expand` request. Termbox expands it without storing it.

For example, to find the brand names of drugs that contain ibuprofen:

{% stepper %}
{% step %}
**Find the ingredient.** Search the ingredients (`TTY = IN`) for "ibuprofen":

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [{ "property": "TTY", "op": "=", "value": "IN" }]
          }]
        }
      }
    },
    { "name": "filter", "valueString": "ibuprofen" },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

```json
{
  "resourceType": "ValueSet",
  "expansion": {
    "total": 1,
    "contains": [
      { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "5640", "display": "ibuprofen" }
    ]
  }
}
```

The RXCUI of ibuprofen is `5640`. `activeOnly` leaves out retired concepts, which otherwise appear in expansions.
{% endstep %}
{% step %}
**Find its brand names.** Brand names (`TTY = BN`) are linked to their ingredient by `tradename_of`. Write the ingredient as `CUI:5640`, the form `$lookup` returns. Search them for "ad":

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "BN" },
              { "property": "tradename_of", "op": "=", "value": "CUI:5640" }
            ]
          }]
        }
      }
    },
    { "name": "filter", "valueString": "ad" },
    { "name": "activeOnly", "valueBoolean": true },
    { "name": "count", "valueInteger": 10 }
  ]
}
```

```json
{
  "resourceType": "ValueSet",
  "expansion": {
    "total": 2,
    "contains": [
      { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "153010", "display": "Advil" },
      { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "900431", "display": "Addaprin" }
    ]
  }
}
```

Without the text filter, the request returns all 18 active brand names of ibuprofen.
{% endstep %}
{% endstepper %}

Add `{ "name": "property", "valueString": "*" }`, or a property name, to return properties with each code.

## Navigate the graph like RxNav

Relationships link neighbouring term types only. A clinical drug (`SCD`) has no `has_ingredient`: it consists of components (`SCDC`), and each component has an ingredient (`IN`). To reach a distant term type, follow several relationships.

Usually you know which relationship you need: the ingredients of a drug, its brand names, its dose form. Tools such as [RxNav](https://mor.nlm.nih.gov/RxNav/) also show every concept related to a drug, grouped by term type. RxNav documents which path it follows from one term type to another in its [Default Paths](https://lhncbc.nlm.nih.gov/RxNav/applications/RxNavViews.html#label:appendix) table. Follow the same paths with filters.

For example, RxNav's [related clinical drugs of Tylenol](https://rxnav.nlm.nih.gov/REST/Prescribe/rxcui/202433/related?tty=SCD) are the clinical drugs (`SCD`) related to the brand name `202433` (Tylenol):

{% stepper %}
{% step %}
**Find the path.** The Default Paths table gives `BN => SBD => SCD`.
{% endstep %}
{% step %}
**Find the relationships.** In [Appendix 1](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix1.html), a branded drug `has_ingredient` its brand name, and a clinical drug `has_tradename` its branded drugs. Remember that the filter reads from the concept you're selecting: "SBDs that `has_ingredient` Tylenol".
{% endstep %}
{% step %}
**Get the branded drugs of Tylenol.**

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "SBD" },
              { "property": "has_ingredient", "op": "=", "value": "CUI:202433" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

This returns 8 branded drugs, among them `209459` (Tylenol Extra Strength 500 MG Oral Tablet) and `828557` (Tylenol Junior 160 MG Chewable Tablet). Without `activeOnly`, it also returns 8 retired ones.

`$lookup` of `202433` with `property=ingredient_of` also lists these branded drugs, but mixed with 16 other active concepts (branded components, dose forms and dose form groups) and 14 retired ones. The expansion selects only what you ask for.
{% endstep %}
{% step %}
**Get the clinical drugs of those branded drugs.** Pass the codes from the previous step with `in`:

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "SCD" },
              {
                "property": "has_tradename",
                "op": "in",
                "value": "CUI:1243440,CUI:1738139,CUI:209387,CUI:209459,CUI:2178758,CUI:2374361,CUI:828555,CUI:828557"
              }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

```json
{
  "resourceType": "ValueSet",
  "expansion": {
    "total": 8,
    "contains": [
      { "code": "1148399", "display": "acetaminophen 650 MG 8HR Extended Release Oral Tablet" },
      { "code": "198436", "display": "acetaminophen 325 MG Oral Capsule" },
      { "code": "198440", "display": "acetaminophen 500 MG Oral Tablet" },
      { "code": "2178755", "display": "acetaminophen 160 MG Oral Powder" },
      { "code": "2374360", "display": "acetaminophen 500 MG Oral Powder" },
      { "code": "307668", "display": "acetaminophen 160 MG in 5 mL Oral Suspension" },
      { "code": "313782", "display": "acetaminophen 325 MG Oral Tablet" },
      { "code": "313820", "display": "acetaminophen 160 MG Chewable Tablet" }
    ]
  }
}
```

(`system` is left out of each entry here for brevity.)
{% endstep %}
{% endstepper %}

## More filter examples

Each request selects active concepts with a different filter.

{% tabs %}
{% tab title="Drug by NDC" %}
The clinical drug with NDC `00113060478`:

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "NDC", "op": "=", "value": "00113060478" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

This returns one concept, `310965` (ibuprofen 200 MG Oral Tablet).
{% endtab %}
{% tab title="Branded versions" %}
The branded drugs of `310965` (ibuprofen 200 MG Oral Tablet):

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "SBD" },
              { "property": "tradename_of", "op": "=", "value": "CUI:310965" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

This returns 8 branded drugs, such as `153008` (Advil 200 MG Oral Tablet) and `201126` (Motrin IB 200 MG Oral Tablet).
{% endtab %}
{% tab title="Same strength" %}
The clinical drugs made of the component `316074` (ibuprofen 200 MG), alone or combined with other ingredients:

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "SCD" },
              { "property": "consists_of", "op": "=", "value": "CUI:316074" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

This returns 16 clinical drugs, such as `310965` (ibuprofen 200 MG Oral Tablet) and `858770` (HYDROcodone bitartrate 2.5 MG / ibuprofen 200 MG Oral Tablet).
{% endtab %}
{% tab title="Dose form" %}
The clinical drugs in the dose form `370674` (ibuprofen Oral Tablet). `isa` matches only the direct members:

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "SCD" },
              { "property": "isa", "op": "=", "value": "CUI:370674" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true }
  ]
}
```

This returns 6 clinical drugs, from `198405` (ibuprofen 100 MG Oral Tablet) to `197807` (ibuprofen 800 MG Oral Tablet).
{% endtab %}
{% tab title="Prescribable" %}
Clinical drugs in the Current Prescribable Content subset, 10 at a time:

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "TTY", "op": "=", "value": "SCD" },
              { "property": "PRESCRIBABLE", "op": "=", "value": "true" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true },
    { "name": "count", "valueInteger": 10 }
  ]
}
```

`expansion.total` gives the size of the subset: about 12,000 clinical drugs.
{% endtab %}
{% tab title="Semantic type and source" %}
Concepts with the semantic type Clinical Drug (`T200`) that the Micromedex source (`MMSL`) also covers, 10 at a time:

```http
POST https://tx.health-samurai.io/fhir/ValueSet/$expand
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "valueSet",
      "resource": {
        "resourceType": "ValueSet",
        "compose": {
          "include": [{
            "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
            "filter": [
              { "property": "STY", "op": "=", "value": "T200" },
              { "property": "SAB", "op": "=", "value": "MMSL" }
            ]
          }]
        }
      }
    },
    { "name": "activeOnly", "valueBoolean": true },
    { "name": "count", "valueInteger": 10 }
  ]
}
```

`expansion.total` gives about 18,000 concepts.
{% endtab %}
{% endtabs %}

## Reference

Termbox follows [Using RxNorm with HL7 Standards](https://terminology.hl7.org/en/RxNorm.html), the HL7 page on RxNorm.

### Term types

The term types used most in queries:

| TTY             | Meaning                                           | Example                      |
| --------------- | ------------------------------------------------- | ---------------------------- |
| `IN`            | Ingredient                                        | ibuprofen                    |
| `BN`            | Brand name                                        | Advil                        |
| `SCDC`          | Clinical drug component: ingredient and strength  | ibuprofen 200 MG             |
| `SCD`           | Clinical drug: ingredient, strength and dose form | ibuprofen 200 MG Oral Tablet |
| `SBD`           | Branded drug                                      | Advil 200 MG Oral Tablet     |
| `SCDF` / `SCDG` | Clinical dose form / dose form group              | ibuprofen Oral Tablet / Pill |
| `GPCK` / `BPCK` | Generic / branded pack                            |                              |

`PSN`, `SY` and `TMSY` are names, not kinds of drug: `TTY = PSN` selects clinical drugs, branded drugs and packs together. The full list is in [Appendix 5](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix5.html).

### Properties and filters

| Property                                                         | Filter operators    | Value                                                                       |
| ---------------------------------------------------------------- | ------------------- | --------------------------------------------------------------------------- |
| `TTY`                                                            | `=`, `in`           | A term type, such as `SCD`                                                  |
| Relationships, such as `has_ingredient`, `tradename_of` or `isa` | `=`, `in`           | `CUI:<rxcui>`. Listed in [Appendix 1](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix1.html) |
| `NDC` and the drug attributes, such as `RXN_AVAILABLE_STRENGTH`  | `=`, `in`, `exists` | The attribute value. Listed in [Appendix 4](https://www.nlm.nih.gov/research/umls/rxnorm/docs/appendix4.html) |
| `PRESCRIBABLE`                                                   | `=`                 | `true` for the Current Prescribable Content subset                          |
| `STY`                                                            | `=`, `in`           | A semantic type, such as `T200` (Clinical Drug)                             |
| `SAB`                                                            | `=`, `in`           | A source that also covers the concept, such as `MMSL`                       |
| `inactive`                                                       | `=`                 | `true` for retired concepts                                                 |

For `in`, separate the values with commas.

### Retired codes

RxNorm never deletes a code. Retired concepts stay in Termbox as inactive, so `$lookup` and `$validate-code` still recognize old codes in your data. They also appear in expansions: add `activeOnly=true` to leave them out.

### No hierarchy

RxNorm defines no subsumption, so the hierarchy filters such as `is-a` and `descendent-of` don't navigate it: `is-a` returns only the code itself. Follow relationships instead, such as `isa`, which links a clinical drug to its dose form and dose form group.

### All RxNorm codes

`http://www.nlm.nih.gov/research/umls/rxnorm/vs` is the value set of all RxNorm codes. To choose a version, add `|<version>` to the URL in `$expand`, or pass `valueSetVersion` in `$validate-code`:

```http
GET https://tx.health-samurai.io/fhir/ValueSet/$validate-code
    ?url=http://www.nlm.nih.gov/research/umls/rxnorm/vs
    &valueSetVersion=12072026
    &system=http://www.nlm.nih.gov/research/umls/rxnorm
    &code=310965
```

## See also

- [Using RxNorm with HL7 Standards](https://terminology.hl7.org/en/RxNorm.html)
- [RxNorm technical documentation](https://www.nlm.nih.gov/research/umls/rxnorm/docs/index.html)
- [ValueSet/$expand](../standard-operations/valueset-expand.md)
- [CodeSystem/$lookup](../standard-operations/codesystem-lookup.md)
