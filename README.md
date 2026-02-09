# Market Viability Scorer

A scalar function that evaluates the intrinsic market potential of a startup idea.

## Overview

The Market Viability Scorer assesses startup ideas across five key pillars to produce a score from 0 (not viable) to 1 (highly viable). Unlike subjective evaluations, this function systematically evaluates the factors that historically correlate with market success.

## Input

The function accepts a startup idea in multiple formats:
- **Text**: A written pitch or description
- **Image**: A pitch deck slide, mockup, or diagram
- **Audio**: A verbal pitch or interview
- **Video**: A demo or presentation
- **Composite**: Any combination of the above

## Output

A scalar score in [0, 1] representing market viability:
- **0.0-0.2**: Low viability - fundamental problems
- **0.2-0.4**: Below average - significant concerns
- **0.4-0.6**: Moderate - balanced strengths/weaknesses
- **0.6-0.8**: Above average - strong potential
- **0.8-1.0**: High viability - exceptional alignment

## Evaluation Pillars

### 1. Market Size and Growth
- Total Addressable Market (TAM)
- Market growth trajectory
- Market creation potential

### 2. Customer Pain Intensity
- Problem severity and frequency
- Customer urgency and awareness
- Quality of existing alternatives

### 3. Willingness to Pay
- Value creation and ROI
- Price sensitivity
- Revenue model viability

### 4. Market Timing
- Enabling technology readiness
- Customer and market readiness
- Macro trend alignment
- Competitive window

### 5. Market Accessibility
- Distribution channel availability
- Gatekeeper and platform risk
- Regulatory barriers
- Switching costs

## Example Usage

```json
{
  "idea": "AI-powered contract analysis for enterprise legal teams. Legal departments at Fortune 500 companies spend $50M+ annually on contract review. We use LLMs to automatically extract key terms, flag risks, and suggest redlines."
}
```

## Limitations

This function evaluates intrinsic market viability only. It does not assess:
- Technical feasibility
- Team capability
- Capital requirements
- Competitive moat
- Ethical implications

Market viability is a necessary but insufficient condition for startup success.
