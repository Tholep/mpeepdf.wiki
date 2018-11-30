
## Usage:
mpeepdf.py [option] PDFFile

Example: **mpeepdf.py -fl test.pdf**

![Run mpeepdf](images/mpeepdf_fl_option.jpeg)

mpeepdf's output provides all basic metadata as well as advanced analysis information such as large streams, suspicious elements, maliciousness score, JS code and shellcode (if found)

**Note:** If you see the warning of PyV8 and pylibemu not installed, mpeepdf can't analyse Javascode and shellcode

Since malicious PDFs may not strictly follow standard format, it is highly recommended to always use mpeepdf with option "-fl" which will ignore errors while parsing a PDF.

mpeepdf may take from few seconds to minutes to parse a PDF depending on its size. If it takes too long (it may due to automatic Javascript analysis), you can add option "-m" to disable automatic JS analysis.

Notably, mpeepdf can export the output to multiple formats, namely JSON, XML and HTML.

Example: **mpeepdf.py -fl -w test.html test.pdf**

![Run mpeepdf](images/mpeepdf_export_html.jpeg)

**All options:**

-h, --help -- show this help message and exit

-i, --interactive -- Sets console mode.

-s SCRIPTFILE, --load-script=SCRIPTFILE -- Loads the commands stored in the specified file and execute them.

-c, --check-vt -- Checks the hash of the PDF file on VirusTotal.

-f, --force-mode -- Sets force parsing mode to ignore errors.

-l, --loose-mode -- Sets loose parsing mode to catch malformed objects.

-m, --manual-analysis -- Avoids automatic Javascript analysis. Useful with eternal loops like heap spraying.

-u, --update -- Updates peepdf with the latest files from the repository.

-g, --grinch-mode -- Avoids colorized output in the interactive console.

-v, --version -- Shows program's version number.

-x, XMLPATH, --xml=XMLPATH -- Exports the document information in XML format.

-j, JSONPATH, --json=JSONPATH -- Exports the document information in JSON format.
                        
-w, HTMLPATH, --html=HTMLPATH -- Exports the document information in JSON format.
                        
-C, COMMANDS, --command=COMMANDS -- Specifies a command from the interactive console to be executed.

## Investigate PDF in interative mode

Normally an analyst would like to interact with the parsed PDF in order to perform further investigation (option -i); hence, mpeepdf is often used with "fli". This section aims to show commonn commands used when analysing a malicious PDF. The exhausted list can be found in [All Commands](https://github.com/Tholep/mpeepdf/wiki/All-Commands).

Example: **mpeepdf.py -fli test.pdf**

![Run mpeepdf in interactive mode](images/mpeepdf_interactive.jpeg)


- **info** command: to show the same output as you first run mpeepdf which highly all interesting elements and may require some further investigation. This is also useful when one need to show back the main info after wandering around.

![Run mpeepdf in interactive mode](images/mpeepdf_info.jpeg)


- **tree** command: is useful as it shows relationship between objects/streams. For example, if a parent object is /AA and a child is /JS, then there is a high chance that Javascript will be executed once the PDF is open.

![Run mpeepdf in interactive mode](images/mpeepdf_tree.jpeg)

- **offsets** command: shows how each object physically located in a PDF.

![Run mpeepdf in interactive mode](images/mpeepdf_offsets.jpeg)

- **object** command: once identified intersting objects for analysing, "object" is the most use command to review decoded content of an object

![Run mpeepdf in interactive mode](images/mpeepdf_object.jpeg)

- **rawobject** command: same as "object" but to show raw data.

![Run mpeepdf in interactive mode](images/mpeepdf_rawobject.jpeg)

- **stream** command: similar to "object", it shows decode content of a stream.

![Run mpeepdf in interactive mode](images/mpeepdf_stream.jpeg)

- **rawstream** command: to show raw content of a stream.

![Run mpeepdf in interactive mode](images/mpeepdf_rawstream.jpeg)

- **extract** command: to extract uri, javascript found in a PDF. Also it can extract url (found in shellcode if found) and analysed javascript code (it may contain multi stages)

![Run mpeepdf in interactive mode](images/mpeepdf_extract.jpeg)

- **set and show** command: to assign a value to a varible and show it.

![Run mpeepdf in interactive mode](images/mpeepdf_extract.jpeg)

- **>,>>** are to use extract/append value to a file. Similarly **$> and $>>** are to use extract/append value to a variable.

![Run mpeepdf in interactive mode](images/mpeepdf_extracttofile.jpeg)

![Run mpeepdf in interactive mode](images/mpeepdf_extracttovariable.jpeg)

- **xor** command


## Javascript analysis