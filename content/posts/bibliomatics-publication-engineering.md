---
title: "Treating a Technical Book Like a Software System"
date: 2026-12-06
draft: false
tags: ["bibliomatics", "publication-engineering", "technical-writing", "technical-publishing", "go", "golang", "standard-library", "developer-tools", "open-source", "asciidoc", "software-engineering", "reproducible-builds", "documentation", "testing", "continuous-integration", "api-coverage", "code-examples", "technical-editing", "quality-assurance", "pdf", "knowledge-graphs", "provenance", "engineering-practices"]
categories: ["architecture", "tools", "open-source"]
description: "How Bibliomatics applies software engineering to large technical books: executable examples, concept dependencies, claim review, API coverage and reproducible builds."
summary: "Lessons from Building AI Agents in Go and sixteen months of work on a Go standard library reference shaped Bibliomatics. A case study in maintaining technical knowledge at scale through explicit dependencies, executable examples, evidence-bound review and reproducible publications."
---

<a href="https://github.com/blackwell-systems/bibliomatics"><img src="/images/bibliomatics.jpg" alt="Bibliomatics: Agent-Native Publication Engineering" width="100%"></a>

Writing my previous technical book, *Building AI Agents in Go*, taught me a great deal about writing a book that has to work as both a learning resource and a technical reference. It also changed how I think about the infrastructure an author needs.

I have been working on a reference book for the Go standard library for about sixteen months. The current estimate is somewhere between 1,500 and 2,000 printed pages, although the size is a consequence of the material rather than a target.

