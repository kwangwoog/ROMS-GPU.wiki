Welcome to the ROMS-GPU wiki!


**## # MPS Setting**

Starting MPS control daemon
As root, run the commands

export CUDA_VISIBLE_DEVICES=0 # Select GPU 0.

nvidia-smi -i 0 -c EXCLUSIVE_PROCESS # Set GPU 0 to exclusive mode.

nvidia-cuda-mps-control -d # Start the daemon.

This will start the MPS control daemon that will spawn a new MPS Server instance for any $UID starting an application and associate it with the GPU visible to the control daemon. Note that CUDA_VISIBLE_DEVICES should not be set in the client process’s environment.

Shutting Down MPS control daemon
To shut down the daemon, as root, run

echo quit | nvidia-cuda-mps-control