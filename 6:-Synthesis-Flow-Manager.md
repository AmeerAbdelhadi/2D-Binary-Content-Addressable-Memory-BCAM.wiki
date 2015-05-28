## `syn`: A Run-in-batch Synthesis Flow Manager ##

### USAGE: ###

    `./syn <Architecture List> <Depth List> <Pattern Width List> <Segment Width List> <Bypassed? List> <Pipelined? List>`

  * Use a comma delimited list; no space; can be surrounded by brackets (), [], {}, <>
  * CAM depth, pattern width and segment width are positive integers
  * Segments width list will be igonred for all architictures except of STR
  * Architecture is one of: REG, TRS, TRC, or STR
    * REG: Register-based Binary Content Addressable Memory
    * TRS: Transposed-RAM Binary Content Addressable Memory
    * TRC: Transposed-RAM Binary Content Addressable Memory
    * STR: Segmented Transposed-RAM Binary Content Addressable Memory
    * Bypassed?  bypassed write to achieve match in the next cycle (Binary; 0/1)
    * Pipelined? bypassed BCAM version (Binary; 0/1)

### EXAMPLES: ###

  * `./syn STR 8192 9 8 0 0`
    * Synthesis an unpipelined/unbypassed STR BCAM with 8K lines, 9 bits pattern width, and 8 bits segments width.
  * `./syn REG,TRC 2048,4096 8,9,10 8 1 1`
    * Synthesis a pipelined/bypassed reg-based/TRC BCAM with 2k or 4k lines, 8, 9 or 10 bits pattern. Segment width is ignored. Total of 6 CAM combinations.

The following files and directories will be created after compilation:
  * syn.res : A list of results, each run in a separate line, including: frequency, resources usage, and runtime
  * log/    : Altera's logs and reports
