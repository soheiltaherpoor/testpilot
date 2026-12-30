# TestPilot

Plan and implement behavior-focused tests, regression coverage and release acceptance checks. English and Persian agent skill.

## Quick start

Place the repository in a directory named `testpilot` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/testpilot.git .agents/skills/testpilot
```

Select the skill in your host or use its explicit invocation syntax.

```text
$testpilot Verify that repeated payment notifications create one subscription using synthetic fixtures.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Contracts | Requirements-to-tests matrix |
| 2 | Design | Prioritized cases with setup, action, expected state and cleanup |
| 3 | Implement | Focused unit, contract, integration or end-to-end checks |
| 4 | Run | Run evidence with counts, environment and reproducible command |
| 5 | Gate | Acceptance decision with skipped checks and owner roles |

### Example decision

Use a synthetic payment fixture with two notifications sharing a provider event ID and a separate valid second event.

**Acceptance check** — One original notification and its replay grant one entitlement. A distinct valid event remains processable.

Skipped, flaky and unexecuted checks cannot count as passing.

## Offline utility

A requirement passes only when it has tests and every associated result passes. Failures, skipped tests, missing tests and flakes stay unverified.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "requirements": [
    "A",
    "B",
    "C"
  ],
  "tests": [
    {
      "id": "t1",
      "requirement": "A",
      "result": "pass"
    },
    {
      "id": "t2",
      "requirement": "B",
      "result": "skip"
    }
  ]
}
```

Expected result

```json
{
  "passed": [
    "A"
  ],
  "unverified": [
    "B",
    "C"
  ]
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$productmind`](https://github.com/soheiltaherpoor/productmind) · [`$bughunter`](https://github.com/soheiltaherpoor/bughunter) · [`$shipit`](https://github.com/soheiltaherpoor/shipit). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
