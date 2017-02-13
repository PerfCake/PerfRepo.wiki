This document should describe in detail purposes of various reports, usecases, capabilities etc.

# Table comparison report
## Description

This is the simplest report. It allows to compare (several) test executions between each other. Table comparison report will replace the simple comparison report known from version 1.x.

## Usecase

We have several versions of a project and we want to know which one is better in some configuration. We want to generate simple comprehensive table report that shows differences of test executions in various metrics.

## Functions
* The core entity is a table. Table is the core logical unit of this report representing comparison of several test executions (they must be "compatible" meaning they need to have at least one common metric. If they don't, informative string is diplayed instead of the table). Table has following attributes/functions:
    * String name.
    * String description. It should also allow to display a HTML tags (hence no escaping).
    * Integer threshold level (see details later).
    * Header of the table contains names of the test executions being compared. Header is a clickable link pointing to the test execution detail page.
    * First column of every row is a name of the metric that all the test executions have in common.
    * Now you need to be able to select the test executions that are involved in the comparison, let's call it comparison item. Comparison item has following properties:
        * Every item has it's own string alias which is displayed in the column header.
        * Item can be selected in 3 ways - execution ID, tags query, parameters query (= new feature). 
        * For every comparison item you need to select a test, from which it will be selected. However, you can do it on per-item basis, meaning you can compare test executions from various tests (assuming they are "compatible"). 
        * Item selection way (exec ID, tag query and parameters query) should be possible also on per-item basis (= new feature).
        * You should be able to select one of the items as a baseline, e.g. using radio button.
    * Once you select all the configuration parameters of comparison reports, table should be created. 
    * Cell displays the percentual difference between the baseline. If you hover over the percentage, a tooltip with actual raw value is displayed. 
    * Cell can have 3 colors - red, green, neutral (gray?). If the percentual difference is lower than threshold (e.g. more than 5 %) and the metric is higher better, the cell is red. Analogically for the green and lower better metrics, see existing implementation in version 1.x for details, it's pretty simple.
    * If the test execution values for given metrics are multi-value, no numbers will be shown, instead there will be e.g. a link like "show multivalue comparison" which displays a chart comparing the multivalues. (= new feature in table comparison report, but already existing in 1.x version in simple comparison report).
* Tables can be grouped into groups. Each group has:
    * String name.
    * String description (no escaping to allow HTML tags).
    * List of tables, see above. 
* Drag and drop functionality for changing order of tables/groups is nice to have.

# Metric history report
TODO

# Test group report
TODO

# Boxplot report
TODO
    



