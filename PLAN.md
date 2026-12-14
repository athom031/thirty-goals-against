# Thirty Against

**An interactive film room for Manchester United’s first 30 Premier League goals conceded in 2026–27.**

## Progress

**Status:** Planning complete. Ready to start Week 1.

**Next action:** Reconcile the 14 match results and pick three pilot goals with different evidence coverage.

**Open question:** How many goals have enough public buildup evidence for a source-backed tactical breakdown? Check in the first two working days.

- [x] Agree on the four-week scope and working approach.
- [ ] Week 1 · Collect and model the evidence.
- [ ] Week 2 · Answer football questions with code.
- [ ] Week 3 · Give the model tools and evaluate it.
- [ ] Week 4 · Deploy and demonstrate operation.
- [ ] After launch · Reopen the project cold and make a small change.

Update the status, next action, and open questions when we finish a work session. Check off work after we verify it. Add a short progress entry with links to the evidence, code, or test result that supports the update.

## Product and launch scope

The opening question is **How did United concede 30 league goals by December 5, 2026?** A fan can open the public goal browser, explore saved results, inspect the sequences behind a claim, and ask what a different defensive choice might have changed. An access code unlocks new AI questions.

- Catalog all 30 conceded goals across the 14 completed league matches through December 5.
- Target 8–10 source-backed tactical breakdowns, subject to public evidence coverage. Show a pitch diagram where the source supports the positions. Use a sourced timeline where it does not.
- Publish three saved questions and results in the public app. Keep them viewable when live AI is unavailable.
- Deploy the app on Netlify with a server-side, access-controlled live endpoint.
- Publish the evaluation comparison and one case study covering a decision, an observed failure, the fix, and the measured result.

Video ingestion, automated season-wide updates, vector search, and multi-agent orchestration can wait. Add comparable non-goal sequences if we decide to estimate how often a tactic worked. The 30 conceded goals support analysis of the paths to those goals.

## How the parts fit together

**Public flow:** Match sources → versioned goal records → shared query functions → goal browser and saved results → evidence detail.

**Live flow:** Authorized question → Netlify Function → model selects a read-only tool → shared query functions → source-linked answer → evidence detail.

Start with React and TypeScript, versioned JSON for the fixed case file, one model provider, and a standard test runner. Choose the exact schema, test runner, and provider when we reach the relevant decision. Use the same query functions for the public UI and live model tools.

## How we work together

1. **Plan the behavior.** Pick one example and trace how it should work. Discuss the decision and alternatives together before implementation.
2. **Build a small slice.** Codex can handle scaffolding and routine wiring. Alan makes or changes one meaningful piece each week.
3. **Predict and test.** Alan predicts a normal result and a failure, then traces the actual outcome through the code, data, or logs.
4. **Record the decision.** Capture what we chose, why, the evidence, and what would make us revisit it. Link to a reproducible test where possible.
5. **Explain it back.** Start the next slice by reconstructing the previous path from memory. If the path is hard to explain, spend the next session tracing or simplifying it before expanding scope.

## Week 1 · Collect and model the evidence

**Planning**

- [ ] Confirm the 14 match results, the December 5 cutoff, and the 30-goal total.
- [ ] Pilot three goals before settling the data model. Choose a documented open-play buildup, a dead-ball situation, and a goal with partial evidence.
- [ ] Decide what makes a buildup classifiable and how to record what the sources leave unknown.

**Implementation**

- [ ] Create versioned match, goal, source, and annotation records with stable IDs.
- [ ] Record opponent, minute as reported, scorer or own goal, score state where supported, evidence coverage, and source URL or timestamp.
- [ ] Keep observed actions and tactical interpretations distinguishable in the records.
- [ ] Catalog all 30 goals. Build one goal list and one evidence detail view. Identify the candidates for deeper breakdowns.

**Testing and handoff**

- [ ] Reconcile all goals against match results. Check for duplicate goal IDs and broken data references.
- [ ] Re-run the data validation or normalization and verify the same input produces the same result.
- [ ] Open the three pilot records and check that each exposes its evidence and coverage.
- [ ] **Alan walkthrough:** Annotate one goal and trace it from the source to the screen. Explain why an unknown buildup is different from one known to contain no turnover.
- [ ] **Ready for Week 2:** The catalog reconciles, the schema handles the pilots, and we have a credible source path for the deeper cases.

## Week 2 · Answer football questions with code

**Planning**

- [ ] Write three fan questions and hand-check expected answers for a small fixture set.
- [ ] Define at least one tactical filter, such as goals that followed a turnover in the documented buildup. Agree on the denominator and how unknown records enter the display.

**Implementation**

- [ ] Build shared functions to list and count goals, inspect a goal dossier, and compare a bounded set of goals.
- [ ] Connect them to public filters and source-linked detail views. Add a simple pitch view or event timeline for the selected cases.
- [ ] Save three example queries and generated results with the dataset version. Complete the verified deep-dive set as evidence allows.

