The plugin **analyzeR** was designed for extensibility. New metrics can be added to the _RScanner_, coded in Python. 

To add a new specific metric, a new pattern match has to be implemented in the _RScanner_ for the OO implementation's constructs and syntax as they would appear in the parsed tree (namely, the XML file). Then, these metrics must be grouped into file-specific, project-based metrics, or class-specific metrics. 

The calculation of new metrics must be defined in `RScanner.py` ([documentation here](https://tdresearchgroup.github.io/analyzeR-SonarQubePlugin/rscanner/)). There are two different processes to add them here, depending on whether they are _derived metrics_ or _bespoke metrics_.


### Adding Derived Metrics

These use existing metrics and can be implemented using current function calls. For example, Martin's Instability Measure (MI)[^1], is defined in terms of afferent (`CA`) and efferent (`CE`) coupling, as: `MI = CE / (CE+CA)`. Therefore, to calculate MI, the plugin first needs to complete the measurement of `CE` and `CA` to use those values in the `MI` equation. 

If the metrics needed are already available in the plugin, adding a new one is relatively straightforward. The new metric would have to be defined in `RMetrics.java` using the `Metric.Builder` API, and instantiated in `RFileMetric.java`, `RClassMetric.java` or `RModule Metric.java` depending on the desired scope of the metric.

In the case the new metric depends on other metrics not yet available in **analyzeR*, those must be added first as _bespoke metrics_. Non-derived metrics must always be included first.


### Adding Bespoke Metrics

These metrics are not derived from existing ones and do not depend on others. Therefore, a new pattern has to be defined in the _RScanner_. This can be achieved by using the `xml.ElementTree` API to determine which node of the RParser's XML file should be targeted and assessed. Once the metric's calculation has been defined, its availability needs to be listed into `metrics.json`. The `metrics` array will then be exported as a `*.json` file, used by SonarQube to display results visually. 

Finally, the metric must be defined in `RMetrics.java` as done for a regular _derived metric_.



### Finalizing the Addition

After that, they must be written into the output file (namely, `metrics.json`). The code below presents an example of a function to return a list of function calls. This list is later differentiated into internal and external function calls to calculate `NMCE` and `NMCI`. 

```
def getFunctionCalls(root):
    """
    Gets a List of function calls
    :param root: Root node of an XML Element tree
    :type root: XML ElementTree root node
    :return: Function Calls
    :rtype: List
    """
    result = []
    for c in root.findall('.//SYMBOL_FUNCTION_CALL'):
        if (c.text in builtins) or (c.text in r6_keywords) or (c.text in s4_keywords):
            pass
        else:
            result.append(c.text)
    return (list(set(result)))
```


## Grouping Metrics

### Project-Wide Metrics

To have project-wide values calculated for a metric, a new `MeasureComputer` class must be implemented in `*.measures.cumulative`, on the Java side of the plugin ([documentation here](https://tdresearchgroup.github.io/analyzeR-SonarQubePlugin/rplugin/)). This can implement the aggregate function of choice by providing the corresponding behavior to those available in the interface, measuring project-wide metrics.

For now, the metrics only display raw output (e.g., values without indicators) because the grades are not available; hence, the visual plots remain empty. However, once the indicators become available in the future, it will be possible to associate 'grades' and 'best values' with them, enabling the plots. To add grades and best values for a metric, they must be set in the metric's `Metric.Builder` in `RMetrics.java`.


### Implementation-Specific Metrics


Currently, the ability to display or hide metrics based on the OO system (namely, to select which metrics to calculate for each OO implementation) has not been implemented. For example, a user cannot choose to skip MI when examining a package built on S3.

This means _non-applicable metrics_ are displayed alongside applicable metrics but showcased values of a dash. New OO-specific metrics can be added but will be considered non-applicable for the other OO implementations. For example, a user-extension can add metric X for R6 only, and if an S3/S4 package is examined, metric `X` will be shown as `X=-` in the results.

Since all three systems use `.R` files, it is not possible to have different metrics for each file. Moreover, packages can use combinations of the OO implementations, and such detection would require further code analyses, deemed as low-priority requirements for **analyzeR**'s first release.


### New Categories

If there is a new category of metrics beyond those currently available, the SonarQube plugin must be extended first. This is done on the Java-side of **analyzeR** ([documentation here](https://tdresearchgroup.github.io/analyzeR-SonarQubePlugin/rplugin/)), by following the same structure as `RProjectMetrics.java`, `RFileMetrics.java`, `RModuleMetrics.java` and `RClassMetrics.java`, which are the classes that implement the logic to categorize metrics in the available categories.




[^1]: [10.17706/jsw.12.1.19-34](https://doi.org/10.17706/jsw.12.1.19-34)