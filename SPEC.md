Create a scalar function that scores the presentation quality of a YC product demo video.

Input schema:
- type: object with a single 'video' field of type video
- The video field contains a product demonstration video

This is a scalar function that returns a score from 0 to 1.

Evaluate the demo video across these dimensions:
1. Clear Value Proposition - opening establishes context, demonstrates core functionality, outcome-focused framing
2. Real Functionality vs Vaporware - evidence of working product, dynamic data, handling edge cases, technical depth
3. Production Quality - clear audio/video, readable UI, logical pacing, minimal glitches
4. Narrative Arc - establishes problem, introduces solution, demonstrates functionality, concludes with vision

The function should have 4 tasks, one for each dimension. Each task should use a vector.completion with binary HIGH/LOW responses and return the probability of HIGH.

IMPORTANT: Use simple input expressions like {"$jmespath": "input.video"} to pass the video to tasks.