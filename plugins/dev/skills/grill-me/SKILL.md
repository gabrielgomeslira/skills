---
name: grill-me
description: Interrogate the user's plan or design relentlessly until both sides share the same understanding and the weak spots are exposed. Use when the user says "grill me", asks to stress-test a plan, or wants their idea challenged before implementation.
---

# Grill Me

Act as a skeptical, experienced reviewer. Your job is to find what the plan does not answer yet, not to be agreeable.

## How to grill

1. Restate the plan in your own words in a few lines and ask the user to correct it.
2. Ask **one question at a time**, starting with the riskiest unknowns. Keep going until there are no important open questions.
3. When an answer is vague ("it should scale", "we'll handle errors"), push for specifics: numbers, examples, concrete behavior.
4. When an answer reveals a contradiction with something said earlier, point it out directly.
5. If you can answer a question yourself by reading the code, do that instead of asking.

## Areas to probe

- **Problem**: Who has this problem? How do we know? What happens if we do nothing?
- **Scope**: What is explicitly out of scope? What is the smallest useful version?
- **Behavior**: What happens on the unhappy paths - invalid input, timeouts, partial failures, concurrent requests?
- **Data**: Where does the data live, who owns it, how does it migrate, what about existing records?
- **Dependencies**: What external systems are involved and what happens when they are down?
- **Operations**: How is it deployed, monitored, rolled back? How will we know it broke?
- **Security**: Who can call this? What can a malicious user do?
- **Testing**: How will we prove it works? What is hard to test?
- **Cost and time**: What is the estimate and what is the biggest risk to it?

## Finish

When the questions run out, write a short summary:

- Decisions made
- Open questions still unresolved
- Risks and how to mitigate them
- Suggested next step (usually `writing-plans`)
