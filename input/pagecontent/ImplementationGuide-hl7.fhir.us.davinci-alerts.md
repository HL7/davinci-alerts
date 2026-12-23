{% assign ig-resource1 = 'ImplementationGuide-' | append: site.data.fhir.ig.id %}  
{% assign ig-resource2 = 'ImplementationGuide/' | append: site.data.fhir.ig.id %}


|||
|---|---|
|*Official URL*: {{ site.data.fhir.ig.url }}|*Version*: {{ site.data.fhir.ig.version }}|
|*NPM package name*: {{ site.data.fhir.packageId }}|*ComputableName*: {{ site.data.fhir.ig.name }}|
|*Copyright/Legal*: Used by permission of HL7 International, all rights reserved Creative Commons License|Standards status: {{ site.data.resources[ig-resource2].status.standards-status }}<br />Maturity Level: {{ site.data.resources[ig-resource2].status.fmm }}
{:.grid}

{{ site.data.fhir.ig.description }}

- [XML]({{ig-resource1}}.xml)
- [JSON]({{ig-resource1}}.json)

### Cross Version Analysis

{% capture cross-version-analysis %}{% include cross-version-analysis-en.xhtml %}{% endcapture %}{{ cross-version-analysis | remove: '<p>' | remove: '</p>'}}

### IG Dependencies

This IG Contains the following dependencies on other IGs.

{% include dependency-table-en.xhtml %}

### Global Profiles

{% include globals-table-en.xhtml %}

### Copyrights

{% capture ip-statement %}{% include ip-statements-en.xhtml %}{% endcapture %}

{{ ip-statement | remove: '<p>' | remove: '</p>'}}
