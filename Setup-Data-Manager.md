# Indexes
* [Step 1: checkout source code]
* [Step 2: config mordor]
* [Step 3: Setup target]

# Step 1: checkout source code
# Step 2: config mordor
# Step 3: Setup target
Target is the machine you want to deploy data manager to. First, you need to install some OS packages.

<details>
<summary>Install OS packages</summary>

```bash
# run this on target machine
yum install tmux mysql-devel graphviz
```
</details>


<details>
<summary>Initialize mordor</summary>

```bash
mordor -a init-host -o mordortest
```
</details>

# Step 4: Build Data Manager and deploy
<details>
<summary>Build Data Manager and deploy</summary>

```bash
pysassc explorer/templates/css/main.scss                explorer/static/css/main.css
npm run build-prod

mordor -a stage -p dm --stage test --update-venv T
mordor -a stage -p dmapps --stage test --update-venv T
```
</details>


