# Market Viability Scorer

A scalar function that evaluates the intrinsic market potential of a startup idea, returning a score from 0 (no viability) to 1 (exceptional viability).

## Overview

The Market Viability Scorer analyzes startup ideas across five key dimensions that determine whether a market opportunity is worth pursuing:

1. **Market Size and Growth** - Is the addressable market large enough? Is it growing?
2. **Customer Pain Intensity** - Is this a painkiller or vitamin? How severe and frequent is the problem?
3. **Willingness to Pay** - Can the solution command real revenue? What are the unit economics?
4. **Market Timing** - Is the market ready now? Are enabling technologies mature?
5. **Market Accessibility** - Can a startup reach these customers cost-effectively?

## Input

The function accepts a startup idea in multiple formats:

- **Text**: A written pitch, description, or one-liner
- **Image**: A pitch deck slide, product mockup, or visual representation
- **Audio**: A verbal pitch or voice memo
- **Video**: A demo, pitch recording, or explainer video
- **Composite Array**: Any combination of the above formats

### Example Inputs

```json
// Simple text pitch
{
  "idea": "An AI-powered platform that helps small businesses automate their accounting and tax preparation, saving 10+ hours per month."
}

// Composite pitch with multiple elements
{
  "idea": [
    "FarmTrack AI - precision agriculture for small farms",
    "Uses satellite imagery and IoT sensors to monitor crop health and optimize irrigation.",
    "Costs $50/month, saves farmers $200+/month. Currently piloting with 15 farms."
  ]
}
```

## Output

A scalar score between 0 and 1:

- **0.0 - 0.2**: Severely limited market viability
- **0.2 - 0.4**: Weak market viability with significant concerns
- **0.4 - 0.6**: Moderate viability with promising signals but gaps
- **0.6 - 0.8**: Strong viability with solid fundamentals
- **0.8 - 1.0**: Exceptional viability with rare alignment across all dimensions

## Evaluation Criteria

### Market Size and Growth
- Total Addressable Market (TAM) scale
- Market growth trajectory and macro trends
- Market creation potential

### Customer Pain Intensity
- Severity of the problem being solved
- Frequency of the pain point
- Customer awareness and urgency
- Quality of existing alternatives

### Willingness to Pay
- Value creation and quantifiable ROI
- Price sensitivity and ability to pay
- Revenue model viability

### Market Timing
- Enabling technology readiness
- Customer and market readiness
- Macro trend alignment
- Competitive window

### Market Accessibility
- Distribution channel accessibility
- Gatekeeper and platform risks
- Regulatory barriers
- Switching costs and lock-in

## Use Cases

- **Founder Self-Assessment**: Evaluate ideas before investing significant time and resources
- **Investor Screening**: Preliminary filter for high-volume deal flow
- **Accelerator Applications**: Incorporate market viability scoring into selection processes
- **Idea Comparison**: Compare relative market viability across multiple directions
- **Pivot Validation**: Evaluate whether a proposed pivot improves market viability
