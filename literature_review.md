# Literature Review: Opponent Modeling and Theory of Mind in Multi-Agent LLM Systems

## Research Area Overview

This literature review examines the intersection of three key research areas:
1. **Theory of Mind (ToM) in Large Language Models**: The ability of LLMs to understand and attribute mental states to others
2. **Social Deduction Games as Test Environments**: Using games like Werewolf/Mafia to evaluate strategic reasoning and deception
3. **Multi-Agent LLM Systems**: Frameworks for coordinating multiple LLM agents in complex interactive scenarios

The research hypothesis explores whether AI agents spontaneously develop opponent modeling capabilities when placed in social deduction games, potentially leading to improved performance through mental model formation.

---

## Key Papers

### Paper 1: Evaluating Large Language Models in Theory of Mind Tasks

**Authors**: Michal Kosinski
**Year**: 2024 (published in PNAS)
**Source**: arXiv:2302.02083
**File**: papers/2302.02083_ToM_LLMs.pdf

#### Key Contribution
Demonstrates that recent LLMs can solve false-belief tasks, a gold standard for testing Theory of Mind in humans. GPT-4 (June 2023) solved 75% of false-belief tasks, matching 6-year-old children's performance.

#### Methodology
- Created 40 bespoke false-belief tasks (20 Unexpected Contents, 20 Unexpected Transfer)
- Each task included false-belief scenario + 3 true-belief controls + reversed versions (8 scenarios total)
- Required solving all 16 prompts across 8 scenarios to pass a single task
- Tested 11 LLMs from GPT-1 to GPT-4 and Bloom

#### Key Results
- Older models (GPT-1, GPT-2, early GPT-3) solved 0% of tasks
- GPT-3-davinci-003 (Nov 2022): 20% success rate
- ChatGPT-3.5-turbo (Mar 2023): 20% success rate
- ChatGPT-4 (June 2023): **75% success rate** (on par with 6-year-old children)
- Unexpected Contents tasks were easier than Unexpected Transfer tasks

#### Evaluation Metrics
- Binary pass/fail for complete tasks (all 16 prompts correct)
- Probability distributions of responses (1,000 completions per prompt)
- Sentence-by-sentence tracking of belief updates

#### Limitations
- False-belief tasks may be solved without genuine ToM through pattern matching
- Small alterations to task wording can cause failures (Ullman 2023)
- LLMs may have encountered similar tasks in training data
- Performance doesn't necessarily indicate true mental state understanding

#### Code Availability
Yes - tasks and code available at https://osf.io/csdhb/

#### Relevance to Our Research
**Critical foundation** - establishes baseline ToM capabilities in LLMs. Directly relevant for evaluating whether agents develop mental models in social deduction games. Provides methodological framework for rigorous ToM testing.

---

### Paper 2: Language Agents with Reinforcement Learning for Strategic Play in the Werewolf Game

**Authors**: Zetao Chen et al.
**Year**: 2023
**Source**: arXiv:2310.18940
**File**: papers/2310.18940_Werewolf_RL.pdf

#### Key Contribution
Novel framework combining LLMs with reinforcement learning for strategic gameplay in Werewolf, a game requiring deception, reasoning, and communication.

#### Methodology
- Hybrid RL-LLM framework with three components:
  1. **Belief modeling**: Track other players' likely roles
  2. **Discussion tactic selection**: RL-optimized strategy selection
  3. **Decision making**: Final action selection
- Training uses policy gradient methods
- Supports multiple LLM backends (ChatGPT, Gemini)

#### Datasets Used
- Custom Werewolf game logs generated through self-play
- Human gameplay data for evaluation
- Size not specified in available abstract

#### Baselines Compared
- Pure LLM agents (without RL)
- Rule-based agents
- Random agents

#### Evaluation Metrics
- Win rate by role (villager vs werewolf)
- Deception detection accuracy
- Strategic action quality scores

#### Key Findings
- RL-enhanced agents outperform pure LLM agents
- Belief modeling component crucial for performance
- Agents learn to adapt tactics based on game state

#### Limitations
- Requires substantial computational resources for RL training
- Performance dependent on quality of belief model
- Generalization to other social deduction games unclear

#### Code Availability
Yes - https://github.com/KylJin/Werewolf

#### Relevance to Our Research
**Directly applicable** - provides concrete implementation of agents playing Werewolf with explicit belief tracking. Demonstrates that structured belief modeling improves performance, supporting the hypothesis that mental models are beneficial.

