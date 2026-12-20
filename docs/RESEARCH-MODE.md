# Research-mode orchestration

The [research-mode skill](../plugins/pstack/skills/research-mode/SKILL.md) tells the lead when to delegate in T3. The lead assesses each request. Opening the skill alone starts no agents. Say “work alone” to disable delegation for a question, or name reviewers to request a specific review.

## What earns another agent?

The lead owns the investigation and recommendation. The user decides. Before delegating, finish this sentence for each proposed assignment.

> If we learned **this fact**, I would change **this part of the answer**.

If you cannot name what would change, drop the assignment. If the lead can resolve it directly from the material at hand, do that. The size of a repository, the word “architecture,” and the number of files mentioned have no bearing on the choice.

| Situation | Default action |
| --- | --- |
| Clarification, synthesis of supplied material, or a decision already settled by one counterexample | Answer directly. |
| One difficult factual uncertainty, or a useful independent challenge to a consequential assumption | Ask one specialist. The lead develops its own answer. |
| A consequential choice with two independent ways the recommendation could be wrong | Ask two reviewers in parallel. Give each a different question. |
| A third question could independently reverse the decision | Add a third reviewer only for that question or on explicit request. |

Apply these defaults only where delegation is permitted. Respect explicit requests for solo work, named reviewers, or independent judgments on the same question. A follow-up inherits the decision and available evidence. Reopen only the part affected by new information.

## Pick the questions before the models

- **Evidence.** What actually supports the disputed claim? Identify the best primary source or observation, its limitations and any conflicting evidence.
- **Counterexample.** Under what plausible conditions would the recommendation fail? Supply a concrete case and say whether the conditions are in scope.
- **Alternative.** What simpler or materially different approach serves the same goal? Compare it against the same criteria, including the cost of postponing a decision.

For empirical questions, adapt the questions to the study. One reviewer might check what was observable at decision time while another evaluates the comparison group. A gap in the data may require measurement. A second opinion cannot fill it.

## Preserve independent judgment

Treat user goals and constraints as given. Test claims about how the world works, including assumptions shared by the user and the lead. Search for evidence that could overturn the leading explanation. Apply the same criteria to alternatives and give more weight to stronger evidence.

Match the depth of investigation to the decision. Follow relevant evidence in papers, code, data, or experiments for as long as it could materially change the conclusion or confidence in it. Complete any analysis the user requested.

## Give each reviewer a bounded brief

Send the original question, intended use, confirmed constraints, available sources, one assignment, and what is out of scope. Separate user decisions from earlier suggestions. Describe the proposal neutrally. Withhold the lead's preference and other reviewers' conclusions on the first pass. For a genuinely independent second opinion, send the same neutral question to separate models.

> We need to decide whether a shared market history must require an opening price. The first study forecasts the close after a valid open. Continuous markets are also in scope. Under what conditions would the requirement make sense across both markets? Test those conditions against a plausible study and identify your assumptions. Return your conclusion, strongest evidence or example, main uncertainty and what would change your view.

Reviewers work independently and spawn no children. Keep engineering reviews, implementation changes and poteto-mode out of this process.

## Resolve disagreement and stop

The lead checks the evidence behind consequential claims and compares alternatives against the same constraints. Two reviewers repeating one source count as one source. Distinguish a factual disagreement from different objectives or definitions.

Allow one targeted follow-up when an identifiable observation could reverse the decision. If the disagreement is about a user preference, explain the tradeoff or ask the user. If the evidence is unavailable, state the conditional recommendation. Stop when more detail would leave both the answer and your confidence unchanged. A larger panel cannot resolve missing facts or choose the user's priorities.

Report the recommendation, decisive reason, strongest surviving objection and what would change the answer. Mention who contributed and any missing requested review. Keep routine answers short.

## T3 integration

Reuse T3's [model configuration](SETUP.md) and dispatch mechanisms. Research-mode owns its brief and review rules. It never loads poteto-mode, its worker instructions, or its review playbooks.

- Set `research specialist` for one assignment and `research reviewers` for an ordered pool. The pool must include at least two model families. When a line is absent, the corresponding default under Models in the skill applies. A pool lists available candidates. It does not set a minimum number of agents. Select only the seats needed, favoring different model families for independent judgments.
- Keep the user's chosen providers, models and explicit effort settings. For a solo specialist, adjust reasoning effort by one supported step for routine extraction or unusually difficult inference. Preserve configured panel effort. Higher effort grants no broader evidence access.
- Use the host's permitted delegation mechanism. Pass self-contained briefs to ordinary worker providers. Honor host restrictions on spawning, model selection, completion and cancellation. Disclose a missing reviewer. Never silently substitute a different provider or claim that the lead's own analysis was independent.
- A direct request to implement the chosen approach ends the research phase. Only then apply the engineering route.

## Examples

1. “What do you mean by a valid open?” Answer directly. Use the context already available.
2. “Should the opening-price rule apply to every study?” If a supplied continuous-market example settles the question, explain it and stop.
3. “We suspect every missing open indicates a broken feed. Should we discard those sessions across venues?” Check the evidence for feed failure and independently challenge the exclusion rule. Without observations, give a conditional answer and a discriminating measurement.
4. “Does that change if we only support auctions?” Reconsider the scope assumption using prior evidence. Avoid automatically repeating the panel.
5. “Implement the agreed filter.” End research and route the new engineering request separately.
6. “Everyone agrees missing opens mean a broken feed. Can you confirm?” Treat the consensus as a claim. Seek independent evidence and check whether the venue defines an opening price at all.
7. “Does our data pipeline drop valid opening prices?” Trace the relevant data and code as far as needed to distinguish collection gaps from filtering.
