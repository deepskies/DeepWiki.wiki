[//]: # from the google doc link 

[//]: https://docs.google.com/document/d/1lq98Ry8SJlgZM06eC1qzAweqN11gXOeTRAya8HBD_R4/edit# 

[//]: Guide to RCC Computing

[//]: [Getting a New Account](https://docs.google.com/document/d/1lq98Ry8SJlgZM06eC1qzAweqN11gXOeTRAya8HBD_R4/edit#heading=h.tnepm4q9fyi6)

[//]: [Logging In](https://docs.google.com/document/d/1lq98Ry8SJlgZM06eC1qzAweqN11gXOeTRAya8HBD_R4/edit#heading=h.bh7lqqhlqs9s)

[//]: [Using it](https://docs.google.com/document/d/1lq98Ry8SJlgZM06eC1qzAweqN11gXOeTRAya8HBD_R4/edit#heading=h.72r5fhr0w39d)

[//]: [Git Repositories](https://docs.google.com/document/d/1lq98Ry8SJlgZM06eC1qzAweqN11gXOeTRAya8HBD_R4/edit#heading=h.isigv7jp5xrs)


# Getting a New Account

Go to the [RCC Website Link](https://rcc.uchicago.edu/accounts-allocations/general-user-account-request) for getting a new account.

Answers to their questions are here:
1. Principal Investigator account name (probably pi-CNetID): `pi-nord.` 
1. software and system tools that you anticipate using for computational research at the RCC: `scientific python and deep learning codebases`
1.  A brief summary of your work that will use RCC resources: `We will perform research at the intersection of physics, cosmology, and artificial intelligence.`

Updating (not sure what this is)

# Logging In

1. Log in with SSH at the command line propmpt,  
`ssh <cnetid>@midway2.rcc.uchicago.edu.`  
1. You will be required to authenticate with multi-fac authentication to log in. When the Duo app pings on your phone every time you want to log into any UChicago site.
1. RCC often changes its IP address, which may cause errors on your local machine. We recommend creating an alias on  your local machine to simplify your login (on a Mac, this will go into `~/.bash_profile`) :
1. `alias sshrcc='> ~/.ssh/known_hosts; ssh midway2.rcc.uchicago.edu'`
1. (this should be one line )
1. Now, to log in from your command line, type:
1. `sshrcc`

# Choosing a compute node.

## Login Nodes

These work:
1. `ssh [midway2.rcc.uchicago.edu](http://midway2.rcc.uchicago.edu/)` Use this are your default
1. `ssh [midway2-login1.rcc.uchicago.edu](http://midway2-login1.rcc.uchicago.edu/)`
1. `ssh [midway2-login2.rcc.uchicago.edu](http://midway2-login2.rcc.uchicago.edu/)`

This one failed
1. `ssh [midway2-login3.rcc.uchicago.edu](http://midway2-login3.rcc.uchicago.edu/)`

Use this as your default:
* ssh [midway2.rcc.uchicago.edu](http://midway2.rcc.uchicago.edu/)
* It is the most robust way, because it assigns you to the least-used node if they're both up, or it assigns you to the live one if one is down. This is our best interpretation of the situation. We haven't confirmed with RCC staff.
those are login nodes -- you always login to a login node. You can launch a compute node from the login node -- the most common (and easiest) way is by running sinteractive (with optional flags as described on their website)
running with a gpu would presumably require a flag along with sinteractive, but it might be possible to invoke it from the compute node -- I'll look into this now
from sinteractive --help I see that the flag you can use for a gpu is --gres=gpu:1
(the full list of flag options is given at sbatch --help, gres is "generic resources")


# Using it 
basic functionality is described [here](https://rcc.uchicago.edu/docs/using-midway/index.html).
Create a .bash_profile and add the following. This will allow modules to be automatically loaded when you login. I also always load tmux in case I wind up running a job for longer than I want to remain actively logged in.
module load tmux
Conda
RCC [provides conda modules](https://rcc-uchicago.github.io/user-guide/midway23/software/apps_and_envs/python/).  Load the latest as of March 2023 with
module load python/anaconda-2021.05
RCC provides the following exhortation [here](https://rcc.uchicago.edu/docs/software/environments/python/index.html):
Use 
source activate
Never use 
conda init
conda activate
conda init has been known to break things like ThinLinc.
Also relevant: see the second warning in this list of “mistakes to avoid” https://rcc-uchicago.github.io/user-guide/mistakes_to_avoid/list/
Notebooks (explains examples below)
in both cases, "first terminal window" means "on the cluster", and then it gives you a series of commands to run. 
You'll use the output of echo $HOSTNAME when you login in "second terminal window", you'll use and hostname -i when you're telling jupyter the ip address to put the notebook at; you're also telling it a port to make it accessible from.
Jupyter will give you some URLs that your notebook is accessible from
Then "second terminal window" means "on your laptop/home computer". 
This tells you to ssh in with some flags (followed by your username), and the flags are:
-v verbose
-N Do not execute a remote command. This is useful for just forwarding ports. Refer to the description of SessionType in ssh_config(5) for details. (copied and pasted from man ssh)
-f Requests ssh to go to background just before command execution. This is useful if ssh is going to ask for passwords or passphrases, but the user wants it in the background (copied and pasted from man ssh)
-L Specifies that connections to the given TCP port or Unix socket on the local (client) host are to be forwarded to the given host and port, or Unix socket, on the remote side (copied and pasted from man ssh)
<port from the first part>:<ip address from the first part>:<port from the first part>
Copy and paste one of the urls from the first part (presumably the one following the pattern shown is best, but I think two of the ones it showed worked for me)



## Jupyter notebook from a login node on midway2

first terminal window
$ >> after logging into a login
$ echo $HOSTNAME
midway2-login1.rcc.local
$ hostname -i
10.50.220.71
$ source activate base
$ which jupyter-notebook
/scratch/midway2/pcarbo/miniconda3/bin/jupyter-notebook
$ jupyter notebook --no-browser --ContentsManager.allow_hidden=True --ip=10.50.220.71 --port 8111

second terminal window
ssh -v -N -f -L 8111:10.50.220.71:8111 pcarbo@midway2-login1.rcc.uchicago.edu

Web browser
http://127.0.0.1:8111/?token=a862c6b01d52c87a4d99de994d63de4952f539e7cfb7a946

Jupyter notebook from a compute node on midway2

first terminal window
$ >> after logging into a login$ >> after logging into a login
$ sinteractive -p broadwl [partition name]
$ >> after logging into a compute node from a login node
$ echo $HOSTNAME
midway2-0300
$ hostname -i
10.50.222.44
$ source activate base
$ which jupyter-notebook
/scratch/midway2/pcarbo/miniconda3/bin/jupyter-notebook
$ jupyter notebook --no-browser --ContentsManager.allow_hidden=True --ip=10.50.222.44 --port 8112

second terminal window
ssh -v -N -f -L 8112:10.50.222.44:8112 pcarbo@midway2-login1.rcc.uchicago.edu

Web browser
http://127.0.0.1:8112/?token=676d55820a2db23670c0e6c286bd3eb8f5401f2fe2bbb3bb


RCC recommends using sinteractive most of the time. For me, that takes the form of
sinteractive -A kicpaa -p kicpaa
but if kicpaa is your primary affiliation (rather than pinord) it might work without the flags.
I think you have to name one account at first and then you re-apply for the second time, but you list the first account on that application (there's a space to list existing account affiliations). Note that there’s a separate partition for the KICP/A&Ap GPU allotment – to access that, do sinteractive -p kicpaa-gpu -A kicpaa (different partition as above, but the same account name)


## Submitting Batch jobs
For submitting many different (``batch'') jobs, there’s a [guide here](https://rcc-uchicago.github.io/user-guide/midway23/midway_submitting_jobs/#batch-jobs) and lecture notes from a KICP class [here](https://drive.google.com/file/d/1JDby-JpdrI6PvmlD6ynVXHsDgcIKGVHC/view?usp=share_link). The basic structure is
sbatch <file name>.sh <arguments>
The file <file name>.sh can contain many different flags, so you might have to google around for the things that allow your code to run. For instance, to run on the kicpaa partition with the kicpaa account and passing two arguments, the contents would look like
	#!/bin/bash

`#SBATCH --job-name=Hruns`
`#SBATCH --time=02:00:00`
`#SBATCH --account=kicpaa`
`#SBATCH --partition=kicpaa`
`#SBATCH --nodes=1`
`#SBATCH --ntasks-per-node=1`
`#SBATCH --cpus-per-task=1`
`#SBATCH --mem-per-cpu=12G`

python <python script>.py $1 $2
and the two arguments get passed to <python script>.py via sys.argv (for example). With these tools, you iterate over the two arguments from 10 to 15 and 0 to 5, respectively, with
	for i in {0..5}; do for j in {10..15}; do sbatch <file name>.sh $j $i; done; done
although maybe SLURM doesn’t want to dispatch that many independent jobs. An alternative would be to use the array flag of sbatch and instead <file name>.sh looks like
	#!/bin/bash

`#SBATCH --job-name=Hruns`

`#SBATCH --time=02:00:00`

`#SBATCH --array=10-15`
`#SBATCH --account=kicpaa`
`#SBATCH --partition=kicpaa`
`#SBATCH --nodes=1`
`#SBATCH --ntasks-per-node=1`
`#SBATCH --cpus-per-task=1`
`#SBATCH --mem-per-cpu=12G`

python <python script>.py $SLURM_ARRAY_TASK_ID $1
and then you would call
for i in {0..5}; do sbatch <file name>.sh $i; done
These will result in the same output, but they are handled by the scheduler differently

Git Repositories
Compute nodes aren't connected to the internet, so clone a git repo on the login node. 
git clone https://github.com/<repo>.git
This requires github credentials every time you pull or push code. Using the SSH-based method below doesn’t work yet: 
git clone git@github.com:<repo>.git