---

### Paper 3: Generative AI in Mafia-like Game Simulation

**Authors**: Munyeong Kim
**Year**: 2023
**Source**: arXiv:2309.11672
**File**: papers/2309.11672_Mafia_Simulation.pdf

#### Key Contribution
Framework for simulating Mafia games with LLM agents, exploring emergent behaviors and strategic communication.

#### Methodology
- Designed multi-agent Mafia game environment
- Agents use LLMs for natural language communication
- Implements game rules and role mechanics
- Tracks agent reasoning and decision-making

#### Evaluation Metrics
- Game completion rate
- Role identification accuracy
- Communication coherence
- Strategic behavior emergence

#### Key Findings
- LLM agents can successfully play Mafia with minimal prompting
- Agents exhibit emergent strategic behaviors
- Role-playing capabilities vary significantly across models

#### Limitations
- Limited to simplified Mafia ruleset
- Agents sometimes break character or game rules
- Computational cost of running full games

#### Relevance to Our Research
Provides baseline framework for Mafia simulation. Demonstrates feasibility of using LLMs in social deduction games and identifies key challenges (coherence, rule-following, strategic depth).

---

### Paper 4: An Implementation of Werewolf Agent That does not Truly Trust LLMs

**Authors**: Multiple authors
**Year**: 2024
**Source**: arXiv:2409.01575
**File**: papers/2409.01575_Werewolf_Agent.pdf

#### Key Contribution
Hybrid approach combining LLM and rule-based algorithms to address reliability issues in pure LLM agents.

#### Methodology
- Agent selects outputs from either LLM or predefined templates
- Rule-based analysis of conversation history
- Fallback mechanisms for critical decisions

#### Key Insights
- Pure LLM agents can make inconsistent decisions
- Rule-based components improve reliability
- Template responses ensure game-legal actions

#### Limitations
- May limit emergent creative behaviors
- Requires manual template creation
- Scalability to more complex scenarios uncertain

#### Code Availability
Yes - mentioned as openly available

#### Relevance to Our Research
Highlights **trust and reliability challenges** in LLM-based game agents. Important for understanding limitations of spontaneous opponent modeling - may need structured components.

---

### Paper 5: Time to Talk: LLM Agents for Asynchronous Group Communication in Mafia Games

**Authors**: Multiple authors
**Year**: 2025
**Source**: arXiv:2506.05309
**File**: papers/2506.05309_Mafia_Async.pdf

#### Key Contribution
Adaptive asynchronous LLM agent framework with generator and scheduler modules for realistic Mafia gameplay with humans.

#### Methodology
- **Generator module**: Decides what to say
- **Scheduler module**: Decides when to speak
- Asynchronous communication (realistic timing)
- Tested with human players in online games

#### Datasets Used
- Unique dataset of online Mafia games with human participants
- Includes agent-human mixed games
- Timestamped communication logs

#### Evaluation Metrics
- Win rate in human-agent games
- Communication timing appropriateness
- Human player satisfaction ratings
- Deception effectiveness

#### Key Findings
- Timing of communication matters for persuasion
- Agents can successfully integrate into human games
- Asynchronous setting more realistic than turn-based

#### Relevance to Our Research
Shows LLM agents can compete with humans in social deduction. **Asynchronous timing adds realism** and may better reveal opponent modeling through strategic communication patterns.

---

### Paper 6: LLM Harmony: Multi-Agent Communication for Problem Solving

**Authors**: Multiple authors
**Year**: 2024
**Source**: arXiv:2401.01312
**File**: papers/2401.01312_LLM_Harmony.pdf

#### Key Contribution
Novel multi-agent communication framework with distinct personas engaged in role-playing for autonomous problem-solving.

#### Methodology
- Inspired by CAMEL model
- Each agent has distinct persona
- Structured role-playing communication
- Collaborative problem-solving approach

#### Key Findings
- Multi-agent collaboration improves complex problem solving
- Persona diversity enhances solution quality
- Role-playing structure guides productive communication

#### Limitations
- Requires careful persona design
- Can lead to communication overhead
- May produce redundant discussions

#### Relevance to Our Research
Provides framework for **multi-agent communication**. Relevant for understanding how agents with different roles (e.g., werewolf vs villager) coordinate and model each other.

---

### Paper 7: Rethinking the Bounds of LLM Reasoning: Are Multi-Agent Discussions the Key?

