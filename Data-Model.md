`./schemas.js` contains the model definition and is fairly self-explanatory. The idea behind this specific model is the following:

* All `Metrics` are reported against their projects
* All `Projects` are grouped by Portfolios for the purpose of both grouping and ease of access separation
* All metrics are grouped by `MetricGroups` - this way all metrics are grouped logically
* Metrics have two key attributes - name and `MetricType`; since all metric data is stored as `String`, MetricType denotes their specific data type via a regex - this way you can add multiple metric types and validate their entry and storage based on any regex you want (we will introduce automatic regex setting for some primitive types)
* All metric data are stored as `MetricReports` - they are bundled in array in a single record against a project, this way you can update multiple metrics in a single run and have one document created for it - this is currently experimental since potentially there will be problems collecting large number of documents for the sake of selecting a time series of a single metric progression for a single project.