# Accessing the SCC

We run the vast majority of our experiments on the Boston University Shared Compute Cluster (SCC). The SCC uses Open Grid Scheduler; if you're used to using `qsub` and related commands, you will likely not find it too difficult to get used to the cluster.

If you're new to BU, please ask Aaron (or your main advisor) to add you to an SCC project.

# Directory Structure

Regardless of which project you join, you will have a home folder. You will only get 10GB here, so _do not_ save any experiment outputs or large python packages here.

You will also have access to a backed-up and non-backed-up workspace for each SCC project you're a member of:
1. `/project/<project_name>/`
2. `/projectnb/<project_name>/`

Folders under `/project/` are backed up. Typically, this will contain about 100GB of space per project, which still isn't much. Thus, most people do most of their work from non-backed-up `/projectnb/` folders, which are much larger.

## SCC Projects

The SCC consists of many **projects**, each of which comes with its own hard disk storage. Some projects come with priority access to certain GPUs. In BAAIGL, the two most common projects you will typically be added to two projects:
* `ivc-ml`: the shared project for all of the CS machine learning researchers at BU. This project has a lot of disk space and high limit on the number of files. It also has priority access to fancier GPUs that many other projects do not.
* `buinlp`: a project solely for BAAIGL members and visitors. This project has a bit over 5TB of disk space, but it does not have priority access to any fancy GPUs. That said, most students never wait more than a few minutes to get something like an L40S; for A100s or H100s, you may need to wait a few hours.

Most students tend to work from `ivc-ml`. Sometimes, this project runs out of disk space (this is especially common close to ML conference deadlines). When this happens, many students will instead start saving experiment outputs to `buinlp`.

# Submitting Jobs

The SCC uses Open Grid Engine with the `qsub` family of commands. The most important commands you'll use regularly include:
* `qsub`: submits a shell script job
* `qlogin`: submits a request for an interactive job. Good for debugging, but low time limit, so not good for long experiments
* `qstat`: lists all queued and active jobs. You will typically use the `-u <user_name>` argument to restrict the view to only your jobs.

## Configuring Job Scripts

Please see this page for more detailed documentation: https://www.bu.edu/tech/support/research/system-usage/running-jobs/submitting-jobs/

And see this page for detail specifically about using GPUs: https://www.bu.edu/tech/support/research/software-and-programming/gpu-computing/


## Example VS Code setup

It is possible to use the [vs-code remote ssh](https://code.visualstudio.com/docs/remote/ssh) package to directly work on the clusters.

Some tips and tricks:
- If you want to avoid logging in repeatedly with your password, add you ssh key (`ssh-copy-id -i ~/.ssh/id_rsa.pub remote-user@remote-host`)
- If you want to run repeated small interactive test scripts on the cluster, an agent, or a Jupyter notebook, the usage limits on the login node prevent you from doing that. Processes longer than 15min with significant CPU usage will be killed. Instead, start an interactive session e.g. via `qrsh -P ivc-ml -now n -l h_rt=8:00:00 -pe omp 8 -l mem_per_core=8G -verbose`. 
- To connect vs code to your interactive node, you can specify the correct node by finding it in `stat -u $USER`. For convenience, you can configure your `~/.ssh/config` by adding the following host setup: 

```
Host buc
    HostName scc2.bu.edu
    User <BU-username>

# Automated Target that always finds your active qrlogin node. Leave the name dummy, it doesn't matter.
Host buc-compute
    HostName dummy
    User <BU-username>
    ProxyCommand ssh buc "nc \$(qstat -u \$USER | grep QRLOGIN | awk '{print \$8}' | awk -F'[@.]' '{print \$2}') 22"
    ForwardX11 yes
    ForwardX11Trusted yes
```

# Further Documentation

The SCC has pretty great documentation. Please see the SCC Support Page for more detailed info: https://www.bu.edu/tech/support/research/