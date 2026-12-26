# Accessibility Baseline & Repository Architecture Audit

## 1. Project Overview
Website audited: Amazon India
URL: https://www.amazon.in/
Audit tool: Google Lighthouse / PageSpeed Insights
Audit type: Accessibility and website architecture

## 2. Audit Objectives
- Identify accessibility problems.
- Check keyboard navigation.
- Review website accessibility using Lighthouse.
- Document issues and suggest improvements.

## 3. Accessibility Audit Results

The following five areas will be checked and verified during the audit:

| No. | Area | Priority |
|---|---|---|
| 1 | Missing image alternative text | High |
| 2 | Insufficient color contrast | Medium |
| 3 | Missing form labels | High |
| 4 | Keyboard navigation accessibility | High |
| 5 | Heading structure and hierarchy | Medium |

Note: These are audit checkpoints, not confirmed Amazon defects. Final findings must be supported by actual test evidence.

## 4. Testing Method
1. Run Google Lighthouse using PageSpeed Insights.
2. Record the Accessibility score.
3. Test keyboard navigation.
4. Capture screenshots of verified issues.
5. Record remediation recommendations.

## 5. Remediation Plan
- Add meaningful alternative text to informative images.
- Improve text and background contrast.
- Provide accessible labels for form controls.
- Ensure interactive elements work with keyboard navigation.
- Use a logical heading hierarchy.

## 6. Repository Architecture

accessibility-baseline-audit/
- client/
- server/
- docs/
- tests/
- README.md

## 7. Conclusion
This project establishes an accessibility audit baseline for Amazon India and documents the testing process, evidence, and recommended improvements.

Final findings and screenshots will be added after testing.
