# Code Repositories for Opponent Modeling Research

This directory contains cloned repositories with implementations, baselines, and tools relevant to studying opponent modeling and Theory of Mind in multi-agent LLM systems.

## Repository 1: Werewolf-RL-Agent (KylJin/Werewolf)

### Overview
- **URL**: https://github.com/KylJin/Werewolf
- **Purpose**: RL-instructed LLM agent framework for One Night Ultimate Werewolf
- **Location**: code/Werewolf-RL-Agent/
- **Paper**: "Learning to Discuss Strategically: A Case Study on One Night Ultimate Werewolf" (NeurIPS 2024)

### Description
Implementation of the One Night Ultimate Werewolf game environment with an RL-based agent framework featuring:
- Belief modeling component
- Discussion tactic selection using reinforcement learning
- Decision making module
- Backend access to ChatGPT and Gemini

### Key Files
- `agent.py`: Main agent implementation
- `environment.py`: Game environment setup
- `rl_trainer.py`: Reinforcement learning training loop
- `belief_model.py`: Belief modeling component

### How to Use
```bash
cd code/Werewolf-RL-Agent

# Install dependencies
pip install -r requirements.txt

# Run a game simulation
python main.py --num_players 6 --llm_backend chatgpt
```

### Relevance to Research
- Provides baseline RL+LLM agent implementation
- Demonstrates belief modeling in deception games
- Can be adapted for opponent modeling experiments
- Includes evaluation metrics for strategic gameplay

---

## Repository 2: werewolf-arena (Google Research)

### Overview
- **URL**: https://github.com/google/werewolf_arena
- **Purpose**: Platform for evaluating LLMs in Werewolf game with dynamic turn-taking
- **Location**: code/werewolf-arena/
- **Paper**: "Werewolf Arena: A Case Study in LLM Evaluation via Social Deduction" (July 2024)

### Description
A comprehensive platform featuring:
- Dynamic turn-taking system where players bid to speak
- Multiple game modes and configurations
- Support for different LLM backends
- Evaluation metrics and logging

### Key Files
- `arena.py`: Main arena implementation
- `game_engine.py`: Werewolf game logic
- `dynamic_turn_taking.py`: Bidding system for turn order
- `evaluator.py`: Performance evaluation metrics

### How to Use
```bash
cd code/werewolf-arena

# Install dependencies
pip install -r requirements.txt

# Run a game with specific LLM configuration
python run_game.py --config configs/default.yaml
```

### Relevance to Research
- State-of-the-art evaluation platform
- Supports comparison of different LLM models
- Includes comprehensive logging for analysis
- Dynamic turn-taking adds realism to interactions

---

## Repository 3: llm-theory-of-mind (sileod)

### Overview
- **URL**: https://github.com/sileod/llm-theory-of-mind
- **Purpose**: Testing Theory of Mind in LLMs using epistemic logic
- **Location**: code/llm-theory-of-mind/
- **Framework**: MindGames using Dynamic Epistemic Modal Logic

### Description
Evaluation framework for ToM capabilities featuring:
- Epistemic logic-based task generation
- Comprehensive ToM benchmarking
- Support for multiple LLM backends
- Automated evaluation pipeline

### Key Files
- `mind_games.py`: Main evaluation framework
- `epistemic_logic.py`: Logical reasoning components
- `benchmarks/`: Standard ToM benchmarks
- `evaluation.py`: Automated evaluation scripts

### How to Use
```bash
cd code/llm-theory-of-mind

# Install dependencies
pip install -r requirements.txt

# Run ToM evaluation
python evaluate_llm.py --model gpt-4 --benchmark sally-anne
```

### Relevance to Research
- Provides rigorous ToM evaluation methodology
- Can be extended to multi-agent scenarios
- Includes false belief task implementations
- Useful for baseline ToM capability assessment

---

## Repository 4: awesome-theory-of-mind (Mars-tin)

### Overview
- **URL**: https://github.com/Mars-tin/awesome-theory-of-mind
- **Purpose**: Curated collection of machine Theory of Mind research
- **Location**: code/awesome-theory-of-mind/
- **Type**: Resource collection and literature survey

