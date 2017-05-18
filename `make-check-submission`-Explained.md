The command `make check-submission` is our central automatic tool to validate if code changes are ready to be merged into master. It performs a series of checks and reports errors or warnings.

Therefore, it makes the code review process easier. Since every developer can execute it on their local machine, the feedback loop is much tighter resulting in a faster submission process.
However, it cannot fully replace manual code reviews. Although, many issues are caught in this process it has its limitations.

Since it possibly outputs a lot of information, this page explains how to interpret the results.

[Here](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945) an example how the output should look like if all checks are OK
  * [Successful build without compiler warnings](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L930-L1015)
  * [All tests pass](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1017-L1026)
  * [`clang-format` does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1063)
  * [`clang-tidy` does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1092)
  * [`cpplint` does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1145)
  * [doxygen does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1150)
