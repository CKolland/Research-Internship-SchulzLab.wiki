# AnnData Object
[Source](https://anndata.readthedocs.io/en/latest/tutorials/notebooks/getting-started.html)

***

> AnnData is designed for matrix-like data.

- **X**
&rarr; Holds the actual data matrix (e.g. expression data)

- **obs**
&rarr; Observations represent the rows of the matrix

- **var**
&rarr; Variables represent represent the columns of the matrix

- **obsm / varm**
&rarr; Hold respective metadata for the observations / variables

***

### <u>Schema</u>
[Source](https://anndata.readthedocs.io/en/latest/tutorials/notebooks/getting-started.html)

![anndata_schema](https://github.com/ChrisKoll/Master-Internship/assets/57948805/f74af8a8-5792-4fbf-84da-fbae27ebad15)

### <u>Working with AnnData</u>

##### Backed Mode

If a single `.h5ad` is very large, you can partially read it into memory by using backed mode:

`adata = anndata.read_h5ad('my_results.h5ad', backed='r')`

Or if you want to change the values of X:

`adata = anndata_read_h5ad('my_results.h5ad', backed='r+')`

##### Subsetting

You can subset AnnData very fast by using the metadata that is attached to the AnnData object:

`bdata = adata[adata.obs.cell_type == "A"]`