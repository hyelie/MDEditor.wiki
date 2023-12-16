## Problem
All tests run with `./gradlew test` passes.

![image](uploads/3cd681c5fe86782932f4f19294f6eddc/image.png)

However, any coverage in the test coverage run with `./gradlew jacocoTestReport` is displayed as 0%.

![image](uploads/a016f80517587815b07186fb7d65c399/image.png)

I'm not sure exactly why this problem occurs. Despite including all source code in build.gradle.kts, test coverage is always displayed as 0%.

## Solution
This method uses the test coverage report supported within IntelliJ, and is not a perfect solution but a substitute.

How to use it is as follows.

1. Right-click the test package and run the test with the `Run with Coverage` command.
2. Afterwards, click `Generate Coverage Report` that appears on the right side of IntelliJ to download the test report.
3. 
![image](uploads/6d614ffdf39be999529eabd03d2d8546/image.png)

![image](uploads/f1474eff6b302b008900c398897882c6/image.png)

The resulting test coverage report is as follows.

![image](uploads/a083a349e2173fbf11d932ce896e45cd/image.png)

![image](uploads/50f17cec689c120af6ec1df32edc6e60/image.png)