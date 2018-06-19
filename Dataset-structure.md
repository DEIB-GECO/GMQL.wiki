
A dataset consists of a set of sample data files, a set of metadata files describing the samples, and a schema file.

GMQL dataset is based on [Genomic Data Model (GDM)](http://www.sciencedirect.com/science/article/pii/S1046202316303012). In GDM, every sample file (for example: sample1.bed) should be associated with a metadata file with the same name (sample1.bed.meta), as shown in the figure below. 

The sample file contains genomic regions information, a region is a genomic interval that is described by a chromosome number, start position, end position, strand, and a set of optional attributes that describe the region (such as score, p-value, or q-value). 

The samples of the same dataset must conform to a common schema for the attributes; this schema is either a well-known standard schema (can be selected from a list of well-known schemas, such as [BED](https://genome.ucsc.edu/FAQ/FAQformat#format1), [Narrow peaks](https://genome.ucsc.edu/FAQ/FAQformat#format12), or [Broad Peaks](https://genome.ucsc.edu/FAQ/FAQformat#format13) formats) or uploaded with the dataset. For example, the schema file for the example below is described in an XML file as follows:

```
	<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
	<gmqlSchemaCollection name="GLOBAL_SCHEMAS" xmlns="http://www.bioinformatics.deib.polimi.it/GMQL/">
		<gmqlSchema name="TAB_DELIMITED_EXAMPLE" type="TAB">
			<field type="STRING">chrom</field>
			<field type="LONG">start</field>
			<field type="LONG">stop</field>
			<field type="CHAR">strand</field>
			<field type="DOUBLE">pvalue</field>
		</gmqlSchema>
	</gmqlSchemaCollection>
```

Different datasets can have different schemas; GMQL engine takes care of the heterogeneity of the datasets while performing GMQL operations.

A metadata file contains a list of attribute names and values separated by a tab. In the below example, we show two samples ( ID:1 and  ID:2 ). 

![GDM](https://github.com/DEIB-GECO/GMQL/blob/master/docs/GDM.png)


# File format


To create the datasets which is available to the system, user provides pair of files data and its metadata. The metadata file name is same as the region file with a ".meta" suffix at the end.

Data files contains the same number of columns defined as in the schema file, otherwise the system discard the lines which is not compatable with respect to the schema definition, both the number of the columns and also the type of the column.


Both file types are tab seperated as shown in the figure below and metadata files have two columns that contains attribute and value metadata pairs for each sample.

Example region file        |  Example metadata file
:-------------------------:|:-------------------------:
![RegionFile](images/region_example.png) |  ![GDM](images/metadata_example.png)




