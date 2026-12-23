# Da Vinci Unsolicited Notifications Implementation Guide

Source for the HL7 FHIR R4 Da Vinci Unsolicited Notifications Implementation Guide (IG), sponsored by the HL7 Infrastructure and Messaging (INM) Work Group. The guide was originally named "Da Vinci Alerts"; the canonical base, package ID, repository name, and Zulip stream keep that name.

- Published guide: <http://hl7.org/fhir/us/davinci-alerts/> (version history: <http://hl7.org/fhir/us/davinci-alerts/history.html>)
- Continuous integration (CI) build: <http://build.fhir.org/ig/HL7/davinci-alerts/branches/master/index.html>

## Status

The current version is 1.1.0 (STU 1.1). The STU period ends in March 2027, and the Da Vinci Project Management Office (PMO) has paused work on this guide for 2027. The options under discussion (let the STU expire, request an extension, reballot, or withdraw) are in the Zulip topic [Community Input on Future of Notifications IG](https://chat.fhir.org/#narrow/channel/205917-Da-Vinci-Alerts/topic/Community.20Input.20on.20Future.20of.20Notifications.20IG).

## Building

The guide is built with SUSHI and the HL7 IG Publisher. The last maintenance build (December 2026) used IG Publisher 3.0.11, SUSHI 3.21.1, and the `hl7.davinci.template#current` template.

1. Run SUSHI from the repository root: `sushi .`
2. Run the IG Publisher: `java -jar publisher.jar -ig ig.ini`
3. Review `output/qa.html`.

The repository has no FHIR Shorthand (FSH) source. SUSHI only generates the ImplementationGuide resource, the menu, and supporting files from `sushi-config.yaml` into `fsh-generated/`.

**The CI build does not run SUSHI.** It builds from the committed `fsh-generated/` folder. After any change to `sushi-config.yaml`, run SUSHI and commit `fsh-generated/`, and regenerate the page data copy of the ImplementationGuide resource:

```sh
yq -p=json -o=yaml fsh-generated/resources/ImplementationGuide-hl7.fhir.us.davinci-alerts.json > input/data/ig.yml
```

The CI build also rejects page sources that start with `<`: it copies each page's markdown source to the output root and refuses any such file it could mistake for HTML. A local build does not perform this check.

Build output is not committed: `output/`, `temp/`, `template/`, `input-cache/`, and the files the build writes to the repository root (`FHIR-us-davinci-alerts.xml`, `ImplementationGuide-*.json`, `Requirements-fromNarrative.json`).

### Expected QA

As of December 2026 the QA report shows 6 errors and 1 warning, local and CI alike:

- 4 errors on `ImplementationGuide.dependsOn` for the US Core 6.1.0 and 3.1.1 dependencies. The configuration matches the Da Vinci CDex guide. Changing the dependency `uri` to the `v610`/`v311` canonical clears these errors but makes the IG Publisher check, and fail to resolve, every link into US Core 3.1.1.
- 2 errors: the ADT Notification Condition profile binds `Condition.code` as preferred, while US Core 3.1.1 and 6.1.0 require extensible.
- 1 warning: the IG Publisher proposes a revised Jira specification file (see below).

### Suppressed messages

`input/ignoreWarnings.txt` suppresses reviewed warnings and information messages. Each group has a numbered comment explaining it.

- Copy messages from `output/qa.txt`, not `output/qa-eslintcompact.txt`. Matching is on a prefix of the message.
- `%` is a wildcard. A leading `%` matches any prefix; a trailing `%` covers a varying tail such as version numbers.
- Messages about a page need the severity and the `en/` page path, for example `INFORMATION: en/guidance.html: ...`.
- Errors are never suppressed; a matching entry only attaches its comment to the error.
- After a build, check the "Suppressed Messages" section of `output/qa.html`. An entry showing `(0 uses)` matched nothing in that build. Confirm against a CI build before deleting one.

### Jira specification file

The IG Publisher writes `FHIR-us-davinci-alerts.xml` to the repository root on every build. It is a proposed update to the guide's Jira specification file, whose master copy is `xml/FHIR-us-davinci-alerts.xml` in [HL7/JIRA-Spec-Artifacts](https://github.com/HL7/JIRA-Spec-Artifacts). To update Jira's lists of versions, artifacts, and pages, submit the proposed file as a pull request to that repository.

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

Keep grouping descriptions in `sushi-config.yaml` to plain text: the template's artifacts table displays them as raw text, so markdown (bold, lists, tables) appears unformatted.

The FHIR Artifacts menu links to the artifacts page by group position (`artifacts.html#1` through `#7`), because the template defines numbered anchors only. Renumber these links, and the matching references in `input/includes/link-list.md`, if a grouping is added or reordered.

## Open Items

- [FHIR-50801](https://jira.hl7.org/browse/FHIR-50801): allow `MessageHeader.response`, or add a response MessageHeader profile.
- The `MessageHeader.event` code system is being reviewed against HL7 terminology policy. A reballot requires replacing it; the likely replacement is the HL7 V2 event type codes (Table 0003).
- The `Condition.code` binding strength and the US Core dependency errors described under Expected QA.

## Support and Engagement

- Discussion: Zulip stream [#Da Vinci Alerts](https://chat.fhir.org/#narrow/channel/205917-Da-Vinci-Alerts)
- Project page: <https://confluence.hl7.org/pages/viewpage.action?pageId=51225442>
- Implementer support: <https://confluence.hl7.org/display/DVP/Notifications+Implementer+Support>
- Jira: [Specification dashboard](https://jira.hl7.org/secure/Dashboard.jspa?selectPageId=11905); change requests through the "Propose a Change" link at the bottom of any page of the guide
- CI build progress: Zulip [committers/notification](https://chat.fhir.org/#narrow/stream/179297-committers.2Fnotification/topic/ig-build); build log at <http://build.fhir.org/ig/HL7/davinci-alerts/branches/master/build.log>
