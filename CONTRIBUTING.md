# Contributing to AppealRight

Thank you for contributing to AppealRight. Contributions should support the project's goal of providing property owners with transparent, evidence-based property tax assessment analysis and tools for evaluating potential tax appeals.

## Contribution Principles

Contributions should:

- Maintain compliance with the GNU Affero General Public License v3.0 or later (AGPL-3.0+).
- Preserve the modular architecture of the AppealRight specification.
- Prioritize property owner interests and transparent analysis.
- Use verifiable and appropriately sourced data.
- Clearly distinguish verified information, calculated information, estimates, assumptions, and unresolved information.
- Avoid manipulating data or analysis to produce an artificially favorable assessment.
- Preserve human review and override capabilities.
- Maintain an auditable record of material calculations and decisions.
- Avoid introducing vendor lock-in where practical.
- Support jurisdiction-aware implementation.

## Specification Contributions

Contributors may propose improvements to:

- Core modules.
- Optional plugin modules.
- Comparable sales analysis.
- Assessment calculations.
- Assessment ratio calculations.
- Tax rate calculations.
- Tax appeal analysis.
- Tax savings calculations.
- Tax relief and assistance programs.
- Pending sales monitoring.
- Market trend analysis.
- Assessment anomaly detection.
- Data verification and provenance.
- Audit and transparency mechanisms.
- Jurisdiction-specific functionality.

New modules should have a clearly defined purpose and should integrate with the modular architecture without unnecessarily duplicating existing functionality.

## Comparable Sales Contributions

Changes involving comparable sales must preserve the core comparable selection requirements:

- Closed sales are the primary evidence for valuation analysis.
- Standard comparable sales must generally have occurred within the previous six months.
- The initial search radius is five miles from the subject property.
- Standard tax assessment comparables should be located within the same municipality.
- More recent and more similar qualifying properties receive greater priority.
- The lowest credible indicated value receives priority when supported by sufficiently comparable evidence.
- Pending and asking prices must not be treated as substitutes for verified closed sale prices.
- Out-of-municipality comparables require a documented human override when qualifying municipal comparables cannot be found.

## Assessment and Tax Contributions

Contributions involving assessments, taxes, ratios, exemptions, deductions, freezes, caps, rebates, or other tax calculations should identify the applicable jurisdiction and provide sufficient documentation to verify the underlying rules.

Mathematical changes should include clear explanations of the formulas, inputs, assumptions, and expected results.

Jurisdiction-specific rules should be implemented through appropriate modular or plugin-based functionality whenever practical.

## Appeal Analysis Contributions

Contributions to the Tax Appeal Module should preserve the system's ability to evaluate both the potential benefit and potential risk of an appeal.

Changes should consider:

- Current assessment.
- Supportable market value.
- Target assessment.
- Applicable assessment methodology.
- Potential tax savings.
- Appeal deadlines.
- Appeal procedures.
- Potential assessment increases.
- Jurisdiction-specific appeal risks.

The system should recommend an appeal when the available evidence reasonably supports a lower assessment and the potential benefit justifies the identified risks.

## Assessment Anomaly Contributions

The Assessment Anomaly Detection Module should continue to identify significant discrepancies between recorded assessments and independently calculated supportable assessments.

A discrepancy of 20% or greater should remain sufficient to trigger further research into the assessment.

An anomaly should not automatically be represented as proof of an assessment error.

## Tax Relief Contributions

Contributions involving tax assistance programs should identify the applicable municipality, county, state, or other jurisdiction.

Where possible, contributors should document:

- Eligibility requirements.
- Filing requirements.
- Effective dates.
- Benefit amounts.
- Income limits.
- Age requirements.
- Residency requirements.
- Property-use requirements.
- Combination or stacking restrictions.
- Official sources.

Eligibility should be presented as verified, likely, possible, unlikely, or unknown rather than guaranteed when sufficient evidence is unavailable.

## Data and Source Requirements

Material data should come from reliable and appropriately authorized sources.

Contributors should preserve source information whenever practical, including:

- Source name.
- Source location.
- Retrieval date.
- Data type.
- Jurisdiction.
- Verification status.

Changes should not silently replace verified information with estimated or unverified information.

## Testing

Contributors should test changes that affect:

- Property identification.
- Comparable selection.
- Geographic restrictions.
- Six-month sales requirements.
- Assessment calculations.
- Tax calculations.
- Assessment anomaly detection.
- Appeal recommendations.
- Tax savings calculations.
- Tax relief eligibility.
- Human overrides.
- Audit records.

Tests should include insufficient-data conditions and conflicting-data conditions where applicable.

## Pull Requests

Pull requests should:

- Clearly describe the proposed change.
- Explain the reason for the change.
- Identify affected modules.
- Identify any jurisdiction-specific requirements.
- Include relevant documentation.
- Include tests where applicable.
- Preserve existing functionality unless a change is intentionally proposed.
- Avoid unrelated changes.
- Maintain attribution requirements.

## Documentation

Changes that modify system behavior, module responsibilities, calculations, rules, or user-facing functionality should include corresponding specification or documentation updates.

New contributors and material contributions should also be reflected in `notice.md`.

## Human Oversight

AppealRight is designed to assist property owners, not replace appropriate human judgment.

Contributions should preserve the ability for qualified human reviewers to inspect, correct, or override system conclusions when circumstances require additional judgment.

Human overrides should remain documented and distinguishable from the original AI analysis.

## Code of Conduct

Contributors should communicate professionally and constructively. Contributions should focus on improving the accuracy, transparency, reliability, accessibility, and usefulness of AppealRight.

## License & Notice Requirements

AppealRight is released under the **GNU Affero General Public License v3.0 or later (AGPL-3.0+).**   
By contributing to any Open Arsenal project, you agree that your contributions will also be released under this license.

Please note the following:

- All contributions must comply with the **AGPL-3.0+** terms.
- Under **Section 7** of the license, all redistributions, forks, and derivative works must preserve attribution to:
  **Roxanne Ardary** and **[roxanneardary.com](https://www.roxanneardary.com/)**.
- AppealRight specifications are free to use with attribution. A Specification Branding License can be negotiated upon request.
- The project's **notice.md** file tracks attribution requirements and contributor acknowledgments.   
  Any update that adds new contributors or modifies attribution should also update `notice.md`.
- When submitting a pull request, ensure that any new files maintain the attribution headers where applicable.
- Network-deployed versions of this software must also remain fully AGPL-3.0+ compliant, including exposure of source code modifications when applicable under the license.

For full legal details, please refer to the AGPL-3.0+ license and the project's `notice.md` file.

**Open Arsenal Hub**  
[https://gitlab.com/Roxanne_Ardary/open-arsenal-specs](https://gitlab.com/Roxanne_Ardary/open-arsenal-specs)