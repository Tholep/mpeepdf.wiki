#Investigate a malicious PDF with mpeepdf

## Usage:
mpeepdf.py [option] PDFFile

Example: mpeepdf.py -fl test.pdf

![Run mpeepdf](images/peepdf_fl_option.jpeg)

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

-x XMLPATH, --xml=XMLPATH -- Exports the document information in XML format.

-j JSONPATH, --json=JSONPATH -- Exports the document information in JSON format.
                        
-w HTMLPATH, --html=HTMLPATH -- Exports the document information in JSON format.
                        
-C COMMANDS, --command=COMMANDS -- Specifies a command from the interactive console to be executed.
