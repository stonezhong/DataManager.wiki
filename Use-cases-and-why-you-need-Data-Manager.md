* [Use case scenarios](#)
* [Typical Data Lake Problems](#)

# Use case scenarios
# Typical Data Lake Problems
<table>
    <tr>
        <th>Symptom</th>
        <th>Category</th>
        <th>Solution</th>
    </tr>
    <tr>
        <td>Our data lake has too many assets, I have a hard time to find the asset I need.</td>
        <td>Data Catalog</td>
        <td>Data Manager provides a Data Catalog, through it, you can 
            <ul>
                <li>Browse all datasets with metadata, such as aithor, team, when it is published, schema, snippet, versions</li>
                <li>Browse all assets for a given dataset</li>
            </ul>
            Please checkout an example <a href="https://prod.dmbricks.com/explorer/datasets">her</a>
        </td>
    </tr>
    <tr>
        <td>Our data team has 5 data engineers, 10 data scientists and analysts, and around 100 business users. User constantly need to build new ETL pipeline to add or enhance fact table, dimension table. However, all the request goes to those 5 data engineers since they need to write python code to build ETL pipeline and deploy the code to airflow, so data engineer becomes the bottleneck.</td>
        <td>Automation of ETL pipeline</td>
        <td>Data Manager allows user to build ETL pipeline using SQL statement, creation, deployment and schedule of the pipeline can be done via UI. <a href="https://prod.dmbricks.com/explorer/pipelines">Here</a> is an example</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>
