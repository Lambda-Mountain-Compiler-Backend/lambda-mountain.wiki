### Role in Larger Build Processes

LM is not a universal build tool.
Input files are simply manipulated as directed and placed into output files.
If other programs need to be executed during the build process, then this action should be orchestrated by a higher level script or tool.
This limited scope allows LM to depend only on reading and writing from files as its most complicated system interaction.