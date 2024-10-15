## Project-specific schema extensions

Deltaretrovirus-GLUE extends GLUE's **[core schema](http://glue-tools.cvr.gla.ac.uk/#/coreSchema)** through the incorporation of a number of additional fields in the sequence table, and a project-specific custom table: 'isolate'. These schema extensions are defined **[here](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE/blob/master/glue/build/core/deltaSchemaExtensions.glue)**. The isolate table is linked to the main 'sequence' table via the sequence ID field. It contains information pertaining to viral isolates, e.g. species sampled, date and location of sample.

*****