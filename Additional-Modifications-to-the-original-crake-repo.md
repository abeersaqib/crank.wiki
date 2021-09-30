1. Go into the Makefile and Change all commands that start with . With “source”

2. sudo apt install ffmpeg

3. there will be an error message saying: “Output of qsub was: sh: 1: qsub: not found”
	-  the solution: install the gridengine and connect it to the cluster on Amazon AWS
	
4. The slurm configuration file is going to be missing. Set the location to the slurm configuration file (slurm.conf) using:
	- $ export SLURM_CONF=/path/to/your/copy
	
5. $ make crake
6. ...