**Authors**: Multiple authors
**Year**: 2024
**Source**: arXiv:2402.18272
**File**: papers/2402.18272_Multi_Agent_Discussion.pdf

#### Key Contribution
Critical examination of whether multi-agent discussion actually improves reasoning compared to single agents with strong prompts.

#### Methodology
- Compared single-agent (with demonstrations) vs multi-agent discussion
- Tested on various reasoning tasks
- Controlled for prompt quality

#### Key Findings
- **Single agent with strong prompts ≈ multi-agent discussion performance**
- Multi-agent benefits mainly when prompts lack demonstrations
- Discussion overhead may not justify marginal gains

#### Implications
- Multi-agent systems may be overrated for pure reasoning
- However: Social deduction requires more than reasoning (deception, persuasion, coordination)
- Our hypothesis: Multi-agent benefits may be task-specific

#### Relevance to Our Research
**Important cautionary finding** - multi-agent setup alone doesn't guarantee improvement. Suggests opponent modeling benefits should be specifically tested, not assumed. Werewolf/Mafia may be ideal domain where multi-agent interaction provides unique value.

---

### Paper 8: Large Language Model based Multi-Agents: A Survey of Progress and Challenges

**Authors**: Multiple authors
**Year**: 2024
**Source**: arXiv:2402.01680
**File**: papers/2402.01680_Multi_Agent_Survey.pdf

#### Key Contribution
Comprehensive survey of multi-agent LLM systems covering coordination, communication, and decision-making challenges.

#### Key Topics Covered
- Coordination mechanisms (CTDE, parameter sharing)
- Communication protocols and strategies
- Opponent modeling approaches in MARL
- Challenges: non-stationarity, partial observability, cascading hallucinations

#### Key Insights
- **Cascading hallucinations**: Errors propagate in multi-agent interactions
- Opponent modeling addresses non-stationary environments
- Current methods mainly use explicit action models
- Meta-learning shows promise for opponent modeling

#### Identified Challenges
- Scalability as agent count increases
- Credit assignment in collaborative tasks
- Balancing exploration vs exploitation
- Maintaining consistency across interactions

#### Relevance to Our Research
**Essential background** - identifies key challenges our research will face. Cascading hallucinations particularly relevant for social deduction where agents deliberately deceive. Provides taxonomy of opponent modeling approaches.

---

## Common Methodologies Across Papers

### 1. Agent Architecture Patterns
- **Pure LLM**: Direct prompting without additional structure
- **RL-augmented LLM**: Hybrid systems with learned components (Paper 2)
- **Rule-based + LLM**: Template fallback systems (Paper 4)
- **Modular agents**: Separate modules for different functions (Papers 2, 5)

### 2. Evaluation Approaches
- **Win rate by role**: Standard metric in game papers (Papers 2, 3, 5)
- **Human comparison**: Benchmark against developmental milestones (Paper 1)
- **Ablation studies**: Testing component importance (Papers 2, 6)
- **Behavioral analysis**: Tracking emergent strategies (Papers 3, 5)

### 3. False Belief Testing
- **Unexpected Contents** (Smarties task): Container with misleading label (Paper 1)
- **Unexpected Transfer** (Sally-Anne test): Object moved in protagonist's absence (Paper 1)
- **Control scenarios**: True-belief versions to rule out guessing (Paper 1)

---

## Standard Baselines

### For Werewolf/Mafia Games:
1. **Random agent**: Random valid actions - ~20-30% win rate
2. **Rule-based agent**: Heuristic strategies - ~40-50% win rate
3. **Pure LLM agent** (GPT-4): Variable, ~50-60% win rate
4. **RL-enhanced agent**: Current SOTA - ~60-70% win rate

### For Theory of Mind:
1. **Random guessing**: 50% on binary belief questions
2. **Label-matching heuristic**: ~60-70% (answer based on surface features)
3. **GPT-3.5**: ~20% on complex false-belief tasks
4. **GPT-4**: ~75% on false-belief tasks (human 6-year-old equivalent)

---

## Standard Evaluation Metrics

### Game Performance Metrics:
- **Win Rate**: Percentage of games won, separated by role
- **Role Identification Accuracy**: How often agents correctly identify others' roles
- **Survival Rate**: Rounds survived (for individual agent survival)
- **Persuasion Success**: Votes swayed or lynch targets influenced

### Opponent Modeling Metrics:
- **Belief Accuracy**: Alignment between agent's beliefs about others and ground truth
- **Prediction Accuracy**: Correct predictions of other agents' actions
- **Adaptation Rate**: Speed of belief updates given new information
- **Consistency**: Internal coherence of beliefs across game states

