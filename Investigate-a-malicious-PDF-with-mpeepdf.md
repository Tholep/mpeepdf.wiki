
## Usage:
mpeepdf.py [option] PDFFile

Example: mpeepdf.py -fl test.pdf

![Run mpeepdf](images/mpeepdf_fl_option.jpeg)

mpeepdf's output provides all basic metadata as well as advanced analysis information such as large streams, suspicious elements, maliciousness score, JS code and shellcode (if found)

**Note:** If you see the warning of PyV8 and pylibemu not installed, mpeepdf can't analyse Javascode and shellcode

Since malicious PDFs may not strictly follow standard format, it is highly recommended to always use mpeepdf with option "-fl" which will ignore errors while parsing a PDF.

mpeepdf may take from few seconds to minutes to parse a PDF depending on its size. If it takes too long (it may due to automatic Javascript analysis), you can add option "-m" to disable automatic JS analysis.

Notably, mpeepdf can export the output to multiple formats, namely JSON, XML and HTML.

Example: mpeepdf.py -fl -w test.html test.pdf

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

Example: mpeepdf.py -fl test.pdf

![Run mpeepdf in interactive mode](images/mpeepdf_interactive.jpeg)

**info** command: to show the same output as you first run mpeepdf. This is useful

**tree**

**offset**

**object**

**rawobject**

**stream**

**rawstream**

**extract**

**set**

**>,>>,$> and $>>**

**xor**



## Javascript analysis