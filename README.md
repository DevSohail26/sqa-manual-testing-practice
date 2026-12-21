# SQA Manual Testing Practice

Manual software testing (SQA) practice by **Muhammad Sohail Abbas** — test cases, bug reports, checklists, and testing notes.

## Purpose

A structured learning and portfolio collection for software quality assurance fundamentals: writing clear test cases, reporting reproducible bugs, and documenting testing work professionally. Examples are practice exercises and are labelled as such; they do not claim testing of any employer's or client's product.

## Skills practised

- Functional, regression, usability, exploratory, and compatibility testing
- Positive, negative, and boundary-value test design
- Bug reporting with severity and priority
- Test documentation: test cases, checklists, and test summary notes
- Reviewing web and mobile app flows (including my own Flutter/Dart apps)

## Test case template

| Field | Detail |
|---|---|
| Test case ID | TC-001 |
| Feature / module | Login |
| Title | Verify login with valid credentials |
| Preconditions | Registered user exists; app is open |
| Steps | 1. Enter valid email 2. Enter valid password 3. Tap Login |
| Test data | Valid email and password |
| Expected result | User reaches the home screen |
| Actual result | (record during execution) |
| Status | Pass / Fail / Blocked |
| Priority | High / Medium / Low |

### Sample practice test cases (login feature)

| ID | Scenario | Expected result |
|---|---|---|
| TC-001 | Valid email and password | Login succeeds |
| TC-002 | Wrong password | Clear error message; no login |
| TC-003 | Empty email field | Validation message shown |
| TC-004 | Invalid email format | Validation message shown |
| TC-005 | Password field masking | Characters are hidden while typing |
| TC-006 | Repeated failed attempts | Account protection message, if implemented |

## Bug report template

```markdown
**Title:** [Module] Short, specific summary of the defect
**Environment:** Device / OS / browser / app version
**Severity:** Critical | Major | Minor | Trivial
**Priority:** High | Medium | Low
**Steps to reproduce:**
1. ...
2. ...
3. ...
**Expected result:** ...
**Actual result:** ...
**Evidence:** Screenshot / screen recording attached
**Frequency:** Always | Sometimes | Once
```

## Severity vs. priority

| Term | Meaning | Example |
|---|---|---|
| Severity | Technical impact of the defect | App crashes on login = Critical |
| Priority | Urgency of fixing it | Wrong logo on home screen = Low |

## Web / mobile review checklist

- [ ] All buttons, links, and navigation work as labelled
- [ ] Forms validate empty, invalid, and boundary inputs
- [ ] Error messages are clear and do not expose technical details
- [ ] Layout works on small and large screens; text is readable
- [ ] Images load; no broken icons or overlapping elements
- [ ] Back button / navigation history behaves correctly
- [ ] Data saved correctly after restart (for apps)
- [ ] Accessibility basics: labels, contrast, touch target size

## Practice plan

1. Write test cases for a login and a registration form.
2. Test a simple e-commerce flow: search, cart, checkout (test mode only).
3. Review one of my Flutter apps, e.g. [School Lab Manager](https://github.com/DevSohail26/school-lab-manager), and log findings.
4. Practise regression checklists after each app update.
5. Study testing terminology and the software testing life cycle (STLC).

## Related work and interests

Computer Science teacher and Flutter/Dart developer; MS IT research interest in post-quantum cryptography (PQC) for TLS and quantum-safe cybersecurity. See my [profile](https://github.com/DevSohail26) and [projects showcase](https://github.com/DevSohail26/flutter-dart-projects-showcase).

> Status: Active practice collection, updated as new exercises are completed.

## Author

Muhammad Sohail Abbas — Sargodha, Punjab, Pakistan

- Email: muhammad.sohail.abbas.kalyar@gmail.com
- LinkedIn: https://www.linkedin.com/in/msohailabbaskalyar/
- Medium: https://medium.com/@sohailabbaskalyar
- GitHub: https://github.com/DevSohail26
