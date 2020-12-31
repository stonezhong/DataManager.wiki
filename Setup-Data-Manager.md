# Step 1: checkout source code
# Step 2: config mordor
# Step 3: Initialize target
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

mordor -a stage -p dm --stage test --update-venv F
```
</details>


