The command `make check-submission` is our central automatic tool to validate if code changes are ready to be merged into master. It performs a series of checks and reports errors or warnings.

Therefore, it makes the code review process easier. Since developers can execute it on their local machine, the feedback loop is much tighter, resulting in a faster submission process.
Although, many issues are caught, it has its limitations. Thus, it cannot fully replace manual code reviews. 

Since it possibly outputs a lot of information, this page explains how to interpret the results.

[Here](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945) an example how the output should look like if all checks are OK
  * [Successful build without compiler warnings](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L930-L1015)
  * [All tests pass](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1017-L1026)
  * [`clang-format` does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1063)
  * [`clang-tidy` does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1092)
  * [`cpplint` does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1145)
  * [doxygen does not report issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233559945#L1150)

[Here](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836) an example of a **passing build**, but with issues in many categories -- these issues must be fixed as well:
  * [Compiler warning](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L936-L940)
  * [`clang-format` reports issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L1047-L1051) 
  * [Since there were issues, they are displayed](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L1059-L1079)
  * [`clang-tidy` reports issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L1086-L1093)
  * [Since there were issues, they are displayed](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L1100-L1114)
  * [`cpplint` reports issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L1119-L1129)
  * [doxygen reports issues](https://travis-ci.org/BioDynaMo/biodynamo/jobs/233636836#L1133-L1142)
