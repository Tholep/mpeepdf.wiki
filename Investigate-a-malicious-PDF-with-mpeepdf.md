
## Usage:

**Basic usage**

**mpeepdf.py [option] PDFFile**

Example: **mpeepdf.py -fl test.pdf**

![Run mpeepdf](images/mpeepdf_fl_option.jpeg)

mpeepdf's output provides all basic metadata as well as advanced analysis information such as large streams, suspicious elements, maliciousness score, JS code and shellcode (if found)

**Note:** 
    
* If you see the warning of PyV8 and pylibemu not installed, mpeepdf can't analyse Javascript code and shellcode respectively

* Since malicious PDFs may not strictly follow standard format, it is highly recommended to always use mpeepdf with **option "-fl"** which will ignore errors while parsing a PDF.

* mpeepdf may take from few seconds to minutes to parse a PDF depending on its size. If it takes too long (it may due to automatic Javascript analysis), you can add option "-m" to disable automatic JS analysis.

**Export**

Notably, mpeepdf can export the output to multiple formats, namely JSON (-j), XML (-x) and HTML(-w).

Example: **mpeepdf.py -fl -w test.html test.pdf**

![Run mpeepdf](images/mpeepdf_export_html.jpeg)

**All options:**

* **-h, --help** -- show this help message and exit

* **-i, --interactive** -- Sets console mode.

* **-s SCRIPTFILE, --load-script=SCRIPTFILE** -- Loads the commands stored in the specified file and execute them.

* **-c, --check-vt** -- Checks the hash of the PDF file on VirusTotal.

* **-f, --force-mode** -- Sets force parsing mode to ignore errors.

* **-l, --loose-mode** -- Sets loose parsing mode to catch malformed objects.

* **-m, --manual-analysis** -- Avoids automatic Javascript analysis. Useful with eternal loops like heap spraying.

* **-u, --update** -- Updates peepdf with the latest files from the repository.

* **-g, --grinch-mode** -- Avoids colorized output in the interactive console.

* **-v, --version** -- Shows program's version number.

* **-x, XMLPATH, --xml=XMLPATH** -- Exports the document information in XML format.

* **-j, JSONPATH, --json=JSONPATH** -- Exports the document information in JSON format.
                        
* **-w, HTMLPATH, --html=HTMLPATH** -- Exports the document information in JSON format.
                        
* **-C, COMMANDS, --command=COMMANDS** -- Specifies a command from the interactive console to be executed.

## Investigate PDF in interative mode

Normally an analyst would like to interact with the parsed PDF in order to perform further investigation (**option -i**); hence, mpeepdf is often used with **"-fli"**. This section aims to show commonn commands used when analysing a malicious PDF. The exhausted list can be found in [All Commands](https://github.com/jesparza/peepdf/wiki/Commands).

Example: **mpeepdf.py -fli test.pdf**

the command above returns an interactive shell where an analyst can examine all PDF contents, metadata and analysis information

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

- **>,>>** are to use extract/append value to a **file**. 

    ![Run mpeepdf in interactive mode](images/mpeepdf_extracttofile.jpeg)

- **$> and $>>** are to use extract/append value to a **variable**.

    ![Run mpeepdf in interactive mode](images/mpeepdf_extracttovariable.jpeg)

- **xor_search_pe** command: to look for PE file based the magic header (MZ...PE). If provided a key, it will "xor" the content with a key and look for PE file. Otherwise, it will bruteforce all possible key (255 since this is 1-byte xor); however, this may take long time depending on the size of the provided content. Please note that this could have false detection since this is just a pure text search.

    ![Run mpeepdf in interactive mode](images/mpeepdf_xorsearchpe.jpeg)

## Javascript analysis

- **js_code** command: is to show found javascript code. In the figure below, object 1 contains Javascript; hence, the command **js_code 1** will display JS embedded.

    ![Run mpeepdf in interactive mode](images/mpeepdf_js_code.jpeg)

- **js_eval** command: Executes the Javascript code stored in the specified variable, file or object

    ![Run mpeepdf in interactive mode](images/mpeepdf_js_eval.jpeg)

- **js_beautiful** command: is useful to beautifulize obfruscated Javascripts. It is especially useful when considering Javascript from external sources (js_code internally also uses js_beautiful)

    ![Run mpeepdf in interactive mode](images/mpeepdf_js_beautiful.jpeg)

- **js_unescaped** command: is to unescapes especaped bytes

    ![Run mpeepdf in interactive mode](images/mpeepdf_js_unescaped.jpeg)

- **js_analyse** command: use a wrapper of v8 Javascript intepreter, PyV8. It overwrite the "eval" method to only print out provided decoded script (next stage script), then "js_analyse" repeatly evaluate the next-stage script till no further-stage found and print all next JS stages as well as found unescaped bytes and URLs. However, this function doesn't take data from parts of the PDF to enrich its evaluation.

    ![Run mpeepdf in interactive mode](images/mpeepdf_js_analyse1.jpeg)
    ![Run mpeepdf in interactive mode](images/mpeepdf_js_analyse2.jpeg)
    ![Run mpeepdf in interactive mode](images/mpeepdf_js_analyse3.jpeg)

- **js_unpack** command: adopts the [JSUnpack](https://github.com/urule99/jsunpack-n)'s approach. It uses the V8 Javascript intepreter directly since V8 provides some benefits over PyV8. In principle, it is similar to "js_analyse"; however, it enriches the analysed code by PDF's metadata, annotation (to provide return for getAnnot() and getAnnots() function) and fields in XML (if the script in the analysed object is contained in an XML. /XFA and /Acroform may contains Javascript in an embedded XML). Furthermore, it evaluates all Javascript codes with multiple **app.viewerVersion** (some JavaScripts only work in a certain Adobe version, currently, mpeepdf evaluates over three main versions: 9.0, 10.0 and 11.0. These versions are configurable). The outcome of this command is stages of Javascript codes, unescaped bytes, URLS. **Note**: This command is run to every Javascript codes found in a PDF (same as "js_analyse"). It is recommended to use -w (for html) or -j (for json) or -x (for xml) option which export results in a specified format.

e.g. **js_unpack object 1** and the result looks as in figures below. (For the sake of brevity, results are shortened)

    ![Run mpeepdf in interactive mode](images/mpeepdf_js_unpack1.jpeg)
    ![Run mpeepdf in interactive mode](images/mpeepdf_js_unpack2.jpeg)
    ![Run mpeepdf in interactive mode](images/mpeepdf_js_unpack3.jpeg)

