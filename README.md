# Market Viability Scorer

A scalar function that evaluates the intrinsic market potential of a startup idea, returning a score from 0 (no viable market) to 1 (exceptional market opportunity).

## Overview

This function provides a comprehensive market viability assessment based on five key dimensions:

1. **Market Size and Growth** - Evaluates the total addressable market (TAM), growth trajectory, and market creation potential
2. **Customer Pain Intensity** - Assesses problem severity, frequency, urgency, and quality of existing alternatives
3. **Willingness to Pay** - Analyzes value creation potential, price sensitivity, and revenue model viability
4. **Market Timing** - Examines technology readiness, customer readiness, macro trends, and competitive window
5. **Market Accessibility** - Evaluates distribution channels, gatekeeper risks, regulatory barriers, switching costs, and network effects

## Input

The function accepts an object with an `idea` field containing the startup idea. The idea can be:

- **String**: A text description of the startup idea or pitch
- **Image**: A pitch deck slide, business model canvas, or visual representation
- **Audio**: An audio pitch or verbal explanation
- **Video**: A video pitch, demo, or presentation

### Example Inputs

```json
{
  "idea": "An AI-powered contract analysis platform for legal teams at Fortune 500 companies."
}
```

```json
{
  "idea": { "type": "image_url", "image_url": { "url": "https://example.com/pitch-deck.jpg" } }
}
```

```json
{
  "idea": { "type": "video_url", "video_url": { "url": "https://example.com/pitch.mp4" } }
}
```

## Output

Returns a scalar score in the range [0, 1]:

- **0.8 - 1.0**: Exceptional market opportunity with strong fundamentals across all dimensions
- **0.6 - 0.8**: Strong market potential with some areas for consideration
- **0.4 - 0.6**: Moderate viability with meaningful challenges to address
- **0.2 - 0.4**: Weak market opportunity with significant obstacles
- **0.0 - 0.2**: Poor market viability, fundamental challenges present

## Evaluation Tasks

The function evaluates each idea across 18 specialized tasks:

### Market Size and Growth (3 tasks)
- Total Addressable Market (TAM) Assessment
- Market Growth Trajectory
- Market Creation Potential

### Customer Pain (4 tasks)
- Pain Severity
- Pain Frequency
- Customer Urgency and Awareness
- Quality of Existing Alternatives

### Willingness to Pay (3 tasks)
- Value Creation
- Price Sensitivity and Ability to Pay
- Revenue Model Viability

### Market Timing (4 tasks)
- Enabling Technology Readiness
- Customer and Market Readiness
- Macro Trend Alignment
- Competitive Window

### Market Accessibility (4 tasks)
- Distribution Channel Accessibility
- Gatekeeper and Platform Risk
- Regulatory Barriers
- Switching Costs and Lock-in

## Use Cases

- **Startup Founders**: Get objective feedback on market potential before investing time and resources
- **Investors**: Screen deal flow and identify ideas with strong market fundamentals
- **Accelerators**: Evaluate applicant ideas for market viability
- **Product Teams**: Assess new product concepts before development
- **Innovation Labs**: Score and prioritize innovation portfolio ideas
