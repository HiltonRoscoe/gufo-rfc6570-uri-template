# gUFO-URI Template

A gUFO specification ontology of RFC 6570. Namespace `https://hiltonroscoe.com/ns/gufo/uritemplate#`. Turtle prefix `uritemplate`.

The ontology modules, the clause map, and the competency questions are CC BY 4.0. See `LICENSE`. The file `references/rfc6570.txt` remains under the IETF Trust Legal Provisions.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

RFC 6570, March 2012, URI Template. No erratum is in force. The tracked copy is `references/rfc6570.txt`.

Normative references are the ones the citation graph in HiltonRoscoe/formalize-everything records for this RFC. The decision for each one is `docs/clause-map.md`. The spine imports `https://hiltonroscoe.com/ns/gufo/uri#` and uses `uri:URI`. It does not declare a second URI class. A template is not a URI. Edition mismatches for UAX #15 (April 2003) and RFC 2119 (March 1997) are in `ontology/references.ttl`. That module imports `https://hiltonroscoe.com/ns/gufo/citation#`. The reasoned spine does not.

The catalog mark for the tracked text is free-to-copy. The archetype copyright value is `original`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

`uritemplate:UriTemplate` is the template, an abstract individual, disjoint with `uri:URI`. `uritemplate:UriTemplateSyntax` is the grammar, a formal language, aligned with `uri:UriSyntax` and not a subclass of it. `uritemplate:Expression` is a brace-delimited part and is not itself a template. Operators are a closed set. Prefix and explode are the two modifiers.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import. The sibling checkout `../gufo-rfc3986-uri` supplies the URI import. `ci/upstream.lock` names those repositories at `main`. It does not pin a SHA.

Definitions in the Turtle are original wording. `uritemplate:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/rfc6570.txt          pinned edition
ontology/foundational.ttl       spine. Imports gUFO, markup, and the URI ontology
ontology/alignment.ttl          markup:alignsWith for the template and the grammar
ontology/references.ttl         T2 citation records. Not loaded by the reasoned spine
ontology/foundational-abox.ttl  examples, including one imported URI
ontology/clauses.ttl            leaf manifest
ontology/coverage.ttl           one Coverage- entry per leaf
ontology/extracted-manifest.txt re-extraction of references/
ontology/provisions.tsv         requirement rows from that extraction
cq/                             competency-question catalog the gate executes
docs/clause-map.md              clause to phase map, written before the axioms
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The clause map names every leaf. Expansion rewrites are recorded because OWL 2 DL does not state the character scan. Do not add a `gufo:Kind` of `gufo:Object`.

## Event-B

This ontology stays in OWL. No Event-B machine is committed. A machine would be Camille text, and Rodin XML would be a build product. The expansion procedure rewrites characters, octets, and percent-encodings. Those steps are the recorded leaves. The spine does not declare them as classes, so there is no behavior to refine. gUFO-markup has no Event-B model. The imported URI ontology does not declare the components an expansion would change.
