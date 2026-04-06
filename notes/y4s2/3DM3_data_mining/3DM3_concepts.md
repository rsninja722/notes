# 3DM3 Concepts

## introduction

- **data mining** - extraction of interesting (non-trivial, implicit, previously unknown, and potentially useful) patterns or knowledge from huge amounts of data
    - data mining is needed due to the growing amount of data amount and availability

- three steps of data mining
    1. **big data** - not well structured and too big to understand
    2. **patter** - well structured and easy to understand
    3. **big value** - insightful and actionable information

- what is data?
    - data is represented by values and/or items
    - data is a low-level abstraction of information
        - abstraction causes trouble since data is specific, and desired knowledge is high level

- data mined to lead to:
    - pattern discovery
    - classification
    - cluster analysis
    - outlier analysis
    - trend and evolution analysis
    - network analysis

### what is data 

- **data object** (data point, instance, example, sample) - representation of an entity 
    - described by **attributes** (dimensions, features, variables)
        - **nominal attributes** (categories, states, names of things)
            - **binary** - nominal attribute with exactly 2 states
                - **symmetric** - both attributes equally important
                - **asymmetric** - one outcome more important (example: positive virus test)
        - **ordinal attributes** - values have a meaningful order
            - **quantity** - integers/real values
            - **interval** (example: temp in celsius, calendar dates)
                - measured on scale of equal sized units
                - `no zero point`
            - **ratio** (example: temp in kelvin, length, money)
                - measured on scale of equal sized units
                - `inherent zero-point`
            - **discrete** - finite or countably infinite set of values
            - **continuous** - real numbers as attribute values
                - practically only represented with finite precision

### statistical descriptions of data

- statistical descriptions of data are used to better understand data
    - **mean** - $=\frac{1}{n} \sum_{i=1}^{n} x_i$
    - **weighted arithmetic mean** - $= \frac{\sum_{i=1}^{n} w_i x_i}{\sum_{i=1}^{n} w_i}$
    - **trimmed mean** (extreme values removed)
    - **median** - central tendency
        - cannot be used for interval attributes
        - for grouped data, assume uniform distribute and estimate by interpolation
    - **mode** - most frequent value
        - unimodal - empirical formula $mean - mode = 3 \times (mean-median)$
        - multi-modal
            - bimodal
            - trimodal
    - **variance**
    - **standard deviation** $\sigma$ (is the square root of variance)
- **symmetric data** - mean, median, and mode are all close
- **skewed data**
    - positive skew - mean above median above mode
    - negative skew - mode above median above mean 

### visual analysis

- **data visualization**:
    - provides insight into information space through mapping
    - provides a qualitative overview
    - helps the search for patter,s trends, structures, irregularities, relationships, ect.
    - helps finding interesting regions and suitable parameters for quantitative analysis
    - provides visual proof

- **boxplot**
    - quartiles
        - Q1 - 25th percentile
        - Q3 - 75th percentile
    - inter-quartile range (IQR) = Q3 - Q1
        - height of the box
    - outliers: usually 1.5x higher/lower than IQR, plotted on their own    
- box using five number summary: 

```
  =  <- max
  |
=====  <- Q3
|   |
=====  <- median
|   |
|   |  <- box
=====  <- Q1
  |
  |  <- whisker
  =  <- min
```

- **histogram vs bar chart**

Histogram | Bar chart
---|---
Distribution of values of a single variable | Compare values of multiple variables
Plot binned quantitative data | Plot values of categorical data
Bars cannot be reordered | Bars can be reordered

- histograms convey more data than boxplots, but take more space

- **quantile plot** - displays all the data, sorted by f-value
- **scatter plot** - visualizes bivariate data, each pair of values is treated as a coordinate
    - positive correlation: upwards slope
    - negative correlation: downwards slope
    - uncorrelated: no slope
        -  vertical or horizontal slopes don't convey a correlation, because it just means the chart's range for an axis is too large
- **pixel-oriented visualization techniques** - for data of $m$ dimensions, create $m$ windows and show each data point as a shade of pixel at the same position in each window
    - windows can be laid out next to each other in for example, a circle
- **scatter plot matrices** - scatter plot for every pair of attributes
    - for $m$ dimensions, there are $m^2$ plots
    - diagonals are perfectly linear since they are the attributes paired with themselves
- **landscapes**
- **parallel coordinates**

### numerical analysis

- **data matrix**
- **proximity**
    - **similarity**
    - **dissimilarity**
        - **dissimilarity matrix**
    - for binary attributes
        - contingency table 
        - distance
        - jaccard coefficient
    - for ordinal variables
- **distance metric**
    - satisfies three axioms
        - symmetry
        - self similarity
        - triangle inequality
- vector **cosine similarity**
- **kullback-leibler (KL)** divergence


#### standardizing numeric data

- **z-score**

### preprocessing

raw data is usually not useful due to reasons like

- Missing data
- Noisy data
- Scattered data
- Inconsistent data
- Redundant data
- Curse of dimensionality


#### Data cleaning

Handle missing data,
smooth noisy data,
identify or remove
outliers, and resolve
inconsistencies.

#### Data integration

Integration of multiple
databases, data cubes,
and files.

#### Data reduction 

Dimensionality reduction,
numerosity reduction,
data compression, etc.

#### Data transformation 

Attribute construction,
etc.

## finding useful patterns

### transaction data

(transaction-id, item1, item2...)

#### frequent patterns

items that are commonly transacted together

- **anti-monotonic property** 
    - any subset of a frequent itemset must also be frequent
    - any superset of an infrequent itemset must also be infrequent
        - use to reduce number of itemsets to test

- **apriori-based mining**
    - generate length $k+1$ candidate itemsets from length k frequent itemsets, and test the candidates against the transaction database
        - generate with self joining (internal combinations), then pruning (removing candidates with subsets not in the previous set)
    - drop the least frequent candidates
    - counting matches: hash-tree

- **association rules**
    - a rule of a item subset implying another
    - number of supporting occurrences
    - confidence percentage (sup(left and right) / sup(left))

- avoiding candidate generation
    - itemsets form a lattice, reduced into a tree
    - a border can be drawn, subsets above are frequent

- projected database - reduces checks for if XY is frequent
    - $Sup(Milk)=3 \in TDB|_{bread}$ equivalently means $Sup(Bread, Milk)=3 \in TDB$

- **FP-tree** - database compression
- partitioning frequent patterns

- recursive mining

### constraint based pattern mining

- when there is more than one constraint on the patterns we are trying to find

## clustering analysis

### bi-clustering and pattern-based clustering

grouping attributes and data objects simultaneously into bi-clusters