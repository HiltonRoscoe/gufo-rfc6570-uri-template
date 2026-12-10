# Clause-to-phase map

RFC 6570, March 2012. URI Template. Proposed Standard. No erratum is in force. The tracked copy is `references/rfc6570.txt`.

The citation graph in HiltonRoscoe/formalize-everything records the normative references below for `https://www.rfc-editor.org/rfc/rfc6570`. BCP 14 is the RFC 2119 entry. BCP 166 is the RFC 6365 entry. ISO/IEC 10646 is recorded from the UTF-8 reference title; this RFC states no separate date for it.

## How this ontology refers to others

Rows decided before the axioms. The same text is in the comment of `ontology/foundational.ttl`. Edition mismatches are individuals in `ontology/references.ttl`, which imports `https://hiltonroscoe.com/ns/gufo/citation#`. The reasoned spine does not.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | — | `http://purl.org/nemo/gufo#` | Import. Not a reference-table row. |
| markup | — | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Publication, formal language, constraint, violation, amends, and alignsWith. Not a reference-table row. |
| RFC 3986 | STD 66, January 2005 | `https://hiltonroscoe.com/ns/gufo/uri#`, RFC 3986, STD 66, January 2005 | T5. Editions match. Import and use `uri:URI`. No second URI class. A template is not a URI: the identifier axiom is false. Disjoint. `markup:alignsWith` is in `ontology/alignment.ttl`. The template grammar is not `uri:UriSyntax`. |
| RFC 3987 | January 2005 | `https://hiltonroscoe.com/ns/gufo/iri#`, January 2005 | T4. Editions match. The IRI conversion stays in that ontology. Not an import. No IRI class here. |
| RFC 5234 | STD 68, January 2008 | `https://hiltonroscoe.com/ns/gufo/abnf#`, that edition | T4. That ontology says later specifications cite it and do not re-axiomatize the notation. The template grammar is not the ABNF metalanguage. Not an import. |
| RFC 3629 | STD 63, November 2003 | `https://hiltonroscoe.com/ns/gufo/utf8#`, that edition | T4. Editions match. The octet transform is recorded. Not an import. No octet class. |
| RFC 6365 | BCP 166, September 2011 | none | T4. Terminology. No classes. |
| RFC 2119 | BCP 14, March 1997 | `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels`, BCP 14 (RFC 2119 as clarified by RFC 8174) | T2. Citation record. The spine does not import the requirement-level module. |
| UAX #15 | April 2003 | `https://hiltonroscoe.com/ns/gufo/uax15#`, revision 58, 2026-08-12, Unicode 18.0.0 | T2. Citation record. Not an import. Normalization is recorded. |
| Unicode 6.0.0 | 2011 | none (`gufo-unicode-core` has no ontology) | T4. No character-code class. |
| ANSI X3.4-1986 | 1986 | none | T4. |
| ISO/IEC 10646 | no separate date in this RFC | none | T4. The graph records it from the UTF-8 title. |

OpenSearch, UPU S42, WADL, and WSDL are informative. They are not incorporated.

`uritemplate:UriTemplateSyntax` narrows `markup:FormalLanguage`. No owner axiom is false of this class.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl`, `ontology/alignment.ttl` | Every leaf below. Encoded terms are the template, the grammar, the expression, the variable, the operator set, the level set, and the two modifiers. Expansion rewrites are recorded. |

Section 1 and section 6 have no normative opening, so they are not leaves. Appendix A is a leaf the text extractor does not number; the manifest still lists it.

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`.

## Leaves

| Leaf | Status | Term or rationale |
|---|---|---|
| 1.1 Overview | encoded | `uritemplate:UriTemplate` |
| 1.2 Levels and Expression Types | encoded | `uritemplate:ExpressionOperator`, introduced at a `uritemplate:TemplateLevel` |
| 1.3 Design Considerations | recorded | Comparisons and a single-pass implementation. No requirement keyword and no production. |
| 1.4 Limitations | encoded | `uritemplate:UriTemplate` is disjoint with `uri:URI` |
| 1.5 Notational Conventions | recorded | RFC 2119 keyword convention. T2 record. Not a template class. |
| 1.6 Character Encoding and Unicode Normalization | recorded | Code-point scan and UTF-8 percent-encoding. OWL 2 DL does not state that transform. |
| 2 Syntax | encoded | `uritemplate:UriTemplateSyntax` |
| 2.1 Literals | recorded | Code-point alternation. `uritemplate:Literal` names the copied character. |
| 2.2 Expressions | encoded | `uritemplate:Expression` and the closed operator set |
| 2.3 Variables | encoded | `uritemplate:Variable`. `uritemplate:hasValue` is functional. |
| 2.4 Value Modifiers | encoded | `uritemplate:ValueModifier` |
| 2.4.1 Prefix Values | encoded | `uritemplate:PrefixModifier`. The reasoned range is a positive integer. The production ceiling below 10000 is that definition; the character cut is not axiomatized. |
| 2.4.2 Composite Values | encoded | `uritemplate:ExplodeModifier` |
| 3 Expansion | recorded | The value is formed before the scan. OWL 2 DL does not state the scan or the partial error result. |
| 3.1 Literal Expansion | recorded | Copy or UTF-8 percent-encoding. |
| 3.2 Expression Expansion | encoded | An expression is disjoint with a template, so it does not contain an expression. |
| 3.2.1 Variable Expansion | recorded | Undefined values and the percent-sign filter. The static value is `uritemplate:hasValue`. |
| 3.2.2 through 3.2.9 | recorded | Each operator's substitution. The operator individual is in the spine. |
| 4 Security Considerations | recorded | URI security considerations and who supplies the template and the values. |
| 5 Acknowledgments | recorded | Contributor names. No construct. |
| 6.1 Normative References | recorded | The rows in this map. |
| 6.2 Informative References | recorded | Not incorporated. |
| A Implementation Hints | recorded | Non-normative scan and operator table. |

## Type / token

`uritemplate:UriTemplate` is the type. `uritemplate:sampleTemplate` is one token. The grammar is one abstract individual, `uritemplate:level4Syntax`. The publication `uritemplate:rfc6570` defines that individual. A URI token is `uritemplate:sampleUri`, an individual of the imported class `uri:URI`.

## Lock

For every row above, the competency catalog asks the positive and negative questions. A template individual is an abstract individual. It is not a URI and not an object. The grammar is a formal language and is not the URI grammar. Fragment expansion is introduced at level 2.
