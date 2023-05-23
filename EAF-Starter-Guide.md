# Tutorial
1. Navigate to the EAF  [Jupyter Hub Home Page](https://analytics-hub.fnal.gov/)
1. Login using `Services account`
1. Start your server: Use the `Astro/Cosmic Frontier` group.
1. Clone your GitHub repo using the terminal command and accessing your GitHub account.
    - You will need a personal access token to clone the repo. It can be obtained in your Github settings:
        1. `Settings` -> `Developer settings` -> `Personal Access tokens` -> `Tokens (Classic)` -> `Generate new Token`
        1. Give access to the `repository.` 
        1. Copy your personal access token, and store it safely.
1. Setup your environment if needed. 
    1. To use conda or mamba, you need to first initialize your shell. 
    1. From a terminal launcher, run mamba init.
    1. Create a `.profile` in your home directory with the following content:
<br>
`if [ -f ~/.bashrc ]; then`<br>
    `. ~/.bashrc`<br>
`fi`
* For additional concerns, refer to the documentation: https://eafjupyter.readthedocs.io/en/latest/