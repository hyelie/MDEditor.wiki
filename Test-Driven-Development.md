### Test Driven Development
We try to introduce Test-Driven-Development.

We write the tests first and then the detailed implementation.

As an example;

[table parser test case commit](https://csed332.postech.ac.kr/md_editor/md_editor/-/commit/4b3bf0b963ce1c84d4636c9cc6045228183993cb) was committed before [table parser detailed implementation commit](https://csed332.postech.ac.kr/md_editor/md_editor/-/commit/1d33cd5028519e483805ce830f8d8d93302f87e0). And actual development proceeded in the same order.

### Test coverage

You can run the test by entering the following command.

```
./gradlew test
```

There was a bug where all coverages showed 0%, when create a coverage report using Jacoco test report.

So we used the test coverage supported by IntelliJ.

![coverage1](https://csed332.postech.ac.kr/md_editor/md_editor/-/raw/develop/docs/coverage1.png)

* Right-click the test package.
* Click `Run with Coverage`

![coverage2](https://csed332.postech.ac.kr/md_editor/md_editor/-/raw/develop/docs/coverage2.png)

* Then, IntelliJ make test coverage.
* You can even extract coverage report.

![image_152](uploads/1b8044a92f618ce03dc05e141b436a7c/image_152.png)

* Our line coverage achieves **over than 90%**, excluding the editor package that handles the GUI.
