This document should describe in detail purposes of various reports, usecases, capabilities etc.

# Table comparison report
## Description

This is the simplest report. It allows to compare (several) test executions between each other. 

## Usecase

We have several versions of a project and we want to know which one is better in some configuration. We want to generate simple comprehensive table report that shows differences of test executions in various metrics.

## Functions
* The core entity is a table. Table is the core logical unit of this report representing comparison of several test executions (they must be "compatible" meaning they need to have at least one common metric. If they don't, informative string is diplayed instead of the table). Table has following attributes/functions:
    * String name.
    * String description. It should also allow to display a HTML tags (hence no escaping).
    * Header of the table contains names of the test executions being compared. Header is a clickable link pointing to the test execution detail page.
    * First column of every row is a name of the metric that all the test executions have in common.
    * Now you need to be able to select the test executions that are involved in the comparison, let's call it comparison item. Comparison item has following properties:
        * Every item has it's own string alias which is displayed in the column header.
        * Item can be selected in 3 ways - execution ID, tags query, parameters query (= new feature). 
        * For every comparison item you need to select a test, from which it will be selected. However, you can do it on per-item basis, meaning you can compare test executions from various tests (assuming they are "compatible"). 
    



