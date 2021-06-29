# Templates
Templates allows you to save a job as a template, so you can quickly create a new job without having to set up all the parameters. The template saves the attack mode, wordlist, rules, or mask settings to use launching future jobs using the Tasks functionality.

# Tasks
Tasks are groups of jobs, created using the add Task function. This lets you use pre-set Templates to create hashcat jobs faster and more efficiently, entering the hash list, hash mode and name only once to spawn multiple jobs.

# Usage
To create a new Template simply add a job using your desired hashcat parameters, then from the Job Details window hit Save Template and give it a name. Then when you want to run a new Task open the 'Q Task' window from the Home dashboard, give the Task a name and select the Templates you want to use. CrackQ will then create multiple Jobs with the Task name prefix and create an entry in the SQLite database user store to track the Jobs belonging to each Task. These can be viewed from the Tasks page or individually in the usual locations (Queue, Complete etc.).