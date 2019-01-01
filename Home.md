# Welcome to the mpeepdf wiki!

- For user guides, refer to [Investigate a malicious PDF with mpeepdf](https://github.com/Tholep/mpeepdf/wiki/Investigate-a-malicious-PDF-with-mpeepdf) and [All Commands](https://github.com/jesparza/peepdf/wiki/Commands)
- For installation, refer to the original wiki page of [peepdf](https://github.com/jesparza/peepdf/wiki/Installation). The easiest way is to clone this repository in a [Remnux](https://remnux.org/) which has all dependencies installed

# **mpeepdf is a modified version of peepdf**

mpeepdf is a **Python tool to explore PDF files** which provides security analysts and researcher a single powerful platform to investigate PDF. The ultimate goal of (m)peepdf is to provide a unique, all-you-need framework for security researchers and analysts to investigate a PDF file.


## **Notable functionalities**:

**1. PDF Parser:** provide an advanced parser that supports multiple compression/filter mechanisms as well as presents a PDF in both local and physical views which allows analysts to investigate all information in a single platform

  * Decodings: hexadecimal, octal, name objects
  * More used filters
  * References in objects and where an object is referenced
  * Strings search (including streams)
  * Physical structure (offsets)
  * Logical tree structure
  * Metadata
  * Modifications between versions (changelog)
  * Compressed objects (object streams)
  * Extraction of old versions of the document
  * Easy extraction of objects, Javascript code, shellcodes (>, >>, $>, $>>)
  * Detect known vulnerabilities and exploits which are highligted in the output as well as contributed to the maliciousness score
  * Checking hashes on **VirusTotal**
  * Suspicious Elements
  * Maliciousness score (by [Rohit Dua](https://www.honeynet.org/node/1304)) 

**2. Javascript analysis:**
  * Analysis and modification of Javascript (PyV8): unescape, replace, join
  * Enrich Javascript analysis with information in Info object (e.g author, created date), annotation data (to suplement dat for getAnnot() and getAnnots()) and field names in XML used in /XFA and /Acroform
  * Automatic Javascript analysis based on [JSUnpack method](https://github.com/urule99/jsunpack-n)
  * Shellcode analysis (Libemu python wrapper, pylibemu)



**3. Powerful Interactive Console:** This makes peepdf stand out from other tools since it provides you a framework to work on a parsed PDF.

  * Allow examining all data of a PDF including objects, streams, byte offset, tree view, offset view as well as other metadata such as changelog and hashes. Data can be examined in both raw or decompressed/parsed forms.
  * Support examining relationship between objects/streams via tree view as well as from references to/from an identified object.
  * Support 1-byte XOR as well as bruteforce XOR to a defined content
  * Support 1-byte XOR bruteforce to look for PE files embedded
  * Support variables assignment (via set command and display a variable content via show command). This allows analysts to create varabiles, assign values during their investigation.

**4.Creation/Modification:**

  * Basic PDF creation
  * Creation of PDF with Javascript executed wen the document is opened
  * Creation of object streams to compress objects
  * Embedded PDFs
  * Strings and names obfuscation
  * Malformed PDF output: without endobj, garbage in the header, bad header...
  * Filters modification
  * Objects modification


## **Changes in mpeepdf**:

**1. Javascript analysis: adopt the JSUnpack approach: 
    (a)) enriching Javascript analysis by data in PDF files: metadata, anotation (supporting for getAnnot and getAnnots)
    (b) using a post processing script to capture escaped/unescaped strings
    (c) Overwrite Eval function to print out

**2. Maliciousness score: This is done by (by [Rohit Dua](https://www.honeynet.org/node/1304)) and was implemented as a branch in the peepdf repository. Since the factors used for scoring are thorough, the author decided to merge into mpeepdf.

**3. tree command: was modified to display more information regarding objects/streams as well as highlight "interesting" artefacts.

**4. Javascript code detection: was modified to make it less sensitive to texts that have a-like characteristics as Javascript codes

**5. Add URIs display: /URI(s) found in PDF will be displayed in the main output.

**TODO:**

  * Adop the logging library and enrich more logging inforamtion
  * Adop YAML to store all configuration
  * Build a web server
  * Support Flash analysis
  * Support other common de-ofruscation technique a part from XOR (cunrretly only support XOR via xor_search_pe)
  * Support Shellcode search