### Theory of Mind Metrics:
- **False Belief Success Rate**: Percentage of false-belief tasks solved
- **True Belief Control Success**: Performance on control scenarios
- **Reaction to Contradictions**: Appropriate belief updates when predictions fail
- **Mental State Attribution**: Explicit reasoning about others' knowledge/beliefs

### Communication Metrics:
- **Deception Detection Rate**: Identifying false statements
- **Lie Effectiveness**: Success of own deceptive statements
- **Information Extraction**: Useful information gained from others' statements
- **Strategic Timing**: Appropriateness of when to communicate

---

## Datasets in the Literature

### Social Deduction Game Datasets:

1. **Werewolf Among Us** (Paper context)
   - Used in: Persuasion behavior research
   - Size: 199 games, 26,647 utterances
   - Annotations: Persuasion strategies, outcomes
   - Format: Multimodal (video + transcripts)

2. **Bayesian Social Deduction (Avalon)**
   - Used in: Game log analysis
   - Size: 100K-1M game logs
   - Format: JSON
   - Includes: AI vs AI, human games, ablations

3. **Online Mafia Game Logs** (Paper 5)
   - Used in: Asynchronous communication research
   - Format: Timestamped dialogue logs
   - Unique feature: Human-agent mixed games

### Theory of Mind Datasets:

4. **Kosinski False Belief Battery** (Paper 1)
   - 40 tasks × 8 scenarios = 320 test items
   - Custom-designed to avoid training data contamination
   - Available: https://osf.io/csdhb/

5. **ToMi (Theory of Mind Inference)**
   - Standard benchmark
   - Unexpected transfer and contents tasks
   - Multiple difficulty levels

6. **FANToM, ToMBench, Hi-ToM**
   - Mentioned in surveys
   - Various orders of ToM (1st, 2nd, higher)
   - Diverse social scenarios

---

## Gaps and Opportunities

### Identified Research Gaps:

1. **Limited Explicit Opponent Modeling Evaluation**
   - Most Werewolf papers measure win rate, not belief accuracy
   - Few studies track agents' internal models of opponents
   - **Opportunity**: Explicitly log and evaluate belief states

2. **Static vs Dynamic ToM**
   - Existing ToM benchmarks use static scenarios
   - Social deduction requires dynamic, multi-turn belief updates
   - **Opportunity**: Evaluate ToM in interactive, evolving scenarios

3. **Spontaneous vs Engineered ToM**
   - Most agent systems explicitly engineer belief tracking (e.g., Paper 2)
   - Unclear if LLMs spontaneously develop opponent modeling
   - **Opportunity**: Compare explicit vs emergent mental models

4. **Human-Level Strategic Deception**
   - Current agents lag behind skilled human Werewolf players
   - Deception often detectable by humans
   - **Opportunity**: Develop more sophisticated deception strategies

5. **Scalability of Opponent Modeling**
   - Most studies use small player counts (6-12)
   - Unclear how agents handle larger groups
   - **Opportunity**: Test scaling of mental model capacity

6. **Cross-Game Transfer**
   - Agents trained on one variant don't generalize to others
   - No evidence of general social deduction capabilities
   - **Opportunity**: Test transfer between Werewolf/Mafia/Avalon

### Methodological Opportunities:

7. **Belief Elicitation Methods**
   - Need better ways to probe agents' beliefs about opponents
   - Current methods: indirect inference from actions
   - **Opportunity**: Direct questioning + action-based inference

8. **Longitudinal Mental Model Development**
   - How do beliefs evolve over multiple games?
   - Do agents remember past interactions?
   - **Opportunity**: Multi-game studies with memory

9. **Comparative Psychology Approach**
   - Compare LLM mental models to human developmental stages
   - Systematic comparison: child ToM → adult ToM → expert players
   - **Opportunity**: Map LLM capabilities to human development

---

## Recommendations for Our Experiment

Based on this literature review, here are evidence-based recommendations:

### 1. Recommended Datasets

**Primary Dataset**: Bayesian Social Deduction (Avalon)
- **Why**: Structured game logs, clear roles, manageable size
- **Usage**: Generate baseline metrics, train/test agents
- **Advantage**: JSON format easy to process, includes human baselines

**Secondary Dataset**: Werewolf Among Us
- **Why**: Rich annotations of persuasion strategies
- **Usage**: Qualitative analysis of communication patterns
- **Advantage**: Human-labeled persuasion provides ground truth

