1. Go into the Makefile and Change all commands that start with . With “source”

2. sudo apt install ffmpeg

3. If you are using the "python3" command instead of "python", make the same changes in the /tools/Makefile and in /egs/vaevc/vcc2020v1/run.sh. 

Otherwise, use "python" for your version of python3.

4. set the variable train_cmd using the command line.
        - Example: export train_cmd="/home/ubuntu/crank/utils/queue.pl"

5. there will be an error message saying: “Output of qsub was: sh: 1: qsub: not found”
	-  the solution: install the gridengine and connect it to the cluster on Amazon AWS
	
6. The slurm configuration file is going to be missing. Set the location to the slurm configuration file (slurm.conf) using:
	- $ export SLURM_CONF=/path/to/your/copy
	
7. $ make crake
9. ...