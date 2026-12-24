# Da Vinci Unsolicited Notifications Implementation Guide

Source for the HL7 FHIR R4 Da Vinci Unsolicited Notifications Implementation Guide (IG), sponsored by the HL7 Infrastructure and Messaging (INM) Work Group. The guide was originally named "Da Vinci Alerts"; the canonical base, package ID, repository name, and Zulip stream keep that name.

- Published guide: <http://hl7.org/fhir/us/davinci-alerts/> (version history: <http://hl7.org/fhir/us/davinci-alerts/history.html>)
- Continuous integration (CI) build: <http://build.fhir.org/ig/HL7/davinci-alerts/branches/master/index.html>

## Status

The current version is 1.1.0 (STU 1.1). The STU period ends in March 2027, and the Da Vinci Project Management Office (PMO) has paused work on this guide for 2027. The options under discussion (let the STU expire, request an extension, reballot, or withdraw) are in the Zulip topic [Community Input on Future of Notifications IG](https://chat.fhir.org/#narrow/channel/205917-Da-Vinci-Alerts/topic/Community.20Input.20on.20Future.20of.20Notifications.20IG). The rationale for a two-year extension is on the Confluence page [2027 STU Extension Rationale](https://confluence.hl7.org/spaces/DVP/pages/515413820/2027+STU+Extension+Rationale).

## Building

The guide is built with SUSHI and the HL7 IG Publisher. The last maintenance build (December 2026) used IG Publisher 3.0.11, SUSHI 3.21.1, and the `hl7.davinci.template#current` template.

1. Run the IG Publisher from the repository root: `java -jar publisher.jar -ig ig.ini`. It runs SUSHI first.
2. Review `output/qa.html`.

The repository has no FHIR Shorthand (FSH) source. SUSHI only generates the ImplementationGuide resource, the menu, and supporting files from `sushi-config.yaml` into `fsh-generated/`, which is not committed.

The IG Publisher runs SUSHI itself when an `input/fsh/` folder exists, so the CI build runs SUSHI on every build. `input/fsh/README.md` is a placeholder that keeps that folder in git; do not delete it. A change to `sushi-config.yaml` needs no regeneration step: pages read the guide's id, version, URL, name, and description from `site.data.fhir`, which the IG Publisher fills in from the generated ImplementationGuide resource.

Earlier versions authored the artifacts in YAML, converted them to JSON before each build, and committed `fsh-generated/`, so the CI build did not run SUSHI. The YAML sources have been removed and the JSON in `input/resources/` and `input/examples/` is now edited directly.

`oids.ini` at the repository root holds the OID assigned to each resource. The IG Publisher maintains it; commit it whenever a build changes it, so that OIDs stay stable.

Build output is not committed: `output/`, `temp/`, `template/`, `input-cache/`, and the files the build writes to the repository root (`FHIR-us-davinci-alerts.xml`, `ImplementationGuide-*.json`, `Requirements-fromNarrative.json`).

### Expected QA

As of December 2026 the QA report shows 6 errors and 1 warning, local and CI alike:

- 4 errors on `ImplementationGuide.dependsOn` for the US Core 6.1.0 and 3.1.1 dependencies. The configuration matches the Da Vinci CDex guide. Changing the dependency `uri` to the `v610`/`v311` canonical clears these errors but makes the IG Publisher check, and fail to resolve, every link into US Core 3.1.1.
- 2 errors: the ADT Notification Condition profile inherits a preferred binding on `Condition.code` from its US Core 7.0.0 base, but claims compliance (`compliesWithProfile`) with the US Core 3.1.1 and 6.1.0 profiles, which require extensible. See [FHIR-60537](https://jira.hl7.org/browse/FHIR-60537).
- 1 warning: the IG Publisher proposes a revised Jira specification file (see below).

### Suppressed messages

`input/ignoreWarnings.txt` suppresses reviewed warnings and information messages. Each group has a numbered comment explaining it.

- Copy messages from `output/qa.txt`, not `output/qa-eslintcompact.txt`. Matching is on a prefix of the message.
- `%` is a wildcard. A leading `%` matches any prefix; a trailing `%` covers a varying tail such as version numbers.
- Messages about a page need the severity and the `en/` page path, for example `INFORMATION: en/guidance.html: ...`.
- Errors are never suppressed; a matching entry only attaches its comment to the error.
- After a build, check the "Suppressed Messages" section of `output/qa.html`. An entry showing `(0 uses)` matched nothing in that build. Confirm against a CI build before deleting one.

### Jira specification file

The IG Publisher writes `FHIR-us-davinci-alerts.xml` to the repository root on every build. It is a proposed update to the guide's Jira specification file and is not committed here. For how to use it, see the [HL7/JIRA-Spec-Artifacts README](https://github.com/HL7/JIRA-Spec-Artifacts/blob/master/README.md).

### Known undocumented build issues

These IG Publisher and template behaviors are not documented elsewhere, and a local build reports none of them.

- **Page sources that start with `<`:** the CI build rejects them. It copies each page's markdown source to the output root and refuses any such file it could mistake for HTML. A local build does not perform this check.
- **Grouping descriptions:** keep the grouping descriptions in `sushi-config.yaml` to plain text. The template's artifacts table displays them as raw text, so markdown (bold, lists, tables) appears unformatted.
- **Artifacts page anchors:** the FHIR Artifacts menu links to the artifacts page by group position (`artifacts.html#1` through `#7`), because the template defines numbered anchors only. Renumber these links, and the matching references in `input/includes/link-list.md`, if a grouping is added or reordered.

## Where Things Live

| Content | Location |
|---|---|
| Narrative pages | `input/pagecontent/` |
| Profile introduction text | `input/pagecontent/StructureDefinition-*-intro.md` |
| Profiles, value sets, code system, ConceptMap, CapabilityStatements (JSON, edited directly) | `input/resources/` |
| Example Bundles (JSON, edited directly) | `input/examples/` |
| Example names and descriptions | `resources:` block in `sushi-config.yaml` |
| Groupings, pages, menu, and dependencies | `sushi-config.yaml` |
| Page includes | `input/includes/` |
| Direct ADT mapping table shown on the Use Case page | `input/data/DirectToDaVinciMap.csv` |
| Direct ADT mapping workbook (published download) | `input/images/tables/DirectToDaVinciMap.xlsx` |
| Suppressed QA messages | `input/ignoreWarnings.txt` |

The Direct ADT mapping files and the ConceptMap were first generated by Python notebooks that are no longer kept in this repository. Edit the committed files directly:

- `input/resources/conceptmap-direct-alerts.json`: the equivalence values were reviewed by hand. Regenerating the ConceptMap from the workbook would reset every mapping to `equivalent`. Keep the workbook's Equivalence column in step with the ConceptMap.
- `input/data/DirectToDaVinciMap.csv`: the source of the Use Case mapping table.

## Open Items

- [FHIR-50801](https://jira.hl7.org/browse/FHIR-50801): allow `MessageHeader.response`, or add a response MessageHeader profile.
- [FHIR-60538](https://jira.hl7.org/browse/FHIR-60538): replace the `MessageHeader.event` code system with HL7 V2 event type codes (Table 0003). A reballot requires this change.
- [FHIR-60537](https://jira.hl7.org/browse/FHIR-60537): limit the US Core dependencies to 6.1.0, or 6.1.0 and 9.0.0. The change should clear the `Condition.code` binding errors and the `dependsOn` errors described under Expected QA.
- Direct ADT mapping form (no tracker; for a reballot). The value mapping is a ConceptMap, which fits code-to-code translation. The element mapping (V2 field to FHIR element) is only a narrative table built from `input/data/DirectToDaVinciMap.csv`, so it is not computable. Options for a reballot:
  - Keep the ConceptMap for values. Three groups (patient class S and V, provider role TF) have no `source` system and cannot be used for translation; give them source systems or move those codes to comments. The `DSM` entry is an element mapping (to the US Core Direct extension) recorded as `unmatched`; move it to the element mapping.
  - Make the element mapping computable with `ElementDefinition.mapping` on the profiles this guide owns. Patient, Practitioner, Location, and other resources use US Core profiles directly, so their rows stay in the table.
  - Consider citing the HL7 V2-to-FHIR ADT mappings and documenting only the DirectTrust differences.
  - A logical model of the DirectTrust message models another body's specification and drifts when it changes; build one only at DirectTrust's request. A StructureMap (executable transform) needs a V2 source model, test messages, and ongoing maintenance, and is out of scope for this guide.
  - FHIR-60538 changes the target of the LOINC event group, so rework the mapping together with that tracker.

## Support and Engagement

- Discussion: Zulip stream [#Da Vinci Alerts](https://chat.fhir.org/#narrow/channel/205917-Da-Vinci-Alerts)
- Project page: <https://confluence.hl7.org/pages/viewpage.action?pageId=51225442>
- Implementer support: <https://confluence.hl7.org/display/DVP/Notifications+Implementer+Support>
- Jira: [Specification dashboard](https://jira.hl7.org/secure/Dashboard.jspa?selectPageId=11905); change requests through the "Propose a Change" link at the bottom of any page of the guide
- CI build progress: Zulip [committers/notification](https://chat.fhir.org/#narrow/stream/179297-committers.2Fnotification/topic/ig-build); build log at <http://build.fhir.org/ig/HL7/davinci-alerts/branches/master/build.log>
