- Use python2.7
- If you use https://github.com/nii-yamagishilab/VCC2020-database you'll get the following error when trying to train:
"RuntimeError: Error opening 'downloads/vcc2020_training/TEF1/E10051.wav': System error."

**Because it the folder TEF1 doesn't exist in this database.**
 
- If you skip to stage 5 (evaluation) using 
$ ./run.sh --n_jobs 10 --stage 5 --stop_stage 5 You will get 
"AssertionError: ERROR: Do not accept CPU training."

**This error occured because the cuda path wasn't defined for python2.7 on the machine.**