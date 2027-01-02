# Shall-Driven Development: optional rules

The optional second part of the standard: rules for code and its tests that do not depend on the
programming language or the subject of a project. Each project decides which of them it adopts:
all, some or none. Its constitution says so (`process.md`, section 1.1) and adds the project's own
rules. The rules a project adopts are as binding for it as [process.md](process.md).

**The numbers of the rules are stable,** so that a project can name single rules, e.g. "rules 1 to
4". A new rule gets the next free number. A removed one leaves an entry "removed" in the list, so
that its number is not reused and the rules after it keep theirs.

**Code older than the adoption of a rule** may still break it. Each such place is a known
limitation in `4_design.md` ([process.md](process.md), section 3.1), which names the planned
feature that removes it. New and changed code follows the rule from its adoption on.

---

## Testing rules

1. **Decision logic is pure.** It lives in pure functions and types that are tested with plain
   values. The code that reads and writes only gathers their inputs and acts on their results.
   - **Example:** whether a failed request is repeated, and after how long, is a function of the
     error and the number of attempts so far. The code that sends the request calls it.
2. **Heavy resources are owned once.** Connections, sessions, clients and caches are created in
   one place, the composition root, and borrowed everywhere else.
   - **Example:** an import receives an open database session as an argument. It neither opens
     one nor closes it.
3. **Fakes are checked against the real thing.** A hand-written fake that carries behaviour is
   checked by contract tests: the same tests run against the fake and against the real
   implementation.
   - **Example:** a fake store that keeps its records in memory passes the tests of the real
     store, including the one that writes a record twice.
4. **Tests check commands and outcomes, and stub queries.** A test asserts what a unit did or
   returned: the record it wrote, the request with a side effect it sent, the value it computed.
   It does not assert that a read happened; reads are only given their answers.
   - **Example:** a test of an import checks which records were written. It supplies the answer of
     the external service, but does not check how often or in which order the service was asked.
   - **Exception:** if the specification itself sets how often something is read, that number is an
     outcome and is checked, e.g. that a failed request is sent at most three times, or that a
     service that charges per request is asked only once.
5. **Tests use a unit only through its public interface.** No test reads or sets a private field,
   calls a private function, or replaces a private name or a collaborator the unit created itself:
   no reflection or other means of bypassing the language's access rules, no mocking of
   constructors or static functions, and no member made public only for a test.
   - **Example, state:** a test of an account does not look into its internal list of bookings. It
     books an amount and then asks the account for its balance, as the rest of the system does.
   - **Example, time:** a test that needs a certain time does not overwrite a time field inside the
     unit. It passes in a clock set to that time.
   - **If a test cannot be written this way,** the production code is missing a seam: the
     collaborator belongs in the constructor, or the logic in a pure function of its own (rule 1).
     The production code is changed, not the rule bent.
   - **Reason:** such tests keep passing when the inside of a unit is rebuilt, and fail only when
     its behaviour changes.

## Terms

| Term | Meaning |
| ---- | ------- |
| **Composition root** | The one place that creates the concrete objects, e.g. the database session and the clients of other systems, and hands them to the code that needs them. |
| **Contract test** | A test of an interface that every implementation of it has to pass, the fakes included. |
| **Fake, stub** | Stand-ins for a real collaborator in a test. A *stub* returns prepared answers; a *fake* behaves like the real thing in a simpler way, e.g. in memory. |
| **Pure function** | A function that only computes: values in, values out, with no network, storage, clock or file access. |
| **Seam** | A place where a collaborator can be exchanged without changing the code that uses it, e.g. a constructor parameter. |
