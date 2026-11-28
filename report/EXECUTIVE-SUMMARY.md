# Web application security test: executive summary

**System:** Derry Training lab web application (a deliberately vulnerable training build)
**Test:** grey-box application test, 14 Nov 2026 · **Full technical report:** [`report.md`](report.md) ([PDF](report.pdf))
**Audience:** leadership. One page, no jargon; the technical report holds the detail and evidence.

## Bottom line
Before the fixes, **anyone on the internet could log in as the administrator without a password**,
read any customer's personal records, and use the server to reach the cloud provider's internal
credentials service. All six problems found have been fixed, and **every one was re-tested and
confirmed closed**. No further action is needed for these findings; the recommendations below stop the
same kinds of flaw coming back.

## What was at risk
| What an attacker could have done | Business consequence | Severity | Status |
|---|---|---|---|
| Log in as any user, including the administrator, with no password | Full control of the application and its data | Critical | Fixed, re-tested |
| Forge an admin pass and enter the admin area | Same as above, by a second route | Critical | Fixed, re-tested |
| Read any customer's personal record by changing a number in a web address | Personal-data breach; regulatory notification and reputational damage | High | Fixed, re-tested |
| Make the server fetch internal addresses, including the cloud credentials service | Possible takeover of the hosting account | High | Fixed, re-tested |
| Plant script in a page that runs in a victim's browser | Session theft and impersonation of users | High | Fixed, re-tested |
| Recover user passwords from stored values (weak, unsalted hashing) | If the database leaked, passwords would be quickly cracked and reused elsewhere | Medium | Fixed, re-tested |

## Why it happened: three root causes, not six accidents
1. **Untrusted input was trusted.** Four of the six findings come from using what a visitor sends without checking it (login, web addresses, page text).
2. **Access was checked at the door but not at each room.** Logged-in users could reach records that weren't theirs.
3. **Security settings left at weak defaults.** Token signatures weren't verified, and passwords were stored with an outdated method.

## Recommendations (to stop recurrence)
| # | Action | Effort | Owner |
|---|---|---|---|
| 1 | Make the fixed patterns the standard: parameterised database queries, per-record access checks, output encoding | Low: already written once | Engineering |
| 2 | Add automated security checks to every code change (static analysis and dependency scanning in CI) | Low | Engineering |
| 3 | Use the platform's vetted libraries for login tokens and password storage; never hand-roll them | Low | Engineering |
| 4 | Re-test after any change to login, access control or file/URL handling | Medium | Security |
| 5 | Short secure-coding refresher on the three root causes above | Low | Engineering lead |

## Scope and limits
A deliberately vulnerable lab build, tested grey-box against its six routes, mapped to OWASP Top 10:2025
and rated with CVSS v4.0. A real engagement would also cover infrastructure, third-party services and
people (phishing), which were out of scope here.
