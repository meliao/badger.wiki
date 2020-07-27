# Definitions

The definitions specify important metadata parts of the submission, such as logging paths, the type of HPC submission cluster, preparation commands, etc. 

## command

One fillable argument in the submission template must be named `command`, and it must be specified. This is usually used for the main command being executed by each job. 

## template

Specify the location of the submission template with respect to the location of the YAML file. 

## copy_to_item 

??? TODO

## default_arguments

If the `arguments` section doesn't specify a field which appears in the submission template, it will be filled in with a value from this list, if possible. I usually specify job resource requirements here. 

## submission

Specify (with a tag) the type of submission queue. Currently, the implemented tags are `!PBSQueue` and `!SLURMQueue`.
Keys under this tag include `jobs_folder` which specifies the path to which the jobs will be written; `job_name_key` the argument which specifies the filename of each job (usually I use `job_name` argument); `fake_submission` which when specified and marked `true` only writes the job files but doesn't submit or execute them. 

## constants

This is a good place to specify long reused filepaths with YAML's anchor functionality. 

## pre_command

Specify a bash string to run before doing anything else, such as setting up result directories. Don't worry about setting up the folders for `jobs_folder` or `logs_folder`. 
