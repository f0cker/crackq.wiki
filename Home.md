
![CrackQ](https://github.com/f0cker/crackq/blob/master/docs/crackq_medium.png)
***

A Python 3 REST API & JS GUI for managing Hashcat crack jobs in a queuing system.

## CrackQ Demo Video
<video src="https://f0cker.github.io/crackq/CrackQDemo.mp4" poster="https://f0cker.github.io/crackq/crackq_dash1.png" controls="true" allowfullscreen="true" preload></video>

[![CrackQ Demo](https://f0cker.github.io/crackq/crackq_dash1.png)](https://f0cker.github.io/crackq/CrackQDemo.mp4)

## CrackQ Dashboard
![CrackQ Dashboard](https://github.com/f0cker/crackq/blob/master/docs/crackq_dash.jpg)

## Sample Report Images 

![AD Password analysis stacked donut chart](https://github.com/f0cker/pypal/blob/master/tests/test_donut.png)

![Password analysis report Geo-location chart](https://github.com/f0cker/crackq/blob/master/docs/password_analysis.png)

![Password analysis report Top 10 passwords based on City names](https://github.com/f0cker/crackq/blob/master/docs/password_chart.png)

## Feature List

* REST API
* Remote Python client or JS GUI
* Cracked passwords analysis and reporting, including AD dump analysis
* Uses Hashcat API directly via libhashcat, no shell commands
* Easy installation using docker containers
* SQL, LDAP or SAML2 Authentication
* Multi-user support with privilege separation for jobs
* Job queues with pause/restore/move
* Always supports the latest Hashcat version and algorithms
* Email notifications when a hash cracks or job finishes
* Intelligent queuing, new jobs added to the queue undergo a speed/show check immediately and will instantly show previously cracked hashes from the pot file without waiting
* Automated Brain integration, Brain activates when it becomes efficient (uses above speed check)
* Detailed job stats/charts for active jobs
* Preconfigured rate-limiting
* Markov stats pre-configured
* Sample mask files included
* Hashcat benchmark visualisations
* Templates & Tasks allow you to save preset cracking techniques to create grouped jobs
* Potfile++ - a wordlist automatically updated from the potfile daily can be optionally used with each job


### Roadmap

See [Projects](https://github.com/f0cker/crackq/projects/1) section.

