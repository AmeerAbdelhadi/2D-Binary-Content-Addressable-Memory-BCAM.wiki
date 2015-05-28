All **.v &**.vh files in this package should be copied into your work directory.
Copy the following instantiation, change parameters and connectivity to fit your design.

```
  // instantiate a 2D BCAM
  bcam #( 
    // parameters
    .CAMD ( CAMD ), // CAM depth
    .CAMW ( CAMW ), // CAM/pattern width
    .SEGW ( SEGW ), // Segment width
    .INOM ( INOM ), // binary / Initial CAM with no match (has priority over IFILE)
    .REGW ( REGW ), // binary / register write inputs wEnb, wAddr, & wPatt?
    .REGM ( REGM ), // binary / register match input mPatt?
    .REGO ( REGO ), // binary / register outputs match & mAddr?
    .BRAM ( BRAM ), // BRAM type- "M20K":Altera's M20K; "GEN":generic
    .TYPE ( TYPE )  // implementation type: BHV, REG, TRAM, STRAM
  ) bcam_inst (
    // ports
    .clk  ( clk    ), // clock                  / in
    .rst  ( rst    ), // global registers reset / in
    .wEnb ( wEnb   ), // write enable           / in
    .wAddr( wAddr  ), // write address          / in: [`log2(CAMD)-1:0]
    .wPatt( wPatt  ), // write pattern          / in : [      CAMW -1:0]
    .mPatt( mPatt  ), // patern to match        / in : [      CAMW -1:0]
    .match( match  ), // match indicator        / out:
    .mAddr( mAddr  )  // matched address        / out: [`log2(CAMD)-1:0]
  );
```
