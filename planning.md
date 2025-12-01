# Research Plan: Opponent Modeling in Multi-Agent LLM Systems

## Research Question

**Do AI agents form mental models of each other in social deduction games, and does opponent modeling improve performance?**

Specifically: Will AI agents playing Werewolf/Mafia with explicit opponent modeling mechanisms outperform agents without such mechanisms in terms of win rates, role identification accuracy, and strategic decision-making?

## Background and Motivation

### Why This Matters

Large language models demonstrate impressive capabilities in dialogue, reasoning, and even Theory of Mind tasks (Kosinski 2024: GPT-4 achieves 75% on false-belief tasks). However, it remains unclear whether these ToM capabilities translate to **dynamic, multi-agent competitive scenarios** where deception, persuasion, and strategic reasoning are essential.

Social deduction games like Werewolf and Mafia provide an ideal testbed because they require:
- Hidden information and uncertainty
- Deception detection and generation
- Multi-round belief updates
- Strategic communication timing
- Trust calibration under pressure

### Gap in Literature

**Key Finding from Literature Review**: Existing research shows that:
1. LLMs have baseline ToM capabilities (Kosinski 2024)
2. Explicit belief modeling improves Werewolf performance (Chen et al. 2023)
3. Pure LLM agents can play social deduction games (Kim 2023, multiple 2024-2025 papers)

**HOWEVER**: No study has systematically compared:
- Agents with **explicit opponent modeling** vs. **no explicit opponent modeling**
- Both **performance metrics** (win rate) AND **mental model quality** (belief accuracy)
- Whether mental models **spontaneously emerge** or must be **explicitly engineered**

### Our Contribution

This research will fill that gap by:
1. Implementing two agent types: explicit opponent modeling vs. dialogue-only
2. Measuring both game performance AND internal belief state quality
3. Analyzing whether distinct mental models of specific players emerge
4. Testing if opponent modeling provides measurable advantages in social deduction

## Hypothesis Decomposition

### Primary Hypothesis
Agents with explicit opponent modeling will outperform dialogue-only agents in Werewolf games.

### Sub-Hypotheses (Testable)

**H1: Performance Advantage**
- H1a: Opponent-modeling agents will have higher win rates (>10% improvement)
- H1b: Win rate advantage will be larger for villagers than werewolves (villagers need inference)

**H2: Inference Quality**
- H2a: Opponent-modeling agents will identify hidden roles more accurately (>15% improvement)
- H2b: Role identification will occur faster (fewer rounds to correct identification)

**H3: Belief Dynamics**
- H3a: Opponent-modeling agents will maintain more consistent beliefs across rounds
- H3b: Belief updates will be more responsive to new evidence (faster convergence)

**H4: Strategic Behavior**
- H4a: Opponent-modeling agents will exhibit more targeted communication (address specific players)
- H4b: Deception will be more effective (werewolf lies less detectable)

### Operationalization

| Hypothesis | Metric | Measurement Method | Success Criterion |
|------------|--------|-------------------|------------------|
| H1a | Win rate | Fraction of games won | >10% improvement |
| H1b | Win rate by role | Separate win rates for villager/werewolf | Larger villager Δ |
| H2a | Role ID accuracy | P(correct role belief) at end of game | >15% improvement |
| H2b | ID speed | Round number when correct belief first formed | <2 rounds faster |
| H3a | Belief consistency | Variance in belief scores for same player | <20% variance |
| H3b | Convergence rate | Rounds until stable belief | <1.5 rounds faster |
| H4a | Communication targeting | % of statements mentioning specific players | >20% increase |
| H4b | Deception effectiveness | Werewolf survival rate when lying | >10% improvement |

## Proposed Methodology

### Approach Overview

We will implement a **simplified Werewolf game** with real LLM agents (GPT-4 via API) and compare two agent architectures:

1. **Baseline Agent (Dialogue-Only)**: Uses conversation history as context but no explicit belief tracking
2. **Opponent-Modeling Agent**: Maintains explicit belief state about each player's likely role and updates beliefs based on discourse

### Why This Approach?

