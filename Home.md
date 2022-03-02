# analyzeR

**analyzeR** is an open-source SonarQube plugin for automated software analysis and measurement of R packages written using one (or a combination of) the following OO implementations in R: _S3_, _S4_, and/or _R6_. It is built on the [SonarQube Plugin Example](https://github.com/SonarSource/sonar-custom-plugin-example)

The resulting measurements are presented through the SonarQube interface to improve readability and comparisons with other outputs.

Overall, **analyzeR** offers the following functionalities:

- Enables automated static code analyses of OO-structured R packages, through a process that can be incorporated into a CI setup, following current industry practices[^1].

- Calculates metrics on a per-file, per-module, per-class, and per-project basis. Note that, in OO R programming, projects/modules are represented as packages.

- Capabilities to analyze R packages written with S3, S4 or R6 OO systems, with scope to extend the plugin to support additional OO systems, like `proto` and `R.oo`, or newer systems that may become available in the future

- The plugin's implementation combines R, Python and Java. The original parsing of R packages is done through the _RParser_ (a script written in R). The code scanning and measurement is written in Python and favour extensibility to add additional metrics. The _RPlugin_ is written in Java. Documentation for all three parts is available here.

- Measurement results are available through the SonarQube interface, respecting the placement and structure provided in the plugins used to examine other languages. This allows distinguishing between comparable and custom measurements, aggregation, and visualization of results.
