This project was created to demonstrate the difference between **string concatenation** and building up large strings using a stream-based approach -- in this case, using the Java `StringBuilder` and `StringBuffer` classes. It was built as a RESTful API on **MuleSoft Anypoint**, since it is playing double duty (demonstrating the difference in building strings, as well as a sample Anypoint API).

The code simply concatenates a hard-coded string, over and over, using one of these methods, and then returns how long it took to build the completed string. There are two APIs included in this project:
1. The `/test` API, which executes a test. It takes in `testType` and `numIterations` URL parameters, indicating what type of test to perform (string concatenation, `StringBuilder`, or `StringBuffer`), as well as how many times the strings should be appended. (The default is to do string concatenation, and to do it 10 times.)
2. The `/testDriver` API, which executes the `/test` API 1,000 times (actual number included in a property file), and accumulates statistics on how long the test took to run. The `/testDriver` API takes in the same URL parameters as the `/test` API, and passes them on accordingly.

# JavaDoc
The project takes advantage of the **APIviz** library for creating JavaDoc documentation, so that UML class diagrams can be included. For this reason, [Graphviz](http://www.graphviz.org/) is also required to properly generate the JavaDoc documentation.

JavaDoc can be generated using Maven's JavaDoc capability:

    mvn javadoc:javadoc