**Rationale for Simplified Werewolf**:
- Full Werewolf with 12+ players is computationally expensive (~$50-100 per game)
- Literature shows core strategic dynamics emerge with 5-6 players
- Simplified version allows more replications for statistical power
- Focus on core mechanics: hidden roles, discussion, voting, role inference

**Rationale for GPT-4**:
- State-of-the-art ToM capabilities (75% false-belief success, Kosinski 2024)
- Strong strategic reasoning and communication
- API access enables real experiments (not simulations)
- Cost-effective for research scale (~$0.10-0.20 per game with 5 players)

**Rationale for Two-Agent Comparison**:
- Chen et al. (2023) showed RL+belief modeling beats pure LLM
- Our question: Is it the belief modeling specifically that helps?
- Clean A/B test isolates the opponent modeling variable
- Simpler than multi-way comparison, easier to interpret

### Experimental Steps

#### Phase 1: Environment Setup (1-2 hours)

1. **Create virtual environment**
   - Use `uv venv` for isolated environment
   - Initialize `pyproject.toml` for this workspace only
   - Install: `openai`, `anthropic`, `numpy`, `pandas`, `matplotlib`, `seaborn`

2. **Implement game environment**
   - Simple Werewolf rules: 5 players (3 villagers, 2 werewolves)
   - Game phases: Night (werewolf kills), Day Discussion, Day Vote
   - Win conditions: Villagers eliminate all werewolves OR werewolves equal/exceed villagers
   - Log all game states, actions, and communications

3. **API integration**
   - Use OpenAI API for GPT-4 agents
   - Implement retry logic with exponential backoff
   - Track token usage and costs
   - Set temperature=0.7 for strategic variety

#### Phase 2: Agent Implementation (2-3 hours)

**Baseline Agent Architecture**:
```
Input: Game state + conversation history
↓
LLM (GPT-4) with role-specific prompt
↓
Output: Action (statement, vote, kill)
```

**Opponent-Modeling Agent Architecture**:
```
Input: Game state + conversation history
↓
Belief Update Module: Update role probabilities for each player
↓
LLM (GPT-4) with role-specific prompt + current beliefs
↓
Output: Action (statement, vote, kill) + updated beliefs
```

**Belief Representation**:
- For each player: `{player_id: {role_probs: {"villager": p1, "werewolf": p2}, confidence: c, evidence: [list]}}`
- Initialize with prior (uniform for villagers, informed by role for werewolves)
- Update after each statement using Bayesian-inspired heuristics

**Key Implementation Details**:
- Both agents use same base LLM (GPT-4) for fairness
- Opponent-modeling agent explicitly prompted to reason about beliefs
- Conversation history identical for both (same information access)
- Random seed controlled for reproducibility

#### Phase 3: Pilot Study (1-2 hours)

