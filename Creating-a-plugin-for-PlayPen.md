# Caveat lector

You will need to have some knowledge of Java, as large parts of PlayPen are undocumented. PlayPen plugins currently only run on the network coordinator.

# Setting up your environment

Make sure to clone `playpen-core` and compile it. You will need to add `playpen-core` to your classpath or dependencies in order to use the PlayPen API.

# Setting up your `plugin.json`

PlayPen will look for a `plugin.json` file in your plugin's JAR file. If it is not found, PlayPen will refuse to load the plugin.

PlayPen expects a JSON document with the plugin's ID, version, and main class. It will look like this:

```json
{
    "id": "example",
    "version": "0.1",
    "main": "io.playpen.plugin.example.ExamplePlugin"
}
```

# Setting up your plugin's main class

Let's create the plugin class now:

```java
package io.playpen.plugin.example;

import io.playpen.core.plugin.AbstractPlugin;

public class MCBalancerPlugin extends AbstractPlugin {
}
```

This is a very simple bare-bones plugin to get you started.

# What does PlayPen provide for me?

PlayPen network coordinators provide the functionality of the network coordinator (i.e. provisioning and deprovisioning servers) through `Network.get()`.

PlayPen currently includes the JSON library from JSON.org, [ZeroTurnaround's ZIP library](https://github.com/zeroturnaround/zt-zip), [log4j 2](https://logging.apache.org/log4j/2.x/), [StringTemplate 4](https://github.com/antlr/stringtemplate4), commons-codec, [Guava 18](https://github.com/google/guava), [Google Protocol Buffers 2.x](https://developers.google.com/protocol-buffers/) and [Netty 4](http://netty.io). Note, however, that some of the libraries shipped with PlayPen are merely implementation details and are due to change at any time. 