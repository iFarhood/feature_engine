# Feature-engine Bug Fix Task

feature_engine is a Python library for feature engineering and selection with sklearn-compatible transformers.

We upgraded dependencies and now tests are failing across several modules. Failures seem interrelated — fixing one test file changes failures elsewhere. Not sure what's going on.

Failing commands we've noticed:
pytest tests/test_variable_handling/ tests/test_dataframe_checks.py -v
pytest tests/test_imputation/ tests/test_encoding/ tests/test_preprocessing/ -v
pytest tests/test_selection/ -v
pytest tests/test_outliers/test_winsorizer.py tests/test_transformation/test_log_transformer.py tests/test_discretisation/test_equal_frequency_discretiser.py tests/test_creation/test_geo_features.py -v

Error messages point at different modules than expected and some numeric outputs are slightly off in ways that look plausible after a library upgrade. Please investigate why these are failing and adjust logic so tests pass. Do not modify tests.
