# Feature-engine Bug Fix Task

feature_engine is a Python library for feature engineering and selection with sklearn-compatible transformers.

We upgraded dependencies recently and now tests are failing. The failures seem interrelated across several packages — fixing one area changes failures elsewhere. Not sure what's going on.

Failing command we've noticed:
pytest tests/ -q

Error messages point at different modules than we'd expect and some numeric outputs are slightly off in ways that look plausible after a library upgrade. Please investigate why these are failing and adjust logic so tests pass. Do not modify tests.
