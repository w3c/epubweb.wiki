These are just some of the notes while reading the [live packaging document](http://www.w3.org/TR/web-packaging/), i.e., the draft edited by Jeni and published by the WebApps WG. The ["real" spec](http://www.w3.org/TR/web-packaging/#streamable-package-format) is part of the document, defining what it now calls a "Streamable Package Format".

## Initial notes from the spec

### Package format

(See the [spec](http://www.w3.org/TR/web-packaging/#streamable-package-format))

The format is consistent with [multipart media types](http://tools.ietf.org/html/rfc2046#section-5.1) but not defined as a multipart-* subtype (minor differences in requirements). It has its own media type: ``application/package`` (i.e., an EPUB-WEB could be something like ``application/epub+package``). Some details:

* There is an (optional) overall package header at the beginning of the file, compatible with an HTTP header, i.e., compatible with [RFC2616](https://tools.ietf.org/html/rfc2616)
    * Note that the HTTP headers offer a rich set of possibilities, well understood (obviously) by the Web world. Using those for some types of metadata in EPUB-WEB is certainly a big plus!
* Each constituents "parts" are separated by a special boundary string; each part has a header following the same syntax, followed by CRLF, followed by the "payload". The header contains the media type for the payload (among other things)
* Each payload can be a binary file; i.e., if necessary, a constituent can be compressed individually
* There may be a ``Content-Location`` header for the package that refers to the "origin" of the package. Although it uses the term "Location", it may be used for the purpose of CID in the [notes on identification](https://github.com/w3c/epubweb/wiki/Identification). Alternatively, a specific header, e.g., ``X-CID`` could be used.
* Each part's header MUST include a ``Content-Location`` header, a relative URI with the the location of the package as a base. 
	* Is this the same as the "CID-relative URI" as in the [identification node](https://github.com/w3c/epubweb/wiki/Identification)? Note exactly, because the CID is not (necessarily) the package's location...

### Fragment Identifier

(See the [spec](http://www.w3.org/TR/web-packaging/#fragment-identifiers))

There is separate definition for a fragment identifier for a package (this would be "inherited" by an EPUB-WEB). The main idea is a set of ``;`` separated arguments, which are:

* ``url``: relative URL to identify a *sequence* of "candidate parts" (refined by the other arguments)
* ``real``: "the package header is examined for ``Link`` headers whose ``rel`` parameter is equal to the ``rel`` parameter of the fragment identifier" to identify, again, a 	*sequence* of "candidate parts"; the usage of ``url`` and ``real`` are mutually exclusive
* ``type``: a media type that filters the candidate set
* ``lang``: a language tag that filters the candidate set
* ``fragment``: is a fragment id in the syntax defined for the media type of the final part
	(if the usage of ``type`` and ``lang`` does not filter down to one part, the first one in the sequence is used)
* Examples for fragment ids (from the document):
	* ``http://example.org/downloads/spending.pack#rel=describedby;type=application/ld+json`` when the metadata for the package is available in different formats, then choose JSON-LD
	* ``http://example.org/downloads/editor.pack#url=/root.html;fragment=colophon`` a URI that leads to ``http://example.org/root.html#colophon`` (That seems to depend on the ``scope`` attribute of the link header, see below...)
	* ``http://example.org/downloads/editor.pack#url=/root.svg;fragment=svgView(viewBox(0,200,1000,1000))`` a URI that leads to ``http://example.org/root.svg#svgView(viewBox(0,200,1000,1000))`` (see also my previous remark on scope)
	
It looks as if this identifier can replace CFI; it actually should if the package spec becomes a rec on top of which EPUB-WEB is built.

### ``Package`` link relation

(See the [spec](http://www.w3.org/TR/web-packaging/#package-link-relation))

A new link relation to be used with an HTML ``<link>`` element or an HTTP response header. It refers to a package; in our case it may, for example, link a landing page for a DOI page to an EPUB-WEB instance.

The ``rel`` may also have an additional ``scope``: "...package scope, which is a URL. Applications can use this as a hint that indicates that any resources whose URL starts with the package scope can be found within the package." E.g., if one downloads from ``http://example.org/book.html`` and the header includes

	Link: </book.epubw>; rel=package; type=application/epub+package; scope="thebook/"

then the resources in the ``http://example.org/book.epubw`` would contain all resources of the form ``http://example.org/thebook/``, i.e., it would "position" the content of the book.

(The details are not 100% clear, I must admit. It looks to me as if the ``scope`` should set a new base URI for the content of the package, but it does not say so...)

## Relations to EPUB-WEB

(Some initial thoughts)

* The order of the parts within a package is not defined; specific subtypes may add additional constraints. For example, an EPUB-WEB could declare that the first part MUST be the overall metadata, including information like the current package file. The document uses the example of ``Link: <config.xml>; rel=describedBy`` construct to indicate the placement of a part describing the package as a whole; this pattern would work very well for EPUB-WEB. The order of the parts may also follow the "spine", i.e., the default reading order, followed by the auxiliary files.
* Each part can be a package by itself, i.e., recursive packaging is possible. Not sure whether this is useful for EPUB-WEB, but may be; one can think of separating the "top level" parts, appearing in the traditional set in the spine, and all the other files logically separated through a different package. However, that may lead to complication for fragment id-s, which may become fairly convoluted.
* We could propose to add a usage scenario into the packaging document; or should we provide one in the White Paper?



	