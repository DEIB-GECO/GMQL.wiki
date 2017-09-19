![GMQL](https://github.com/DEIB-GECO/GMQL/blob/master/docs/gmql_logo.png)

1. [What is GMQL?](https://github.com/DEIB-GECO/GMQL/wiki#what-is-gmql)
2. [GenoMetric Query Language Engine](https://github.com/DEIB-GECO/GMQL/wiki#genometric-query-language-gmql-engine)

# WHAT IS GMQL?

GMQL is a closed algebra over datasets: each operation applies to one or two datasets including many samples; the result of each operation is a new dataset, also including many samples. Thus, operations build new regions and trace the provenance of each resulting sample, by computing the sample metadata. It is inspired by Pig Latin (a language in the Hadoop family) and targeted to cloud.

GenoMetric Query Language (GMQL) Engine
=======================================

A GMQL script is expressed as a sequence of GMQL operations with the following structure:
```
<dataset> = operation(<parameters>) <datasets>
```
where each dataset stands for a [Genomic Data Model (GDM)](https://github.com/DEIB-GECO/GMQL/wiki/Data-set-structure) dataset. Operations are either unary (with one input dataset), or binary (with two input datasets), and construct one result dataset.

For Quick Start please refer to:
> [Installation Guide](https://github.com/DEIB-GECO/GMQL/wiki/GMQL-QuickStart)

For detailed GMQL language documentation:
> [GMQL Language Commands and documentation.](http://www.bioinformatics.deib.polimi.it/genomic_computing/GMQL/doc/GMQL_V2_manual.pdf)


For a look at GDMS architecture:
> [Engine architecture and deployments.](https://github.com/DEIB-GECO/GMQL/wiki/GMQL-Architecture)


For programmatical importing of GDMS kernel JARs in Scala applications and programmatically scripting GMQL in Scala: 
> [Scripting GMQL programmatically.](https://github.com/DEIB-GECO/GMQL/wiki/GMQL-APIs)

For more information about GDMS repository architecture and repository manager:
> [Repository Manager](https://github.com/DEIB-GECO/GMQL/wiki/Repository)


GDMS repository is based on a dataset notion, for more information about the data module and GDM dataset architecture:
> [GDM DataSet architecture.](https://github.com/DEIB-GECO/GMQL/wiki/Data-set-structure)

Shell API is provided for GDMS repository, to list datasets, add, delete, alter datasets in GDMS repository:
> [Repository Manager shell API](https://github.com/DEIB-GECO/GMQL/wiki/Linux-Shell-API)

The first step in the installation is to understand the engine configurations, currently, we have two sets of configurations. One set of configurations for the repository and the other for the executor.
> [Engine Configurations.](https://github.com/DEIB-GECO/GMQL/wiki/Configurations)
