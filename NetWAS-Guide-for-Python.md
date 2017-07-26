> [Wiki](Home) ▸ **Guides** ▸ **NetWAS Using Python**

**Version 1.0**

**GIANT API Python** module can be used to run **NetWAS** analyses from Python.

---

## Prerequisites

### Requests

[Requests](http://docs.python-requests.org/en/latest) module is needed to communicate with the GIANT servers. It can be installed using:

`$ pip install requests`

### Pandas (Python Data Analysis Library)

NetWAS job results are returned in [Pandas data frames](http://pandas.pydata.org/pandas-docs/stable/dsintro.html#dataframe). Scientific Python distributions such as Anaconda will already have [Pandas](http://pandas.pydata.org). Otherwise, it can be installed using:

`$ pip install pandas`

---

## Installation ##

```
$ git clone https://github.com/FunctionLab/giant-api.git
$ cd client/python
```

Include `from giantapi import NetwasJob` in your Python session or scripts.

---

## Usage

### Example 1

After installation, start a Python session.

`$ python`

Import `NetwasJob` from the giantapi module.

`>>> from giantapi import NetwasJob`

Define a new NetWAS job.

```
>>> nj1 = NetwasJob(title="NetWAS Python client demo I", 
	   			    gwas_file="./inputs/aloof_vegas.txt", 
				    gwas_file_format="vegas", 
				    tissue_network="api-demo", 
				    p_value=0.01)
```

The keyword argument `tissue_network='api-demo'` will invoke a special demo mode on the GIANT servers, simulating a short NetWAS job. (Ordinary NetWAS jobs take up to 30 minutes to complete.) 

You can optionally include an email address using the keyword argument `email='email@example.com'`, which will receive notification of job results. 

Job status can be checked simply by displaying (or printing) the job object.

```
>>> nj1
{
    "id": null,
    "created": null,
    "title": "NetWAS Python client demo I",
    "email": null,
    "gwas_file": "./inputs/aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": 0.01,
    "log_file": null,
    "result_file": null,
    "status": null
}
```

To start the SVM training, use the `start` command.

```
>>> nj1.start()
```

Job status can be checked by printing the job as usual.

```
>>> nj1
{
    "id": "d32492a5-9dbd-41c3-a15f-9fa60a43c93c",
    "created": "2015-08-06T19:50:38.093858Z",
    "title": "NetWAS Python client demo I",
    "email": null,
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": 0.01,
    "log_file": "http://giant-api.princeton.edu/media/results/.../log.txt",
    "result_file": null,
    "status": "running"
}
```

Training log can be viewed using:

```
>>> print nj1.log()

Reading genes
NEW Class array
Cross Validation Trial 0
SLACK NORM =1
ALG=3
Learned
Classified 3103 examples
NEW Class array
Cross Validation Trial 1
SLACK NORM =1
...

```

After a short while, results of the demo will be available.

```
>>> nj1
{
    "id": "d32492a5-9dbd-41c3-a15f-9fa60a43c93c",
    "created": "2015-08-06T19:50:38.093858Z",
    "title": "NetWAS Python client demo I",
    "email": null,
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": 0.01,
    "log_file": "http://giant-api.princeton.edu/media/results/.../log.txt",
    "result_file": "http://giant-api.princeton.edu/media/results/.../result.txt",
    "status": "completed"
}
```

The result file can be downloaded from the given URL or it can be returned as a Pandas data frame:

```
>>> df1 = nj1.result()
>>> df1.head()

        assoc     z_val
gene                   
ABL1       -1  0.822598
MAP3K3     -1  0.655722
FOXO1      -1  0.641937
ARL2BP     -1  0.560576
DHCR24     -1  0.547778
```

---

### Example 2

The second example illustrates NetWAS with actual networks. Define two jobs with the same GWAS file but on different tissues.

```
>>> nj1 = NetwasJob(title="GIANT API Python Client Example 2 - Heart",
                    gwas_file="./inputs/bmi-2012.txt",
                    gwas_file_format="vegas",
                    tissue_network="heart",
                    p_value=0.05)
>>> nj2 = NetwasJob(title="GIANT API Python Client Example 2 - Muscle",
                    gwas_file="./inputs/bmi-2012.txt",
                    gwas_file_format="vegas",
                    tissue_network="muscle",
                    p_value=0.05)
```

Jobs can be started and their progress monitored.

```
>>> nj1.start()
>>> nj2.start()

>>> print nj1.log()
...
>>> print nj2.log()
...
```

When the jobs are completed, read their results into data frames.

```
>>> df1 = nj1.result()
>>> df2 = nj2.result()
>>> df1.head()

         assoc    z_val
gene                   
NAP1L1      -1  2.06044
LMF1        -1  1.81052
PPA2        -1  1.80502
SOS1        -1  1.69904
TMEM30A     -1  1.66365

>>> df2.head()

        assoc     z_val
gene                   
KRT6B      -1  0.817125
EFTUD2     -1  0.793585
CDKN1B     -1  0.792667
ITGA2B     -1  0.725828
DLAT       -1  0.686413
```

Result data frames can be joined on the gene column for comparison.

```
>>> dfc = df1.join(df2, lsuffix='_heart', rsuffix='_muscle')
>>> dfc.head()

         assoc_heart  z_val_heart  assoc_muscle  z_val_muscle
gene                                                         
NAP1L1            -1      2.06044            -1     -0.076636
LMF1              -1      1.81052            -1      0.054080
PPA2              -1      1.80502            -1     -0.552529
SOS1              -1      1.69904            -1     -0.311439
TMEM30A           -1      1.66365            -1     -0.003742
```

Results can be filtered or processed using the standard [Pandas dataframe functions](http://pandas.pydata.org/pandas-docs/stable/merging.html). For example, we can filter for genes whose network-prioritized rankings moved in the 
same direction for both tissues. (Although the *z*-scores were too small in this particular example to be meaningful.)

```
>>> dfc[(dfc['assoc_heart'] * dfc['assoc_muscle'] > 0) & 
        (dfc['z_val_heart' ] > 0.5) & 
        (dfc['z_val_muscle'] > 0.5)]

        assoc_heart  z_val_heart  assoc_muscle  z_val_muscle
gene
SNRPN            -1     1.153500            -1      0.615083
IQGAP1           -1     0.534167            -1      0.685550
```

---

## Testing

Source code for the previous two examples are provided in `example-1.py` and `example-2.py` scripts respectively. These can be executed using:


```
$ python -i example-1.py
$ python -i example-2.py
```

The corresponding sample output files are `example-1.py.out` and `example-2.py.out` in the `outputs` directory.

---

## Retrieving old jobs from the GIANT server

Use the class method `NetwasJob.from_server()` with a valid job ID to retrieve that job from the GIANT server. This allows checking the progress and results of long-running jobs from subsequent Python sessions. (Users are still responsible for keeping track of IDs of any NetWAS jobs they create.)

### Example

Define and start a new NetWAS job, record its ID, then exit Python.

```
>>> nj1 = NetwasJob(title="NetWAS job retrieval demo",
	   			    gwas_file="./inputs/aloof_vegas.txt",
				    gwas_file_format="vegas",
				    tissue_network="api-demo",
				    p_value=0.01)
>>> nj1.start()
>>> nj1
{
    "id": "a99e5848-ee59-4e55-a8d2-95186441634c",
	...
	 "status": "running",
	...
}
>>> exit()

```

Now start a new Python session and retrieve the previous job using its ID.

```
>>> nj1 = NetwasJob.from_server('a99e5848-ee59-4e55-a8d2-95186441634c')
>>> nj1
{
    "id": "a99e5848-ee59-4e55-a8d2-95186441634c",
    "created": "2015-08-06T19:54:46Z",
    "title": "NetWAS job retrieval demo",
    "email": "",
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": "0.0100",
    "log_file": "http://giant-api.princeton.edu/media/results/.../log.txt",
    "result_file": "http://giant-api.princeton.edu/media/results/.../result.txt",
    "status": "completed"
}
>>> print nj1.result().head()

        assoc     z_val
gene
ABL1       -1  0.822598
MAP3K3     -1  0.655722
FOXO1      -1  0.641937
ARL2BP     -1  0.560576
DHCR24     -1  0.547778
```
