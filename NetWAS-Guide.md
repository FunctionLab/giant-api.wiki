> [Wiki](Home) ▸ **Guides** ▸ **NetWAS**

**GIANT API** can be accessed from the command line using any HTTP client that can make GET and POST requests. This guide provides some examples using **cURL**.

---

## Prerequisites

### cURL

Command line tool [cURL](https://github.com/bagder/curl) is available on all major Linux distributions. If it is not already installed on your system, you can use one of:

`$ yum install curl`

or

`$ apt-get install curl`

for RedHat/Fedora or Ubuntu/Debian systems, respectively.

---

## Installation ##

```
$ mkdir netwas && cd netwas
$ curl -o aloof_vegas.txt https://raw.githubusercontent.com/amr4/giant-api-doc/master/resources/netwas/aloof_vegas.txt
```

This downloads a sample GWAS results file to be used as input of the NetWAS job.

---

## Usage

### Creating a new NetWAS job

From the command line, enter the following command, which sends a POST request to the GIANT API. `title` and `email` fields are optional. You can replace `email@example.com` with your own email to receive notification of job results.
 
```
$ curl http://giant-api.princeton.edu/netwas/jobs \
       -F title="NetWAS cURL demo"                \
       -F email="email@example.com"               \
       -F gwas_file="@aloof_vegas.txt"            \
       -F gwas_file_format="vegas"                \
       -F tissue_network="api-demo"               \
       -F p_value=0.01
```

This will return a JSON response like the following.

```
{
    "id": "8fec8bb2-8f38-442b-93ca-89ca01573cfa",
    "created": "2015-08-06T21:25:16.990460Z",
    "title": "NetWAS cURL demo",
    "email": "email@example.com",
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": "0.0100",
    "log_file": null,
    "result_file": null,
    "status": "not_started"
}
```

Note that:

* Job ID is **8fec8bb2-8f38-442b-93ca-89ca01573cfa**.
* Job status is **not_started**. The GIANT API does not automatically start jobs.
* The submitted GWAS file is now available at [http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt](http://giant-api.princeton.edu/media/uploads/netwas/1.0/gwas-files/2015/08/06/10e211af-fad3-4984-a76a-6e3d35e49e5e/aloof_vegas.txt). The GWAS input can be viewed using cURL (or a browser).
* Log and result files are currently `null`.

### Checking status of an existing NetWAS job

Use the following command to perform a GET request for the status of an existing NetWAS job. You must replace the job ID with the one reported to you in the previous step.

`$ curl http://giant-api.princeton.edu/netwas/jobs/8fec8bb2-8f38-442b-93ca-89ca01573cfa`

This will return the same JSON response as before.

```
{
    "id": "8fec8bb2-8f38-442b-93ca-89ca01573cfa",
    "created": "2015-08-06T21:25:16Z",
    "title": "NetWAS cURL demo",
    "email": "email@example.com",
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": "0.0100",
    "log_file": null,
    "result_file": null,
    "status": "not_started"
}
```

### Starting a NetWAS job

This requires sending a POST request to a job created earlier. Note the `/start` suffix in the API endpoint.

`$ curl -X POST http://giant-api.princeton.edu/netwas/jobs/8fec8bb2-8f38-442b-93ca-89ca01573cfa/start`

This will respond with the status of the job changed to `queued`.

```
{
    "id": "8fec8bb2-8f38-442b-93ca-89ca01573cfa",
    "created": "2015-08-06T21:25:16Z",
    "title": "NetWAS cURL demo",
    "email": "email@example.com",
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": "0.0100",
    "log_file": null,
    "result_file": null,
    "status": "queued"
}
```

Depending on the number of free worker nodes available on the GIANT servers, it may take some time for the job to actually start executing. Until then, the job will wait in queue. 

### Viewing progress of a running NetWAS job

About 15 seconds after starting the job in the previous section, we can query its status again.

`$ curl http://giant-api.princeton.edu/netwas/jobs/8fec8bb2-8f38-442b-93ca-89ca01573cfa`

```
{
    "id": "8fec8bb2-8f38-442b-93ca-89ca01573cfa",
    "created": "2015-08-06T21:25:16Z",
    "title": "NetWAS cURL demo",
    "email": "email@example.com",
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": "0.0100",
    "log_file": "http://giant-api.princeton.edu/media/results/.../log.txt",
    "result_file": null,
    "status": "running"
}
```

Note that:

* Job status has changed to **running**.
* A log file is now available at [http://giant-api.princeton.edu/media/results/.../log.txt](http://giant-api.princeton.edu/media/results/netwas/1.0/2015/08/06/10e211af-fad3-4984-a76a-6e3d35e49e5e/log.txt). The log can be viewed using cURL (or a browser) to check on the job's progress.

```
$ curl -s http://giant-api.princeton.edu/media/results/netwas/1.0/2015/08/06/10e211af-fad3-4984-a76a-6e3d35e49e5e/log.txt | tail

SLACK NORM =1
ALG=3
Learned
Classified 3101 examples
NEW Class array
Cross Validation Trial 4
SLACK NORM =1
ALG=3
Learned
Classified 3101 examples

```

The status and log queries can be repeated as necessary until the job completes.

### Viewing results of a completed NetWAS job

Once NetWAS jobs start executing, they normally complete between 15 to 30 minutes later. In this special demo mode however (as indicated by `tissue_network="api-demo"` in the job definition), jobs are simulated to complete in about 1 minute. We can check the updated status as usual.

```
$ curl http://giant-api.princeton.edu/netwas/1.0/jobs/8fec8bb2-8f38-442b-93ca-89ca01573cfa
{
    "id": "8fec8bb2-8f38-442b-93ca-89ca01573cfa",
    "created": "2015-08-06T21:25:16Z",
    "title": "NetWAS cURL demo",
    "email": "email@example.com",
    "gwas_file": "http://giant-api.princeton.edu/media/uploads/.../aloof_vegas.txt",
    "gwas_file_format": "vegas",
    "tissue_network": "api-demo",
    "p_value": "0.0100",
    "log_file": "http://giant-api.princeton.edu/media/results/.../log.txt",
    "result_file": "http://giant-api.princeton.edu/media/results/.../result.txt",
    "status": "completed"
}
```

Note that:

* Job status has changed to **completed**.
* A result file is now available at [http://giant-api.princeton.edu/media/results/.../result.txt](http://giant-api.princeton.edu/media/results/netwas/1.0/2015/08/06/10e211af-fad3-4984-a76a-6e3d35e49e5e/result.txt). The results can be viewed using cURL (or a browser).

```
$ curl -s http://giant-api.princeton.edu/media/results/netwas/1.0/2015/08/06/10e211af-fad3-4984-a76a-6e3d35e49e5e/result.txt | head

ABL1    -1      0.822598
MAP3K3  -1      0.655722
FOXO1   -1      0.641937
ARL2BP  -1      0.560576
DHCR24  -1      0.547778
FOXI2   -1      0.518612
VAT1    -1      0.508879
NUMA1   -1      0.472038
KLK6    -1      0.468709
STARD4  -1      0.452127
```

If a valid email was provided when the job was created, a link to the results page will also be received at that address following completion of the job.