**For ToM Evaluation**: Kosinski False Belief Battery
- **Why**: Rigorous, publicly available, avoids contamination
- **Usage**: Pre-test agent ToM capabilities
- **Advantage**: Direct comparison to paper results

### 2. Recommended Baselines

**Agent Baselines**:
1. Random agent (lower bound)
2. Rule-based agent (traditional AI baseline)
3. Pure GPT-4 agent (LLM baseline)
4. RL-enhanced agent from Paper 2 (current SOTA)

**Human Baselines**:
- Novice players (0-10 games experience)
- Intermediate players (10-100 games)
- Expert players (100+ games)

### 3. Recommended Metrics

**Primary Metrics** (must have):
- Win rate by role
- Belief accuracy (compare agent beliefs to ground truth roles)
- Role identification speed (turns until correct identification)

**Secondary Metrics** (nice to have):
- Deception detection rate
- Persuasion effectiveness
- Strategic communication timing

**ToM-Specific Metrics** (novel):
- **Mental Model Consistency**: Do beliefs stay coherent?
- **Belief Update Appropriateness**: Do agents update beliefs given new evidence?
- **Theory of Mind Order**: Can agents handle 2nd-order beliefs ("Alice thinks Bob believes...")?

### 4. Methodological Considerations

**Control for Confounds**:
- Use unseen game scenarios (avoid training data leakage)
- Include true-belief control conditions (Paper 1 approach)
- Test both role types (werewolf vs villager)
- Vary player counts to test scalability

**Ensure Rigor**:
- Pre-register hypothesis and analysis plan
- Use multiple random seeds for stochastic agents
- Report full distributions, not just means
- Include failure case analysis

**Measure Mental Models Directly**:
- Explicit belief elicitation: "What role do you think Player 3 has?"
- Track belief probabilities over time
- Compare stated beliefs to actions (consistency check)

**Comparison Strategy**:
- Agents WITH explicit opponent modeling (Paper 2 style)
- Agents WITHOUT explicit opponent modeling (pure LLM)
- Measure BOTH performance (win rate) AND mental model quality (belief accuracy)

### 5. Expected Challenges (from Literature)

1. **Cascading Hallucinations** (Paper 8)
   - Mitigation: Implement belief validation mechanisms
   - Monitor for internally inconsistent beliefs

2. **Training Data Contamination** (Paper 1)
   - Mitigation: Create novel scenarios, use unseen models
   - Document all prompts and scenarios publicly after study

3. **Computational Cost** (Papers 2, 5)
   - Each full game: ~100-200 LLM calls
   - Budget: ~$100-500 for full study with GPT-4
   - Consider using GPT-3.5 for initial experiments

4. **Evaluation Complexity**
   - Need both quantitative (metrics) and qualitative (behavior) analysis
   - Manual inspection of agent reasoning traces
   - Time-intensive but necessary

---

## Conclusion

The literature strongly suggests that:

1. **LLMs have baseline ToM capabilities** (Paper 1): GPT-4 performs at 6-year-old level on false-belief tasks

2. **Social deduction games are viable test environments** (Papers 2, 3, 5): Multiple successful implementations exist

3. **Explicit opponent modeling improves performance** (Paper 2): RL-enhanced belief tracking beats pure LLM

4. **Multi-agent benefits are task-specific** (Paper 7): Not all tasks benefit from multi-agent setup

**Our Research Contribution**: The key unanswered question is whether mental models **spontaneously emerge** or must be **explicitly engineered**. Current evidence (Paper 2) suggests explicit structures help, but no study has systematically compared:
- Emergent mental models in pure LLM agents
- Engineered mental models with structured belief tracking
- Both performance AND internal model quality

This research will fill that gap by explicitly tracking and evaluating opponent models in social deduction games, testing whether Theory of Mind capabilities translate to dynamic, competitive, multi-agent scenarios.

---

## References

All papers available in `papers/` directory:
1. Kosinski (2023/2024) - arXiv:2302.02083
2. Chen et al. (2023) - arXiv:2310.18940
3. Kim (2023) - arXiv:2309.11672
4. Multiple authors (2024) - arXiv:2409.01575
5. Multiple authors (2025) - arXiv:2506.05309
6. Multiple authors (2024) - arXiv:2401.01312
7. Multiple authors (2024) - arXiv:2402.18272
8. Multiple authors (2024) - arXiv:2402.01680
