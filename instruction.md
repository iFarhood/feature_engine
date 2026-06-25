# Feature-engine Bug Fix Task

feature_engine is a Python library for feature engineering and selection with sklearn-compatible transformers. Transformers follow fit/transform API, learn parameters from training data in fit(), and apply them in transform(), preserving pandas DataFrames.

We upgraded dependencies recently and now a batch of tests are failing across several modules. The failures look interrelated rather than isolated - something in shared base classes or variable handling seems off, and fixing one area might change others.

Failing test suites we've noticed so far:
- tests/test_imputation/test_mean_median_imputer.py and tests/test_imputation/test_base_imputer.py - imputed values don't match reference, and NA handling behavior changed.
- tests/test_encoding/test_rare_label_encoder.py - encoder dict contents differ and transformed frames show wrong categories marked as rare. Column order also looks strange in output.
- tests/test_outliers/test_winsorizer.py - capped values far from expected, right and left tails appear swapped, indicators flipped.
- tests/test_transformation/test_log_transformer.py - transform output differs by base parameter, inverse doesn't round-trip.
- tests/test_selection/test_drop_correlated_features.py, test_probe_feature_selection.py, test_recursive_feature_selectors.py, test_smart_correlation_selection.py - correlated feature lists wrong length, probe threshold seems backwards, permutation importance returns empty for KNN/SVR, tie-breaking non-deterministic.
- tests/test_discretisation/test_equal_frequency_discretiser.py - binner dict shape mismatch, bin count off.
- tests/test_creation/test_geo_features.py - haversine distances way too small, around 2445 instead of 3935.
- tests/test_preprocessing/test_match_columns.py - output shape mismatch, columns missing unexpectedly.
- tests/test_variable_handling/test_find_variables.py - variable order returned looks reversed compared to input DataFrame order.
- tests/test_dataframe_checks.py - NA checks no longer raising when they should.

Reproduce with pytest -v on individual test files above. Not sure where root cause is - possibly shared base classes in _base_transformers, variable_handling, dataframe_checks, or selection base utilities. Please investigate why these are failing and adjust logic so tests pass. Do not modify tests.
