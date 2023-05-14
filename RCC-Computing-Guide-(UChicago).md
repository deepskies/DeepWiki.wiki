# Getting a New Account

Here, we show the link needed for signing for an account, and then the appropriate answers to each question in the application.


1. Go to the [RCC Website Link](https://rcc.uchicago.edu/accounts-allocations/general-user-account-request) to get a new account.
1. Use the following responses to answer the application questions:
    1. Principal Investigator account name (probably pi-CNetID): 
`pi-nord.`
    1. software and system tools that you anticipate using for computational research at the RCC: 
`We will use scientific Python and deep learning codebases.`
    1.  A brief summary of your work that will use RCC resources: 
`We will perform research at the intersection of physics, cosmology, and artificial intelligence.`

If you want multiple accounts, apply as above and then re-apply for the second time, including the first account on that application (there's a space to list existing account affiliations).

&nbsp;
&nbsp;

# VPN

Sign up for VPN. You will need it for RCC access. Signing up for the UChicago VPN is fairly easy. You'll need to download Cisco AnyConnect Secure Mobility Client and log into the VPN [here](https://vpn.uchicago.edu)


# Logging In

## Instructions
1. Log in with SSH at the command line,
> ```bash
> ssh <cnetid>@midway2.rcc.uchicago.edu
> ```
1. Authenticate your ID with the Duo multi-fac application (multi-fac authentication).  
1. Create an alias on  your local machine to simplify your login:
    1. Open `~/.bash_profile` locally (on your home machine).
    1. add this line: `alias sshrcc='> ~/.ssh/known_hosts; ssh midway2.rcc.uchicago.edu'`
    1. save and exit the file.
    1. Test by typing `sshrcc` at the command line

## Notes
1. RCC often changes its IP address, which may cause errors on your local machine. This is why we recommend creating the alias.
1. `<cnetid>` is your UChicago username.
1. if the username on your computer is the same as your `<cnetid>`, you can use `ssh midway2.rcc.uchicago.edu` instead.

&nbsp;
&nbsp;

***

#  Nodes on RCC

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
* `ssh midway2.rcc.uchicago.edu`
* It is the most robust way, because it assigns you to the least-used node if they're both up, or it assigns you to the live one if one is down. This is our best interpretation of the situation. We haven't confirmed with RCC staff.


&nbsp;
&nbsp;

***

# Usage
functionality is described [in the user guide here](https://rcc-uchicago.github.io/user-guide/).

RCC recommends `sinteractive` for most use cases. To use a CPU, that takes the form of
`sinteractive -A kicpaa -p kicpaa`
but if `kicpaa` is your primary affiliation (rather than `pinord`) it might work without the flags.

There is a separate partition for the KICP/A&Ap GPU allotment – to access that, do `sinteractive -p kicpaa-gpu -A kicpaa` -- *different partition as above, but the same account name*


## Bash profile
1. Create a `.bash_profile` in your home directory on RCC and add any commands you want to run by default immediately upon logging in 
1. I always load tmux in case I wind up running a job for longer than I want to remain actively logged in, so I include `module load tmux`
1. I also activate a virtual environment (described more below) with `source activate <env_name>`

## Conda

### Notes
1. RCC uses `conda` for package management
1. RCC provides many [prebuilt conda modules](https://rcc-uchicago.github.io/user-guide/midway23/software/apps_and_envs/python/).  
1. For guidance on creating virtual environments, see the second warning in this [list of “mistakes to avoid”](https://rcc-uchicago.github.io/user-guide/mistakes_to_avoid/list/)
1. After creating a virtual environment named `env_name`, RCC prefers `source activate <env_name>` as described [here](https://rcc.uchicago.edu/docs/software/environments/python/index.html)

### Instructions
1. Load the latest anaconda python: 
`module load python/anaconda-2021.05` (as of March 2023)
1. Use 
    - `source activate`
1. Never use 
    - `conda init` (has been known to break things like `ThinLinc`.)
    - `conda activate`


## Notebooks 

there is a guide for running Jupyter notebooks on RCC [available here](https://rcc-uchicago.github.io/user-guide/midway23/software/apps_and_envs/python/#running-jupyter-notebooks). Note that this differs if you are on VPN or not.

## Submitting Batch jobs

### Notes:
1. For submitting batch jobs, there’s a [guide](https://rcc-uchicago.github.io/user-guide/midway23/midway_submitting_jobs/#batch-jobs)
1. lecture notes from a KICP class [here](https://drive.google.com/file/d/1JDby-JpdrI6PvmlD6ynVXHsDgcIKGVHC/view?usp=share_link). 

The basic approach is as follows
1. Write a script: `mybatchscript.sh`
2. Submit a script: `sbatch mybatchscript.sh <arguments>`


The batch file can contain use different flags. For instance, to run on the `kicpaa` partition with the `kicpaa` account and passing two arguments to a script `mypyscript.py`, the contents would look like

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

python mypyscript.py $1 $2
```
and the two arguments get passed to `mypyscript.py` via `sys.argv` (for example). With these tools, you can iterate over the two arguments from 10 to 15 and 0 to 5, respectively, with `for i in {0..5}; do for j in {10..15}; do sbatch <file name>.sh $j $i; done; done`
This might be unnecessarily slow if SLURM doesn’t want to dispatch that many independent jobs. An alternative would be to use the `array` flag of sbatch and instead `mybatchscript.sh` looks like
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

python mypyscript.py $SLURM_ARRAY_TASK_ID $1
```
The `array` flag will ensure that `mypyscript` is run with the first argument taking on values from 10-15 (inclusive) for any values of the second argument. To iterate over the second argument from 0-5 (inclusive), you would write
`for i in {0..5}; do sbatch mybatchscript.sh $i; done`
in the command line interface.

These two sets of scripts and commands will result in the same output, but they are handled by the scheduler differently.

# Using Git Repositories

## Notes
Compute nodes aren't connected to the internet, so if you want to clone a github repository hosted at `https://github.com/myrepo` do the following on the login node. 
1. Login to a login node
1. do `git clone https://github.com/myrepo.git`
1. provide your username and either your password (which you will need to reenter every time) or a token (as documented [by git here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token))
1. if you need compilers to install a development package, RCC has `gcc`, though it must be loaded with `module load gcc`
