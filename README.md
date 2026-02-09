# Demo Video Quality Scorer

A scalar function that scores the presentation quality of Y Combinator-style product demo videos on a 0-1 scale.

## Overview

This function evaluates product demonstration videos across four key dimensions of demo excellence, returning a single quality score from 0 (poor demo) to 1 (excellent demo).

## Input

The function accepts a single input:

- **video** (required): A product demonstration video to evaluate. This should be a YC-style demo showcasing a startup's product, including screen recordings, narration, and/or presenter footage.

## Evaluation Dimensions

### 1. Clear Value Proposition
Evaluates whether the demo effectively communicates what the product does and why it matters:
- Does the opening quickly establish context?
- Is core functionality demonstrated within the first minute?
- Is the explanation accessible without insider jargon?
- Are outcomes and transformations emphasized over features?

### 2. Real Functionality vs Vaporware
Assesses evidence that the demo shows a real, working product:
- Is the product being used live or are we seeing mockups?
- Does the demo show dynamic data with natural variation?
- Are there signs of a production environment (URLs, timestamps)?
- Are technical claims specific and credible?

### 3. Production Quality
Rates the technical execution of the video itself:
- Is audio clear and properly leveled?
- Is video resolution sufficient and sharp?
- For screen recordings, is the UI readable?
- Is pacing logical and transitions smooth?

### 4. Narrative Arc
Evaluates whether the demo tells a compelling story:
- Does it establish a problem that viewers feel?
- Is the product introduced as the natural solution?
- Does demonstration build from simple to complex?
- Is there a satisfying conclusion with vision?

## Output

Returns a scalar value between 0 and 1:
- **0.0 - 0.25**: Poor demo quality - significant issues across multiple dimensions
- **0.25 - 0.5**: Below average - notable weaknesses in presentation
- **0.5 - 0.75**: Good quality - solid execution with room for improvement
- **0.75 - 1.0**: Excellent demo - strong execution across all dimensions

## Use Cases

- **Investor Pre-Screening**: Prioritize which demo videos warrant full viewing
- **Founder Self-Assessment**: Evaluate demos before publishing and iterate
- **Accelerator Evaluation**: Compare presentation quality across applicants
- **Content Quality Control**: Set minimum thresholds for published demos
- **Competitive Analysis**: Evaluate competitor demo quality

## Example

```json
{
  "video": {
    "type": "video_url",
    "video_url": {
      "url": "https://example.com/startup-demo.mp4"
    }
  }
}
```

Returns a score like `0.73`, indicating good demo quality with some areas for improvement.
