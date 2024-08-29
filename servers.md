# Servers

Currently, we have one GPU server

**FHMLFYSLNX001**

## Connecting
* Simply connect via `ssh` using your normal UM credentials.
* Using Windows `Remote Desktop Connection`, which requires a separate User and Password.

## Getting data on the server
Data for your projects should be stored in `/projects`.
An administrator (i.e. Christian) will create a folder for you.
Copy data to the server with your favorite scp client (e.g. WinSCP)

## Using python on the server
You need to install your own python environments, for example with `miniconda`

## VS Code remote
[Install the Remote - SSH extension](vscode:extension/ms-vscode-remote.remote-ssh)

Connect via SSH (bottom left corner) - Work on VSCode as normal

## To use CUDA:
I want to use those cool GPUs, how do I do this?
Run the following commands once:
```
echo "export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}" >> ~/.bashrc
echo "export LD_LIBRARY_PATH=/usr/local/cuda-12.2/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}" >> ~/.bashrc
```

# To use freesurfer
Run the following commands once:
```
echo "FREESURFER_HOME=/usr/local/freesurfer" >> ~/.bashrc
echo 'source $FREESURFER_HOME/SetUpFreeSurfer.sh' >> ~/.bashrc
```

The patient folder is set to `/project/imaging/subjects`
