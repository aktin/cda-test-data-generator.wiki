
** _Disclaimer:_ The project is set up so that no configuration is necessary! But this tool allows you to costumize the generation of CDAs in many ways**

## Standard Config
By installing this repository you will download 2 files: 
* Excel file: Where all variables are defined
* XSLT file: A Skeleton which defines the style of the CDA and with what variables it will be filled

Those 2 files are required to run the program. Since they are already set up, they can be used to run the program now.

***


## How to make configurations?

The Excel and the XSLT files are your configuration files. To make changes on how CDAs are generated only those 2 are needed.

### Configure the generation of variable


***
### Change the CDA format
the  XSLT file can be seen as a text with clozes with variables. Variables defined in the Excel also have to be inserted at the right spot in the Skeleton.
We dont recommend changes here, because the Schema of CDAs is very complex and removing or adding a part can make them invalid.

If you know what you are doing, you can use xsl commands to place variables.
**Examples:**
<xsl:value-of select="document_id"/>

***
### Add a new Variable
for adding a new variable the Skeleton has to be changed. This can make the CDA invalid






