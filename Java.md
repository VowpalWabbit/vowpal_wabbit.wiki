This doc describes the basic usage of [Java API](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/java) for Vowpal Wabbit. This Java API uses the [Java Native Interface](https://en.wikipedia.org/wiki/Java_Native_Interface) to communicate between Java and the native Vowpal Wabbit code. The philosophy of this layer is to expose a simple type-safe, thread-safe interface so that Java developers can use Vowpal Wabbit for learning and inference.

# Build

_(Tested on 64-bit Ubuntu 20.04)_

## Prerequisites

In addition to the [VW dependencies](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Dependencies), Java Development Kit (JDK) and [Apache Maven](https://maven.apache.org/) need to be installed.

As an example, on Ubuntu 20.04, they can be installed with `apt`:
~~~sh
sudo apt install default-jdk
sudo apt install maven
~~~

## Build from Source

Although Java API is supported, its build is disabled by default. To enable Java build, turn on CMake option `BUILD_JAVA` as follows:
~~~sh
git clone --recursive https://github.com/VowpalWabbit/vowpal_wabbit.git
cd vowpal_wabbit/
mkdir build
cd build
cmake -DBUILD_JAVA=ON ..
make -j$(nproc)
~~~

It is also possible to turn on `STATIC_LINK_VW_JAVA` to link the vw-jni library statically.

After executing the commands above, JAR files will be created under directory `vowpal_wabbit/java/target/`. For example, the `vw-jni-<VERSION>.jar` can then be used to enable VW in other projects.

Note that the native dependencies are included in the JAR file. In case it does not work (because of this [issue](https://github.com/VowpalWabbit/vowpal_wabbit/issues/1579)), the compiled JNI library can be found at `java/target/bin/natives/*vw_jni*`, where the `*` are platform-specific. For example, on 64-bit Ubuntu, the shared library is `linux_64/libvw_jni.so`, which then needs to be installed to the `java.library.path`.

Finally, a CI build pipeline can be found [here](https://dev.azure.com/vowpalwabbit/Vowpal%20Wabbit/_build?definitionId=33).

# Usage

Instead of building from source files, published JAR files (built for `linux_64`) can be downloaded from the [maven repository](https://mvnrepository.com/artifact/com.github.vowpalwabbit/vw-jni).

To verify the JAR works, execute the following command (after replacing `<VERSION>`) to run a test VW program:
~~~sh
java -cp vw-jni-<VERSION>.jar vowpalWabbit.VW
~~~

## Program Example

The example program below demonstrates the same regression problem using a house dataset in this [VW tutorial](https://vowpalwabbit.org/tutorials/getting_started.html).

~~~java
import vowpalWabbit.learner.*;

class Example {
    public static void main(String[] args) {
        // Create a model.
        VWScalarLearner learner = VWLearners.create("-f model.vw");

        // Learn some data.
        learner.learn("0 | price:.23 sqft:.25 age:.05 2006");
        learner.learn("1 2 'second_house | price:.18 sqft:.15 age:.35 1976");
        learner.learn("0 1 0.5 'third_house | price:.53 sqft:.32 age:.87 1924");

        // Closing finalizes the model and frees up the native memory.
        try {
            learner.close();
        } catch (Exception e) {
            e.printStackTrace();
        }

        // Use the model for inference.
        learner = VWLearners.create("-i model.vw -t --quiet");

        // Compute a prediction.
        float prediction = learner.predict("| price:0.23 sqft:0.25 age:0.05 2006");

        // Output the prediction result.
        System.out.println(prediction);

        // Close and cleanup.
        try {
            learner.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
~~~

Assuming the JAR file (`vw-jni-<VERSION>.jar`) is in the same directory of this example Java program, compile and run it as follows:
~~~sh
javac -cp vw-jni-<VERSION>.jar Example.java
java -cp .:vw-jni-<VERSION>.jar Example
~~~

As aforementioned, the JNI library (e.g., `libvw_jni.so`) might need to be manually specified on certain platforms (`-Djava.library.path=<PATH_TO_VW_JNI>`). More examples of using other learners can be found in the [tests](https://github.com/VowpalWabbit/vowpal_wabbit/tree/master/java/src/test/java/vowpalWabbit/learner).

## Apache Spark

To improve the performance when hosting VW in Spark, an additional optimized layer can be found in `org.vowpalwabbit.spark.*`. An example of its usage can be found in the test [here](https://github.com/VowpalWabbit/vowpal_wabbit/blob/master/java/src/test/java/org/vowpalwabbit/spark/VowpalWabbitNativeIT.java).

In the future, we would like to converge into one unified set of Java API.

# Release

To perform a release, follow the steps below:

1. Make sure the sub-version is set correctly and does **not** include -SNAPSHOT (e.g. .0) in the [pom.xml.in](https://github.com/VowpalWabbit/vowpal_wabbit/blob/master/java/pom.xml.in#L7)
2. Manually run the build [pipeline](https://dev.azure.com/vowpalwabbit/Vowpal%20Wabbit/_build?definitionId=27).
3. Visit [Sonatype](https://oss.sonatype.org/#stagingRepositories) and "close & release" the staged jar.
4. Published artifacts can be found here: https://search.maven.org/artifact/com.github.vowpalwabbit/vw-jni

# Contribution

There are also other open-source Java wrappers for VW, such as [vowpal-wabbit-java](https://github.com/indeedeng/vowpal-wabbit-java), if you wish to use them.

We always welcome community contributions to the Java interface of VW. Thank you to all community contributors.
