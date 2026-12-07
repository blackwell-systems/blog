---
title: "Treating a Technical Book Like a Software System"
date: 2026-12-06
draft: true
tags: ["bibliomatics", "publication-engineering", "technical-writing", "technical-publishing", "go", "golang", "standard-library", "developer-tools", "open-source", "asciidoc", "software-engineering", "reproducible-builds", "documentation", "testing", "continuous-integration", "api-coverage", "code-examples", "technical-editing", "quality-assurance", "pdf", "knowledge-graphs", "provenance", "engineering-practices"]
categories: ["architecture", "tools", "open-source"]
description: "How Bibliomatics helps us engineer a large Go standard library reference through executable examples, API coverage, verified claims, and reproducible builds."
summary: "A production case study in treating a technical reference as a versioned engineering artifact. What Bibliomatics makes easier, what still requires editorial judgment, and why verification becomes increasingly important as a manuscript grows."
---

I am writing a reference book on the Go standard library. The current estimate is somewhere between 1,500 and 2,000 printed pages, although the size is a consequence of the material rather than a target.

The difficult part of this project is maintaining the relationships between everything on those pages.

A chapter on buffered I/O depends on an earlier explanation of stream contracts. That explanation depends on the reader understanding interfaces, slice ownership, errors and partial progress. The examples need to behave as described. The API references need to correspond to the version of Go being taught. The index needs to lead to the right material after the chapter has been revised and repaginated.

Each relationship is manageable in isolation. Maintaining them across a large reference work is an engineering problem.

