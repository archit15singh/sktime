# sktime constructor check

Ran on macOS arm64 with CPython 3.13.18. Install requirements.txt and install the checkout with pip install --no-deps -e . in a fresh environment. Run the commands in plan.json from each source root. Apply only the regression test file from the candidate to the base. Verify the imported source path before running tests.

Two wrappers lose the fitted state of a NaiveForecaster. One stores an unfitted clone and one resets the original. The regression expects the constructor check to catch each change. Separate controls check a valid wrapper, reserved parameter substitution and failure to store an attribute. The candidate suite selects constructor checks and test utilities with available dependencies. The full project suite was not run.

The fixture returns the same fitted forecaster on repeated calls. shared-on-previous.log shows the reset case on the previous candidate 5a9cb9851744e6672171c6a7ca5fc38975bca331 with the updated fixture.

A third wrapper calls set_params(strategy="mean") on an unfitted argument whose strategy was "last". The mutation-on-previous.log run applied the new regression cases to 54a52c8c648b74035b9b1c34c98ec1d2cd8b5029. Only the mutation case failed. The check compares shallow parameter dictionaries so changes within shared mutable values remain outside its scope.
