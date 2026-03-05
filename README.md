# Maneuver ID Challenge

Participation in the [AIA Maneuver Identification Challenge](https://maneuver-id.mit.edu/) as preparation for DAF-MIT AI Accelerator Phantom Fellowship (Cohort 15).

## Objective

Build a machine learning model to automatically identify and classify ~30 distinct aircraft maneuvers from Pilot Training Next (PTN) VR simulator data.

## Why This Matters

- **For Pilot Training:** Enables AI-assisted coaching and automated grading
- **For FADE Research:** Demonstrates edge-deployable ML for real-time maneuver detection
- **For My Application:** Shows hands-on AI work aligned with Phantom program research

## Project Roadmap

### Phase 1: Foundation
- [ ] Download and explore dataset from maneuver-id.mit.edu
- [ ] Read papers: arXiv:2108.11503, arXiv:2211.15552
- [ ] Understand data structure (time-series flight data)
- [ ] Visualize sample maneuvers

### Phase 2: Baseline Model
- [ ] Preprocess time-series data
- [ ] Implement simple classifier (Random Forest, basic neural net)
- [ ] Establish baseline accuracy
- [ ] Identify areas for improvement

### Phase 3: Iteration
- [ ] Try advanced approaches (LSTM, 1D CNN, Transformers)
- [ ] Feature engineering based on domain knowledge
- [ ] Cross-validation and hyperparameter tuning
- [ ] Document what works and what doesn't

### Phase 4: Submission & Documentation
- [ ] Submit to challenge leaderboard
- [ ] Write summary of approach and results
- [ ] Prepare talking points for Phantom application

## Technical Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | Python 3.10+ | Standard for ML |
| Data | pandas, numpy | Data manipulation |
| Visualization | matplotlib, seaborn | EDA and results |
| ML (basic) | scikit-learn | Baselines, preprocessing |
| ML (advanced) | PyTorch | Deep learning models |
| Experiment tracking | MLflow (optional) | Track iterations |

## Project Structure

```
maneuver-id/
├── CLAUDE.md           # Context for AI assistants
├── README.md           # This file
├── requirements.txt    # Python dependencies
├── data/               # Downloaded datasets (gitignored)
│   └── .gitkeep
├── notebooks/          # Jupyter notebooks for exploration
│   └── 01_data_exploration.ipynb
├── src/                # Python source code
│   ├── __init__.py
│   ├── data.py         # Data loading and preprocessing
│   ├── models.py       # Model definitions
│   └── train.py        # Training scripts
└── results/            # Model outputs, figures
    └── .gitkeep
```

## Getting Started

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download data (instructions at maneuver-id.mit.edu)
# Place in data/ directory
```

## Key References

1. **Maneuver ID Challenge Paper**
   - arXiv:2108.11503
   - https://arxiv.org/abs/2108.11503

2. **AI Enabled Maneuver Identification**
   - arXiv:2211.15552
   - https://arxiv.org/abs/2211.15552

3. **Challenge Website**
   - https://maneuver-id.mit.edu/

## Connection to Phantom Program

This project directly supports my application to the [Phantom Fellowship](https://www.aiaccelerator.af.mil/Phantom-Program/) by demonstrating:

1. **Initiative** - Proactively engaging with AIA research challenges
2. **Technical growth** - Building ML skills from medium Python / beginner ML baseline
3. **Operational relevance** - Working on pilot training AI, directly AF-applicable
4. **FADE alignment** - Time-series classification deployable at edge for real-time use

## License

Personal project for educational purposes and Phantom Program application preparation.
