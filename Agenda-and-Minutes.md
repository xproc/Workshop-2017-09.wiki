# Agenda

* Status update
* [Diagnostics](https://github.com/xproc/3.0-specification/labels/diagnostics)
* [Rename `p:input` `p:with-input`](https://github.com/xproc/3.0-specification/issues/106) when it’s used for a connection. [For an example please see this page](https://github.com/xproc/Workshop-2017-09/wiki/Renaming-p:input-to-p:with-input-for-port-connections).
* Representation of non-XML documents (please read the section about [proxy documents](http://spec.xproc.org/master/head/xproc30/#proxy-documents) as it is an attempt to specify what we discussed at the [2017-06 FTF meeting](https://github.com/xproc/Workshop-2017-06/wiki/Minutes))
* Dynamic evaluation (the proposed [`p:run`](https://github.com/xproc/3.0-specification/issues/97) step)
* [User-defined functions](https://github.com/xproc/3.0-specification/labels/user-defined-functions)
* Semantics of text value templates: Should we adopt the XSLT-style of tvts, where everything is converted to a text node or should we follow the proposal in the current version of the specs to allow node (via variables) to be inserted in tvts?
* Selected issues from other categories, in particular [core spec](https://github.com/xproc/3.0-specification/labels/core-spec) issues and [issues that apply to multiple steps](https://github.com/xproc/3.0-specification/labels/crosscutting-steps).  
* Step library (see the [`atomic-step` category](https://github.com/xproc/3.0-specification/labels/atomic-step) and the 2017-06 minutes mentioned above)
* Schedule for next XProc workshop before XML Prague? (Thanks to Jirka we will have a room for Feb. 6th and 7th 2018.)

## Participants

* Achim Berndzen (AB)
* Gioele Barabucci (GBa)
* Erik Siegel (ES)
* Ari Nordström (AN), Chair of the W3C [XProc Next Community Group](https://www.w3.org/community/xproc-next/)
* Geert Bormans (GBo)
* Martin Kraetke (MK)
* Hans Hübner (HH)
* Gerrit Imsieke (GI)
* David Maus (DM)
* Norman Walsh (NDW)

# Minutes

* Filed [#136](https://github.com/xproc/3.0-specification/issues/136) as requested by GBa

## Diagnostics

* Briefly discussed diagnostics. Some new points re debugging:
  * GBa, HH: Maybe have a pipeline-independent option that will specify which ports’ input and output will be written to disk
  * GI: If the storage path depends on the name/type/base URI/…, you also have to include iteration position in the path when looping
  * AB: Jostein made a similar proposal some time
  * GI: Maybe each pipeline should have a special port for debugging configuration?
  * DM: Probably doesn’t belong into the core sped
  * HH: Error (executed step) locator is crucial
  * GBa: 3 different things: 1. Where did an error happen (line?). 2. How did I get there (stack trace). 3. ?
  * AB, ES: XPath location in the pipeline minimum location information
  * Maybe add `xml:id`s to steps in order to have locators (as tuples of pipeline types and IDs/XPaths, or multiple of these tuples for an execution path on the stack trace) also for dynamic evaluation
  * AB: Do we have to specify error attributes and stack trace language?
  * GBo: Use injection (and then dynamic execution) for additional validation and logging
  * Maybe exclude it from the core spec and have a distinct specification for injection (AB: If the processor is message based, intercepting messages is easy)

Agreement to put injection and execution path location into a different spec.

GBa: In the meantime, I’d ask implementers to add an implementation-specific option so that I can just dump everything that appears on every port into files (maybe as a stack trace / “execution plan” whose items link to the files that the processor stores in the file system)

## `p:with-input`

Consensus to [change `p:input` into `p:with-input`](https://github.com/xproc/3.0-specification/issues/106) when used for connections.

## Proxy Documents

* Proposal perceived as inelegant or arbitrary by some
* GI argues that this is partly due to circumstances (XML vs. non-XML docs, XPath as expression language, `p:…()` functions may not be evaluated by steps – the `p:split-sequence` problem).
* Proposal (NDW): Instead of letting magic (primary input/output of the processing step is specified to be XML) decide when to process a proxy document as XML or not, have an explicit compound step that accepts any XML or non-XML document, provides a basic XML representation of the document properties and that emits whatever author produces when manipulating this XML, re-attaching any identifiable change to metadata from this XML representation back to the original document. Document properties will be updated from `/c:document-properties/my:prop`, where the property `my:prop` will be an atomic value (maybe as per an `xsi:type` annotation) or an XML structure, depending on whether its content is flat or not. As a prerequisite:

* Change document properties to map QName → XDM item

* Updating then `content-type` property might be flagged as an error. Use `p:cast-content-type` for it.

* The split-sequence issue can be solved with for-each with different output baskets (no requirement any more to have the same output ports in each branch of a p:choose within the p:for-each)

## `p:finally`

* allow arbitrary outputs (will be added to the outputs of the containing `p:try`)
* maybe the catch error port as error input port?


## `p:filter` / AVTs for XPath-constructing attributes

* Permit AVTs for `@select` for building XPath expressions?
* Same for `p:string-replace/@replace`?
* Someone needs to identify all candidates for attributes that are AVTs

## User-defined functions

There should be instructions to import at least XQuery and XSLT functions. 

Maybe a commercial Saxon is necessary for implementations that use Saxon. 

Question: Make support implementation-defined (“I support only import of XSLT”, for example)?

ES: What happens with global variables when the library is loaded?

NDW: Whatever is supplied as value when it is loaded (during static analysis phase).



## `p:run`

HH: Rename it `p:eval`, in line with everyone else’s naming conventions for these things. Agreement.

Runs in its own context; does not inherit any environment except for the documents and options passed to it.

Agreement that the interface (port / option signature) needs to be specified in advance. This prevents us from inventing output ports as we go within the dynamically created. 

NDW: Maybe introduce an option `all-ports-declared="input|output|both true|false"`.

Dynamic error if it reads an input that wasn’t specified. Dynamic error if it doesn’t provide an output port that was specified...

Otherwise, see the discussion at https://github.com/xproc/3.0-specification/issues/97

## `@use-when` evaluated statically?

[Add static to variable declarations](https://github.com/xproc/3.0-specification/issues/138)

Align with XSLT (underscore?)

## Semantics of text value templates

* Consensus to not restrict to creating strings/text, but also to enable creating structures (and see whether it creates problems or is too confusing)

## `core-spec` issues

* [#136 Change implicit primary port behavior for p:pipeline](https://github.com/xproc/3.0-specification/issues/136): Almost consensus, need to agree on a name for `p:declare-step`
* [#135 User-defined functions per p:variable?](https://github.com/xproc/3.0-specification/issues/135): More analysis necessary. Maybe make support of function items optional.
* [#132 Do we want to bring p:data back?](https://github.com/xproc/3.0-specification/issues/132): Consensus to use `<p:document override-content-type"…"/>` and see how it works in practice
* [#112 What is an XSLTMatchPattern in 3.0?](https://github.com/xproc/3.0-specification/issues/112) see last comments
* [#128 try-catch-finally](https://github.com/xproc/3.0-specification/issues/128) accepted without discussion
* [#111 Document the difference between step-evaluated and pipeline-evaluated expressions](https://github.com/xproc/3.0-specification/issues/111): add note
* [#104 Think about more implicit connections](https://github.com/xproc/3.0-specification/issues/104) declined (too complicated, limited use)
* [#100 Specify function names/signatures and default result representations for invocations from XDM-compliant environments](https://github.com/xproc/3.0-specification/issues/100): postpone, and exclude it from the core spec
* [#93 content-type attribute on p:output](https://github.com/xproc/3.0-specification/issues/93) see comments

