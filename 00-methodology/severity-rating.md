# Severity rating

Severity = likelihood x impact, both rated 1-5.

| Score | Severity | Expected action |
| --- | --- | --- |
| 20-25 | Critical | Immediate, before the report is final |
| 12-19 | High | Within 30 days |
| 6-11 | Medium | Within 60-90 days |
| 1-5 | Low | Planned improvement |

**Likelihood:** 1 rare, needs insider access and several failures · 3 plausible with
common attack techniques · 5 actively exploited or trivially exploitable from the internet.

**Impact:** 1 negligible · 3 loss of confidentiality or availability for one service or
group · 5 tenant-wide compromise, personal data of many people, or operations stopped.

Raise severity one level when the affected data is about children or special categories
of personal data. Record the reasoning in the finding, not just the score.
