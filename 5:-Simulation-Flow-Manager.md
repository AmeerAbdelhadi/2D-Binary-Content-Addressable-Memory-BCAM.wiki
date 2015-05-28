## `sim`: A Run-in-batch Simulation Flow Manager ##

### USAGE: ###

    `./sim <CAM Depth List> <Pattern Width List> <Segment Width List> <#Cycles>`

  * Use a comma delimited list; no space; can be surrounded by brackets (), [], {}, <>
  * CAM depth, pattern width, segment width and cycles are positive integers

### EXAMPLES: ###

  * `./sim 8192 9 8 1000000`
    * Simulate 1M cycles of a 8K lines CAM, 9 bits pattern width, 8 bits segments
  * `./sim 2048,4096 8,9,10 8,16 1000000`
    * Simulate 1M cycles of CAMs with 2k or 4k lines, 8, 9, or 10 bits pattern, 8 or 16 bits segment. Total of 12 CAM combinations

The following files and directories will be created after simulation :
  * sim.res : A list of simulation results, each run in a separate line, including all design styles.
