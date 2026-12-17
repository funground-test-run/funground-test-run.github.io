# The funground test runner

Runs the sketches of the [funground test site](https://funground-hq-test.github.io/). There is nothing to see here, and learners
should use the [real site](https://funground-hq.github.io/).

Nothing is edited here. `.github/workflows/test-runner.yml` copies `funground-run/funground-run.github.io` every three hours, or by
hand from any branch, and points the copy at the test addresses. `tools/make_test_copy.py` is the same file as in
`funground-hq-test/funground-hq-test.github.io`, which has its tests: change it there first.
