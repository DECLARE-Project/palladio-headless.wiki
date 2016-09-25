> The current API provides an abstraction for performance analyzers and performance analysis results that is not bound to Palladio and hence, can be reused for other implementations as well. In a future step, the concerned interfaces and classes will be put into a separate project.

# Overview

There are three important interfaces:

**PerformanceAnalyzer**: The `PerformanceAnalyzer` interface is the entry point for performance analyzers. A performance analyzer is specific to a certain model and can be thought of as "factory" for `AnalysisContext`s, which will perform the actual analysis.

**AnalysisContext:** The `AnalysisContext` provides a single `analyze()` method that performs the actual analysis. It has been configured by the `PerformanceAnalyzer` to analyze a single system with a certain configuration. The analysis returns a `PerformanceResult`.

**PerformanceResult:** A `PerformanceResult` is a collection of `PerformanceMetrics` attached to elements of the model under analysis. Hence, each result is related to a certain part of the model. The result values are value objects and provide very fine-grained semantics to what the analysis results mean.