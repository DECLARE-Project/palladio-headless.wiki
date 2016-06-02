This page explains how PCM2LQNS headless works.

## High-level Overview

The headless approach works by directly instantiating Palladio objects and calling the right methods of their API. You can [read the source](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/1c62de78dc2ef5ffff28e5bc09b492ad4c930055/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L151-L167) ([and you should, Luke](https://blog.codinghorror.com/learn-to-read-the-source-luke/)) and see how the Palladio components interact.

### ILaunchConfiguration

Part of the approach is to create a launch configuration, that the `Pcm2LqnStrategy` uses. Palladio provides an implementation, but the implementation is not flexible enough for the headless approach, as some parameters need to be customized. The current implementation therefore [implements a customized launch configuration](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/1c62de78dc2ef5ffff28e5bc09b492ad4c930055/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L223-L486), which implements the least amount of methods required to make it work.