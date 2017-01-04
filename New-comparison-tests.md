### Current status
Currently comparison test script automatically finds tests in given directory. This is not flexible enough - a lot of parameters may be needed for *vcdMerge* tests and encoding them in file name is bad idea.
### Proposal
Tests should be described in some file. For simplicity it can be *xml* file with structure given below:
```xml
<tests>

  <maker>
    <input>input_name.txt</input>
    <output>output_name.vcd</output>
    <time_unit>time_unit<time_unit>
    <line_counter>optional_line_counter_name</line_counter>
  </maker>

  <merge>
    <output>output_name.vcd</output>
    <time_unit>optional_time_unit<time_unit>
    <sources>
      <source>
        <sync_point>source1_sync_point</sync_point>
        <time_unit>source1_time_unit<time_unit>
        <prefix>source_1_prefix</prefix>
        <line_counter>source1_line_counter_name</line_counter>
        <input>source_1_file_name.txt</input>
      </source>
    </sources>
  </merge>

</test>
```
*vcdMaker* and *vcdMerge* command-line parameters should be generated according to description in the *xml* file. One file can contain many tests for both applications. All filenames should be relative to *xml* file directory. All files should be generated in current directory. Most of the test script behavior should stay the same.

New test script parameters should be as follows:
* `--vcdmaker` *vcdMaker* executable path,
* `--vcdmerge` *vcdMerge* executable path,
* `--test` **.xml* test description file path,
* `--verbose` verbose output, the same meaning as in current script.

Paths to executables can be omitted, tests will be executed only for given ones.