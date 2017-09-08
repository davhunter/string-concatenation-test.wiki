# Canonical Data Model, and JSON serialization
The application leverages a CDM, implemented as Java POJO objects. The `@JsonAutoDetect` annotation is used for serialization and deserialization to JSON; the older, `org.codehaus.jackson.annotate.JsonAutoDetect` version of the annotation is used, since it seems to work better in the context of Anypoint.

# Transformers
The actual test being performed is done at the Java level, since this is the point of this test. Therefore, the actual work of concatenating the strings is done in Java Transformers, rather than using MuleSoft's DataWeave Transformation Language. (A DTL transformation has also been implemented, but shouldn't be used, as the performance often crashes the embedded MuleSoft Runtime.)

The final transformation from the `/testDriver` API is also implemented as a Java Transformer, since it makes heavy use of the **Apache Commons Math** library.

# Runtime
The application assumes a runtime property named `mule.env` to set the environment; this is used for loading the application's property file. At the time, the only property file created is for the DEV environment, so `mule.env` should be set to `DEV`.

# JavaDoc
The project takes advantage of the **APIviz** library for creating JavaDoc documentation, so that UML class diagrams can be included. For this reason, [Graphviz](http://www.graphviz.org/) is also required to properly generate the JavaDoc documentation.

JavaDoc can be generated using Maven's JavaDoc capability:

    mvn javadoc:javadoc