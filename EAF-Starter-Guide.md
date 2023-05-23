# Tutorial
* Navigate to the JupyterHub home page https://analytics-hub.fnal.gov/
* Login using Services account
* Start your server. Use the Astro/Cosmic Frontier group.
* Clone your desired GitHub repo using the terminal command and accessing your GitHub account.
You will need a personal access token to clone the repo. It can be obtained in your Github settings:
Settings -> Developer settings -> Personal Access tokens -> Tokens (Classic) -> Generate new Token and give access to 'repo' at least. Copy your PAT and store it safely.
* Setup your environment if needed. To use conda or mamba, you need to first initialize your shell. From a terminal launcher, run mamba init. Then, create a .profile in your home directory with the following content:<br>
`if [ -f ~/.bashrc ]; then`<br>
    `. ~/.bashrc`<br>
`fi`
* For additional concerns, refer to the documentation: https://eafjupyter.readthedocs.io/en/latest/