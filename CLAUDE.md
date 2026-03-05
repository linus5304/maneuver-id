# Maneuver ID Challenge

## Purpose
This project focuses on the [AIA Maneuver Identification Challenge](https://maneuver-id.mit.edu/) - classifying ~30 aircraft maneuvers from Pilot Training Next VR simulator data.

## Context
Part of preparation for DAF-MIT AI Accelerator Phantom Fellowship (Cohort 15) application. This project aligns with the [FADE research track](https://www.aiaccelerator.af.mil/Research/Fast-AI-Data-Center-Edge-Computing/).

## Owner Technical Level
- **Python:** Medium
- **ML:** Beginner (learning through this project)

## Problem
- **Type:** Time-series classification
- **Input:** Flight trajectory data (positions, velocities, orientations)
- **Output:** Maneuver label (one of ~30 classes)
- **Data Source:** Pilot Training Next (PTN) VR simulators

## Challenge Tasks
1. Distinguish realistic trajectories from implausible ones
2. Classify trajectories by maneuver type
3. Assess maneuver execution quality

## Data Access
- **URL:** https://maneuver-id.mit.edu/data
- **Requirement:** Sign Data Sharing Agreement (DSA) via DocuSign
- **Delivery:** Download instructions emailed after signing

## Key References
- arXiv:2108.11503 - Maneuver ID Challenge paper
- arXiv:2211.15552 - AI Enabled Maneuver Identification
- https://maneuver-id.mit.edu/

## Technical Approach
1. Start with feature engineering + Random Forest (baseline)
2. Progress to LSTM or 1D CNN for temporal patterns
3. Iterate based on results

## Status
- [x] Project structure created
- [ ] Sign DSA and download data
- [ ] Explore data structure
- [ ] Implement baseline model
- [ ] Iterate and improve
- [ ] Submit to challenge

## Instructions for AI Agents
- Owner is learning ML - explain concepts when introducing new techniques
- Prefer simple approaches before complex ones
- Focus only on the Maneuver ID challenge in this project
