|#|column name|variable|
|-|-|-----|
|1|F|NAMEOFTHEIMPORTER|
|2|M|PAN|
|3|P|COUNTRYOFORIGIN|
|4|Q|CCON- country of consignment|
|5|AS|SUPPLIERNAME|
|6|AW|SUPPLIERCOUNTRY|
|7|BF|INVOICEVALUE|
|8|BH|INVOICECUR|
|9|BA|PAYMENTTERMS- large invoice value without LC (Letter of credit), if the company is not a subsidiary, it is suspicious)|
|10|BU|ITEMDESCRIPTION|
|11|BV|ITEMDESCRIPTION|
|12|BX|MANUFACTURERNAME|
|13|BZ|RITCCODE (Import tarif code)|
|14|CF|UQC|
|15|CG|UNITPRICE|
|16|CJ|CRG|
|17|CL|END_USE|

For the same ITC and description
unit price converted to base currency in the same unit
In the same time period


Notes:
Shipment from one place, invoice from another place- those entries where country of consignment is diffrent from country/port of shipment (another company involved)

Same company has sold to which all companies it has sold? Is the duty same?

Over invoicing
1. List of imports having different Country of Origin, Country of Consignment, Supplier Name and Supplier Country can be taken out as if supplier country is different from country of origin/country of consignment, goods being sold by an intermediate company is there which can be investigated to see when invoice value is large to investigate whether it is used for over invoicing to siphon out money out of India
2. Payment terms without L/C may also be listed if invoice value is large since such payment terms are agreed if it is a parent/subsidiary/associate company and if not, it may be a shell company used for invoicing
3. ITC code wise listing along with Item description, Unit of Measurement, Unit Price and Invoice currency can be taken out to check if the same item is being imported by different parties at different rates during a particular period can be compared to check over invoicing/under invoicing if difference is high - This is useful primarily in the case of commodities & petro products 
4. If GSTIN number of Importer is insisted in BE and captured in the database, End use requirement can be checked by integrating with GSTIN database or extracting information from GSTIN database

Issues:
1. PAN extracted in some cases is not proper and hence in such cases, only the first 10 digits to be extracted from that cell
2. Country of Origin & Country of Consignment are depicted in Country codes whereas Supplier Country is listed as it is and hence for extraction of list of cases where supplier country is different from country of orign/country of consignment, all should be uniform or a linkage which converts supplier country into country code to be made to facilitate extraction of such list