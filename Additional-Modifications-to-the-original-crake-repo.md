- Use python2.7
- If you use https://github.com/nii-yamagishilab/VCC2020-database you'll get the following error when trying to train: AssertionError: ERROR: Do not accept CPU training.
- If you skip to stage 5 (evaluation) using 
$ ./run.sh --n_jobs 10 --stage 5 --stop_stage 5 You will get ""