[Bibliomatics](https://github.com/blackwell-systems/bibliomatics) grew out of those two experiences. That earlier book was the inspiration. The standard library book gave the system a more precise set of problems to solve.

I did not begin the reference project with a finished publication engineering toolkit. The toolkit was shaped by the work. Over those sixteen months, the challenge became increasingly clear: writing a useful explanation is one task, maintaining its relationship to everything else in a large manuscript is another.

A chapter on buffered I/O depends on an earlier explanation of stream contracts. That explanation depends on the reader understanding interfaces, slice ownership, errors and partial progress. The examples need to behave as described. The API references need to correspond to the version of Go being taught. The index needs to lead to the right material after the chapter has been revised and repaginated.

Each relationship is manageable in isolation. Maintaining them across a large reference work is an engineering problem.

The question that interests me is whether the size of a technical publication has to determine the rigor with which we maintain it. A reference can grow to hundreds of thousands of words without requiring its author to hold every dependency, technical assertion and outstanding review in working memory. The relationships have to live somewhere more durable than the author's recollection.

I think of this discipline as **editorial engineering**: designing the representations, verification procedures and review boundaries that let a publication retain its integrity as it grows. Bibliomatics supplies reusable infrastructure for that discipline. The book supplies the editorial decisions and the material against which we can evaluate it.

## What my previous book taught me

<a href="https://www.packtpub.com/en-us/product/building-ai-agents-in-go-9781809310859"><img src="/images/building-ai-agents-in-go-packt.jpg" alt="Building AI Agents in Go: From the Agent Loop to Production, by Dayna Blackwell, a new release from Packt" width="100%"></a>

**[Buy the book on Gumroad](https://blackwellsystems.gumroad.com/l/go-agents)** · [Leanpub](https://leanpub.com/building-ai-agents-in-go) · [Free sample](https://golang-agents.com/sample/building-ai-agents-in-go-sample-light.pdf) · [Packt edition](https://www.packtpub.com/en-us/product/building-ai-agents-in-go-9781809310859)

Writing *Building AI Agents in Go* gave me a perspective that I could not have acquired by designing a publishing tool in isolation. A technical book must satisfy two audiences: the reader trying to understand a subject for the first time, and the reader returning to the book because they need to solve a particular problem.

The first audience needs a coherent progression. If a later explanation relies on a distinction that the reader has not yet encountered, it may be technically correct and still fail as instruction. The second audience needs reliable entry points into the material, with enough context and navigation to find the missing pieces.

A technically sophisticated manuscript has to serve both. It needs to make sense in reading order and remain useful when consulted out of order.

The standard library reference intensifies that problem. The library is not one application that can be developed from beginning to end. It consists of many packages that expose different parts of a common set of abstractions. A reader who understands how an interface value works is better prepared to reason about a stream wrapper. A reader who understands the lifetime of a slice's backing storage is better prepared to use borrowed buffers. The same foundations support dozens of later topics.

This has consequences for the organization of the book. A chapter boundary is not necessarily a conceptual boundary. A subject can have one canonical explanation and many legitimate uses elsewhere.

The more connections a book has, the less effective it is to think of chapters as independent documents. They are independently editable units of a much larger instructional system.

That was the motivation for Bibliomatics. I wanted a way to make these relationships visible without forcing authors to replace their existing editors, manuscript formats, source repositories or rendering tools with a new publishing platform.

## From authoring pressure to system design

The design is easiest to understand in terms of the questions it is intended to answer. Each of the following pressures has a corresponding mechanism in Bibliomatics or in the book's integration of it.

| Pressure encountered in technical publishing | Design response |
|---|---|
| A chapter assumes knowledge introduced somewhere else. | Explicit concept definitions and prerequisite relationships. |
| The book is written in a different order from its reading order. | Planned destinations, destination ownership and reference regression checks. |
| One topic appears in many packages or contexts. | Stable section identities, canonical concept homes and related subject entries. |
| Source examples, displayed listings and explanations can diverge. | Registered executable examples, tagged source includes and expected outputs. |
| API documentation changes while the manuscript is being developed. | Versioned inventories, selected coverage plans and declaration fingerprints. |
| A technical assertion or review finding applies to particular content. | Claim identities, evidence references, explicit dispositions and controlled status transitions. |
| The same material must survive a change in layout or edition. | Stable destinations and derived indexes, with verification against rendered outputs. |
| A previous verification result may no longer describe the current book. | Declared inputs, content identities and verification receipts. |

These are not all problems of the same kind. Some are pedagogical, some are structural, some concern execution and others concern evidence. Combining them into a single notion of "document correctness" would hide distinctions that are important to the author.

The design therefore gives them separate representations and checks. It also preserves a distinction between obligations a machine can evaluate and decisions that require editorial judgment.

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

The book is still in production. The following aggregate counts describe a December 2026 development checkpoint, not a published edition. Source words include manuscript markup and are not a measure of final typeset length.

| Measure | Count |
|---|---:|
| Manuscript source words | Approximately 200,500 |
| Planned chapters | 50 |
| Complete initial manuscripts | 22 |
| Additional chapter in partial draft | 1 |
| Registered example entries | 235 |
| Selected API obligations | 1,881 |
| Drafted API coverage rows | 1,524 |
| Registered technical claims | 1,394 |
| Claims with recorded verification | 1,325 |
| Registered concepts | 209 |
| Canonical technical figures | 198 |
| Configured SVG theme variants | 990 |

In one independent verification batch, the production process generated 25 PDFs containing 2,165 rendered pages across five reading themes. That count includes repeated content in different themes. The checks included text extraction, pagination, navigation, index links and page geometry, along with visual inspection at different levels of detail. It does not mean that a human proofreader read 2,165 pages at full size.

The scale of the verification matters as much as the scale of the text. In a separate preparation checkpoint, we reproduced all 990 theme-specific figures across three builds. Adding 65 variants left the hashes of the previous 925 unchanged. The new figures also received visual inspection. That is a concrete example of adding material while retaining a testable invariant over the existing publication.

Having a manuscript, reviewing it and accepting it for publication are separate states. These figures also illustrate why I want progress to be measured across several independent dimensions. The fact that the manuscript grows does not imply that its verified coverage grows at the same rate.

This is evidence of a substantial working publication pipeline, not proof of unlimited scale or a measured speedup over another authoring method. A quantitative scalability study would also measure verification time, peak memory, storage, cache reuse and the cost of an incremental change as the corpus grows. We have not conducted that comparison.

## 1. Coverage becomes a tractable problem

The standard library is a particularly good example of why an author needs an explicit definition of coverage.

A package may expose dozens or hundreds of declarations. Some deserve sustained explanations, some belong together under a single capability, and some should only be mentioned in the context of a more appropriate abstraction. Reproducing the API documentation in print would be both impractical and of questionable educational value.

This is a different pressure from the one presented by an application-oriented book. In an application book, the author's examples naturally determine which parts of a library are relevant. In a reference, the library itself imposes a much larger set of possible obligations, and silence about a facility may represent a deliberate decision or an accidental omission.

The process begins with an inventory of what exists in the pinned version of Go. We then select the declarations that the book intends to teach. These are different sets.

The generic inventory model in Bibliomatics deliberately does not assume that every declaration must receive written coverage. It can reconcile planned, drafted, reviewed, complete and explicitly excluded dispositions. The book determines the policy that selects and groups the declarations. This is how we avoid confusing an inventory of available APIs with a curriculum.

A declaration fingerprint also makes a specific kind of change visible. If an API's signature or its versioned inventory identity changes, the fingerprint attached to a previously reviewed coverage entry can become stale. The author has to review the affected treatment rather than silently carry an old disposition over to a new contract. A fingerprint is evidence about the declaration; the accuracy of the explanation and the freshness of its review still require separate consideration.

For a buffered I/O chapter, an author might select reader construction, lookahead, partial reads, delimiter handling, scanner configuration, split functions, buffered output and composition. Individual declarations are assigned to the capabilities that explain them.

The author determines the teaching scope. Bibliomatics and the book's reconciliation checks make it possible to compare that scope against the actual API inventory and the registered manuscript coverage.

| Question | Data needed |
|---|---|
| Does this declaration exist? | Versioned API inventory |
| Is it relevant to this publication? | Selected teaching scope |
| Where is it explained? | Coverage entry and stable section anchor |
| Has the explanation been reviewed? | Editorial disposition and review evidence |

There is a subtle consequence for progress reporting. Suppose a small reference has drafted 80 of its 100 selected API obligations. Planning another package adds 50 obligations to the selected scope. The reported fraction falls from 80% to roughly 53%, even though no manuscript work was lost. The denominator has changed.

I want to distinguish the inventory of available APIs, the selected obligations so far, the drafted treatments and the independently reviewed treatments. Retained packages whose exact worklists have not yet been selected are another form of outstanding work. Until those worklists exist, a percentage of the selected obligations cannot be interpreted as a percentage of the finished book. A new planning decision should make the remaining work more visible rather than make the project appear to have gone backwards.

Without this arrangement, I would need to maintain and repeatedly reconcile spreadsheets, API documentation, manuscript headings and review notes. Those systems can work, but a change to one of them is unlikely to automatically reveal an inconsistency in another.

With an explicit inventory and coverage model, the book can report missing obligations, unknown declaration IDs and invalid destinations. A reviewer can inspect a known list instead of reconstructing it from prose.

{{< callout type="info" >}}
A coverage row establishes that a selected API has a registered treatment. It does not establish that the treatment is correct, sufficiently detailed or pedagogically effective. We review the explanation itself before acceptance.
{{< /callout >}}

## 2. Examples remain executable source

Technical books often contain short examples that appear to be independent fragments of text. In reality, the reader expects them to behave like programs.

A book creates two representations of a program: the code that a developer can execute and the listing that a reader sees. Maintaining these separately creates a synchronization obligation. The complete example may have been fixed while the printed fragment still presents the previous behavior.

I prefer to keep the source of an example outside the manuscript and include selected regions of it when rendering. The complete program can then be formatted, compiled and tested using its normal development tools.

The source region is important here. A useful teaching listing is often much smaller than a complete executable program. It should be possible to show just the operations relevant to an explanation without sacrificing the ability to test the complete program. Tagged includes make the two representations part of one source lifecycle rather than two separately edited artifacts.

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

A chapter is too large a unit for many verification questions. If a reviewer confirms one assertion about a read operation, it does not follow that the rest of the chapter is correct. If I later revise another assertion about the same operation, the old review may no longer cover the statement that the reader will encounter.

That pressure explains why technical claims have their own identity in the system instead of being represented exclusively by a chapter-level review flag.

We record material technical claims as reviewable entries associated with their location, evidence and status. The registry makes pending assertions discoverable. It allows reviewers to work on bounded sets of claims and return explicit dispositions.

This also changes the nature of a disagreement. Instead of debating whether an entire section is accurate, a reviewer can point to the particular assertion, distinguish its public-contract or implementation basis, and record why the available evidence is insufficient. The resulting revision can be much more precise.

For example, the Go documentation promises a validity interval for the slice returned by a buffered reader's Peek method. A reviewer can examine that contract, the actual explanation of borrowed storage and the accompanying example. An assertion about a specific internal read path may instead require reading the implementation in the pinned Go release.

The distinction matters because a technically accurate observation can become an inaccurate promise when the qualification is removed.

Bibliomatics supplies the editorial registry and structured inspection. Our review procedure establishes what counts as adequate evidence and who can accept a claim. It is a human-directed fact-checking workflow, not automated proof of the truth of arbitrary sentences.

The status transition itself also deserves a contract. A claim should not become verified without a record of what supports that decision. Nor should accepting one review batch inadvertently modify claims outside that batch.

Bibliomatics provides a transactional claim operation for this purpose. Here is an illustrative command using independent example identifiers rather than records from the book:

```bash
bibliomatics claims promote \
  --registry metadata/claims.json \
  --ids reader-boundary,buffer-lifetime \
  --verified-against "Pinned library documentation and source; independent review at <revision>" \
  --dry-run
```

A dry run prints the proposed changes without modifying the registry. After reviewing those changes, the author can execute the same command without `--dry-run`. The operation updates status and provenance together, atomically replaces the file and preserves unrelated rows. A request containing an unknown or repeated identifier, an inappropriate current status or missing evidence is refused as a whole. A complementary `claims reopen` operation returns a verified claim to pending when it needs another review; the old evidence remains in version control history.

The distinction between review and recording is fundamental. The command does not inspect the cited evidence and determine that the assertion is true. It records a decision already made through review. A subsequent registry check validates the affected records and their section destinations. The parser-backed `check` and the faster `document --claims` check enforce the same relevant claim integrity rules, although release completeness is a separate gate.

In the reference project, we have exercised this process against two real batches containing 70 and 58 independently supported claims. Each transaction began with a dry run, used the pinned toolkit, changed only the intended records and passed subsequent verification on its frozen source. Replaying the changes reproduced the recorded registry hashes before the results were reconciled with the advancing manuscript. This is a useful production test of the operation: the review can finish on one revision while new, unreviewed assertions are being written elsewhere, without accidentally promoting those new assertions.

Without structured claim tracking, this is one of the hardest parts of a large reference to manage. The author may remember that a chapter was reviewed but not which assertion was independently checked, against which version, or whether subsequent changes invalidated the original review.

## 4. Concepts have relationships, not just locations

The concept prerequisite graph is one of the clearest examples of a feature shaped by the requirements of a technical book.

The problem is not simply finding every occurrence of a word. Knowing that a section mentions an interface does not tell me whether the reader needs to understand interface semantics in order to follow the argument. Knowing that a chapter links to another chapter does not tell me which explanation should come first.

Consider an explanation of borrowed storage in a buffered reader. A reader needs to understand that a slice describes a region of backing storage and that another operation may reuse that storage. An explanation of tokenization can then build on the same distinction when it discusses whether a scanner's current token can be retained.

Without an established conceptual home, there is a temptation to explain slices again in each chapter. That introduces several problems. The repeated explanations consume space, interrupt the immediate subject, and may gradually diverge as the manuscript changes. The alternative of simply referring to an earlier chapter only works if that earlier explanation actually establishes the necessary model.

The problem calls for an explicit distinction between three relationships.

| Relationship | Meaning | Example |
|---|---|---|
| Build dependency | A document consumes an input required for its construction. | A chapter includes a source listing. |
| Cross-reference | A passage directs the reader to another destination. | A scanner discussion links to slice ownership. |
| Concept prerequisite | Understanding one concept is necessary for understanding another. | Understanding aliasing precedes understanding a borrowed buffer view. |

A forward cross-reference can be entirely appropriate. A build dependency has nothing to do with the order in which a reader learns a concept. A declared prerequisite, however, should be established before the explanation that relies on it in the canonical reading order.

That distinction shaped the concept model in Bibliomatics. It uses a directed graph of explicitly declared concepts, each with a definition location and a list of prerequisites. The graph captures part of the editorial intent independently of the file layout.

Here is an illustrative graph for a small collection of Go concepts. It is constructed for this article, rather than exported from the book.

{{< mermaid >}}
flowchart TB
    subgraph foundations["Foundational concepts"]
        V["Values and storage"]
        A["Aliasing"]
        R["Stream read contract"]
    end
    subgraph derived["Derived concepts"]
        B["Borrowed buffer view"]
        T["Token ownership"]
        P["Read-ahead"]
    end
    subgraph applied["Application"]
        C["Retaining a token safely"]
        F["Preserving stream position"]
    end
    V --> A
    A --> B
    R --> B
    B --> T
    T --> C
    R --> P
    P --> F
    style foundations fill:#3A4A5C,stroke:#6b7280,color:#f0f0f0
    style derived fill:#3A4C43,stroke:#6b7280,color:#f0f0f0
    style applied fill:#4C4538,stroke:#6b7280,color:#f0f0f0
{{< /mermaid >}}

Each arrow means that the preceding concept is a declared prerequisite of the next. The concept of aliasing can support several explanations without having to be redefined in each one.

### Making instructional order checkable

The underlying representation is deliberately simple. A small independent example of the toolkit's concept registry looks like this:

```json
{
  "aliasing": {
    "term": "Aliasing",
    "defined_at": "shared-storage",
    "requires": []
  },
  "borrowed-view": {
    "term": "Borrowed view",
    "defined_at": "buffer-views",
    "requires": ["aliasing"]
  }
}
```

The manuscript identifies where each concept is introduced:

```asciidoc
[#shared-storage]
[booktool-defines=aliasing]
== Shared storage

Two references can designate the same storage.

[#buffer-views]
[booktool-defines=borrowed-view]
== Borrowed views

A borrowed view refers to storage managed elsewhere.

[booktool-requires=aliasing]
A later operation can change what an existing view observes.
```

Bibliomatics can now compare the declared prerequisite relation with the order of the actual parsed manuscript. If the definition of the borrowed view is moved before the definition of aliasing, the anchor and cross-reference may still be valid, but the concept-order check detects the declared dependency violation.

The graph supports topological ordering, prerequisite layers and diagnostics for cyclic dependencies. A cycle is worth investigating: it may indicate that two concepts have been defined in terms of one another without first establishing a simpler shared foundation. It does not necessarily mean the subject is impossible to teach. It may mean the chosen granularity or definition order needs revision.

A topological order also does not prescribe the complete table of contents. Independent topics can be taught in several valid orders. The author chooses among those orders based on narrative, reader needs and the structure of the subject.

The important point is that the graph makes a particular class of editorial decision inspectable. It can tell me that a declared teaching dependency is violated after a reorganization. It cannot tell me whether the definitions themselves are good, whether the reader will understand them, or whether I forgot to declare an important dependency.

### Why this becomes useful as a reference grows

The graph is useful during writing as well as during verification. Before developing a chapter, I can identify the foundations its explanations depend on. During review, I can distinguish a genuinely missing prerequisite from a concept that has already been established and merely needs a short contextual reminder.

If I revise a foundational concept, its declared dependents provide candidates for closer inspection. I still have to assess the prose, but I have a more useful starting point than searching a large manuscript for every occurrence of a term.

The toolkit's broader structured inspection model also represents relationships such as document dependencies, sections, editorial claims and coverage. This is valuable because an author rarely asks about a concept entirely in isolation. The questions are usually about where it is taught, what depends on it, which examples demonstrate it, and what evidence exists for the relevant claims.

Those relationships have different meanings and should remain distinguishable.

The alternative would be to maintain a conceptual map in a separate planning document and continually check whether the manuscript still conforms to it. That is possible for a small book, but increasingly difficult when chapters are developed and reorganized over many months. Connecting the declarations to the actual manuscript is the part that changes the maintenance problem.

For a reproducible demonstration, see Bibliomatics' [concept dependency tutorial](https://github.com/blackwell-systems/bibliomatics/tree/main/examples/concept-dependencies), which contrasts a correct teaching order with a reversed one.

## 5. Forward references stop being guesswork

The other side of conceptual organization is navigation. A book is usually written in an order that differs from its reading order.

An explanation in an early chapter can legitimately refer to material that is planned but has not been drafted. That should not force the author to create an empty placeholder section or disable broken-link checking.

The book declares intended destinations derived from its chapter and package plan. Bibliomatics distinguishes an existing anchor, an explicitly planned future target and an unresolved target. Planned destinations can carry an owner label, such as the chapter responsible for providing the explanation. Book-specific review navigation distinguishes a section that exists elsewhere in the manuscript from a section that is still forthcoming.

A reference report therefore becomes a useful planning input. It can group pending targets by destination chapter, show where the requests originate and report how many reference events each target has accumulated. Parser events are not necessarily a count of every macro spelling in the original text, so the reporting unit must be understood when comparing totals.

The report can also be compared with a reviewed baseline. A previously resolved reference becoming pending or unresolved is a regression; deleting its source reference is not the same as fulfilling the original promise. A deliberate structural change can warrant a reviewed baseline change, but the tool does not treat a lower pending count as inherently better.

This gives draft and release checks different responsibilities. During drafting, explicitly planned references allow a legitimate production sequence. Unknown targets are still failures. At release, pending references must be resolved or the publication's scope revised through an explicit editorial decision.

This lets us ask a useful question when planning the next chapter: what did earlier sections already promise the reader would find there?

A cross-reference from an explanation of stream ownership is a teaching obligation as well as a hyperlink. If the later chapter contains the correct anchor but does not explain the promised behavior, structural validation may pass while the editorial obligation remains unfulfilled.

We use the reference information to locate those promises and the chapter plan to record how they will be satisfied. Concept definitions and prerequisite relationships provide another structured view of the manuscript.

This also informs the order in which I produce chapters. The table of contents describes a path for the reader, not a work schedule for the author. When several chapters are available to develop, I look for the material that makes the best use of established foundations, fulfills promises already made in the manuscript and enables later explanations. A chapter can be a good next production task even if its eventual place in the book is much later.

The stronger test is whether a reader can transfer an earlier contract into a new setting. For example, a general explanation of partial reads and resource ownership should help a reader reason about a file or a network stream. The later explanation needs to identify what remains true and what the new abstraction adds. Merely inserting a cross-reference, or creating an edge in a concept graph, does not teach that relationship. I regard the graph as an aid to identifying these opportunities, not an algorithm for choosing the next chapter.

As the manuscript grows, this becomes a practical aid to avoiding repeated explanations and inconsistent terminology.

## 6. Indexes and pagination become derived artifacts

An index is unusually sensitive to change. Adding a paragraph near the beginning of a chapter can move every later page reference, without changing the subject matter of any of those pages.

We keep stable source anchors and derive printed page numbers from the rendered document.

Bibliomatics includes an Asciidoctor print-index extension that generates anchors and linked index entries. Our renderer uses paged-media CSS to resolve those anchors to printed page numbers. Metadata-driven glossary, subject, package and API indexes complement the inline occurrence index.

There is a useful continuity with the experience of writing earlier books here. A print index needs to survive the ordinary process of rewriting and moving material. Treating it as a list of manually maintained numbers makes every change to pagination a potential indexing task. A stable destination can survive a change to page numbering, while the printed number must be recomputed for the actual edition.

The book's rendering pipeline emits destination sidecars bound to each PDF's hash. Printed index numbers are currently checked by the book's own scripts and by page inspection. Bibliomatics' native PDF verification has reconciled the book's index rows in trials, but the book has not adopted it yet. That verification operates on the rendered artifacts and configured expectations, rather than assuming a particular renderer generated them correctly.

This is a good example of where the abstraction boundary matters. Bibliomatics supplies reusable index and PDF verification capabilities, while the book owns the edition's page numbering, layout decisions, destination manifests and integration policy.

We can currently render a chapter independently for review. Later, the canonical source chapters can be assembled into a larger volume with different page numbering. Stable source destinations survive that change; the final edition will still require its own pagination and index verification.

## 7. A successful source check does not establish a correct page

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

For a manuscript entry rendered in several themes, Bibliomatics also provides a `pdf-review` command that combines recurring mechanical review checks into one advisory report. Depending on the supplied manifest, it can compare page counts, dimensions, extracted text and destinations; check internal links, detect exposed anchor identifiers and verify print-index expectations. The author can choose to make its findings a gate, but an advisory report is not automatically an acceptance decision.

The distinction is useful when a layout defect affects every theme. If a reference label accidentally prints a raw source identifier, all five PDFs can agree perfectly. The parity check succeeds because the themes agree; the raw-identifier check can still identify the problem. Conversely, an intentional edition design that differs structurally needs a comparison policy appropriate to that design. Each check answers a particular question.

Page inspection remains indispensable. A mechanical report can show that the text is present and the destination resolves, but it cannot establish that the explanation fits the page comfortably or that a figure communicates its intended relationship.

## 8. Evidence has a lifetime

The most valuable architectural decision may be treating verification evidence as something with explicit inputs. A project developed over sixteen months cannot depend on every decision remaining fresh in the author's memory. Even a careful reviewer can return to a chapter and have difficulty determining what a prior "passed" status actually meant.

Suppose a chapter was tested and rendered last week. Today we correct one paragraph and a figure. What does last week's successful result tell us about today's revision?

It tells us what was checked on the previous revision. It does not establish that the current revision passes.

Bibliomatics supports verification receipts that bind declared inputs and generated reports to a run. Its inspection operations can reject stale evidence. The book additionally records exact Git revisions, toolchain identity, artifact hashes and review scope.

There is a distinction between retaining a historical result and asserting that a new result is current. We can preserve a passing run, compare revisions and determine which unchanged evidence remains relevant to a narrowly defined review question. The current candidate still needs fresh verification for changed inputs and applicable gates. We never turn an old receipt into a current one by editing its metadata.

Evidence availability is a separate dimension from a passing result. A native verification run can produce valuable reports without producing a fresh sealed receipt. A missing receipt does not mean the checks failed; it means the stronger receipt-bound evidence is unavailable. Likewise, a report can describe a completed test even if part of its original execution log has been lost. Preserve the distinction, disclose the missing artifact and do not pretend to have independently inspected evidence that is no longer available.

A receipt says that a whole run has gone stale. A claim or a review can now say which part has. Bibliomatics can bind a verified claim to its section's content fingerprint and to a digest of the examples and figure sources that section depends on. Review records carry the same fingerprints. After a one-sentence correction, only that section's claims and reviews become stale. Unchanged sections, with their examples and their figures in every theme, stay fresh. The binding records the author's statement about what was verified, not a new review. It also has limits: it does not yet cover shared document attributes, configuration or fixtures in nested directories, so "fresh" helps decide what to re-examine rather than replacing that judgment.

A toolkit change is an input change too. When we adopt a new Bibliomatics revision, we can compare the same manuscript under the old and candidate toolchains. We split the upgrade into separate candidates: an unchanged baseline, a change to the pinned revision alone, then the configuration changes that use its new features. Each is verified independently from a clean checkout, so a difference in output can be attributed to the pin or to the configuration rather than to both at once. The comparison checks that semantic outputs remain equivalent where expected, that every generated figure hash is unchanged, that old regression controls still reject their invalid inputs and that rendered artifacts remain consistent. Cache invalidation should force a rebuild when the relevant tool changes, while an identical repeat invocation should reuse the result where the consumer's caching policy permits. This is how we change the production machinery without treating a dependency upgrade as an unexamined leap of faith.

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

A review can also be blocked by a defect in the verification machinery itself. If a build rule fails before the reviewer reaches the material, it is reasonable to investigate the remaining checks separately to find out whether there are additional problems. Those diagnostic results are valuable, but they do not turn the original failed gate into a pass. I want to retain both facts: what the investigation established and which verification step still needs to succeed on a corrected candidate.

This is why the build and review procedures themselves deserve regression tests. As a small hypothetical example, a publication might require that every generated figure have a corresponding manifest entry. Testing only a matching manifest does not establish that a defective manifest will be rejected. A deliberately missing entry and an extra entry provide two useful negative controls. The mechanism checking the obligation is part of the system we need to trust.

This is useful even when only one person is working on a book. Over a long project, the version of myself returning to a chapter months later needs the same evidence that another engineer would need to take over a codebase.

## 9. CI turns publication requirements into regression checks

One lesson from writing a large technical book is that verification needs to be part of the ordinary production process. It cannot be something I remember to perform once a chapter feels finished.

A corrected code example, a reorganized chapter or a new package in the manuscript can invalidate a relationship that was previously correct. Reviewing the new material alone may never reveal the regression in an older chapter.

Bibliomatics is designed to run from a shell, so it fits into the same continuous integration infrastructure we already use for software. There is no separate authoring service that CI needs to access. The CLI works against a checkout of the publication and its versioned configuration.

In the standard library book, the GitHub Actions workflow installs the pinned Go toolchain, bootstraps the pinned Bibliomatics revision and invokes the same underlying verification targets used by the local workflow. For a chapter candidate, we first establish that its executable tests pass, then run the broader verification and configured quality checks. The following is an abbreviated illustration of the local sequence, with setup and artifact handling omitted:

```bash
make bootstrap
make deps
make test
make check
make quality
```

These are the book's integration targets, not commands that every Bibliomatics consumer has to implement. Among other operations, `make check` invokes the native manuscript checker with example execution enabled:

```bash
bibliomatics check --run-examples \
  --report build/diagnostics.json
```

The same pipeline runs Go formatting, vet and race-enabled tests; reconciles API inventories and selected scope; validates manuscript headings, references and review entries; checks index projections; and reproduces the diagram variants. The native checks and the book-specific tests contribute different pieces of the verification contract.

A separate preview job runs the locked rendering pipeline and verifies its configured outputs. The workflow collects diagnostic reports, coverage results, generated indexes, quality summaries and configured preview artifacts. It also exercises the sealed pilot verification and checks its evidence through Bibliomatics. That receipt is deliberately scoped to the pilot; it is not a receipt for the entire book.

During the current production period, we run much of this work locally against exact frozen revisions. The hosted book workflow is available through explicit dispatch and configured review-checkpoint tags, rather than automatically executing a full render on every ordinary push. A different publication can run its structural and example checks on every pull request, and reserve expensive rendering for appropriate changes or release candidates.

{{< mermaid >}}
flowchart TB
    A["Changed manuscript, examples or metadata"] --> B["Pinned checkout and toolchain"]
    B --> C["Structural checks and executable examples"]
    C --> D{"Blocking findings?"}
    D -->|"Yes"| E["Fail the check and retain diagnostics"]
    D -->|"No"| F["Continue applicable publication gates"]
    F --> G["Coverage, indexes and rendering"]
    G --> H["Reports and source-bound evidence"]
    H --> I["Independent editorial acceptance"]
    classDef source fill:#3A4A5C,stroke:#6b7280,color:#f0f0f0
    classDef process fill:#3A4C43,stroke:#6b7280,color:#f0f0f0
    classDef artifact fill:#4C4538,stroke:#6b7280,color:#f0f0f0
    class A,B source
    class C,D,F,G process
    class E,H,I artifact
{{< /mermaid >}}

The diagram describes the logical acceptance sequence, not a claim that all hosted jobs execute serially. In the book's GitHub Actions configuration, checks and previews are separate jobs. Any authorized review-checkpoint packaging requires both to succeed.

### Turn a discovered defect into a permanent check

A useful property of this approach is that a publication can accumulate regression tests alongside its content.

Consider two standalone chapters that both contain stream-related material. An index projection that selects a section by a shared anchor prefix can accidentally include a subject belonging to the other chapter. The links may be structurally valid in the complete manuscript, yet the individual chapter cannot resolve those subjects to its own printed page numbers.

That is a different kind of defect from a broken anchor. It requires checking ownership in the specific publication entry being rendered.

A focused regression fixture can contain a local subject, an external subject with the same prefix, and a mixed subject with destinations in both chapters. The expected result is that the standalone index excludes the external-only term and retains only the local destination of the mixed term. The generated manuscript fragment and target manifest should agree. Actual rendered pages still need to be checked against the destination headings.

We can retain that fixture in the book's normal CI checks. A later change that reintroduces the same projection mistake then has an opportunity to fail before it reaches another review copy.

The same principle applies to Bibliomatics itself. Its [public native CI workflow](https://github.com/blackwell-systems/bibliomatics/blob/main/.github/workflows/ci.yml) deliberately introduces invalid inputs and verifies that the checks fail. It tests incorrect golden output, unknown references, unresolved planned destinations at release, declaration fingerprint changes and regression from a resolved reference to a pending one. Those negative tests are important: a verification system needs to demonstrate that it rejects a known error, not merely that a valid example passes.

### What a passing CI run means

CI gives the publication repeatable enforcement of the checks we have defined. A failure can identify a regression while its change is still recent. A successful run establishes that the applicable checks passed against the inputs used by that run.

It cannot establish that every explanation is correct or that every relevant relationship was declared. An index link can agree with its printed page number and still point to the wrong subject. A new sentence can introduce a misconception without changing any executable example. These are reasons to improve the checks and maintain independent review, not reasons to abandon automation.

Bibliomatics makes the results available as machine-readable reports and a standalone HTML quality summary. Missing reports are marked as not-run rather than passed, and the quality command does not grant publication approval. This makes it possible to distinguish a stage that failed, a stage that remains incomplete and a stage that was never requested.

The long-term benefit is cumulative. Each useful regression test reduces the amount of previously solved work that an author has to remember to repeat. We can spend more of the next review on the new explanation instead of rediscovering a defect we already understand.

A large manuscript is also a demanding consumer of its verification infrastructure. A seemingly reasonable representation of a destination plan can grow faster than necessary if it repeats ownership metadata for every standalone review entry. A build guard can expose a size or recipe defect before an expensive render begins. These failures are useful design feedback, provided the system reports the blocker accurately and preserves the distinction between the checks that passed and those that never ran.

This is the scalability property I want to demonstrate. Adding a chapter should increase the amount of material to teach and review, but it should not require reconstructing the correctness history of the entire publication by hand. Section-level freshness for claims and reviews is the mechanism intended to make that true; we have not yet measured its cost at the scale of the whole book. The author can establish new obligations, check the relationships that changed and rerun the appropriate broader gates. The system's computational costs still have to be measured and managed; no corpus is literally without limits.

## 10. What changes in the author's day

The benefit is not that writing becomes mechanical. The benefit is that more of the mechanical work becomes explicit and repeatable.

Before drafting a chapter, we identify the APIs and capabilities it will own, the problems the reader should be able to solve, and the prerequisites it needs. We prepare examples and figures around those capabilities. Then we write the explanation, register the relevant claims and concepts, and run checks.

### Establish the example before writing the explanation

I prefer to settle the capability plan and exercise the code before investing in the corresponding prose. This means reading the primary sources for the supported version, working out the cases the reader needs to understand, and verifying that the examples actually exhibit those behaviors. For concurrency and resource lifetimes, a deterministic test of the relevant state transition or failure is often more informative than a successful demonstration of the normal path.

Doing this first changes the writing process. A surprising result can change the planned explanation before that explanation has been repeated in a figure, an exercise and a related chapter. It is cheaper to revise an assumption at the planning or example stage than to propagate a correction through several representations of the same idea. There is still a need to check the finished prose against the examples and primary sources.

### Review the chapter from several perspectives

The technical and editorial review has separate responsibilities. A reader who knows Go well can identify an inaccurate statement without necessarily noticing the prerequisite a beginner is missing. Conversely, an explanation that feels accessible to a beginner can still contain an incorrect generalization.

| Review perspective | Question it should answer |
|---|---|
| Beginner | Can a reader with the expected prerequisites predict the result of an unfamiliar example? |
| Expert code | Does the code demonstrate the contract, including failure cases and ownership boundaries? |
| Expert prose | Are the claims, qualifications and explanations accurate and clear? |
| Continuity | Can the reader apply earlier concepts here without learning a conflicting model? |
| Coverage | Does the treatment satisfy the selected obligations, rather than merely mention the APIs? |
| Evidence | Can the material observations be independently checked or reproduced? |
| Layout | Does the actual rendered page communicate the intended material? |

The beginner review is especially important. A useful test of instruction is a new problem with inputs or conditions that the chapter's examples did not already demonstrate. Repeating the original example can show that the reader remembers it. Predicting the behavior of a different example gives the reviewer a better way to examine whether the explanation supports reasoning.

These are review responsibilities, not a claim that seven people independently reviewed each chapter. Reviews can be human or AI-assisted. I distinguish the nature and scope of the review from its result. A reviewer working independently of the draft still needs authoritative sources and reproducible observations; agreement between two models is not independent evidence that a technical assertion is true. Author acceptance remains a separate decision.

### Make the project resumable

The distinction allows production to continue without treating a passing build as editorial acceptance. We can work on a new chapter while a frozen earlier candidate is being reviewed, provided the work and evidence remain distinct.

For a long project, especially one where I use AI-assisted writing and review, the state of the work needs to survive the end of any particular session. The versioned manuscript, production plans, review findings and handoff notes should tell a returning author or reviewer which revision was examined, what was established, what remains blocked and which activity is permitted next. A conversation can help us arrive at a decision, but should not be the only record of it.

I can therefore resume the work by inspecting the current repository and its evidence rather than relying on the recollection of whoever last worked on a chapter. I also want to avoid accumulating disconnected draft branches that eventually need to be reconciled by memory. Integrating coherent increments while keeping review candidates tied to immutable revisions allows the manuscript to advance without invalidating the historical record of what was reviewed.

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
| Revising previously reviewed material | Remember to recheck earlier work manually | Run configured CI checks and retained regression fixtures |

None of these activities is impossible with conventional tools. An experienced technical author can build a reliable workflow with spreadsheets, shell scripts, a good editor and a disciplined review process.

The problem is that each of those mechanisms has to remain synchronized with the others. A manuscript can move faster than its checklist. A corrected example can leave obsolete prose behind. A reviewed chapter can acquire an invalid link during a later restructuring.

Bibliomatics gives us common representations and checks across those boundaries. The book-specific scripts can then concentrate on decisions that belong to this book instead of reimplementing generic manuscript validation.

## 11. What Bibliomatics cannot tell me

The toolkit cannot tell me whether an explanation of generics makes a difficult type constraint intuitive. A registered definition does not establish that a beginner will understand it. A passing example does not establish that the surrounding discussion addresses the failure cases a reader will encounter in a real program.

Nor can a tool decide how much conceptual depth a topic deserves.

The editorial process still needs to ask whether the reader can apply a contract in an unfamiliar situation, distinguish documented behavior from an implementation detail, and choose between reasonable alternatives. Those questions require actual review of the explanation.

There is also an adoption cost. You need stable identifiers, explicit registries, executable examples and a trustworthy build procedure. A short article may not justify the same degree of structure as a multi-volume reference. The useful amount of machinery depends on the number and complexity of obligations that need to survive future changes.

Bibliomatics is pre-release software. AsciiDoc is its currently implemented manuscript format. Some capabilities require external runtimes or PDF tools, and adoption of a new subsystem must be verified in the consumer's own environment. The standard library book is informing that development through actual use.

The toolkit's optional inspection interfaces can also help agents navigate the same structured information. That is valuable, but it is not the reason the underlying publication model matters. An author, editor, CI job or agent should all have access to the same explicit evidence instead of inferring correctness from a confident paragraph.

## Seeing the verification results in Studio

The CLI and CI workflow are the primary verification interfaces. Sometimes, however, it is easier to inspect relationships through a visual workbench than to read a series of JSON reports.

Bibliomatics Studio is an optional, local browser interface for inspecting recorded publication evidence. It uses the same receipt-bound service as the CLI. It does not edit the manuscript, rerun verification or approve a publication.

The [public Studio demonstration](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/guides/demonstrations.md) documents reproducible browser captures from a synthetic publishing rehearsal. The [project README](https://github.com/blackwell-systems/bibliomatics#see-it) also shows a deliberately limited set of authorized captures from the standard library reference: overview, concept relationships, coverage, quality, section readiness and cross-references. Their [capture provenance](https://github.com/blackwell-systems/bibliomatics/blob/main/assets/screenshots/book/provenance.json) identifies the recorded evidence and image hashes. These are historical captures, not a live dashboard of the manuscript's current state.

These views illustrate several of the pressures discussed in this article:

- Concept relationships expose declared prerequisites and help locate the explanations that depend on them.
- Coverage shows the recorded treatment of selected declarations, including work that remains incomplete.
- Edition comparison and recorded page previews connect the source-oriented model to the rendered publication.
- Dependency impact and readiness expose affected inputs and outstanding obligations without treating successful checks as editorial approval.

Both sets of captures show actual recorded evidence, including incomplete coverage and outstanding review requirements. Studio remains a development preview. The optional MCP adapter exposes bounded read-only inspection for compatible clients. It does not grant manuscript editing or publication authority.

The [Studio guide](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/guides/studio.md) explains how to reproduce the inspection workflow locally.

## Starting with a smaller publication

A publication does not need to adopt the entire model at once.

If your immediate problem is that examples drift away from the prose, start by extracting them into executable source and comparing their output. If you maintain a library guide, establish a versioned API inventory and declare what the guide intends to cover. If chapters are being reordered frequently, stable anchors and parser-backed reference validation may offer the greatest immediate benefit.

For a larger reference, add concept prerequisites, editorial claims and version-bound review evidence as those relationships become difficult to manage manually. Establish actual rendered-page checks before relying on generated index numbers.

Bibliomatics includes a [public publishing example](https://github.com/blackwell-systems/bibliomatics/tree/main/examples/acceptance) and a [quickstart](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/getting-started/quickstart.md). The public example is a separate reproducible fixture, not an extract of the private book. It provides a useful starting point for evaluating the approach on a real manuscript.

## Where this leaves the book

*Building AI Agents in Go* gave me the experience to recognize these problems. The standard library reference has given me the sustained pressure needed to turn them into concrete engineering requirements. Bibliomatics is the result of trying to make the second project easier to maintain without sacrificing the standards that made the earlier project such a valuable learning experience.

The reference is still a work in progress. There are chapters to write, technical claims to review, design decisions to make and a complete edition to assemble.

What has changed is my ability to reason about the work that already exists. I can separate a drafted chapter from a reviewed one, distinguish verified examples from pending assertions, locate promised explanations and preserve the evidence associated with earlier revisions.

That matters more as the book grows. The author should be spending time deciding how to explain a difficult concept, not trying to remember whether a code listing changed three chapters ago or whether an index entry still points to the correct page.

I want a technical reference to retain the properties we expect of a well-maintained software system: explicit dependencies, reproducible outputs, meaningful tests and an honest account of what remains unverified.

The goal is not to make a book fit the limitations of its production system. It is to develop a production system capable of accommodating the depth the subject deserves. The standard library reference is both the book I want to write and a practical test of that proposition. Its eventual quality will depend on the explanations, examples and editorial decisions that reach the reader. Bibliomatics helps me maintain the conditions under which that work can remain rigorous as it grows.

---

**Project:** [Bibliomatics on GitHub](https://github.com/blackwell-systems/bibliomatics) (Apache 2.0)

**Further reading:** [Adopting an existing manuscript](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/getting-started/adoption.md), [concepts and prerequisites](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/concepts/concepts.md), and [rendered PDF verification](https://github.com/blackwell-systems/bibliomatics/blob/main/docs/guides/pdf-verification.md).
