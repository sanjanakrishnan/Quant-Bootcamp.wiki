1.13 lakh rows for 5 months

* GSTIN_NO
* CONSIGNEE_NAME
* CONSIGNEE_ADRS1
* CONSIGNEE_ADRS2
* CONSIGNEE_CITY
* CONSIGNOR_NAME
* CONSIGNOR_COUNTRY
* CBE_DESCRIPTION
* COUNTRY_OF_ORIGIN
* CTSH_DECLARED (Custom Tariff Sub Heading)
* ASSESSED_VALUE

Questions:
Analyse sample and gift couriers. 
1. Consignee and consigner address- check parcels by address instead of name
1. Is there a prescribed limit on samples that can be sent? Has a consignee received more than the prescribed limit of a samples within a particular time period? 
2. Listing based on Consignor Name wise could provide information as to how many samples have been sent by that consignor during a particular period and if same consignor is sending samples to many parties, it may require investigation

Clean data
1. Standardise the region, district and state name using the PIN codes- all_india_PO_list.csv
2. Standardise flight names and country column
3. Separate Column CBE_NO using Text to column to get Port Name, 
4. Export country- some in code, some in text
