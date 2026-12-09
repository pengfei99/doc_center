# SNDS tables metadata


## HDH datacatalog tool

HDH has built a tool https://health-data-hub.shinyapps.io/dico-snds/.

You can find the repo here https://gitlab.com/healthdatahub/applications-du-hdh/dico-snds/-/tree/master/app?ref_type=heads

The source is from `DRESS(Direction de la Recherche, des Etudes de l'Evaluation et des Statistiques)`, 
`CNAM(Caisse Nationale d'Assurance Maladie)` and `Constances`. 

There are five csv files in `app_data`:
- `snds_nodes.csv`: a list of 220 tables summery of snds data (less information, so we don't use it in our etl workflow)
- `snds_tables.csv`: a list of 220 tables of snds data with (with more details)
- `snds_vars.csv`: a list ~5500 columns summery of the snds data
- `snds_nomenclatures.csv`: A list of all value tables(which explains the code in categorical columns)
- `snds_links.csv`: describe the join variables between tables. 

It also contains a folder `nomenclatures` which contains a `csv file`(e.g. AT_AAT_V.csv) for each categorical columns.
It describes all possible value and description of the column

## SNDS db schema 

The source of the SNDS db schema can be found here https://gitlab.com/healthdatahub/applications-du-hdh/schema-snds


