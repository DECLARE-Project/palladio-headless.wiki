This page explains how PCM2LQNS headless works.

## High-level Overview

The headless approach works by directly instantiating Palladio objects and calling the right methods of their API. You can [read the source](https://github.com/SQuAT-Team/palladio-lqns-headless/blob/master/src/main/java/de/fabiankeller/palladio/RunLQNS.java#L151-L167) ([and you should, Luke](https://blog.codinghorror.com/learn-to-read-the-source-luke/)) and see how the Palladio components interact.