**Sample Size Calculation**:
- Expected effect size: medium (Cohen's d ≈ 0.5)
- Power: 0.8, Alpha: 0.05
- Required: ~64 games per condition (128 total)
- **Pilot**: 20 games per condition (40 total) to validate

**Pilot Goals**:
1. Verify game mechanics work correctly
2. Check agents produce valid actions
3. Estimate variance for power analysis
4. Debug belief tracking implementation
5. Validate logging captures all needed data

**Pilot Protocol**:
- 20 games: Baseline vs. Random opponents
- 20 games: Opponent-Modeling vs. Random opponents
- Randomize role assignments
- Log everything: game states, beliefs, communications, outcomes

#### Phase 4: Main Experiments (2-4 hours)

**Experimental Conditions**:

| Condition | Agent Type | N Games | Purpose |
|-----------|-----------|---------|---------|
| 1 | 5x Baseline | 30 | Baseline performance |
| 2 | 5x Opponent-Modeling | 30 | Treatment performance |
| 3 | 3x Baseline + 2x Opponent-Modeling | 30 | Mixed environment |
| 4 | 2x Baseline + 3x Opponent-Modeling | 30 | Reverse mixed |

**Total**: 120 games (estimated cost: $12-24 with GPT-4)

**Randomization**:
- Random role assignment each game
- Random player order
- Multiple random seeds for replication

**Data Collection**:
- Game outcome (winner: villagers/werewolves)
- Individual win/loss for each agent
- Role assignment for each player
- Full conversation logs
- Belief trajectories (opponent-modeling agents)
- Vote patterns
- Kill patterns (werewolves)
- Execution timestamps

#### Phase 5: Analysis (2-3 hours)

**Statistical Analysis Plan**:

1. **Primary Outcome: Win Rate**
   - Two-sample t-test: Opponent-Modeling vs. Baseline win rates
   - Separate by role: villager wins, werewolf wins
   - Effect size: Cohen's d
   - Confidence intervals: 95%

2. **Secondary Outcome: Role Identification**
   - Accuracy: P(correct belief about each player at end game)
   - Speed: Round number when first correct
   - Compare using t-tests and survival analysis

3. **Belief Dynamics**
   - Consistency: Variance in beliefs for same player over time
   - Convergence: Time to stable beliefs
   - Responsiveness: Belief change after key events

4. **Behavioral Analysis**
   - Communication patterns: targeting, timing, content
   - Voting patterns: consistency with stated beliefs
   - Deception analysis: werewolf lies and detection

**Robustness Checks**:
- Sensitivity to random seed (run subset with different seeds)
- Sensitivity to player count (try 4 or 6 players)
- Outlier analysis (games with unusual patterns)

**Qualitative Analysis**:
- Case studies: 5 best and 5 worst games for each agent type
- Identify common failure modes
- Document emergent strategies

### Baselines

**Agent Baselines** (in order of sophistication):

1. **Random Agent** (control): Random valid actions
   - Purpose: Lower bound on performance
   - Expected win rate: ~40% (chance level)

2. **Rule-Based Agent** (traditional AI): Heuristic rules
   - Purpose: Non-learning AI baseline
   - Expected win rate: ~45-50%
   - Not implemented due to time constraints, using Random instead

3. **Baseline LLM Agent** (pure GPT-4): Our baseline
   - Purpose: LLM without opponent modeling
   - Expected win rate: ~50-55% (literature: Kim 2023)

4. **Opponent-Modeling Agent** (GPT-4 + beliefs): Our treatment
   - Purpose: LLM with explicit opponent modeling
   - Expected win rate: ~60-65% (literature: Chen et al. 2023 RL+belief)

**Human Baselines** (from literature):
- Novice players: ~50% win rate
- Intermediate: ~60% win rate
- Experts: ~70-75% win rate
- Our agents expected between novice and intermediate

### Evaluation Metrics

#### Primary Metrics (Must Have)

1. **Win Rate** (main outcome)
   - Definition: Percentage of games where agent's faction wins
   - Calculation: (# faction wins) / (# total games)
   - Why: Direct measure of strategic success
   - Interpretation: Higher = better performance

2. **Role Identification Accuracy** (opponent modeling quality)
   - Definition: Percentage of correct role beliefs at end game
   - Calculation: P(belief matches true role) for all players
   - Why: Measures mental model accuracy
   - Interpretation: Higher = better opponent understanding

3. **Belief Consistency** (mental model coherence)
   - Definition: Variance in belief scores for same player over time
   - Calculation: σ²(belief_scores_for_player_i)
   - Why: Inconsistent beliefs suggest poor mental model
   - Interpretation: Lower = more coherent reasoning

#### Secondary Metrics (Nice to Have)

4. **Role Identification Speed**
   - Definition: Round number when correct role first identified
   - Why: Faster identification enables better strategy
   - Interpretation: Lower = faster learning

5. **Communication Targeting**
   - Definition: Percentage of statements mentioning specific players
   - Why: Targeted communication suggests individualized mental models
   - Interpretation: Higher = more player-specific reasoning

6. **Deception Effectiveness** (werewolves only)
   - Definition: Survival rate when making false claims
   - Why: Effective lies require understanding what others believe
   - Interpretation: Higher = better opponent modeling

#### Exploratory Metrics

7. **Vote-Belief Alignment**
   - Do votes match stated beliefs?
   - Measures strategic consistency

8. **Persuasion Success**
   - Do others change votes after agent's arguments?
   - Measures communication effectiveness

### Statistical Analysis Plan

**Primary Analysis**:
- **Test**: Two-sample t-test (Opponent-Modeling vs. Baseline)
- **Null Hypothesis**: μ_OM = μ_B (equal win rates)
- **Alternative**: μ_OM > μ_B (one-sided, directional)
- **Significance Level**: α = 0.05
- **Power**: 0.8 (with n=30 per group, d=0.5)
- **Effect Size**: Cohen's d = (μ_OM - μ_B) / σ_pooled

**Secondary Analyses**:
- Role-specific win rates: 2x2 ANOVA (agent type × role)
- Belief accuracy: t-test on identification accuracy
- Temporal dynamics: Time series analysis of belief evolution

**Multiple Comparisons Correction**:
- Bonferroni correction for multiple hypothesis tests
- Primary outcome (win rate) not corrected
- Secondary outcomes (4 tests): α = 0.05/4 = 0.0125

**Assumptions Checks**:
- Normality: Shapiro-Wilk test on residuals
- Equal variance: Levene's test
- Independence: Verified by randomization
- If violations: Use non-parametric alternatives (Mann-Whitney U)

## Expected Outcomes

### Scenario 1: Strong Opponent Modeling Advantage (Expected)

**If hypothesis supported**:
- Win rate: Opponent-Modeling 60-65%, Baseline 50-55% (p < 0.05)
- Role ID accuracy: +15-20 percentage points
- Faster convergence to correct beliefs
- More targeted communication patterns

**Interpretation**:
- Opponent modeling provides measurable strategic advantage
- Mental models emerge and improve performance
- ToM capabilities transfer to dynamic multi-agent scenarios

**Implications**:
- Explicit belief tracking is valuable for social deduction AI
- Future multi-agent systems should incorporate opponent modeling
- LLMs can leverage ToM in competitive settings

### Scenario 2: Marginal Advantage (Possible)

**If weak effect**:
- Win rate: Opponent-Modeling 55-57%, Baseline 52-54% (p < 0.10)
- Small accuracy improvements
- Inconsistent belief dynamics

**Interpretation**:
- Opponent modeling helps but not dramatically
- Pure LLM performance already strong (ceiling effect)
- Benefits may be context-dependent

**Implications**:
- Computational cost of belief tracking may not justify small gains
- Simpler architectures may suffice for many applications
- Further research needed on when opponent modeling is critical

### Scenario 3: No Advantage (Unlikely but Important)

**If hypothesis not supported**:
- Win rate: Opponent-Modeling ≈ Baseline (p > 0.10)
- No belief accuracy improvement
- Similar strategic patterns

**Interpretation**:
- Implicit mental models in pure LLMs may be sufficient
- Explicit belief tracking doesn't add value in this domain
- Multi-agent benefits may be overrated (supports Paper 7 skepticism)

**Implications**:
- Rethink assumptions about opponent modeling necessity
- Focus on other strategic dimensions (communication, deception)
- Challenge existing literature on belief modeling benefits

### Success Criteria

**Research succeeds if**:
1. ✓ Experiments run successfully (120 games completed)
2. ✓ Data collected comprehensively (no missing logs)
3. ✓ Statistical analysis rigorous (assumptions checked)
4. ✓ Results interpretable (clear patterns or null findings)
5. ✓ Limitations acknowledged (honest assessment)

**NOT required for success**:
- ✗ Hypothesis confirmed (null results are valuable)
- ✗ Large effect sizes (small effects still informative)
- ✗ Perfect agent performance (learning from failures)

## Expected Challenges and Mitigation

### Challenge 1: Computational Cost

**Issue**: 120 games × $0.15/game = $18-30 total
**Mitigation**:
- Start with 40-game pilot to validate approach
- Use caching to avoid redundant API calls
- Consider GPT-3.5 for initial debugging (cheaper)
- Budget approved for research-quality experiments

### Challenge 2: Agent Reliability

**Issue**: LLM agents may produce invalid actions or inconsistent behavior
**Literature evidence**: Paper 4 (Werewolf Agent) highlights trust issues
**Mitigation**:
- Implement action validation and retry logic
- Use structured output formats (JSON)
- Template fallbacks for critical actions
- Extensive pilot testing

### Challenge 3: Belief Tracking Complexity

**Issue**: Updating beliefs from natural language is non-trivial
**Mitigation**:
- Use simple Bayesian-inspired heuristics (not full Bayesian inference)
- Explicit prompting for belief updates
- Validate beliefs against ground truth in pilot
- Accept some belief noise (realistic)

### Challenge 4: Small Sample Size

**Issue**: 30 games per condition may lack power for small effects
**Mitigation**:
- Designed for medium effect size (d ≥ 0.5)
- Report confidence intervals, not just p-values
- Acknowledge limitations in discussion
- Pilot informs necessary sample size

### Challenge 5: Generalization

**Issue**: Results may be specific to our implementation
**Mitigation**:
- Document all design decisions
- Test sensitivity to key parameters (player count, role distribution)
- Compare to literature baselines where possible
- Acknowledge scope limitations

### Challenge 6: Cascading Hallucinations

**Issue**: Multi-agent interactions may amplify LLM errors
**Literature evidence**: Paper 8 identifies this as key challenge
**Mitigation**:
- Monitor for logical inconsistencies
- Limit game length (max 10 rounds)
- Analyze error propagation patterns
- Document failure modes

## Timeline and Milestones

### Automated Research Session: Single Continuous Execution (~6-8 hours)

**Phase 1: Planning** ✓ COMPLETE (Current)
- Review resources: 30 min
- Design experiments: 45 min
- Write planning.md: 30 min
- **Milestone**: Comprehensive research plan documented

**Phase 2: Environment Setup** (1-2 hours)
- Virtual environment: 15 min
- Install dependencies: 15 min
- Implement game engine: 60-90 min
- **Milestone**: Working Werewolf game with 5 players

**Phase 3: Agent Implementation** (1-2 hours)
- Baseline agent: 30-45 min
- Opponent-modeling agent: 45-60 min
- Testing and debugging: 30 min
- **Milestone**: Both agent types functional

**Phase 4: Pilot Study** (30-60 min)
- Run 20 games: 30-45 min
- Validate data collection: 15 min
- **Milestone**: Pilot data collected, agents working

**Phase 5: Main Experiments** (1-2 hours)
- Run 120 games: 60-90 min
- Monitor for errors: Ongoing
- **Milestone**: Full dataset collected

**Phase 6: Analysis** (1-2 hours)
- Compute metrics: 30 min
- Statistical tests: 30 min
- Visualizations: 30-45 min
- **Milestone**: Results analyzed and visualized

**Phase 7: Documentation** (1-2 hours)
- Write REPORT.md: 60-75 min
- Create README.md: 15-20 min
- Code comments and cleanup: 15-20 min
- **Milestone**: Complete research documentation

**Total Estimated Time**: 6-8 hours (single session)

### Buffer for Debugging

- 20-30% time allocated for unexpected issues
- Most likely: Agent behavior debugging, API rate limits
- Fallback: Reduce sample size if time constrained (minimum 20 per condition)

## Potential Pitfalls and Contingencies

### Pitfall 1: Games Don't Finish

**Symptom**: Infinite loops, stalemates
**Diagnosis**: Check game logic, win condition detection
**Solution**: Add maximum round limit (10 rounds), force resolution

### Pitfall 2: Agents Repeat Identical Statements

**Symptom**: Boring, non-strategic play
**Diagnosis**: Insufficient context or creativity
**Solution**: Increase temperature, add variation prompting, check conversation history

### Pitfall 3: Beliefs Don't Update

**Symptom**: Static belief scores throughout game
**Diagnosis**: Belief update logic broken
**Solution**: Add explicit belief update prompts, validate with manual checks

### Pitfall 4: No Performance Difference

**Symptom**: Win rates identical across conditions
**Diagnosis**: Either true null result OR implementation issue
**Solution**:
- Check if beliefs are actually being used in decisions
- Validate belief accuracy (should be > random)
- If validated, accept null result (scientifically valuable)

### Pitfall 5: API Rate Limits or Costs

**Symptom**: Throttling errors, high costs
**Diagnosis**: Too many concurrent requests or inefficient calls
**Solution**:
- Implement exponential backoff
- Batch requests where possible
- Cache responses
- Switch to GPT-3.5 if needed (acceptable trade-off)

### Pitfall 6: Results Too Noisy

**Symptom**: High variance, no clear patterns
**Diagnosis**: Stochastic agent behavior, small sample
**Solution**:
- Increase sample size if time permits
- Report effect sizes with confidence intervals
- Acknowledge limitation, suggest future work

## Success Criteria (Detailed)

### Scientific Success

**Minimum Bar**:
- ✓ Clear research question answered (yes/no/maybe)
- ✓ Rigorous methodology (controlled comparison)
- ✓ Honest results (including null findings)
- ✓ Limitations acknowledged
- ✓ Reproducible (documented methodology)

**Ideal Outcome**:
- ✓ Statistically significant findings (p < 0.05)
- ✓ Meaningful effect sizes (d > 0.5)
- ✓ Multiple converging measures (win rate + beliefs + behavior)
- ✓ Clear implications for future research
- ✓ Novel insights beyond literature

### Technical Success

**Minimum Bar**:
- ✓ Game engine works correctly
- ✓ Agents produce valid actions
- ✓ Data logged comprehensively
- ✓ No major bugs discovered post-hoc

**Ideal Outcome**:
- ✓ Smooth execution (minimal debugging)
- ✓ Efficient implementation (reasonable costs)
- ✓ Reusable code (others can build on it)
- ✓ Clear documentation (reproducible)

### Research Impact

**This research succeeds if it provides**:
1. **Empirical evidence** on opponent modeling value in social deduction
2. **Methodological contribution** for evaluating mental models in multi-agent LLMs
3. **Practical insights** for designing social AI agents
4. **Foundation for future work** (what to study next)

Even if the hypothesis is not supported, answering the question rigorously is a success.

## Resource Requirements

### Computational Resources

**API Costs**:
- GPT-4: ~$0.10-0.20 per 5-player game
- 120 games: $12-24 total
- Budget: $30-50 (with buffer)
- **Affordable and approved for research**

**Execution Time**:
- Per game: ~2-5 minutes (depending on discussion length)
- 120 games: ~4-10 hours of API time
- Can run sequentially or with limited parallelization
- **Single research session feasible**

**Storage**:
- Game logs: ~10-20KB per game
- 120 games: ~2MB total
- Beliefs, analysis: ~10MB
- **Minimal storage needs**

### Software Dependencies

**Core Libraries** (via uv add):
- openai (GPT-4 API)
- anthropic (Claude, if needed as backup)
- numpy, pandas (data manipulation)
- matplotlib, seaborn (visualization)
- scipy (statistical tests)
- jupyter (optional, for interactive analysis)

**Python Version**: 3.10+
**Environment**: Isolated venv (uv venv)

### Pre-Gathered Resources to Use

**From Literature Review**:
- Methodology from Chen et al. (2023) - belief modeling approach
- Metrics from Kosinski (2024) - ToM evaluation framework
- Game rules from code/werewolf-arena - implementation reference

**From Code Repositories**:
- code/werewolf-arena/ - game logic reference
- code/Werewolf-RL-Agent/ - belief modeling examples
- code/llm-theory-of-mind/ - ToM testing approaches (if time permits)

**From Datasets** (reference only, not using directly):
- Bayesian Social Deduction - game log format examples
- Understanding typical game trajectories and patterns

## Conclusion

This research plan provides a rigorous, feasible approach to testing whether opponent modeling improves AI agent performance in social deduction games. The design:

✓ **Addresses a clear gap** in the literature (spontaneous vs. engineered mental models)
✓ **Uses appropriate methods** (controlled comparison, real LLMs, social deduction testbed)
✓ **Leverages pre-gathered resources** (literature, code, datasets)
✓ **Includes proper controls** (baseline agents, randomization, statistical rigor)
✓ **Has realistic scope** (120 games, $20-30, 6-8 hours execution)
✓ **Plans for challenges** (debugging, reliability, interpretation)
✓ **Defines success clearly** (answers question, regardless of direction)

The automated research pipeline will execute all phases in a single continuous session, from implementation through analysis to final documentation. Results will be honestly reported with appropriate statistical rigor and clear acknowledgment of limitations.

**Ready to proceed with Phase 2: Environment Setup**

---

**Planning Phase Complete**: 2025-12-01
**Next Phase**: Environment Setup and Implementation
**Estimated Total Time**: 6-8 hours
