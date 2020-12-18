* [Step 1: config ssh on devbox](#Step-1-config-ssh-on-devbox)
* [Step 2: checkout DataManager from github](#Step-2-checkout-DataManager-from-github)

# Step 1: config ssh on devbox
Apache Spark setup is normal. You need to pick one spark node to act as "bridge", you need to config your `~/.ssh/config` to make sure you can ssh to the `bridge` without password from your devbox.

# Step 2: checkout DataManager from github

```
git clone https://github.com/stonezhong/DataManager.git
```

