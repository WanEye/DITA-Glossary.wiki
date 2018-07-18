# DITA glossary converter

The present utility converts an input file into a DITA <glossgroup> file in the following way.

* Sorts on glossterm.
* Puts an acronym between glossAcronym tags if you have an acronym.

## Use case: Create and maintain a sorted glossary
Maintain glossaries in a spreadsheet. Then, use this utility to create a glossgroup file. From this glossgroup file, your DITA toolkit generates a **sorted** glossary.

## Input
* Format: Flat text file
* Number of fields: 2 or 3
* Field separator: Pipe character |
### Example
* > silicium|Chemical element with symbol Si and atomic number 14. It is a hard and brittle crystalline solid with a blue-grey metallic lustre; and it is a tetravalent metalloid and semiconductor. Also: silicon.|Si
* > silicone|Polymers that include any inert, synthetic compound of repeating units of siloxane, a chain of alternating silicon atoms and oxygen atoms.|

## Files
`glossaryCreate.pl`
Perl code

`input.csv`
Sample input file

`glossary.dita`
Output file, result from input.csv

`io_diagram.jpg`
input-output diagram

`glossaryScriptPS.jpg`
Jackson program structure diagram

`out/topic-pdf/glossary.pdf`
PDF output from `glossary.dita` and DITA Open Toolkit.