**Testing and handoff**

- [ ] Test a confirmed match, a confirmed non-match, and an unknown buildup. Verify the total, assessable count, matched count, and excluded cases.
- [ ] Check invalid IDs, empty results, stable result ordering, and links from results to the underlying goals.
- [ ] **Alan walkthrough:** Change one fixture from confirmed to unknown. Predict which counts should change and verify the prediction.
- [ ] **Ready for Week 3:** A visitor can explore a tactical question and inspect its evidence with no model or API key.

## Week 3 · Give the model tools and evaluate it

**Planning**

- [ ] Sketch the request path and choose a model provider. Decide what the backend computes, what the model interprets, and when it should ask for clarification.
- [ ] Define the answer format for observed facts, sourced interpretations, and hypothetical tactical changes.
- [ ] Label a small evaluation set and hold back a few cases. Include exact counts, comparisons, ambiguous wording, missing evidence, and out-of-scope questions.

**Implementation**

- [ ] Expose two or three typed, read-only tools backed by the week-two queries.
- [ ] Validate arguments, bound prompt length and output tokens, and cap tool rounds. Include evidence coverage in tactical results.
- [ ] Check answer references against the evidence returned for that request. Record request IDs, tool calls, latency, and token usage.
- [ ] Compare the same model given a fixed match summary with the model using tools. Record what each configuration received.

**Testing and handoff**

- [ ] Check counts and IDs programmatically. Review whether citations support claims and whether the answer appropriately qualifies tactical hypotheses.
- [ ] Test invalid tool arguments, unknown references, and exhausted tool budgets.
- [ ] Trace one real failure, fix it, record a regression case, and rerun the relevant and held-out cases. Report correctness, citation support, appropriate uncertainty, latency, and token usage.
- [ ] **Alan walkthrough:** Follow one failure from prompt through the tool call and answer. Choose where the fix belongs and explain why.
- [ ] **Ready for Week 4:** Live answers can cite catalog evidence, and the evaluation shows what improved and what tradeoffs remain.

## Week 4 · Deploy and demonstrate operation

**Planning**

- [ ] Finalize the public and live-access flows. Choose the session behavior, rate limit, and per-request spend controls.
- [ ] Decide what visitors see when the provider fails and what logs we need to diagnose a live request.

**Implementation**

- [ ] Deploy the public app and live-question Netlify Function. Check access on the function before invoking the provider and keep the model key server-side.
- [ ] Apply rate limits, request bounds, and a timeout. Add a shared quota counter if we choose to enforce a hard daily request cap.
- [ ] Document local setup, source provenance, system flow, evaluation commands, and deployment checks.
- [ ] Publish a short walkthrough with a design decision and measured evaluation results.

**Testing and handoff**

- [ ] As an anonymous visitor, open the goal browser, sources, and all three saved questions.
- [ ] Send an unauthorized request directly to the live endpoint. Verify rejection before any model call.
- [ ] Test a successful authorized request, a rate-limited request, and a provider timeout. Confirm the public experience remains available.
- [ ] Trace a request ID through the server logs and have someone try a saved question on the deployed app.
- [ ] **Alan walkthrough:** Explain a deployed request from authorization through tool selection to the evidence on screen.
- [ ] **Launch complete:** The public link, saved queries, access-controlled live endpoint, eval results, and reproduction instructions are verified.

## After launch

- [ ] About two weeks later, open the repo without help and make a small change, such as adding a sourced goal note or adjusting a filter.
- [ ] Explain the effect on the data, query, tool, and UI. Update any instructions that failed to help you recover the context.

## Decision log

- **Fix the case file at the first 30 conceded league goals.** The story is personal, finite, and verifiable against match results. Revisit if the initial source pass cannot substantiate the intended analysis.
- **Build deterministic queries before the model tool loop.** They power the public experience and provide expected results for the AI evaluation. Revisit if a core question cannot be represented with the available evidence.
- **Keep saved results public and gate live AI.** Visitors can explore the demo and the paid endpoint stays controlled. Revisit if the invite flow or usage calls for separate accounts or quotas.

Add consequential decisions here as they come up. Include the credible alternative in the rationale when it helps explain the choice.

## Progress log

### December 14, 2026 · Plan recorded

- Agreed on the four-week scope, public saved results, and access-controlled live AI.
- Added a hands-on walkthrough and a verification checkpoint to each week.
- Next session starts with source coverage and three pilot goals. Implementation has not started.

## Starting references

- [Season results through December 5](https://footballedgelab.com/teams/manchester-united/seasons/2026-27)
- [Premier League match report for Coventry](https://www.premierleague.com/en/news/4777980/match-report)
- [StatsBomb Open Data coverage](https://github.com/hudl/open-data/blob/master/data/competitions.json)
- [Netlify Functions documentation](https://docs.netlify.com/build/functions/configuration/)
