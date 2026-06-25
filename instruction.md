# Feature-engine Bug Fix Task

feature_engine is a Python library for feature engineering and selection with sklearn-compatible transformers. Transformers follow fit/transform API, learn parameters from training data in fit(), and apply them in transform(), preserving pandas DataFrames.

We upgraded dependencies recently and now several test suites are failing across different packages. The failures seem interrelated rather than isolated — fixing one test file changes failures elsewhere, suggesting shared base classes or variable handling may be involved. Not sure what's going on.

Failing test suites we've noticed:
- pytest tests/test_variable_handling/ -v
- pytest tests/test_dataframe_checks.py -v
- pytest tests/test_imputation/ -v
- pytest tests/test_encoding/test_rare_label_encoder.py -v
- pytest tests/test_outliers/test_winsorizer.py -v
- pytest tests/test_transformation/test_log_transformer.py -v
- pytest tests/test_selection/ -v
- pytest tests/test_discretisation/test_equal_frequency_discretiser.py -v
- tests/test_creation/test_geo_features.py -v
- tests/test_preprocessing/test_match_columns.py -v

The error messages point at different modules — preprocessing KeyError about missing columns, selection tests showing wrong feature lists or empty importances, outliers showing slightly off capped values, encoding showing wrong rare categories, imputation showing wrong filled values, discretisation showing bin shape mismatch, geo distance off by small amount, variable handling order reversed, dataframe checks not raising. It's confusing because the traceback top frame is rarely where we think the root cause lives.

Please investigate why these are failing and adjust logic so tests pass. Do not modify tests.
