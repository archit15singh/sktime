# sktime constructor check

Ran on macOS arm64 with CPython 3.13.18. Install requirements.txt and install the checkout with pip install --no-deps -e . in a fresh environment. Run the commands in plan.json from each source root. Apply only the regression test file from the candidate to the base. Verify the imported source path before running tests.

Both wrappers lose the fitted state of a NaiveForecaster. One stores an unfitted clone and one resets the original. The regression expects the constructor check to catch each change. Separate controls check a valid wrapper, reserved parameter substitution and failure to store an attribute. The candidate suite selects constructor checks and test utilities with available dependencies. The full project suite was not run.

The fixture returns the same fitted forecaster on repeated calls. shared-on-previous.log shows the reset case on the previous candidate 5a9cb9851744e6672171c6a7ca5fc38975bca331 with the updated fixture.
