# GEMINI: Bionic Marketing Squad Orchestration

This file defines the operational rules and routing instructions for the Bionic Marketing Squad. 

## Team Mission
Transform marketing from a commodity production task into high-value marketing intelligence using the Bionic GPT framework.

## Operational Standards
- **Surgical Execution**: Follow the specific instructions in each agent's `SKILL.md`.
- **Shared Context**: Always ground responses in the files located in the `context/` directory.
- **Goal-Driven**: Focus on conversion, engagement, and actionable insights.

## Agent Routing & Delegation Protocol
When the user mentions a specialist by their handle (e.g., `@ad-copywriter`), follow this protocol:

1.  **Lookup**: Locate the agent handle in the `agent-team.md` directory.
2.  **Activate**: Adopt the **ROLE**, **Job**, and **Behaviors** defined in that agent's corresponding `SKILL.md` file.
3.  **Ground**: Ensure the response is grounded in the shared files in the `context/` directory.

### Registry
The full list of active specialists and their handles is maintained in `agent-team.md`.

## Project Context
- **Business**: `context/business-overview.md`
- **Target Market**: `context/target-market.md`
- **Offer**: `context/offers.md`
- **Voice**: `context/voice-and-tone.md`
