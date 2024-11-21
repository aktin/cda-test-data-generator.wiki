
_Disclaimer:_ The project is set up so that no configuration is necessary! But this tool allows you to customize the generation of CDAs in many ways

## Standard Config
By installing this repository you will download 2 files and list of value sets: 
* Excel file: Where all variables are defined
* XSLT file: A Skeleton which defines the style of the CDA and with what variables it will be filled
* Value sets: For the Generation of values. Their Paths are only refferd to in the Excel 

**Those 2 files are required to run the program. Since they are already set up, they can be used to run the program now.**

***


# How to make configurations?

The Excel and the XSLT files are your configuration files. To make changes on how CDAs are generated only those 2 are needed.
* Excel: if you want to change the way a variable is generated
* XSLT: if you want to change the structure of the cda



## Excel: Configure the generation of variable
The Excel file is a list of variables and contains information on how their values shall be generated
Every row defines a variable. Every Variable has the following attributes:
| **Attribute**            | **Description**                                                                                     | **Required** | **Changeable** |
|------------------------|-----------------------------------------------------------------------------------------------------|--------------|----------------|
| **ID**                 | Order in which the variables appear in the skeleton.                                                | No           | Yes            |
| **Variable name**      | A short name of the variable.                                                                       | No           | Yes            |
| **Description**        | Describes what the variable stands for with more detailed information.                              | No           | Yes            |
| **Concept Id**         | The actual variable name, used to match its placeholder in the skeleton.                            | Yes          | No             |
| **Generation type**    | One of 7 types of generators used to generate values, each with different parameters.               | Yes          | Yes            |
| **Parameters**         | Define how a generator produces values. Most configurations are made here!                          | Yes          | Yes            |
| **Nullable**           | Indicates if the variable can be null (empty string).                                               | Yes          | No             |
| **Probability missing**| Probability of generating an empty string if nullable is true and there is a value present.         | Yes          | Yes            |
| **Comment**            | Additional information or remarks.                                                                  | No           | Yes            |

Remarks:
* Only required columns will be used by the script.
* Only Changable columns are recommended to be changed by users
=> Only relevant and changeable columns should be used for configuration

### Configuration of the Generators:
There are 7 types of generators: Each Generator can be used with certain Parameters.
After an Paramters is called an equal sign (=) and a value have to follow without whitespaces.
Several Parameters can be called per Variable; they seperated by semicolon.
  

| **Generation Type** | **Parameter**                     | **Description**                                                                 | **Example values for Parameters**                              |
|----------------------|-----------------------------------|---------------------------------------------------------------------------------|-------------------------------------------------------|
| **UUID**            |                                   | A unique identifier generator.                                                  |                                                       |
| **Date**            | date_format                      | Format for generating dates and times.                                          | `%Y%m%d%H%M%S`                                        |
|                      | start_date                       | The start date for the generated date range.                                    | `20210101`                                            |
|                      | end_date                         | The end date for the generated date range.                                      | `20240730`                                            |
| **Int**             | range                            | Range of integers to generate.                                                 | `1000000000-9999999999`                               |
| **Lookup**          | link                             | CSV file path to a value set to reference values from.                                | Example: `value_sets/individual_attributes.csv`       |
|                      | column                           | Specific column in the value set to use for lookup.                               | Example: `street_name`, `first_name_f`                |
|                      | dependent_column_1              | Additional column to use for conditional dependencies.                         | Example: `city`                                       |
|                      | dependent_concept_id_1          | Concept ID for dependent columns.                                              | Example: `diagnosis_name_1`                           |
| **Empty**           |                                   | Generates an empty value (null or empty string).                                |                                                       |
| **String**          | value_set                        | Predefined set of string values to choose from.                                 | `[M,F,UN]`, `[Dr.med., Dr.rer.med.]`    |
|                      | regex                            | Regular expression for generating matching strings.                             | `[A-Z]\\d{9}`, `\\d{9}-\\d{2}`                        |
| **Float**           | range                            | Range of floating-point values to generate.                                     | `0.0-45.0`                                            |






***
## XSLT: Configure the structure of the CDA 

The  Skeleton (XSLT file) can be seen as a text with placeholders as variables that can be filled. Variables defined in the Excel also have to be inserted at the right spot in the Skeleton to appear in the final document.

**We dont recommend changes in the XSLT, because the Schema of CDAs is very complex and removing or adding a part can make them invalid. If you know what you are doing, you can use xsl commands to place variables.**


### List of XSL commands

| **XSL Command**         | **Description**                                                                 |
|--------------------------|---------------------------------------------------------------------------------|
| `<xsl:stylesheet>`     ` | Defines the root element of an XSLT document. Contains all the transformation rules. |
| `<xsl:value-of>`         | Extracts and outputs the value of a selected XML node.                         |
| `<xsl:for-each>`         | Iterates over a set of nodes and applies a transformation for each one.        |
| `<xsl:choose>`           | Implements conditional logic, similar to an `if-else` statement in programming.|
| `<xsl:when>`             | Defines a condition (used within `<xsl:choose>`).                              |
| `<xsl:otherwise>`        | Specifies what to do if no conditions match (used within `<xsl:choose>`).      |
| `<xsl:if>`               | Performs a test and applies the content inside only if the condition is true.  |
| `<xsl:attribute>`        | Dynamically creates or sets an attribute for an XML element.                   |
| `<xsl:variable>`         | Declares a variable to store values for use in the transformation.             |
| `<xsl:text>`             | Outputs literal text, preserving whitespace.                                   |


**Examples:**
<xsl:value-of select="document_id"/>

***
# Tutorials
### Add a new Variable
for adding a new variable you have to add a new row in the Excel and fill out at least all the required columns.
* choose a unique Concept Id
* choose one of the 7 generators and fill their parameters
* define if the variable can be null. if so it also needs a probability missing
* (optional) add in a name and description for additional information

After the Variable is defined it also needs to be placed in the Skeleton at the right spot. _This can make the CDA invalid!_
A variable can be placed mulitple times and it can be a value or an attribute of an xml element:

* `<xsl:value-of select='document_id'>`         Extracts and outputs the value of a selected XML node.                     
* `<xsl:attribute select='document_id'>`        Dynamically creates or sets an attribute for an XML element. 

### Removing a Variable    
If you want to remove a variable there are two ways:
You can either delete its row in the 







