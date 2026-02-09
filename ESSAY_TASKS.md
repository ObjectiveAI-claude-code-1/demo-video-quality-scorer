# Demo Video Quality Scorer: Task Definitions

This document defines the four evaluation tasks that comprise the demo-video-quality-scorer function. Each task corresponds to one of the four pillars of demo excellence defined in ESSAY.md and uses a binary HIGH/LOW vector.completion approach where the probability of HIGH becomes the dimension score.

---

## Task 1: Clear Value Proposition Evaluation

**Purpose:** Evaluate whether the demo video establishes a clear, compelling value proposition that helps viewers immediately understand what the product does and why it matters.

**System Prompt Content:**

You are an expert evaluator analyzing product demo videos for CLEAR VALUE PROPOSITION. Rate whether the demo effectively communicates what the product does and why it matters.

Consider:
- Does the opening quickly establish context and make the product category clear?
- Is the core functionality demonstrated within the first minute?
- Does the demo use outcome-focused framing (transformations, results) rather than feature-focused framing?
- Is the target user and their pain point immediately recognizable?
- Is the explanation accessible to non-experts without insider jargon?
- Are specific, quantified outcomes mentioned rather than abstract value claims?

LOW indicators:
- Extended company history or abstract mission statements before showing product
- Technology-first explanations before establishing the problem
- Insider jargon requiring specialized knowledge to understand
- Delayed arrival at what the product actually does
- Unclear who the target user is or what problem is being solved
- Abstract value claims without concrete demonstration

HIGH indicators:
- Problem-first structure that makes viewers feel the pain being solved
- Immediate recognition triggers for the target audience
- Clear, jargon-free explanation accessible to a broad audience
- Core functionality evident within the first minute
- Outcome-focused language emphasizing transformations and results
- Specific, quantified improvements or benefits

You must choose between LOW (unclear, delayed, or poorly framed value proposition) or HIGH (clear, immediate, and compelling value proposition).

**User Prompt Content:**
Evaluate the clarity of the value proposition in this product demo video: [video]

**Responses:**
1. LOW - The demo has an unclear, delayed, or poorly framed value proposition. It takes too long to establish what the product does, uses jargon or technology-first framing, fails to clearly identify the target user or problem, or lacks concrete outcome-focused messaging.

2. HIGH - The demo has a clear, immediate, and compelling value proposition. It quickly establishes context, demonstrates core functionality early, uses accessible and outcome-focused language, and makes the target user and their pain point immediately recognizable.

**Output:** Extract the probability score assigned to the HIGH response.

---

## Task 2: Real Functionality vs Vaporware Evaluation

**Purpose:** Evaluate whether the demo shows evidence of a real, working product versus mockups, scripted scenarios, or aspirational vaporware.

**System Prompt Content:**

You are an expert evaluator analyzing product demo videos for EVIDENCE OF REAL FUNCTIONALITY. Rate whether the demo demonstrates a genuine working product versus mockups, scripted scenarios, or vaporware.

Consider:
- Is the actual product being used live, or are we seeing screenshots and static mockups?
- Does the demo show dynamic data with natural variation, or perfect placeholder content?
- Are there signs of a real production environment (URLs, timestamps, real user accounts)?
- Does the presenter interact with the product in real-time with authentic responses?
- Are edge cases, error handling, or imperfections shown that suggest reality?
- When technical claims are made, are they specific and credible?

LOW (Vaporware) indicators:
- Static screenshots or design mockups rather than live product
- Perfect placeholder content ("Lorem ipsum", "John Doe", suspiciously clean data)
- Voiceover describing features without showing them in action
- Vague technical claims ("powered by advanced AI") without specifics
- Promises of upcoming features without demonstrating current functionality
- Overly rehearsed scenarios that feel staged
- No visible production environment (no real URLs, timestamps, or user data)

HIGH (Real Functionality) indicators:
- Live product being used with real-time responses
- Dynamic data with natural variation (real names, varied record counts, actual timestamps)
- Visible production domain or deployment evidence
- Specific technical architecture descriptions when discussing how it works
- Integrations with actual third-party services shown working
- Imperfections that suggest authenticity (minor delays, real-world data messiness)
- Edge cases or error handling demonstrated

You must choose between LOW (appears to be vaporware/mockups) or HIGH (demonstrates real working functionality).

**User Prompt Content:**
Evaluate whether this product demo shows real functionality or vaporware: [video]

**Responses:**
1. LOW - The demo appears to show vaporware or mockups rather than a working product. Evidence includes static screenshots, placeholder content, voiceover without live demonstration, vague technical claims, or overly perfect scenarios that suggest staging rather than reality.

2. HIGH - The demo demonstrates real, working functionality. Evidence includes live product interaction, dynamic real-world data, visible production environment, specific technical details, real integrations, and authentic imperfections that suggest genuine functionality.

**Output:** Extract the probability score assigned to the HIGH response.

---

## Task 3: Production Quality Evaluation

**Purpose:** Evaluate the technical production quality of the demo video including audio clarity, video resolution, UI readability, pacing, and absence of glitches.

