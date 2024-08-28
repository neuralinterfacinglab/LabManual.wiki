# Servers

Currently, we have our GPU server

**FHMLFYSLNX001**

## Getting data on the server
Data for your projects should be stored in `/projects`
An administrator (i.e. Christian) will create a folder for you.
Copy data to the server with your favorite scp client (e.g. WinSCP)

## Using python on the server
You need to install your own python environments, for example with `miniconda`

## To use CUDA:
I want to use those cool GPUs, how do I do this:
```
echo "export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}" >> ~/.bashrc
echo "export LD_LIBRARY_PATH=/usr/local/cuda-12.2/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}" >> ~/.bashrc
```

# To use freesurfer
run:
```
echo "FREESURFER_HOME=/usr/local/freesurfer" >> ~/.bashrc
echo 'source $FREESURFER_HOME/SetUpFreeSurfer.sh' >> ~/.bashrc
```