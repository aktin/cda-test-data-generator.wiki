
** _Disclaimer:_ The project is set up so that no configuration is necessary! But this tool allows you to customize the generation of CDAs in many ways**

## Standard Config
By installing this repository you will download 2 files: 
* Excel file: Where all variables are defined
* XSLT file: A Skeleton which defines the style of the CDA and with what variables it will be filled

Those 2 files are required to run the program. Since they are already set up, they can be used to run the program now.

***


# How to make configurations?

The Excel and the XSLT files are your configuration files. To make changes on how CDAs are generated only those 2 are needed.
* Excel: if you want to change the way a variable is generated
* XSLT: if you want to change the structure of the cda



### Excel: Configure the generation of variable
The Excel file is a list of variables and contains information on how their values shall be generated
Every row defines a variable. Every Variable has the fllowing columns:
**ID:** Order in which the Values are placed in the Skeleton relevant: no changeable: yes
**Variable name:** a short name of the variable relevant: no changeable: yes
**Description:** Describes what the variable stands for more detailed information relevant: no changeable: yes
**Concept Id:** The actual variable name. It is used to match its placeholder in the Skeleton relevant: yes changeable: no
**Generation type:** There are 5 types of generators that can be used. Each generator takes different parameter. relevant: yes changeable: yes
**Parameters:** Parameters define the way the a generator generates its values. The most configurations will be made here! relevant: yes changeable: yes
**Nullable:** Indicates if the variable can be null ( = empty string) relevant: yes changeable: no
**Probability missing:** Probability of generating an empty string instead. Only works if Nullable is true and there is a value present relevant: yes changeable: yes
**Comment:** for additional information or remarks relevant: no changeable: yes


***
### XSLT: Configure the structure of the CDA 

The  Skeleton (XSLT file) can be seen as a text with placeholders as variables that can be filled. Variables defined in the Excel also have to be inserted at the right spot in the Skeleton to appear in the final document.

**We dont recommend changes in the XSLT, because the Schema of CDAs is very complex and removing or adding a part can make them invalid. If you know what you are doing, you can use xsl commands to place variables.**


**Examples:**
<xsl:value-of select="document_id"/>

***
### Add a new Variable
for adding a new variable the Skeleton has to be changed. This can make the CDA invalid






