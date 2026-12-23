# input/fsh

This IG has no FHIR Shorthand (FSH) source. Profiles, terminology, and CapabilityStatements are JSON in `input/resources/`; examples are JSON in `input/examples/`.

This file exists so the `input/fsh/` folder is present in git. The IG Publisher runs SUSHI only when that folder exists, and SUSHI generates the ImplementationGuide resource and menu from `sushi-config.yaml` into `fsh-generated/` (not committed).
