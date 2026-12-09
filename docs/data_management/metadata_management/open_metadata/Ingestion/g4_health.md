# Graph4Health

In this repo, we will show how to build a data catalog for SNDS (Système National des Données de Santé.) 
data by using an Open Metadata server.

## 1. Gathering metadata

The source metadata is from  https://gitlab.com/healthdatahub/applications-du-hdh/dico-snds/-/tree/master/app?ref_type=heads

We use three csv files `snds_tables.csv`, `snds_vars.csv`, `snds_nomenclatures.csv`
We clean them and produces three new csv files
- constance_tables.csv: A list of simple table which produced by Constance by using SNDS table
- constance_vars.csv: A list of columns of the simple table
- snds-constance-lineage.csv: A list of column/table lineage between snds and constance

## 2. Cleaning metadata

The snds_tables and snds_vars need some cleanning before the ingestion. For example:
- remove duplicate rows
- clean wrong value format
- rename column names

You can find more details in this script [clean_hdh_snds.py](data_catalog/src/clean_hdh_snds.py)

The output of this script is two parquet file: `snds_tables.parquet` and `snds_vars.parquet`

## 3. Ingest snds raw table metadata

Before you start your ingestion, make sure you have installed an OpenMetadata server correctly. You can follow
this [tutorial](https://github.com/pengfei99/DataCatalogPlayGround/tree/master/OpenMetadata) if you don't have one.

You can find more details in this script [ingest_snds_table.py](data_catalog/src/ingest_snds_table.py)
It requires `snds_tables.parquet` and `snds_vars.parquet` as input.

## 4. Ingest constance simple table metadata

The script is the same as above, you only need to change the config of the script to use `constance_tables.csv` 
and `constance_vars.csv` as input.

## 5. Ingest value table as terms and associate them with related column/table

I have tried to load the value tables as classification/tag, the pros is there is a python api which allow us to
the ingestion easily. The cons are the tag has no individual page, so when clicking on a dag linked to a column or
table, it does not show the dag which you clicked, but the general page of the classification. If you only has few tag, 
it is not a problem, if you have many tag inside the classification, it's hard to find out the right tag.

Each term has an individual page, so when clicking on a term, a redirect to the dedicated page is done.
But we did not find a python api to do the ingestion. As a result, we use the Web UI to load a csv file which
contains the glossary term definition

### 5.1 Generate the glossary term csv file

The csv file contains the below column

- **parent** : The parent column helps to define the hierarchy of the glossary terms. If you leave this field blank, the Term will be created at the root level. If you want to create a hierarchy of Glossary Terms, the parent details must be entered as per the hierarchy. For example, `Banking.Account.Savings_Account`, `Banking` is a glossary. `Account` is a term. `Savings_Account` is a sub term of `Account`.
- **name** : This contains the name of the glossary term, and is a required field.
- **displayName** : This contains the Display name of the glossary term.
- **description** : This contains the description or details of the glossary term and is a required field.
- **synonyms** : Include words that have the same meaning as the glossary term. For e.g., for a term ‘Customer’, the synonyms can be ‘Client’, ‘Shopper’, ‘Purchaser’. In the CSV file, the synonyms must be separated by a semicolon (;) as in Client;Shopper;Purchaser
- **relatedTerms** : A term which has a related concept as the glossary term. This term must be available in OpenMetadata. For e.g., for a term ‘Customer’, the related terms can be ‘Customer LTV (LifeTime Value)’, ‘Customer Acquisition Cost (CAC)’. In the CSV file, the relatedTerms must contain the hierarchy, which is separated by a full stop (.). Multiple terms must be separated by a semicolon (;) as in Banking.Account.Savings account;Banking.Debit card
- **references**: Add links from the internet from where you inherited the term. In the CSV file, the references must be in the format (name;url;name;url) IBM;https://www.ibm.com/;World Bank;https://www.worldbank.org/
- **tags** : Add the tags which are already existing in OpenMetadata. In the CSV file, the tags must be in the format PII.Sensitive;PersonalData.Personal
parent,
- **reviewers**: The person who review and validate the term
- **owner**: The owner of  the term
- **status**: The status of the term, only `Approved` terms can be assigned to a table or a column.

For more details on how the csv file is generated, check this script [generate_snds_nomenclature_as_term.py](data_catalog/src/generate_snds_nomenclature_as_term.py)

To ingest the csv file into an OM server, you can follow this [tutorial](https://docs.open-metadata.org/v1.4.x/how-to-guides/data-governance/glossary).

### 5.2 Add terms to linked table and/or columns

Once the glossary terms are loaded into the OM server, we can add the term to a table, or a column. 
We can do this manually or by using a script.

To get more detail on how to add terms to a table or a column. check this script [ingest_column_term_association.py](data_catalog/src/ingest_column_term_association.py)

### 5.3 Trouble shooting

Term not valid after ingest the csv file. There is a bug when loading the csv file. The `synonyms` colu

## 6. Ingest lineage between SNDS raw and constance simple table

The file **snds-constance-lineage.csv** stores all lineage information about the tables. It has the below column
- origin_tab_name: source table name
- origin_col_name: target table name
- destinataire_tab_name: source column name (optional)
- destinataire_col_name: target column name (optional)
- ref_code : the code which does the data transformation (optional)

As some column is optional, we have three possibilities:

1. a lineage does not have column lineage and ref_code. We call it a table level lineage. We only know
B is generated by A. 
2. a lineage has column lineage but no ref_code, We call it column level lineage without pipeline information.
3. a lineage has column lineage and ref_code, We call it column level lineage with pipeline information.

We recommend you to use the 3rd option which makes your data catalog richer.


For the column level lineage with pipeline ingestion, it has two major steps:
1. Create pipeline entity(DAG) in airflow by reading the code_ref column. Run the DAG at least one time, the OM backend 
in airflow should generate the pipeline entity in OM server. Try to get the pipeline entity via OM api, if success, 
it means the pipeline is created successfully. Then create 
a new column called pipeline_fqn which stores the pipeline_fqn of the lineage. If failed, stop all, ask
user to put the dag file in the airflow or debug the OM backend until the pipeline entity is created correctly
2. If a new dataframe with the pipeline entity is created, then call the ingest_ineage.py to ingest the lineage



### 6.1 Create airflow dag

You can use the below dag template to create your own dag. You need to replace the below parts:

- dag_id: the id of your dag(pipeline in OM server)
- description: the description of your workflow
- tasks: You can have as many tasks as you want in your workflow. For each task, you need to give a **task id** and a
`task query content`. For example the task `t1` has task_id `task_1` and query content 
`select ASS_NIR_ANO,BEN_CDI_NIR, BEN_DCD_AME from IR_BEN_R order by id`
- task dependencies: We need to link the tasks togethor with keyword `>>` and `[]`. 
For example, t1>>t2 means after success execution of task t1, the task `t2` will be executed. `[t1,t2]>>t3` means the task
`t1 and t2` can be run in parallel, after the two tasks finish, the task `t3` will be executed.

```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow_provider_openmetadata.lineage.callback import success_callback, failure_callback

default_args = {
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
    'on_failure_callback': failure_callback,
    'on_success_callback': success_callback,
}

query1 = 'select ASS_NIR_ANO,BEN_CDI_NIR, BEN_DCD_AME from IR_BEN_R order by id'
query2 = 'select AGE_BEN_SNDS,ASU_NAT,ATT_NAT,ETE_CAT_SNDS from OPEN_DAMIR'

with DAG(
        dag_id='build_Pengfei_SIMPLY_tab',
        default_args=default_args,
        description='This pipeline merge the IR_BEN_R table and OPEN_DAMIR table to produce a new simply tale',
        schedule_interval=timedelta(days=1),
        start_date=datetime(2021, 1, 1),
        catchup=False,
        tags=[],
) as dag:
    def show_sql(query: str) -> None:
        print(query)


    # t1, t2 and t3 are examples of tasks created by instantiating operators
    t1 = PythonOperator(
        task_id='task_1',
        python_callable=show_sql,
        op_kwargs={'query': query1},
    )

    t2 = PythonOperator(
        task_id='task_2',
        depends_on_past=False,
        python_callable=show_sql,
        op_kwargs={'query': query2},
    )

    t1 >> t2


```

When you finished the editing of your dag file, you need to load the dag file into your airflow server. Run the dag
at least once, if your airflow is correctly configured with the OM backend, an airflow pipeline should be generated 
inside OM server. If not generated, you need to debug the OM backend. Please check this 
[tutorial](https://github.com/pengfei99/OpenMetaIngestion/blob/main/docs/02.Airflow_lineage_backend.md) for more details. 

### 6.2 Generate OM lineage with the lineage spec csv file.

To facilitate the lineage generation, we developed a script which can read a csv file and generate the lineage entity
automatically. The csv file should contain the below columns:

- **origin_tab_name**: The source table of the lineage (mandatory)
- **origin_col_name**: The source column of the lineage (optional, if empty the lineage is at table level)
- **destinataire_tab_name**: The destination table of the lineage (mandatory)
- **destinataire_col_name**: The destination column of the lineage (optional, if empty the lineage is at table level)
- **ref_code**: The path of the airflow dag file which describe the pipeline of the lineage. (optional, if empty the lineage summery and pipeline entity will be null)

Once you have the lineage spec csv file, you can run this script to do the ingestion [ingest_lineage.py](data_catalog/src/ingest_lineage.py)

> Before running the script, make sure the source and dest table/column are created in the OM server, and the airflow
> pipeline entity are created too. 

## Useful links

OM api swagger: https://docs.open-metadata.org/swagger.html#operation/createOrUpdateGlossaryTerm
