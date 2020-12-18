# Creating compliant induction gamma las files

## Purpose

The purpose of this document is to describe the python based work flow for checking and correcting borehole geophysics metadata with the header of .las files. This workflow is only relevant to Geoscience Australia as it requires access to the rock properties database for extracting borehole metadata.

## Workflow

The basic workflow can be basically summaries by the following points. Each of these steps has an associated python script (name in brackets) and is explained more clearly below.

•	Check that borehole metadata is compliant (check_las_metadata.py)

•	Using the borehole unique well identifier and reference datum id, we extract the borehole spatial metadata from the oracle database using a sql query (get_spatial_metadata_from_oracle.py)


•	Extract the existing metadata from the las files (extract_las_metadata.py)

•	Check and where required edit the metadata manually within excel or other spreadsheet editing method

•	Using the ‘corrected’ metadata spreadsheet, rewrite the las files with updated headers (write_lasfiles.py)

## Requirements

To run this process successfully the user need to with a spreadsheet with the following fields.

**induction_path**	        :	mapped path to raw induction las file

**gamma_path**		        :	mapped path to raw gamma las file

**WELL**		        :	borehole name

**UWI**			        :	unique well identifier, eno in the oracle boreholes database

**DEPTH_REFERENCE_ID**	        :	depth reference id from borehole database

**Reference Point**             :	text description of depth reference

**induction_instrument**        :	the instrument used for the induction data acquisition

**gamma_instrument**	        :	the instrument used for the gamma data acquisition

**FLD**   			:	the project field area


The settings are in the lasfile_parsing_setting.yaml file. This file contains information about the essential metadata fields.

A schematic of the workflow is below.

TODO insert