I built [Bibliomatics](https://github.com/blackwell-systems/bibliomatics), an open-source publication engineering toolkit, to make those relationships explicit and verifiable. The standard library book has become a practical test of that approach.

This article describes how we are using it, the problems it has removed from the writing process, and the problems that still belong to the author.

## A publication has dependencies

Software engineers are accustomed to working with systems whose parts depend on other parts. We have compilers, tests, dependency graphs, build systems and version control to help us understand those relationships.

A substantial technical manuscript has a comparable structure, even if the individual dependencies are less obvious.

Consider a section explaining a buffered reader. It might depend on a prior definition of an interface, an executable example that demonstrates read-ahead, a test of logical consumption, an authoritative API contract, a figure illustrating which bytes are buffered, and a cross-reference to an earlier discussion of slice ownership.

If the example changes, the surrounding explanation may need to change. If the section moves, the index must follow it. If we change the supported language version, some technical assertions may need to be reviewed again.

{{< mermaid >}}
flowchart TB
    subgraph material["Publication inputs"]
        S["Manuscript sections"]
        E["Executable examples"]
        C["Concepts and prerequisites"]
        A["API inventory and selected scope"]
    end
    subgraph checks["Verification"]
        P["Semantic document analysis"]
        T["Example execution"]
        R["Coverage and editorial checks"]
    end
    subgraph artifacts["Publication artifacts"]
        I["Indexes and references"]
        F["Rendered pages"]
        V["Verification reports"]
    end
    S --> P
    E --> T
    C --> P
    A --> R
    P --> R
    P --> I
    T --> V
    R --> V
    S --> F
    I --> F
    style material fill:#3A4A5C,stroke:#6b7280,color:#f0f0f0
    style checks fill:#3A4C43,stroke:#6b7280,color:#f0f0f0
    style artifacts fill:#4C4538,stroke:#6b7280,color:#f0f0f0
{{< /mermaid >}}

These dependencies exist whether or not the publishing tools know about them. If they exist only in an author's memory, every revision requires the author to reconstruct some portion of the system.

Bibliomatics gives us a way to represent a useful subset of them as structured data alongside the manuscript. It does not infer every semantic relationship in the prose, but it gives us something concrete to inspect and check.

## The architecture we actually use

The book is written in AsciiDoc. Code examples live in source files, and ordinary Git commits capture changes to the prose, examples and editorial metadata.

Bibliomatics provides semantic document analysis, executable example verification, concept relationships, inventory and coverage operations, index support and source-bound evidence infrastructure. The book supplies its own editorial scope, production plans, Go-specific inventory reconciliation checks, diagram generator, page design and rendering orchestration.

Asciidoctor converts the manuscript, and Vivliostyle handles the paged-media rendering. The toolkit does not need to own that renderer to participate in verifying the publication.

{{< mermaid >}}
flowchart TB
    subgraph project["Book repository"]
        M["AsciiDoc and examples"]
        D["Editorial registries"]
        B["Book-specific build rules"]
    end
    subgraph toolkit["Bibliomatics"]
        Q["Semantic checks and example verification"]
        K["Inventory, concepts and indexes"]
        E["Evidence and inspection"]
    end
    subgraph output["External rendering pipeline"]
        H["Asciidoctor HTML"]
        P["Vivliostyle PDF"]
        V["Rendered-page checks"]
    end
    M --> Q
    D --> K
    Q --> E
    K --> E
    B --> H
    M --> H
    K --> H
    H --> P
    P --> V
    style project fill:#3A4A5C,stroke:#6b7280,color:#f0f0f0
    style toolkit fill:#3A4C43,stroke:#6b7280,color:#f0f0f0
    style output fill:#4C4538,stroke:#6b7280,color:#f0f0f0
{{< /mermaid >}}

That separation is important. I want the book to be able to change its page design without changing its semantic model. I also want Bibliomatics to remain useful for publications that have nothing to do with Go.

The toolkit runs locally as a native Go CLI, using external tools for the operations that require them. We pin a particular toolkit revision and the language toolchain rather than build against a moving dependency. Git remains responsible for editing, integration and history. No remote authoring service or database is required for the normal workflow.

## The scale of the problem

At the time of writing, the book is still in production. These aggregate counts describe a December 2026 development checkpoint, not a published edition.

| Measure | Count |
|---|---:|
| Planned chapters | 50 |
| Chapters with initial manuscripts | 12 |
| Registered example entries | 122 |
| Drafted API coverage rows | 303 |
| Registered technical claims | 739 |
| Claims with recorded verification | 664 |
| Canonical technical figures | 84 |
| Configured SVG theme variants | 420 |

In one independent verification batch, the production process generated 25 PDFs containing 2,165 rendered pages across five reading themes. That count includes repeated content in different themes. The checks included text extraction, pagination, navigation, index links and page geometry, along with visual inspection at different levels of detail. It does not mean that a human proofreader read 2,165 pages at full size.

Having a manuscript, reviewing it and accepting it for publication are separate states. These numbers establish the scale and recorded status of the work rather than its overall completeness. Nor do they establish a measured speedup over another authoring method. We have not conducted that comparison.

## 1. Coverage becomes a tractable problem

The standard library is a particularly good example of why an author needs an explicit definition of coverage.

A package may expose dozens or hundreds of declarations. Some deserve sustained explanations, some belong together under a single capability, and some should only be mentioned in the context of a more appropriate abstraction. Reproducing the API documentation in print would be both impractical and of questionable educational value.

The process begins with an inventory of what exists in the pinned version of Go. We then select the declarations that the book intends to teach. These are different sets.

For a buffered I/O chapter, an author might select reader construction, lookahead, partial reads, delimiter handling, scanner configuration, split functions, buffered output and composition. Individual declarations are assigned to the capabilities that explain them.

The author determines the teaching scope. Bibliomatics and the book's reconciliation checks make it possible to compare that scope against the actual API inventory and the registered manuscript coverage.

| Question | Data needed |
|---|---|
| Does this declaration exist? | Versioned API inventory |
| Is it relevant to this publication? | Selected teaching scope |
| Where is it explained? | Coverage entry and stable section anchor |
| Has the explanation been reviewed? | Editorial disposition and review evidence |

Without this arrangement, I would need to maintain and repeatedly reconcile spreadsheets, API documentation, manuscript headings and review notes. Those systems can work, but a change to one of them is unlikely to automatically reveal an inconsistency in another.

With an explicit inventory and coverage model, the book can report missing obligations, unknown declaration IDs and invalid destinations. A reviewer can inspect a known list instead of reconstructing it from prose.

{{< callout type="info" >}}
A coverage row establishes that a selected API has a registered treatment. It does not establish that the treatment is correct, sufficiently detailed or pedagogically effective. We review the explanation itself before acceptance.
{{< /callout >}}

## 2. Examples remain executable source

Technical books often contain short examples that appear to be independent fragments of text. In reality, the reader expects them to behave like programs.

I prefer to keep the source of an example outside the manuscript and include selected regions of it when rendering. The complete program can then be formatted, compiled and tested using its normal development tools.

Here is a small, independent example constructed for this article:

```go
package main

import (
    "bufio"
    "fmt"
    "strings"
)

func main() {
    // tag::lookahead[]
    r := bufio.NewReader(strings.NewReader("go:stdlib"))
    prefix, err := r.Peek(2)
    if err != nil {
        panic(err)
    }
    fmt.Println(string(prefix))

    b, err := r.ReadByte()
    if err != nil {
        panic(err)
    }
    fmt.Printf("%c\n", b)
    // end::lookahead[]
}
```

The expected output is:

```text
go
g
```

Peek has inspected the first two bytes without consuming them, so the following read still obtains the first byte. The example is intentionally small; in production code, errors would be handled according to the surrounding operation's contract.

The manuscript can include only the region relevant to that explanation:

```asciidoc
[source,go]
----
include::examples/lookahead/main.go[tag=lookahead,indent=0]
----
```

Bibliomatics supports registered example commands, timeouts, expected exit status and golden output comparisons. The book also runs its own Go-specific checks, including formatting, vet and selected race tests.

An output change becomes visible as a test failure rather than a discrepancy we discover months later while proofreading. A missing include or invalid tagged region can also be detected structurally.

This has a particularly useful consequence for explanations of failure behavior. We can retain a deliberately failing source or a focused test alongside a successful demonstration. The prose can discuss the error contract with a reproducible observation behind it.

The author still has to decide whether the example demonstrates the intended property. A test that proves the wrong thing can pass indefinitely.

## 3. Technical claims become reviewable obligations

Not every statement in a technical reference is equally consequential.

A sentence explaining the naming convention of a type is different from a statement about whether cancellation interrupts an operation, whether a read consumes bytes, or whether a failed write leaves a wrapper usable.

Some assertions come directly from a public contract. Others describe an implementation and require a version qualification. A few need a focused experiment to resolve an ambiguity.

We record material technical claims as reviewable entries associated with their location, evidence and status. The registry makes pending assertions discoverable. It allows reviewers to work on bounded sets of claims and return explicit dispositions.

For example, the Go documentation promises a validity interval for the slice returned by a buffered reader's Peek method. A reviewer can examine that contract, the actual explanation of borrowed storage and the accompanying example. An assertion about a specific internal read path may instead require reading the implementation in the pinned Go release.

The distinction matters because a technically accurate observation can become an inaccurate promise when the qualification is removed.

Bibliomatics supplies the editorial registry and structured inspection. Our review procedure establishes what counts as adequate evidence and who can accept a claim. It is a human-directed fact-checking workflow, not automated proof of the truth of arbitrary sentences.

Without structured claim tracking, this is one of the hardest parts of a large reference to manage. The author may remember that a chapter was reviewed but not which assertion was independently checked, against which version, or whether subsequent changes invalidated the original review.

## 4. Forward references stop being guesswork

A book is usually written in an order that differs from its reading order.

An explanation in an early chapter can legitimately refer to material that is planned but has not been drafted. That should not force the author to create an empty placeholder section or disable broken-link checking.

The book declares the intended destinations derived from its chapter and package plan. Bibliomatics supports validation against planned destinations, distinguishing a declared future target from an unknown reference. Book-specific review navigation also distinguishes a section that exists elsewhere in the manuscript from a section that is still forthcoming.

This lets us ask a useful question when planning the next chapter: what did earlier sections already promise the reader would find there?

A cross-reference from an explanation of stream ownership is a teaching obligation as well as a hyperlink. If the later chapter contains the correct anchor but does not explain the promised behavior, structural validation may pass while the editorial obligation remains unfulfilled.

We use the reference information to locate those promises and the chapter plan to record how they will be satisfied. Concept definitions and prerequisite relationships provide another structured view of the manuscript. They describe declared relationships rather than claiming that a machine understands the entire book.

As the manuscript grows, this becomes a practical aid to avoiding repeated explanations and inconsistent terminology.

## 5. Indexes and pagination become derived artifacts

An index is unusually sensitive to change. Adding a paragraph near the beginning of a chapter can move every later page reference, without changing the subject matter of any of those pages.

We keep stable source anchors and derive printed page numbers from the rendered document.

Bibliomatics includes an Asciidoctor print-index extension that generates anchors and linked index entries. Our renderer uses paged-media CSS to resolve those anchors to printed page numbers. Metadata-driven glossary, subject, package and API indexes complement the inline occurrence index.

The book's rendering pipeline emits destination sidecars and checks their relationship to actual PDFs. Bibliomatics also provides a native PDF verification command. We are still reconciling adoption of that command across the book's rendering matrix, so the current consumer checks remain in place.

This is a good example of where the abstraction boundary matters. Bibliomatics supplies reusable index and PDF verification capabilities, while the book owns the edition's page numbering, layout decisions and the remaining integration work.

We can currently render a chapter independently for review. Later, the canonical source chapters can be assembled into a larger volume with different page numbering. Stable source destinations survive that change; the final edition will still require its own pagination and index verification.

## 6. A successful source check does not establish a correct page

Consider a rendering failure that is particularly relevant to technical publications. A valid Go channel signature contains the literal receive operator:

```go
Done() <-chan struct{}
```

A text substitution that transforms the operator into a typographic left arrow produces something visually plausible but technically incorrect.

The source may be correct while the published representation is wrong.

The following independent AsciiDoc illustration uses a passthrough to preserve the operator:

```asciidoc
The method `+Done() <-chan struct{}+` returns a channel.
```

A conversion regression test can assert that the decoded HTML code span contains the original Go signature, not the substituted character.

This class of defect is why we distinguish source checks from rendered-artifact checks. Neither compiling every Go example nor validating every cross-reference necessarily detects an incorrectly transformed inline signature.

The same applies to diagrams whose labels clip in a particular theme, misplaced chapter openers, incorrect printed index numbers and links that navigate to the wrong page.

A large publication needs checks at more than one layer:

{{< mermaid >}}
flowchart LR
    S["Source"] --> H["Converted HTML"]
    H --> P["Rendered PDF"]
    P --> R["Page inspection"]
    classDef source fill:#3A4A5C,stroke:#6b7280,color:#f0f0f0
    classDef process fill:#3A4C43,stroke:#6b7280,color:#f0f0f0
    classDef artifact fill:#4C4538,stroke:#6b7280,color:#f0f0f0
    class S source
    class H,R process
    class P artifact
{{< /mermaid >}}

Our five-theme setup makes this especially important. One canonical figure produces five variants through the book's own SVG generator. We check generation reproducibility, then inspect the actual rendered figures. Determinism alone would happily reproduce a clipped label five times.

## 7. Evidence has a lifetime

The most valuable architectural decision may be treating verification evidence as something with explicit inputs.

Suppose a chapter was tested and rendered last week. Today we correct one paragraph and a figure. What does last week's successful result tell us about today's revision?

It tells us what was checked on the previous revision. It does not establish that the current revision passes.

Bibliomatics supports verification receipts that bind declared inputs and generated reports to a run. Its inspection operations can reject stale evidence. The book additionally records exact Git revisions, toolchain identity, artifact hashes and review scope.

There is a distinction between retaining a historical result and asserting that a new result is current. We can preserve a passing run, compare revisions and determine which unchanged evidence remains relevant to a narrowly defined review question. The current candidate still needs fresh verification for changed inputs and applicable gates. We never turn an old receipt into a current one by editing its metadata.

{{< mermaid >}}
flowchart TB
    subgraph original["Verified revision"]
        A["Inputs A"] --> B["Checks and evidence A"]
    end
    subgraph changed["New candidate"]
        C["Inputs B"] --> D["Determine affected obligations"]
        D --> F["Run applicable checks"]
        F --> G["New evidence B"]
    end
    B -->|"Historical reference"| D
    A -->|"Compare revisions"| C
    style original fill:#3A4A5C,stroke:#6b7280,color:#f0f0f0
    style changed fill:#3A4C43,stroke:#6b7280,color:#f0f0f0
{{< /mermaid >}}

Our review protocol can freeze a candidate, run inexpensive structural checks first, and only then perform the more expensive rendering and visual inspection. If an early check fails, we correct the underlying issue rather than spend time rendering a known-invalid candidate.

This is useful even when only one person is working on a book. Over a long project, the version of myself returning to a chapter months later needs the same evidence that another engineer would need to take over a codebase.

## 8. What changes in the author's day

The benefit is not that writing becomes mechanical. The benefit is that more of the mechanical work becomes explicit and repeatable.

Before drafting a chapter, we identify the APIs and capabilities it will own, the problems the reader should be able to solve, and the prerequisites it needs. We prepare examples and figures around those capabilities. Then we write the explanation, register the relevant claims and concepts, and run checks.

The technical and editorial review has separate responsibilities: a reviewer can inspect code, another can assess whether the prose teaches an adequate mental model, and another can check continuity with earlier chapters. Evidence and rendered-page review have their own obligations.

The distinction allows production to continue without treating a passing build as editorial acceptance. We can work on a new chapter while a frozen earlier candidate is being reviewed, provided the work and evidence remain distinct.

Here is how I would characterize the practical difference:

| Activity | Without structured publication verification | With Bibliomatics and the book pipeline |
|---|---|---|
| Selecting API scope | Manually reconcile documentation and checklists | Compare selected obligations with versioned inventories |
| Maintaining examples | Copy, update and retest snippets manually | Include executable source and check its output |
| Reviewing assertions | Reconstruct what was reviewed from notes | Locate claims, evidence and pending dispositions |
| Moving sections | Search for references and index entries | Validate stable destinations and regenerate indexes |
| Correcting a chapter | Repeat broad review to regain confidence | Identify affected obligations and perform scoped checks |
| Changing page design | Manually inspect updated page references | Regenerate and verify destination-based indexes |
| Returning to unfinished work | Reconstruct progress from memory | Inspect explicit status, findings and verification records |

None of these activities is impossible with conventional tools. An experienced technical author can build a reliable workflow with spreadsheets, shell scripts, a good editor and a disciplined review process.

The problem is that each of those mechanisms has to remain synchronized with the others. A manuscript can move faster than its checklist. A corrected example can leave obsolete prose behind. A reviewed chapter can acquire an invalid link during a later restructuring.

Bibliomatics gives us common representations and checks across those boundaries. The book-specific scripts can then concentrate on decisions that belong to this book instead of reimplementing generic manuscript validation.

## 9. What Bibliomatics cannot tell me

The toolkit cannot tell me whether an explanation of generics makes a difficult type constraint intuitive. A registered definition does not establish that a beginner will understand it. A passing example does not establish that the surrounding discussion addresses the failure cases a reader will encounter in a real program.

Nor can a tool decide how much conceptual depth a topic deserves.

The editorial process still needs to ask whether the reader can apply a contract in an unfamiliar situation, distinguish documented behavior from an implementation detail, and choose between reasonable alternatives. Those questions require actual review of the explanation.

There is also an adoption cost. You need stable identifiers, explicit registries, executable examples and a trustworthy build procedure. A short article may not justify the same degree of structure as a multi-volume reference. The useful amount of machinery depends on the number and complexity of obligations that need to survive future changes.

Bibliomatics is pre-release software. AsciiDoc is its currently implemented manuscript format. Some capabilities require external runtimes or PDF tools, and adoption of a new subsystem must be verified in the consumer's own environment. The standard library book is informing that development through actual use.

The toolkit's optional inspection interfaces can also help agents navigate the same structured information. That is valuable, but it is not the reason the underlying publication model matters. An author, editor, CI job or agent should all have access to the same explicit evidence instead of inferring correctness from a confident paragraph.

## Starting with a smaller publication

A publication does not need to adopt the entire model at once.

If your immediate problem is that examples drift away from the prose, start by extracting them into executable source and comparing their output. If you maintain a library guide, establish a versioned API inventory and declare what the guide intends to cover. If chapters are being reordered frequently, stable anchors and parser-backed reference validation may offer the greatest immediate benefit.

For a larger reference, add concept prerequisites, editorial claims and version-bound review evidence as those relationships become difficult to manage manually. Establish actual rendered-page checks before relying on generated index numbers.

Bibliomatics includes a [public publishing example](https://github.com/blackwell-systems/bibliomatics/tree/main/examples/acceptance) and a [quickstart](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/quickstart.md). The public example is a separate reproducible fixture, not an extract of the private book. It provides a useful starting point for evaluating the approach on a real manuscript.

## Where this leaves the book

The standard library reference is still a work in progress. There are chapters to write, technical claims to review, design decisions to make and a complete edition to assemble.

What has changed is my ability to reason about the work that already exists. I can separate a drafted chapter from a reviewed one, distinguish verified examples from pending assertions, locate promised explanations and preserve the evidence associated with earlier revisions.

That matters more as the book grows. The author should be spending time deciding how to explain a difficult concept, not trying to remember whether a code listing changed three chapters ago or whether an index entry still points to the correct page.

I want a technical reference to retain the properties we expect of a well-maintained software system: explicit dependencies, reproducible outputs, meaningful tests and an honest account of what remains unverified.

Bibliomatics gives me an increasingly practical way to pursue that standard.

---

**Project:** [Bibliomatics on GitHub](https://github.com/blackwell-systems/bibliomatics) (Apache 2.0)

**Further reading:** [Adopting an existing manuscript](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/adoption.md), [concepts and prerequisites](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/concepts/concepts.md), and [rendered PDF verification](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/guides/pdf-verification.md).
