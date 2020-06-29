**Benchmark**

Finally, you will need to run a system benchmark, which unfortunately takes up to an hour. The good news is you only need to do this once per system. CrackQ uses this information when chosing to enable the brain. In a separate window execute the benchmark script from within the crackq container:

```
sudo docker exec -it crackq /opt/crackq/build/benchmark.sh
```

Also update the supported hash modes list:

```
sudo docker exec -it crackq python3 crackq/update_hashtypes.py
```


The above scripts will create 2 files used by hashcat (/var/crackq/files/sys\_benchmark.txt & /var/crackq/files/hashm\_dict.json ). The benchmarking requirement will likely be removed in later versions.

You can now stop the containers using CTRL-C and you are ready to setup [authentication](https://github.com/f0cker/crackq/wiki/Authentication-Setup).
