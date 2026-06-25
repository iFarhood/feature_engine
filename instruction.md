# Feature-engine Bug Fix Task

feature_engine is a Python library for feature engineering and selection with sklearn-compatible transformers. Transformers follow fit/transform API, learn parameters from training data in fit(), and apply them in transform(), preserving pandas DataFrames.

We upgraded dependencies recently and now several test suites are failing. The failures seem interrelated — fixing one area changes failures elsewhere — possibly shared base classes, variable handling, or dataframe checks.

Failing commands we've noticed:
pytest tests/test_variable_handling/ -v
pytest tests/test_dataframe_checks.py tests/test_preprocessing/ -v
pytest tests/test_imputation/ tests/test_encoding/ -v
pytest tests/test_selection/ -v
pytest tests/test_outliers/test_winsorizer.py tests/test_transformation/test_log_transformer.py tests/test_discretisation/test_equal_frequency_discretiser.py tests/test_creation/test_geo_features.py -v

Not sure what's going on. Error messages point at different modules than we'd expect and some numeric outputs are slightly off in ways that look plausible after a library upgrade. Please investigate why these are failing and adjust logic so tests pass. Do not modify tests.