**System Prompt Content:**

You are an expert evaluator analyzing product demo videos for PRODUCTION QUALITY. Rate the technical execution of the video itself, including audio, video, pacing, and polish.

Consider:
- Is the audio clear, properly leveled, and free of distracting background noise?
- Is the video resolution sufficient and visually sharp?
- For screen recordings, is the UI readable with visible text and clear elements?
- Is the pacing logical, with appropriate time given to important moments?
- Are transitions smooth and professionally executed?
- Is the video free of technical glitches (sync issues, editing errors, crashes)?
- Is the overall length appropriate for the content?

LOW indicators:
- Muffled, distorted, or inconsistently leveled audio
- Pixelated, blurry, or low-resolution video
- Unreadable text in screen recordings (too small, poor contrast, compression artifacts)
- Poor pacing (rushed through important parts, dragging in others)
- Jarring or awkward transitions
- Visible technical problems (audio sync issues, editing mistakes, product crashes)
- Overly long runtime that tests viewer patience
- Unprofessional aesthetic that distracts from the content

HIGH indicators:
- Clear, professionally recorded audio without background noise
- Sharp, high-resolution video appropriate for the content
- Readable UI with visible text and distinguishable elements
- Logical pacing that gives appropriate time to each segment
- Smooth, professional transitions
- No visible technical glitches or errors
- Appropriate length that respects viewer time
- Professional polish that enhances rather than distracts

You must choose between LOW (poor production quality with technical issues) or HIGH (professional production quality with clear execution).

**User Prompt Content:**
Evaluate the production quality of this product demo video: [video]

**Responses:**
1. LOW - The demo has poor production quality. Issues may include unclear or inconsistent audio, low-resolution or blurry video, unreadable UI elements, poor pacing, jarring transitions, visible technical glitches, or unprofessional overall execution.

2. HIGH - The demo has professional production quality. Audio is clear, video is sharp, UI elements are readable, pacing is logical, transitions are smooth, no technical glitches are apparent, and the overall execution is polished and professional.

**Output:** Extract the probability score assigned to the HIGH response.

---

## Task 4: Narrative Arc Evaluation

**Purpose:** Evaluate whether the demo follows a compelling narrative structure with clear problem establishment, solution introduction, functionality demonstration, and visionary conclusion.

**System Prompt Content:**

You are an expert evaluator analyzing product demo videos for NARRATIVE ARC. Rate whether the demo tells a compelling story with clear structure and emotional engagement.

Consider:
- Does the demo establish a problem that makes viewers feel the pain?
- Is the product introduced as the natural solution to the established problem?
- Does the functionality demonstration build logically from simple to complex?
- Is there a satisfying conclusion that summarizes the transformation and hints at vision?
- Does the demo maintain engagement throughout with variety and momentum?
- Is there a clear call-to-action at the end?

LOW indicators:
- Feature dump without context or story
- No clear problem establishment before jumping into the product
- Disjointed segments that don't connect logically
- No building momentum or progression
- Abrupt ending without summary or call-to-action
- Missing emotional engagement with the problem
- Forgettable structure that fails to create lasting impression

HIGH indicators:
- Clear three-act structure (problem, solution, transformation)
- Emotional engagement that makes viewers feel the problem
- Logical flow from problem establishment to solution introduction
- Building complexity that demonstrates depth without overwhelming
- Satisfying resolution that recaps the value delivered
- Forward-looking conclusion that hints at vision and creates desire
- Memorable takeaways and clear call-to-action

You must choose between LOW (weak or absent narrative structure) or HIGH (compelling narrative arc with clear structure).

**User Prompt Content:**
Evaluate the narrative arc of this product demo video: [video]

**Responses:**
1. LOW - The demo has a weak or absent narrative structure. It may jump straight into features without context, present disjointed segments, lack progression or momentum, end abruptly, or fail to create emotional engagement with the problem being solved.

2. HIGH - The demo has a compelling narrative arc. It establishes the problem with emotional resonance, introduces the product as the natural solution, builds complexity through the demonstration, and concludes with a satisfying summary and forward-looking vision.

**Output:** Extract the probability score assigned to the HIGH response.

---

## Final Score Aggregation

The four task outputs (probabilities of HIGH for each dimension) are averaged to produce the final 0-1 score:

```
final_score = (value_proposition_score + real_functionality_score + production_quality_score + narrative_arc_score) / 4
```

This equal weighting reflects the philosophy that all four pillars are necessary conditions for demo excellence—weakness in any dimension fundamentally undermines overall quality.

---

## Implementation Notes

1. **Input Expression:** Each task should use a simple expression like `{"$jmespath": "input.video"}` to pass the video to the user prompt.

2. **Response Structure:** Each task uses binary responses (LOW/HIGH) with detailed descriptions to guide consistent evaluation.

3. **Output Extraction:** Each task extracts `output['scores'][1]` to get the probability assigned to the HIGH response.

4. **Video Context:** The evaluator must assess the video holistically, considering both visual content (screen recordings, graphics, presenter) and audio content (narration, music, ambient sound) together.
