This page explains how PCM2LQNS headless works.

## High-level Overview

The headless approach works by directly instantiating Palladio objects and calling the right methods of their API. You can [read the source](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/1c62de78dc2ef5ffff28e5bc09b492ad4c930055/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L151-L167) ([and you should, Luke](https://blog.codinghorror.com/learn-to-read-the-source-luke/)) and see how the Palladio components interact.

## Workarounds

The following work arounds have been applied to make it work.

#### Register EMF factories

EMF factories are not registered by default, that's why they need to be loaded manually. Currently, there are ~20 factories [manually registered](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/1c62de78dc2ef5ffff28e5bc09b492ad4c930055/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L191-L220).

> *Note:* It is not clear whether **all** available factories are registered and due to the manual registration, this approach needs maintenance when updating Palladio.

#### ILaunchConfiguration

Part of the approach is to create a launch configuration, that the `Pcm2LqnStrategy` uses. Palladio provides an implementation, but the implementation is not flexible enough for the headless approach, as some parameters need to be customized. The current implementation therefore [implements a customized launch configuration](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/1c62de78dc2ef5ffff28e5bc09b492ad4c930055/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L223-L486), which implements the least amount of methods required to make it work.

> *Note:* The launch configuration is adapted from the `SimpleTacticsExample` provided by Palladio and may require tweaking for other models.


#### ExtensibleUriConverter

This is the most intimidating workaround. Palladio references default models by using a `pathmap://PCM_MODELS/...` reference. The pathmap resolution is defined in the `plugin.xml` in the package `org.palladiosimulator.pcm.resources`, which is not loaded by the headless approach. Hence, it is required to specify this path mapping manually.

The workaround is to wrap the existing, default `ExtensibleURIConverterImpl` by a custom implementation intercepting the `pathmap://` prefix. The customized `URIConverter` is then injected into the `public static final` leveraging the reflection API.
[Have a look at the beauty of this code.](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/1c62de78dc2ef5ffff28e5bc09b492ad4c930055/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L104-L137)

> *Note:* This is definitely not the way it's meant to be. If you know a better approach, please [file an issue](https://github.com/SQuAT-Team/palladio-lqns-headless/issues).