### Description
Comprehensive resource collection including:
- Categorized list of ToM papers
- Benchmark datasets (OpenToM, ToMATO, HI-TOM, etc.)
- Implementation links and resources
- Survey of evaluation methodologies

### Key Files
- `README.md`: Main resource catalog
- `papers/`: Organized paper collection
- `benchmarks.md`: List of ToM benchmarks
- `datasets.md`: Dataset catalog

### How to Use
```bash
cd code/awesome-theory-of-mind

# Browse the README for categorized resources
cat README.md

# Explore specific benchmark information
cat benchmarks.md
```

### Relevance to Research
- Comprehensive survey of ToM research landscape
- Quick reference for benchmarks and datasets
- Links to implementation repositories
- Helps identify gaps and opportunities

---

## Additional Recommended Repositories (Not Cloned)

### AutoGen (Microsoft)
- **URL**: https://github.com/microsoft/autogen
- **Purpose**: Multi-agent AI framework
- **Why relevant**: Can be used to build multi-agent Werewolf systems
- **Installation**: `pip install pyautogen`

### LangGraph
- **URL**: https://github.com/langchain-ai/langgraph
- **Purpose**: Graph-based multi-agent orchestration
- **Why relevant**: Alternative framework for agent coordination
- **Installation**: `pip install langgraph`

### xuyuzhuang11/Werewolf
- **URL**: https://github.com/xuyuzhuang11/Werewolf
- **Purpose**: Werewolf game using ChatArena environment
- **Why relevant**: Alternative implementation without parameter tuning

---

## Integration Recommendations

### For Running Experiments:

1. **Game Environment**: Use `werewolf-arena` as the primary game platform
   - Most comprehensive and well-maintained
   - Supports multiple LLMs
   - Includes evaluation metrics

2. **Agent Baseline**: Start with `Werewolf-RL-Agent`
   - Provides RL+LLM hybrid approach
   - Includes belief modeling component
   - Good starting point for opponent modeling

3. **ToM Evaluation**: Use `llm-theory-of-mind`
   - Assess baseline ToM capabilities
   - Compare agent performance to human benchmarks
   - Test belief tracking independently

4. **Literature**: Reference `awesome-theory-of-mind`
   - Stay updated on latest research
   - Identify relevant benchmarks
   - Find additional resources

### Suggested Workflow:

```bash
# 1. Evaluate baseline ToM capabilities
cd code/llm-theory-of-mind
python evaluate_llm.py --model gpt-4

# 2. Set up Werewolf game environment
cd code/werewolf-arena
python setup_experiment.py

# 3. Run multi-agent games
python run_game.py --num_agents 6 --track_beliefs true

# 4. Analyze results for opponent modeling evidence
python analyze_beliefs.py --game_logs logs/game_*.json
```

---

## Development Notes

### Common Dependencies
Most repositories require:
- Python 3.8+
- OpenAI API key (for GPT models)
- PyTorch (for RL components)
- Transformers library

### Setup Script
Create a virtual environment for the project:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install common dependencies
pip install torch transformers openai langchain anthropic
```

### Environment Variables
Set up API keys:
```bash
export OPENAI_API_KEY="your-key-here"
export ANTHROPIC_API_KEY="your-key-here"
```

---

## Contribution Opportunities

### Potential Extensions:
1. **Integrate ToM evaluation into Werewolf games**
   - Add explicit belief tracking to werewolf-arena
   - Use epistemic logic from llm-theory-of-mind

2. **Compare different agent architectures**
   - Test RL-based (Werewolf-RL-Agent) vs pure LLM agents
   - Evaluate opponent modeling capabilities

3. **Create opponent modeling metrics**
   - Track accuracy of belief predictions
   - Measure alignment with other agents' true beliefs
   - Quantify strategic advantage from ToM

4. **Multi-framework comparison**
   - Implement same agent in AutoGen and LangGraph
   - Compare performance and ease of development
