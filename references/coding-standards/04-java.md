# Java Standards

Extends `01-general-coding-standards.md`.

## Tooling

- LTS JDK pinned. Build with Maven or Gradle. Checkstyle, SpotBugs/Error Prone, PMD, JaCoCo.
- Enforce: cyclomatic complexity ≤ 10, method ≤ 40 lines, class ≤ 250 lines, file ≤ 400, parameters ≤ 4, NPath ≤ 200.

## Rules

- Class-level Javadoc begins with `Purpose: ...`. One top-level class per file, one reason to change.
- Package by feature, not by layer alone. Domain packages do not import framework or persistence packages.
- Constructor injection only. No field injection, no static service locators. Compose in a single configuration class.
- Prefer immutable types: `record`, `final` fields, unmodifiable collections.
- Use `Optional` for return values only, never for fields or parameters. No returning `null` collections.
- Checked exceptions at boundaries are wrapped into typed domain errors. Never catch `Exception` or `Throwable` without rethrowing or handling deliberately. Never swallow `InterruptedException`; restore the interrupt flag.
- `PreparedStatement` or named parameters only. Transactions at the application-service boundary, with explicit timeouts.
- Every executor, HTTP client and DB pool has bounded size and timeouts. Shut down resources with try-with-resources.
- SLF4J logging with parameterised messages and allowlisted fields. No sensitive data in logs or exception messages.
- Tests: JUnit 5, one behaviour per test, Testcontainers for database tests, synthetic data only.
