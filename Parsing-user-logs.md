### Parsing user logs
The application shall allow for parsing user logs. The format of the log will be provided by a user created XML file.
### vcdMaker
The application shall accept additional option:
-u <log_format_file>
### vcdMerge
The configuration is passed by the first parameter of the source description. The user format shall be passed by the ‘U’ option as follows:: U(<log_format_file>).
### User log configuration
The expected XML configuration structure has been described below.

```xml
<log_configuration>

<signal>
    <line> Regular expression describing the line including group matching </line>
    <timestamp> E.g. ‘\1’ or’ 60*\1 + \2’ (for min:sec format) or ‘hex2dec(\1) ‘</timestamp>
    <name> Fixed full name or group matching name, e.g. ’\3.Value’</name>
    <type> vector | real | event </type>
</signal>

<signal>
…
</signal>

</log_configuration >
```

To parse the original vcdMaker format one could use the configuration file below:

```xml
<log_configuration>

<signal>
    <line>^#([[:d:]]+) ([[:graph:]]+) ([[:d:]]+) ([[:d:]]+).\r?\n</line>
    <timestamp>\1</timestamp>
    <name>\2</name>
    <value>\3</value>
    <type>vector</type>
    <size>\4</size>
</signal>

<signal>
    <line>^#([[:d:]]+) ([[:graph:]]+) ([[:d:][:punct:]]+) f.\r?\n</line>
    <timestamp>\1</timestamp>
    <name>\2</name>
    <value>\3</value>
    <type>real</type>
</signal>

<signal>
    <line^#([[:d:]]+) ([[:graph:]]+) e\r?\n</line>
    <timestamp>\1</timestamp>
    <name>\2</name>
    <type>event</type>
</signal>

</log_configuration >
```
