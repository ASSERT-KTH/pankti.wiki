# A tutorial on instrumentation and monitoring with Glowroot

[**Instrumentation**](https://docs.oracle.com/javase/7/docs/api/java/lang/instrument/Instrumentation.html) allows us to add extra instructions on top of our code, without modifying the code itself. We might want to do this for several reasons, such as logging, monitoring, calculating code coverage, etc.

In **pankti** and **rick** we use instrumentation to serialize objects when a method is invoked during the execution of an application. For this tutorial, we do a simpler kind of instrumentation to simply count the number of times a specific method gets invoked during the execution of 
DemoSite. Let's go with the method 

### Step 1: Setting up

#### pankti
First, build pankti
```
cd pankti/
mvn clean install
```

#### A case study: BroadLeaf
For this tutorial, we work with an open-source Java project called [**BroadLeafCommerce**](https://github.com/BroadleafCommerce/BroadleafCommerce). Let's start by cloning it.
```
git clone git@github.com:BroadleafCommerce/BroadleafCommerce.git --branch broadleaf-6.2.0-GA
```

The developers of BroadLeafCommerce also provide a demo application called [DemoSite](https://github.com/BroadleafCommerce/DemoSite). Let's clone that as well. We will use DemoSite for our experiments.

```
git clone git@github.com:BroadleafCommerce/DemoSite.git
```
You can build and run it, following the steps in its README. Play around with the website (localhost:8443) to get familiar with it.

#### Glowroot

[**Glowroot**](https://glowroot.org/) is an open-source APM agent. We use it for instrumentation and monitoring. Follow the instructions on the website to download it. Also, create a directory called `plugins` within `glowroot/`.

You can try to attach glowroot as a `javaagent` to DemoSite, by updating its POM and then running DemoSite.

```diff
...
    <properties>
      <debug.args>-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=${debug.port}</debug.args>
      <maven.compiler.source>11</maven.compiler.source>
      <maven.compiler.target>11</maven.compiler.target>
      <boot.jvm.memory>-Xmx1536M</boot.jvm.memory>
-     <boot.jvm.args>${boot.jvm.memory} ${debug.args}</boot.jvm.args>
+     <glowroot.plugin.jar>-javaagent:/path/to/glowroot/glowroot.jar</glowroot.plugin.jar>
+     <boot.jvm.args>${boot.jvm.memory} ${debug.args} ${glowroot.plugin.jar}</boot.jvm.args>
      <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
      <project.uri>${project.baseUri}</project.uri>
    </properties>
...
```

---

### Step 2: Instrumenting a method

**Instrumentation** allows us to add extra instructions on top of our code, without modifying the code itself. We might want to do this for several reasons, such as logging, monitoring, calculating code coverage, etc. In **pankti** and **rick** we use instrumentation (provided by Glowroot) to serialize objects when a method is invoked during the execution of an application. For this tutorial, we do a simpler kind of instrumentation to simply count the number of times a specific method gets invoked during the execution of DemoSite. Let's go with the method 

First,
```
cd pankti-instrument/
```

Since the `./extracted-methods-BroadLeafCommerce.csv` we created in Step 2 has a lot of methods, we can find a list of classes with the most methods with the following:

```
python3 find-cuts.py ../pankti-extract/extracted-methods-BroadLeafCommerce.csv
```

This creates two files: `./cuts.txt` and `./cuts-mockables.txt`.
We'll use `cuts.txt` for test generation with pankti. It has a list of classes, as well the number of target methods within them.
Let's pick ` org.broadleafcommerce.core.catalog.service.dynamic.DynamicSkuPrices` which has 6 potential target methods that we can instrument.

```
python3 instrument.py ../pankti-extract/extracted-methods-BroadLeafCommerce.csv  org.broadleafcommerce.core.catalog.service.dynamic.DynamicSkuPrices`
```

This generates 6 aspect classes (`MethodAspect1` to `MethodAspect6`) in `se.kth.castor.pankti.instrument.plugins` and also updates `pankti-instrument/src/main/resources/META-INF/glowroot.plugin.json` with this list of new aspects. We can finally package this into a plugin with

```
mvn clean install
```

This produces `pankti-instrument/target/pankti-instrument-<version>-jar-with-dependencies.jar`. Copy this jar and paste it in the `glowroot/plugins/` directory we created in Step 1.

---
