
Excerptor links contain all information to locate excerpts. It is possible to find your excerpts by following the information in an excerpt link itself. Even if the PDF files are missing, the excerpt text could be extracted from the excerpt link per se.

A typical excerpt link is as follows (The part in square brackets may be repeated and delimited by "-").

```
excerptor://{FilePathOrDEVONthinkUUID}:{ExcerptText}:[p{PageNumber}_{ExcerptTextLocation}_{ExcerptTextLength}]
```

* Excerpt links begin with "excerptor://", so that system can know the links are supposed to be parsed by Excerptor.

* {FilePathOrDEVONthinkUUID} is the location of the current PDF file. Excerptor locates files by their file paths or DEVONthink's UUIDs (universally unique identifier). Users are not required to configure which locating method Excerptor uses in excerpt links. If DEVONthink Pro is detected by Excerptor, Excerptor uses DEVONthink's UUID if the current PDF file is found in DEVONthink's library, otherwise the file path is used.

* Both {FilePathOrDEVONthinkUUID} and {ExcerptText} are [percent-encoded](https://en.wikipedia.org/wiki/Percent-encoding). Except for [RFC 3986](https://tools.ietf.org/html/rfc3986) section 2.3 Unreserved Characters (January 2005) (ALPHA / DIGIT / "-" / "." / "_" / "~"), characters are percent-encoded with UTF8 encoding.

* {PageNumber} is the one-based index number for the current page.

* {ExcerptTextLocation} and {ExcerptTextLength} represent the range of the excerpt text within all text of the current page. The details depends on system framework PDFKit.

---

Changes since Excerptor 1.2 (backward compatibility)

  - "/" in {FilePathOrDEVONthinkUUID} will not be percent-encoded

  - Spaces in {ExcerptText} will be replaced by "+"