# Accessibility Baseline & Repository Architecture Audit

## 1. Project Overview

Website: Amazon India
URL: https://www.amazon.in/
Audit Tool: Google Lighthouse / PageSpeed Insights
Device: Android Mobile
Audit Date: 26 December 2026
Audit Type: Accessibility Audit

## 2. Lighthouse Results

Mobile Accessibility Score: 92/100

The website achieved a good accessibility score. However, Lighthouse identified ARIA-related issues that require improvement.

## 3. Verified Accessibility Issues

### Issue 1: ARIA attributes do not match their roles

Category: ARIA
Priority: High

Evidence:
Lighthouse identified elements with ARIA attributes that do not match their assigned roles.

Affected areas shown in the report include the Amazon search input and a deals section.

Impact:
Screen readers may not correctly interpret the affected elements.

Recommendation:
Use only ARIA attributes supported by the assigned roles.

### Issue 2: Invalid ARIA role values

Category: ARIA
Priority: High

Evidence:
Lighthouse identified a close button containing role="close".

Impact:
The invalid role may prevent assistive technology from correctly identifying the control.

Recommendation:
Use a valid button element or role="button" and provide an accessible name.

## 4. Manual Screen Reader Testing

Tool: Android TalkBack

Observed results:

1. Search field announced as "Search text field, Search Amazon.in".
2. Navigation menu announced as "Collapsed. Open all categories menu. Button out of list."
3. All categories was identified by TalkBack.
4. TalkBack provided activation instructions for the menu item.
5. Additional menu navigation was explored.

Result:
Basic screen-reader announcements and navigation were observed.

## 5. Keyboard Navigation

Status: Not tested.

A physical keyboard was not available during this mobile audit. Keyboard-only navigation requires separate testing.

## 6. Other Accessibility Checkpoints

The following areas require additional manual verification:

- Image alternative text.
- Text and background color contrast.
- Form labels.
- Logical heading structure.
- Keyboard focus order.

These are pending checks and are not confirmed defects.

## 7. Remediation Plan

1. Correct invalid ARIA role values.
2. Match ARIA attributes with supported roles.
3. Provide accessible names for interactive controls.
4. Verify image alternative text.
5. Improve contrast wherever required.
6. Test keyboard navigation with a physical keyboard.

## 8. Repository Architecture

accessibility-baseline-audit/
  client/
  server/
  docs/
    audit-report.md
  tests/
  README.md

## 9. Limitations

Automated Lighthouse testing detects only a subset of accessibility issues. Additional manual testing is necessary for a complete accessibility assessment.

## 10. Conclusion

The Amazon India mobile homepage achieved a Lighthouse accessibility score of 92/100. Two ARIA-related issues were identified in the automated audit. Basic TalkBack navigation was also explored.

Further testing and remediation are recommended to improve accessibility.
