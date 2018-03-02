# Jupyter notebook

This wiki describes how to run Jupyter notebook on Sherlock 2.0. First, login to `login.sherlock.stanford.edu`.

```
ssh <user>@login.sherlock.stanford.edu
```

It will be a good idea to start a `screen` or `tmux` session so that the notebook server can run in the background. Once you've started that, get a dev node (which runs faster than a normal compute node). By default it will get you 1 CPU core on 1 node for 1 hour in the dev partition with an interactive shell. If you need different resources, you can pass options to sdev to get more cores or nodes or run in a different partition (See `sdev -h`). After login to the dev node, load the necessary modules. 

```
sdev
module load python/3.6.1
module load py-jupyter/1.0.0_py36
```

Then you can run

```
echo $SLURM_NODELIST
sh-101-58

jupyter notebook --no-browser --port=$((30000+RANDOM%29999))
```

The first command prints out which node you are on, in our example `sh-101-58`. The second command starts the notebook on a random port number, in this case `41544`. You will see output like this

```
[I 16:08:53.927 NotebookApp] Writing notebook server cookie secret to /tmp/jupyter/notebook_cookie_secret
[I 16:09:02.353 NotebookApp] Serving notebooks from local directory: /home/users/szmamie
[I 16:09:02.353 NotebookApp] 0 active kernels
[I 16:09:02.353 NotebookApp] The Jupyter Notebook is running at: http://localhost:41544/
```

Copy the port number after `localhost` (`41544` in this case). After that, run the following on your local machine

```
PORT=$((30000+RANDOM%29999))
ssh -t -L 8888:localhost:$PORT <user>@login.sherlock.stanford.edu ssh -L $PORT:localhost:<port on Sherlock> <slurm_nodelist>
```

In the above example, `<port on Sherlock>` is `41544` and `<slurm_nodelist>` will be `sh-101-58`. To access the notebook server, open a web browser on your local machine and go to `http://localhost:8888`. You may need to enter the [authentication token](http://jupyter-notebook.readthedocs.io/en/stable/security.html) that is displayed in the notebook log, if you haven't set a [jupyter notebook password](http://jupyter-notebook.readthedocs.io/en/stable/public_server.html).

