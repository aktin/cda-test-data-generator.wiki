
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
| **Column**            | **Description**                                                                                     | **Relevant** | **Changeable** |
|------------------------|-----------------------------------------------------------------------------------------------------|--------------|----------------|
| **ID**                | Order in which the values are placed in the skeleton.                                               | No           | Yes            |
| **Variable name**      | A short name of the variable.                                                                       | No           | Yes            |
| **Description**        | Describes what the variable stands for with more detailed information.                              | No           | Yes            |
| **Concept Id**         | The actual variable name, used to match its placeholder in the skeleton.                            | Yes          | No             |
| **Generation type**    | One of 5 types of generators used to generate values, each with different parameters.               | Yes          | Yes            |
| **Parameters**         | Define how a generator produces values. Most configurations are made here!                          | Yes          | Yes            |
| **Nullable**           | Indicates if the variable can be null (empty string).                                               | Yes          | No             |
| **Probability missing**| Probability of generating an empty string if nullable is true and there is a value present.         | Yes          | Yes            |
| **Comment**            | Additional information or remarks.                                                                  | No           | Yes            |



***
### XSLT: Configure the structure of the CDA 

The  Skeleton (XSLT file) can be seen as a text with placeholders as variables that can be filled. Variables defined in the Excel also have to be inserted at the right spot in the Skeleton to appear in the final document.

**We dont recommend changes in the XSLT, because the Schema of CDAs is very complex and removing or adding a part can make them invalid. If you know what you are doing, you can use xsl commands to place variables.**


**Examples:**
<xsl:value-of select="document_id"/>

***
### Add a new Variable
for adding a new variable the Skeleton has to be changed. This can make the CDA invalid






