# OrionFlow

**Schema-driven code-impact analysis for database schema evolution**

OrionFlow is a research tool that identifies Java application-code constructs potentially affected by database schema changes. It derives [CodeQL](https://codeql.github.com/) queries from schema-change operations expressed in the **Orion** domain-specific language and supports two Java/Spring persistence technologies: **JPA** and **Spring Data MongoDB**.

The generated queries analyze the *unchanged* application source code. Their findings can be published as SARIF alerts through GitHub code scanning, allowing developers to inspect potential impacts before deciding whether to accept a proposed schema evolution.

**Scope:** OrionFlow detects and reports potential code impacts; it does **not** automatically rewrite or validate adaptations of application code.

## Approach

OrionFlow builds on three model-based components:

- **U-Schema:** a unified metamodel for representing database schemas across data models. See [A unified metamodel for NoSQL and relational databases](https://doi.org/10.1016/j.is.2021.101898) (*Information Systems*, 2022).
- **Athena:** a language for specifying database schemas using U-Schema concepts. See [Athena: A Database-Independent Schema Definition Language](https://doi.org/10.1007/978-3-030-88358-4_4) (CoMoNoS, 2021).
- **Orion:** a language for describing schema-change operations (SCOs), such as renaming or deleting entities and features, changing attribute or reference types, and modifying relationships. See [A Generic Schema Evolution Approach for NoSQL and Relational Databases](https://doi.org/10.1109/TKDE.2024.3362273) (*IEEE Transactions on Knowledge and Data Engineering*, 2024).

For each supported SCO in an Orion script, the generator produces a CodeQL query specialized to the affected schema elements. The queries reuse modular analysis rules for Java, Spring, and the selected persistence technology. Where relevant, they also employ targeted data-flow and bounded call-graph analysis.

The generator processes SCOs in order. An internal `EvolutionContext` tracks schema-element identities across dependent operations, so later SCOs can refer to names introduced earlier while the generated analysis still targets the names present in the unchanged baseline application.

The CI-oriented process has two complementary parts:

1. **Code Impact Analysis:** generate and execute CodeQL queries, export findings in SARIF, and publish alerts for developer review.
2. **Schema Versioning:** manage the acceptance or rejection of proposed Orion scripts and record accepted changes in the schema-evolution history.

The research architecture distinguishes these workflows; the GitHub Actions files in this repository also retain material from the original project and should not be assumed to reproduce the complete experimental configuration used in the paper.

## Repository structure

| Path | Contents |
| --- | --- |
| [`Tools/codeql.generator/`](Tools/codeql.generator/) | Orion-to-CodeQL generator, Maven project, tests, example inputs, and technical documentation. |
| [`Tools/es.um.uschema.xtext.athena.parent/`](Tools/es.um.uschema.xtext.athena.parent/) | Athena/Xtext projects. |
| [`Tools/es.um.uschema.xtext.orion.parent/`](Tools/es.um.uschema.xtext.orion.parent/) | Orion/Xtext projects and related tooling. |
| [`Tools/uschema/`](Tools/uschema/) | U-Schema metamodel and supporting projects. |
| [`UseCase/`](UseCase/) | Java/Spring example application from the original prototype. |
| [`VersionHistory/`](VersionHistory/) | Orion-script history and schema-version tracking files. |
| [`.github/workflows/`](.github/workflows/) | GitHub Actions workflows retained from the project development. |

For the generator's command-line interface, module composition, and detailed behavior, see its [technical README](Tools/codeql.generator/README.md), [architecture](Tools/codeql.generator/docs/ARCHITECTURE.md), and [SCO coverage matrix](Tools/codeql.generator/docs/COVERAGE_MATRIX.md).

## Building and running the CodeQL generator

The evaluated generator version (V3.2) is implemented in Xtend 2.25.0 and built using **Maven and JDK 11**. JDK 11 is required for this build; the Xtend/Xtext version used here is not compatible with building under newer JDKs.

From the repository root:

```bash
cd Tools/codeql.generator
mvn clean test
mvn clean package
```

Generate CodeQL queries for an example Orion script:

```bash
java -jar target/SpringDataJPA.predictor-3.2.0.jar \
  --input model/Prueba.orion \
  --output generated-query-pack \
  --framework jpa
```

The `--framework` option accepts:

- `jpa` — Java/Spring with JPA (the default).
- `mongo` — Java/Spring with Spring Data MongoDB.
- `both` — generate a query pack containing both persistence adapters.

The command writes operation-specific `.ql` queries, reusable `.qll` modules, and the metadata needed to execute the generated query pack. **Query generation alone does not analyze an application**: the queries must be executed by CodeQL against a CodeQL database built from that application's source code.

The experimental toolchain used **CodeQL CLI 2.27.2**, `codeql/java-all` **9.3.2**, and `codeql/dataflow` **2.1.15**. For additional options and examples, consult the [generator README](Tools/codeql.generator/README.md).

## Validation and evaluation

The generator V3.2 was validated with **31 unit tests and 4 integration tests**. In a separate controlled internal fixture, **16 SCO test operations** were exercised for each of the `jpa`, `mongo`, and `both` configurations. All **48 generated queries** compiled and executed successfully in the recorded CodeQL environment. These are functional and compatibility checks, not precision/recall measurements.

A subsequent empirical evaluation analyzed **28 single-SCO cases** drawn from four open-source Java/Spring applications: **Spring PetClinic**, **OpenMRS**, **StudAdvice**, and **DZHW Metadata Management**. The resulting alerts were compared with manually validated, LLM-assisted ground truths of affected source-code constructs. Separate multi-SCO checks exercised sequential operations in PetClinic and StudAdvice; these were not included in the quantitative effectiveness measurements.

The evaluated implementation is identified by Git commit **`8e5d939d45f2`** (11 October 2026), which includes the V3.2 interprocedural-analysis extensions. The JAR used in the experimental campaign from 12 October 2026 onward was built from this implementation.

The experimental inputs, application revisions, workflows, SARIF files, ground truths, and derived results are intended to be documented in a **separate replication package**. Until that package is published, the fixtures and validation artifacts in this repository should not be confused with the full empirical dataset.

See [V3.2 validation results](Tools/codeql.generator/docs/V3_2_TEST_RESULTS.md) for the recorded internal checks.

## Current limitations

OrionFlow is a research implementation with deliberately bounded analysis:

- Only the supported Orion SCOs and Java/Spring persistence constructs documented in the [coverage matrix](Tools/codeql.generator/docs/COVERAGE_MATRIX.md) are analyzed.
- Query-string analysis focuses on statically available JPQL and MongoDB queries and supported field-name APIs; dynamically constructed query text, reflection, and arbitrary string usage are not comprehensively resolved.
- The call-graph extension follows at most two resolved call edges; global data-flow analysis is restricted to the supported CAST operations.
- Reported locations indicate potential impacts requiring developer inspection. They are not automatically generated code fixes and do not guarantee complete detection of all indirect impacts.

See [V3.2 known limitations](Tools/codeql.generator/docs/V3_2_REMAINING_LIMITATIONS.md) for further details.

## Project history

OrionFlow originated in the undergraduate degree project (*Trabajo Fin de Grado*) of **Antonio Pérez**, which developed an initial prototype and CI workflow for database-schema evolution and code-impact detection. The code-impact generator was subsequently extended and evaluated as part of further research, including modular CodeQL support for **JPA** and **Spring Data MongoDB** and targeted interprocedural analysis.

This repository preserves both the original project's supporting artifacts and the later V3.2 generator. The principal entry point for the current generator is [`Tools/codeql.generator/`](Tools/codeql.generator/), not the older usage instructions that appeared in the original root README.