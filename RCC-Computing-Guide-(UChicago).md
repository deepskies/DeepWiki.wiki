

# Getting a New Account

Go to the [RCC Website Link](https://rcc.uchicago.edu/accounts-allocations/general-user-account-request) to get a new account.

Answers to their questions are here:
1. Principal Investigator account name (probably pi-CNetID): 
`pi-nord.`
1. software and system tools that you anticipate using for computational research at the RCC: 
`We will use scientific python and deep learning codebases.`
1.  A brief summary of your work that will use RCC resources: 
`We will perform research at the intersection of physics, cosmology, and artificial intelligence.`

&nbsp;
&nbsp;

***


# Logging In

1. Log in with SSH at the command line propmpt,  
`ssh <cnetid>@midway2.rcc.uchicago.edu.`  
1. You will be required to authenticate with multi-fac authentication to log in. When the Duo app pings on your phone every time you want to log into any UChicago site.
1. RCC often changes its IP address, which may cause errors on your local machine. We recommend creating an alias on  your local machine to simplify your login:
1. locally open your `~/.bash_profile`
1. add this line: `alias sshrcc='> ~/.ssh/known_hosts; ssh midway2.rcc.uchicago.edu'`
1. save and exit the file.
1. To test, type `sshrcc` at the command line

&nbsp;
&nbsp;

***

#  Nodes

1. `Login` nodes are your landing spot -- you always login to a login node. 
1. `Compute` node can be accessed from the login nodes -- the most common (and easiest) way is by running `sinteractive` (with optional flags as described on the RCC website)

## Login Nodes

1. Functioning:
    1. `ssh midway2.rcc.uchicago.edu` Use this as your default
    1. `ssh midway2-login1.rcc.uchicago.edu` if you know you want to be on this particular node
    1. `ssh midway2-login2.rcc.uchicago.edu` if you know you want to be on this particular node
1. Non-Functioning
    1. `midway2-login3.rcc.uchicago.edu` is not typically available
    1. `midway.rcc.uchicago.edu` is decommissioned

### Use this as your default:
* `ssh midway2.rcc.uchicago.edu` [midway2.rcc.uchicago.edu](http://midway2.rcc.uchicago.edu/)
* It is the most robust way, because it assigns you to the least-used node if they're both up, or it assigns you to the live one if one is down. This is our best interpretation of the situation. We haven't confirmed with RCC staff.


&nbsp;
&nbsp;

***

# Usage

1. basic functionality is described [here](https://rcc.uchicago.edu/docs/using-midway/index.html).

## Bash profile
1. Create a .bash_profile in your home directory on RCC and add any commands you want to run by default immediately upon logging in 
1. I always load tmux in case I wind up running a job for longer than I want to remain actively logged in, so I include `module load tmux`
1. I also activate a virtual environment (described more below) with `source activate <env_name>`

## Conda

### Notes
1. RCC uses `conda` for package management
1. RCC [provides many prebuilt conda modules](https://rcc-uchicago.github.io/user-guide/midway23/software/apps_and_envs/python/).  
1. For guidance on creating virtual environments, see the second warning in this [list of “mistakes to avoid”](https://rcc-uchicago.github.io/user-guide/mistakes_to_avoid/list/)
1. After creating a virtual environment named `env_name`, RCC prefers `source activate <env_name>` as described [here](https://rcc.uchicago.edu/docs/software/environments/python/index.html)

### Instructions
1. Load the latest anaconda python: 
`module load python/anaconda-2021.05` (as of March 2023)
1. Use 
    - `source activate`
1. Never use 
    - conda init (has been known to break things like ThinLinc.)
    - conda activate


## Notebooks 

### Notes

there is a guide for running Jupyter notebooks on RCC now [available here](https://rcc-uchicago.github.io/user-guide/midway23/software/apps_and_envs/python/#running-jupyter-notebooks)
1. in both cases, "first terminal window" means "on the cluster", and then it gives you a series of commands to run. 
1. You'll use the output of echo $HOSTNAME when you login in "second terminal window", you'll use and hostname -i when you're telling jupyter the ip address to put the notebook at; you're also telling it a port to make it accessible from.
1. Jupyter will give you some URLs that your notebook is accessible from
1. Then "second terminal window" means "on your laptop/home computer". 
1. This tells you to ssh in with some flags (followed by your username), and the flags are:
    - -v verbose
    - -N Do not execute a remote command. This is useful for just forwarding ports. Refer to the description of SessionType in ssh_config(5) for details. (copied and pasted from man ssh)
    - -f Requests ssh to go to background just before command execution. This is useful if ssh is going to ask for passwords or passphrases, but the user wants it in the background (copied and pasted from man ssh)
    - -L Specifies that connections to the given TCP port or Unix socket on the local (client) host are to be forwarded to the given host and port, or Unix socket, on the remote side (copied and pasted from man ssh)
<port from the first part>:<ip address from the first part>:<port from the first part>
Copy and paste one of the urls from the first part (presumably the one following the pattern shown is best, but I think two of the ones it showed worked for me)



### Jupyter notebook on a `login` node

These are examples with expected results. It assumes login node is `midway2`.

1. Open first terminal window 
1. log into login node and do the following (`$` means new line):
```
$ echo $HOSTNAME
$ hostname -i
$ source activate base
$ which jupyter-notebook
$ jupyter notebook --no-browser --ContentsManager.allow_hidden=True --ip={output of hostname -i} --port 8111
```
1. where the final numerals after `--port` are specified by you (by convention, this is 4 numerals starting with 8)

1. Open second terminal window and do `ssh -v -N -f -L 8111:{output of hostname -i}:8111 {your username}@{output of echo $HOSTNAME}`
1. Open Web browser
1. Go to `http://127.0.0.1:8111/?token=a862c6b01d52c87a4d99de994d63de4952f539e7cfb7a946` where the part after `?token=` will be generated in the first terminal window after you have run the `jupyter notebook --no-browser` command

### Jupyter notebook on a compute node on midway2

1. Open the first terminal on your local machine
1. `ssh` in
1. run `sinteractive -p {partition name} -a {account name}`
1. after your run starts, do
```
$ echo $HOSTNAME
$ hostname -i
$ source activate base
$ which jupyter-notebook
$ jupyter notebook --no-browser --ContentsManager.allow_hidden=True --ip={output of hostname -i} --port 8112

1. Open second terminal window
1. do `ssh -v -N -f -L 8112:{output of hostname -i}:8112 {username}@{output of echo $HOSTNAME}`

1. Open web browser
1. Open this URL: `http://127.0.0.1:8112/?token=676d55820a2db23670c0e6c286bd3eb8f5401f2fe2bbb3bb` where the part after `?token=` will be generated in the first terminal window after you have run the `jupyter notebook --no-browser` command


RCC recommends using `sinteractive` most of the time. To use a CPU, that takes the form of
`sinteractive -A kicpaa -p kicpaa`
but if `kicpaa` is your primary affiliation (rather than `pinord`) it might work without the flags.

You have to name one account at first and then you re-apply for the second time, but you list the first account on that application (there's a space to list existing account affiliations).

There is a separate partition for the KICP/A&Ap GPU allotment – to access that, do `sinteractive -p kicpaa-gpu -A kicpaa` -- *different partition as above, but the same account name*


## Submitting Batch jobs
For submitting many different ("batch") jobs, there’s a [guide here](https://rcc-uchicago.github.io/user-guide/midway23/midway_submitting_jobs/#batch-jobs) and lecture notes from a KICP class [here](https://drive.google.com/file/d/1JDby-JpdrI6PvmlD6ynVXHsDgcIKGVHC/view?usp=share_link). The basic structure is
`sbatch <file name>.sh <arguments>`
The file `<file name>.sh` can contain many different flags, so you might have to google around for the things that allow your code to run. For instance, to run on the `kicpaa` partition with the `kicpaa` account and passing two arguments, the contents would look like
```
#!/bin/bash

#SBATCH --job-name=Hruns
#SBATCH --time=02:00:00
#SBATCH --account=kicpaa
#SBATCH --partition=kicpaa
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=1
#SBATCH --mem-per-cpu=12G

python <python script>.py $1 $2
```
and the two arguments get passed to `<python script>.py` via `sys.argv` (for example). With these tools, you can iterate over the two arguments from 10 to 15 and 0 to 5, respectively, with
	`for i in {0..5}; do for j in {10..15}; do sbatch <file name>.sh $j $i; done; done`
This might be unnecessarily slow if SLURM doesn’t want to dispatch that many independent jobs. An alternative would be to use the `array` flag of sbatch and instead `<file name>.sh` looks like
```
#!/bin/bash

#SBATCH --job-name=Hruns
#SBATCH --time=02:00:00
#SBATCH --array=10-15
#SBATCH --account=kicpaa
#SBATCH --partition=kicpaa
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=1
#SBATCH --mem-per-cpu=12G

python <python script>.py $SLURM_ARRAY_TASK_ID $1
```
and then you would call
`for i in {0..5}; do sbatch <file name>.sh $i; done`
These will result in the same output, but they are handled by the scheduler differently

# Using Git Repositories

## Notes
Compute nodes aren't connected to the internet, so if you want to clone a github repository do so on the login node. 
1. Login to a login node
1. do `git clone https://github.com/<repo>.git`
1. provide your username and either your password (which you will need to reenter every time) or a token (as documented [by git here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token))
