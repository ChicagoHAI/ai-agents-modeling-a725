# Datasets for Opponent Modeling in Multi-Agent LLM Systems

This directory contains information about datasets for researching opponent modeling and Theory of Mind in multi-agent systems playing social deduction games.

**IMPORTANT**: Data files are NOT committed to git due to size. Follow the download instructions below to obtain the datasets locally.

## Dataset 1: Werewolf Among Us

### Overview
- **Source**: https://persuasion-deductiongame.socialai-data.org/ and https://arxiv.org/abs/2212.08279
- **Size**: 199 dialogue transcriptions and videos, 26,647 utterance-level annotations
- **Format**: Multimodal (video + text transcriptions + annotations)
- **Task**: Persuasion behavior modeling in social deduction games
- **License**: CC-BY-4.0

### Description
A multimodal dataset collected from One Night Ultimate Werewolf gameplay sessions. Includes:
- Video recordings of game sessions
- Dialogue transcriptions
- Utterance-level annotations of persuasion strategies
- Game-level outcome annotations (who won, role identification success)

### Download Instructions

**Visit the dataset website:**
```bash
# Navigate to https://persuasion-deductiongame.socialai-data.org/
# Follow instructions on the website to download dataset files
# Extract to: datasets/werewolf_among_us/
```

### Loading the Dataset

Once downloaded, the dataset can be accessed from:
```
datasets/werewolf_among_us/
├── videos/
├── transcripts/
└── annotations/
```

### Use Case
This dataset is highly relevant for:
- Training agents to detect persuasion strategies
- Modeling opponent beliefs in social deduction games
- Analyzing multimodal cues (verbal + non-verbal) in deception tasks
- Evaluating Theory of Mind capabilities in competitive settings

---

## Dataset 2: Bayesian Social Deduction (Avalon)

### Overview
- **Source**: https://huggingface.co/datasets/shahabrahimirad/bayesian-social-deduction
- **Size**: 100K-1M game logs
- **Format**: JSON files
- **Task**: Social deduction game (Avalon) with AI agents and humans
- **Modalities**: Tabular and Text

### Description
Game logs from Avalon social deduction games featuring:
- AI agent vs AI agent games
- Human player games
- Model ablation experiments
- Complete game state tracking (roles, quests, messages, actions)

### Download Instructions

**Using HuggingFace Datasets (recommended):**
```python
from datasets import load_dataset

dataset = load_dataset("shahabrahimirad/bayesian-social-deduction")
dataset.save_to_disk("datasets/bayesian_social_deduction")
```

**Alternative (manual download):**
1. Visit https://huggingface.co/datasets/shahabrahimirad/bayesian-social-deduction
2. Click "Files and versions" tab
3. Download the JSON files
4. Save to `datasets/bayesian_social_deduction/`

### Loading the Dataset

Once downloaded, load with:
```python
from datasets import load_from_disk
dataset = load_from_disk("datasets/bayesian_social_deduction")
```

Or directly load JSON:
```python
import json
with open('datasets/bayesian_social_deduction/data.json', 'r') as f:
    data = json.load(f)
```

### Sample Data Structure

Example game log entry:
```json
{
  "quest_num": 1,
  "turn_num": 3,
  "player_role": "Servant of Arthur",
  "team": "good",
  "message": "I think we should include players 1 and 3 on this quest",
  "action": "propose_party",
  "proposed_party": [1, 3, 4]
}
```

### Use Case
This dataset is ideal for:
- Training Bayesian reasoning agents
- Modeling strategic communication in competitive games
- Evaluating opponent modeling capabilities
- Comparing human vs AI strategic reasoning
- Testing Theory of Mind in multi-turn interactions

---

## Dataset 3: ToMi (Theory of Mind Inference)

### Overview
- **Source**: Available through standard NLP benchmarks
- **Size**: Multiple false belief tasks (unexpected transfer, unexpected contents)
- **Format**: Text-based scenarios
- **Task**: Theory of Mind evaluation via false belief tasks

### Description
Standard benchmark for evaluating Theory of Mind capabilities including:
- Unexpected transfer tasks (Sally-Anne test variants)
- Unexpected contents tasks (Smarties task variants)
- First-order and second-order false belief scenarios

### Download Instructions

The ToMi dataset is typically included in evaluation frameworks. Search for:
```bash
# Look for ToMi benchmark implementations on GitHub
# Common in ToM evaluation libraries
```

For creating custom false belief tasks similar to Kosinski (2023), refer to the methodology in papers/2302.02083_ToM_LLMs.pdf

### Use Case
- Baseline evaluation of Theory of Mind capabilities
- Comparing agent performance to human developmental benchmarks
- Testing belief tracking and mental state attribution

---

## Dataset 4: Hi-ToM (Hierarchical Theory of Mind)

### Overview
- **Source**: Research publications on higher-order ToM
- **Size**: 600 examples across ToM orders 0-4
- **Format**: Text scenarios
- **Task**: Multi-level belief tracking

### Description
Tests progressively complex Theory of Mind reasoning:
- Order 0: Basic state tracking
- Order 1: "Alice believes X"
- Order 2: "Bob believes that Alice believes X"
- Higher orders: Nested belief structures

### Download Instructions

```bash
# Check papers referencing Hi-ToM benchmark
# Often available through research group websites or supplementary materials
```

### Use Case
- Evaluating recursive reasoning capabilities
- Testing limits of opponent modeling depth
- Assessing hierarchical belief representation

---

## Additional Resources

### Mafia/Werewolf Game Simulators

While not datasets themselves, these can generate data:
- **AIWolfCommon**: https://github.com/AIWolfSharp/AIWolfCommon
- **LLM Mafia Game Competition**: Online platform for werewolf games

### Theory of Mind Benchmarks

- **FANToM**: Stress-testing machine Theory of Mind
- **ToMBench**: Comprehensive ToM evaluation suite
- **BigToM**: Large-scale ToM reasoning dataset

---

## Dataset Selection Recommendations

### For Opponent Modeling Research:
1. **Primary**: Bayesian Social Deduction (structured game logs, clear roles)
2. **Secondary**: Werewolf Among Us (rich multimodal data)

### For Theory of Mind Evaluation:
1. **Primary**: ToMi (standard benchmark)
2. **Secondary**: Hi-ToM (advanced reasoning)

### For Persuasion and Communication:
1. **Primary**: Werewolf Among Us (persuasion annotations)

---

## Notes on Data Usage

### Computational Requirements
- **Werewolf Among Us**: High (video data ~50GB+)
- **Bayesian Social Deduction**: Low (JSON text logs ~100MB)
- **ToM Benchmarks**: Very low (text scenarios ~10MB)

### Recommended Processing Pipeline
1. Start with Bayesian Social Deduction (lightweight, structured)
2. Use ToM benchmarks for baseline evaluation
3. Optionally add Werewolf Among Us for multimodal analysis

### Ethical Considerations
- Werewolf Among Us contains human gameplay data - review license
- Bayesian Social Deduction includes human experiments - handle responsibly
- All datasets should be used for research purposes only
