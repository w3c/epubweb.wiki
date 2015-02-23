These are just some of the notes while reading the [live packaging document](http://w3ctag.github.io/packaging-on-the-web/), i.e., editor’s draft of the the [First Public Working Draft](http://www.w3.org/TR/2015/WD-web-packaging-20150115/) edited by Jeni and published by the WebApps WG. The [“real” spec](http://w3ctag.github.io/packaging-on-the-web/#streamable-package-format) is part of the document, defining what it now calls a “Streamable Package Format”.

## Initial notes from the spec

### Package format
(See the [spec](http://w3ctag.github.io/packaging-on-the-web/#streamable-package-format))

The format is consistent with [multipart media types](http://tools.ietf.org/html/rfc2046#section-5.1) but not defined as a multipart-* subtype (minor differences in requirements). It has its own media type: ``application/package`` (i.e., an EPUB-WEB could be something like ``application/epub+package``). Some details:

* There is an (optional) overall package header at the beginning of the file, compatible with an HTTP response header, i.e., compatible with [RFC2616](https://tools.ietf.org/html/rfc2616)
    * *Note:* The HTTP headers offer a rich set of possibilities, well understood (obviously) by the Web tools. Using those for some types of metadata in EPUB-WEB is certainly a big plus. For example, the ``Link`` header can be used to link parts among themselves, like a set of HTML files that follow a logical order.
* Each constituents “parts” are separated by a special boundary string
* Each part has a header following the same HTTP response header syntax, followed by CRLF, followed by the “payload”. The header contains the media type for the payload (among other things)
* Each payload can be a binary file; i.e., if necessary, a constituent can be compressed individually with, say, ``gzip``
* There may be a ``Content-Location`` header for the full package that refers to the “origin” of the package. 
* Each part’s header MUST include a ``Content-Location`` header, a relative URI with the the location of the package as a base. 
    * *Note:* From the spec: “The URL provided by the Content-Location header MUST be a relative URL and MUST NOT be a scheme-relative URL. The URL is resolved using a base URL that is the location of the package.”
* A package may contain another package as a body part.
* Two body parts may share the same ``Content-Location`` header, if some other header(s) differ. Eg, one can have content negotiation (on media type or on language, for example) ”built-in” the package.
    * *Note:* if two parts differ on, say, language, the spec requires to use the ``Vary`` HTTP header to describe this fact; this makes following and grouping the parts easier


### Fragment Identifier
(See the [spec](http://w3ctag.github.io/packaging-on-the-web/#fragment-identifiers))

There is separate definition for a fragment identifier for a package. A fragment is  one or more ``param=value`` pairs, separated by semi-colons. The overall idea is:

1. define a set of “candidate” parts within the package (listing a set of possible URL-s, for example)
1. choose among the candidates using some filters (essentially content negotiations based on ``type`` or ``lang``). If several candidates are found, the first in the sequence is used (*i.e., the order of parts within a package may be important*)
1. use a fragment as defined for that specific media type.

In more details, the parameters may be:

1. For the first step, i.e., setting up candidates
    * ``url``: relative URL to identify a *sequence* of “candidate parts” (e.g., when the same ``Content-Location`` is reused for several parts)
    * ``rel``: "the package header is examined for ``Link`` headers whose ``rel`` parameter is equal to the ``rel`` parameter, to identify, again, a *sequence* of "candidate parts
    * the usage of ``url`` and ``real`` are mutually exclusive
1. For the second step, i.e., filter
  * ``type``: a media type that filters the candidate set
  * ``lang``: a language tag that filters the candidate set
2. For third step, i.e., fragments
  * ``fragment``: is a fragment id in the syntax defined for the media type of the final part (if the usage of ``type`` and ``lang`` does not filter down to one part, the first one in the sequence is used)


Examples for fragment ids (from the document):
* ``http://example.org/downloads/spending.pack#rel=describedby;type=application/ld+json`` when the metadata for the package is available in different formats, then choose JSON-LD
* ``http://example.org/downloads/editor.pack#url=/root.html;fragment=colophon`` a URI that leads to ``http://example.org/root.html#colophon`` (That seems to depend on the ``scope`` attribute of the link header, see below...)
* ``http://example.org/downloads/editor.pack#url=/root.svg;fragment=svgView(viewBox(0,200,1000,1000))`` a URI that leads to ``http://example.org/root.svg#svgView(viewBox(0,200,1000,1000))``
	

### ``Package`` link relation
(See the [spec](http://w3ctag.github.io/packaging-on-the-web/#package-link-relation))

A new link relation to be used with an HTML ``<link>`` element or a ``Link:`` HTTP response header. This means that, when getting to a particular page, a package aware user agent may download (and cache) the whole package in one request and, from that point on, would resolve relative URI-s to the original page by getting the content from the (downloaded) package. The presense of the ``Content-Location`` header assigned to each part makes this possible.

The ``rel`` may also have an additional ``scope``: “...package scope, which is a URL. Applications can use this as a hint that indicates that any resources whose URL starts with the package scope can be found within the package.” E.g., if one downloads from ``http://example.org/book.html`` and the HTTP response header includes

    Link: </book.epubw>; rel=package; type=application/epub+package; scope="thebook/"

then the resources in the ``http://example.org/book.epubw`` would contain all resources of the form ``http://example.org/thebook/``, i.e., it would "position" the content of the package. This is an extra hint beyond the analysis of the package content itself.

## Relations to EPUB-WEB
(Some initial thoughts)

* In many respect, the package is a package of a Web site. The fact that the package may have a ``Content-Location`` header, and each part have that header, too, means that all URL-s whose content is in the package, can be dereferenced locally easily. The “package of a Web site” is very much what an EPUB-WEB document is meant to be…
* The usage of the ``Link`` header in the various packages, as well as the package header itself, may be used to define a default display order of content, e.g., of HTML pages. I.e., the ``spine`` of a book can be encoded in the response headers.
* The combination of a package and a ``package`` link relation gives a clear “starting point” to the access of an EPUB-WEB instance. If that document has a URI that dereferences to some page, that page (or the HTTP response header when accessing that page) may refer to the book somewhere on the Web (or the local file system) quite smoothly.
* I think it is important to note that a package (i.e., and EPUB-WEB document) would “inherit” from the current content negotiation techniques on the Web. For multilingual books, or adaptation by media types, that may be interesting. 
    * I am not sure whether content negotiations would cover other means, i.e., display content or similar, or whether those would fall back on CSS.
* The fragment identifier approach may replace CFI. It has to be investigated what further mechanism would still be necessary in practice, though, e.g., in fragment identifiers within an HTML file. Other, existing mechanisms and developments in that area could be “inherited”, though, i.e., we could avoid reinventing the wheel.
* The whole package approach is deeply rooted in HTTP and, therefore, HTTP URI-s. It is not clear at this moment what the best way is to incorporate non-HTTP URI-s for EPUB-WEB documents (e.g., ISBN-s, etc). 
  * A related question is how to differentiate between a URI that is on the Web at large and from a URI identifying my own book on my system. (after all, a ``file:`` is *not* an HTTP URL, strictly speaking). Does it mean that package must be changed to adapt the ``Content-Location`` of the package? 
  * *Note:* these types of questions are, for me, some of the stickiest points to solve 
* The order and content of the parts within a package is not defined. Specific subtypes may add additional constraints. E.g., an EPUB-WEB specification may requier that the first part should be some sort of a manifest.
   * See, for example, the [experimental Moby Dick EPUB-WEB document](https://lists.w3.org/Archives/Public/www-archive/2015Feb/att-0007/mobydick.pack.zip), as produced by Dave Cramer, which has the ``Link <manifest.json>; rel=describedby`` as part of the package header, referring to a simply manifest. An EPUB-WEB instance may also impose another order on constituents. 



	