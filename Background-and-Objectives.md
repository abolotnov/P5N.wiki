# Why

In the software industry, quality of software products and product creation services is measured by a myriad of various parameters, metrics, SLA and whatnot. There is often a need to have these sit in a single place for purposes of analysis and reporting.

This simple project's objective is to supply a simple metrics store, administration and display facility to help make this task little easier to manage.

Besides, I wanted to learn to program with `nodejs`.

# Functional objectives of the project

* Fast and reliable store for metrics of various kinds
* Ability to quickly introduce new metrics without altering the data storage (all metrics are stored as documents and validated via custom regex)
* REST API for all metric operations (metrics management, metrics reports data entry, metric reports retrieval, user and access administration) to allow integration to other applications and front ends
* Static web site for simple management, entry and view routines
* Basic graphs and charts
* Custom formula-driven SLA calculation (based on metrics)

# Contributors welcome

Feel free to contribute to the codebase and ideas/thoughts on this tool.