# NETMOD thread: "ypath early review"

Source: IETF NETMOD mail archive (https://mailarchive.ietf.org/arch/browse/netmod/). Bodies are copied from the archive's raw messages. Rob's reply omits the quoted copy of Kent's message, as noted. James's reply keeps Kent's text because his comments are interleaved with it.

Draft: draft-jgc-netmod-yang-path (ypath). Retrieved 9 Dec 2026.

---

## 1. Kent Watsen, 31 Aug 2026 (review)

Archive: https://mailarchive.ietf.org/arch/msg/netmod/PQ3dlpOQUhWkm8zcBPXP7kJukAg/

- **From:** Kent Watsen <kent+ietf@watsen.net>
- **Date:** Mon, 31 Aug 2026 17:43:36 +0000
- **Subject:** [netmod] ypath early review
- **Message-ID:** <010001a058eb6489-ea3dfb86-ecc5-415a-b3a0-19ef67f44a02-000000@email.amazonses.com>

### Body

```text
Hi James,

Thank you for writing draft-jgc-netmod-yang-path.  
Some comments below.

Kent // contributor



Overarching:
I appreciate and agree with the general motivation for this work.  For instance, I too sometimes get caught by the instance-identifier syntax, and I generally want the YANG modeling language to drop all references to XPath.
The title is "YANG Path", which sounds right, but the work is definitely not limited to YANG, as a great deal of the text focuses on filters, which would only ever appear in protocols.
I question why so much text regards filters.  How pervasive are filters?  It seems that only NETCONF subtree filters are considered.  Maybe filters should be deemphasized in deference to the list pagination work?
YPath seems to focus on three things: schema node refs, data node refs, and filters.  I somewhat wish the document's structure was organized along these lines.  That said, some sections are already partitioned into schema/instance parts, which has a similar effect, but that structure not uniform throughout
Filters appear to be a variation of an instance data path.  In fact, the ABNF has "filter-predicate = instance-predicate".  This goes to my point above regarding structuring the document by schema node refs, data node refs, and filters...
What is the plan for supporting expressions?  It would seem odd for YANG2 to say when/must are XPaths , except the path-component is a YPath.  I think this document should have a section called "YPath Expressions"
I wish that there was an Appendix (to be removed by RFC Ed) called "Relation to Existing Work" where it enumerates how ypath applies to:
YANG (leafref, instance-identifier, etc.)
NETCONF (subtree filter, xpath filter, list pagination, etc.)
RESTCONF (URLs, list pagination, etc.)
YANG Push (selections, etc.)
Anything else?
Related, I wish the body of the document would say nothing about any of those things, except YANG of course.
In sum, a simpler path syntax in YANG2 would be great, for leafref, instance-identifier, must, when


Major:
Section 1:
The text says:
"However, some have shortcomings for YANG module authors, tool implementers, and operators who need a single, generic, human-readable path format that can<snip/>
I wish this section could be expanded to better explain the issues.  I'm familiar with module-author issues.  For tool-implementors, I wonder if this work would actually complicate things.  For operators, how is it an issue at all, if a GUI hides the ugly bits, or are you thinking specifically about operator scripts?
The text says:
"Selection based on the contents of node values (other than list keys) is out of scope."
My concern is that I think "must" and "when" expressions commonly refer to leafs other than list keys.
Oh, maybe here the text refers to inner-nodes in a ypath?  If so, then it could to stated more clearly.
Section 3.1:
The text says:
"A specification that splits a path into a prefix and a sub-path MUST evaluate both parts together from the root"
When in practice would a path be split into a prefix-path and a sub-path?
Section 3.5:
The text says:
"Imports and includes do not change the namespace of YANG nodes"
which is true for groupings and enumerations, but not so for identities...
Section 3.10.1:
The text says:
"When enumerating schema paths, a path to a list entry MUST include all key names in brackets."
Why?  I assume is for consistency between schema/data ypaths, but it's very different and seemingly unnecessary...
Note that, in the schema tree, a "list" is effectively the same as a "container"
The text says:
"A path that uses the key name as a child segment is invalid."
but what if the ypath wants to reference a key leaf?  e.g., in a "leafref" expression?
Section 3.10.3:
The text says:
"A keyless list in instance data is refered to the same way"
What about using a positional index for a list without keys, per RFC 7950 Section 9.13?
Section 3.14:
This section (along with 3.15 and 3.16) is where the text becomes very filter-specific
The text says:
"If any key in a multi-key list uses a wildcard, all keys in that list entry MUST use wildcards"
Why is this?
Section 4:
The formal syntax only defines an absolute path form, which means it could never be used in must/when statements in groupings.

Minor:
Section 1.1:
The text says:
"convey path information in management protocol error reporting"
but this is the same as "identify specific nodes in YANG instance data" and so seems unneeded.
The text says: 
"This document defines the ypath format only. It does not specify how ypaths are carried on the wire, stored, or processed by a particular protocol such as NETCONF [RFC6241] or RESTCONF [RFC8040]."
Fine, but should the text provide guidance as to if/must/which additional specifications are needed?  [See my comment above regarding an Appendix section]
Section 3.2:
Should "module:identifier" be "module-identifier"?
The text says:
"It is also valid to provide the module name on every path segment."
but maybe we shouldn't allow this? 
Section 3.8:
The text says:
"When walking a schema tree to enumerate paths, implementations MUST emit a path segment for both the choice and case nodes."
What about for shorthand "case" statements, pre RFC 7950 Section 7.9.2
Section 3.10.2:
The text says:
"Key values that are numeric or boolean MAY appear without quotes"
what about the "decimal64" type?
Section 3.13
This section regards Action nodes, but it is unclear when actions need to be addressed.  
Schema or instance tree?
And, if they do need to be addressed, wouldn't "rpc" statements also need to be addressed?  
...and then, what about "notification" statements? 
Section 3.17:
This section is so unexpected.  Consider removing.

Nits:
Section 1:
OLD: such as when and must statements
NEW: such as "when" and "must" statements
Section 1.1:
The text says:
"Ypath is a string syntax for identifying locations in a YANG data tree."
Not just data tree, but schema tree also, right?
Section 3.9:
OLD: /ietf-routing:routing/control-plane-protocols/control-plane-protocol[type]/type
NEW: /ietf-routing:routing/control-plane-protocols/control-plane-protocol[name]/type
```

---

## 2. Rob Wilton, 21 Oct 2026 (reply)

Archive: https://mailarchive.ietf.org/arch/msg/netmod/HHMVkSJWQp7yCQi23WaDCcyaXsQ/

- **From:** "Rob Wilton (rwilton)" <rwilton@cisco.com>
- **Date:** Wed, 21 Oct 2026 14:25:43 +0000
- **Subject:** [netmod] Re: ypath early review
- **Message-ID:** <BL0PR11MB337979A53C80B2FDDBA0A744B59F2@BL0PR11MB3379.namprd11.prod.outlook.com>

### Body

```text
Hi James,

Yes, thank you for putting this together.  I know that we have discussed ypath in the context of YPush v2, and I think that what you have here is a great start and I would like to work with you on this.

I would like to put a dependency on this draft both for Yang Push v2 and also the YANG Packages work (it is needed to support schema-mounted packages).  These both have a requirement of wanting to identify a subtree of nodes, potentially with some level of filtering involved.

Hence, I'm hoping that we can convince the working group to quickly adopt this work, and hopefully also progress is fairly swiftly.

Regarding Kent's overarching questions and some other things that I think need more thought:

  *
Yes, we need to be clear about what is in scope here.
     *
E.g., I agree with Kent regarding expressions.  I think that things like Yang Push v2 and Yang Packages just need a simple expression to identify nodes, but I think that must/when require a more complete expression language.
     *
I think we potentially want to allow relative paths in some cases (e.g., if you ever want to use these for must/when style constraint statements then support for relative paths would be a key requirement)
     *
You have different paths in the schema tree vs the data tree.  I'm not sure whether we want that, or whether we should only specify it for the data tree (which would make it closer to how XPath is used in YANG).

I intend to go through the draft in more detail and give more detailed comments.

Kind regards,
Rob

[Quoted text of Kent Watsen's 31 Aug 2026 message omitted here; see the message above.]
```

---

## 3. James Cumming, 4 Dec 2026 (reply)

Archive: https://mailarchive.ietf.org/arch/msg/netmod/ssNmSqD5Oah0sBX9EMtNIL_H_2Q/

- **From:** "James Cumming (Nokia)" <james.cumming@nokia.com>
- **Date:** Fri, 4 Dec 2026 21:02:58 +0000
- **Subject:** [netmod] Re: ypath early review
- **Message-ID:** <SA3PR08MB54014810A2BAABAC332CFB7642FF4A2@SA3PR08MB540148.namprd08.prod.outlook.com>
- **In-Reply-To:** <010001a058eb6489-ea3dfb86-ecc5-415a-b3a0-19ef67f44a02-000000@email.amazonses.com>

### Body

```text
Hi Kent,

Sorry for the delayed response and thank you for your fairly extensive early review, much appreciated.

My comments inline.

The working copy can be found here: https://draft-jgc-netmod-yang-path.jgc.dev/draft-jgc-netmod-yang-path.html or https://github.com/jgcumming/draft-jgc-netmod-yang-path

Kind regards

James


________________________________
From: Kent Watsen <kent+ietf@watsen.net>

Overarching:

  *
I appreciate and agree with the general motivation for this work.  For instance, I too sometimes get caught by the instance-identifier syntax, and I generally want the YANG modeling language to drop all references to XPath.

[JGC: As a long term goal, I think we're aligned here]

  *
The title is "YANG Path", which sounds right, but the work is definitely not limited to YANG, as a great deal of the text focuses on filters, which would only ever appear in protocols.

[JGC: I believe this is a function of my choosing filter path as a name, really this is a selection path (and so I have renamed it for the next version).  It can be used in filters (imagine replacing a subtree-filter in NETCONF with a ypath selection path, but it can also be used to reference a set of nodes (rather than filtering out from a wider set).]

  *
I question why so much text regards filters.  How pervasive are filters?  It seems that only NETCONF subtree filters are considered.  Maybe filters should be deemphasized in deference to the list pagination work?

[JGC: Probably naming again, but one of the main use-cases is selecting a set of nodes (or filtering if you prefer) in protocols like YANG push v2.  I don't think this has any bearing on the list pagination work]

  *
YPath seems to focus on three things: schema node refs, data node refs, and filters.  I somewhat wish the document's structure was organized along these lines.  That said, some sections are already partitioned into schema/instance parts, which has a similar effect, but that structure not uniform throughout

[JGC: There were a few ways to slice this and they each had their disadvantages.  I picked the one that IMHO had the least issues]

  *
Filters appear to be a variation of an instance data path.  In fact, the ABNF has "filter-predicate = instance-predicate".  This goes to my point above regarding structuring the document by schema node refs, data node refs, and filters...

[JGC: Yes, perhaps selection path and instance path can be collapsed.  I will review.  It's important (at least to me) to not loose sight of the use-cases though]

  *
What is the plan for supporting expressions?  It would seem odd for YANG2 to say when/must are XPaths , except the path-component is a YPath.  I think this document should have a section called "YPath Expressions"

[JGC: I am purposely setting them as out-of-scope for this version of ypath as there are drafts that are looking to rely on it and so I'd like to accelerate it.  That said, the draft does not close the door on anything and it is extensible in future if required.  I have made this a little clearer in the upcoming -01 version]

  *
I wish that there was an Appendix (to be removed by RFC Ed) called "Relation to Existing Work" where it enumerates how ypath applies to:
     *
YANG (leafref, instance-identifier, etc.)
     *
NETCONF (subtree filter, xpath filter, list pagination, etc.)
     *
RESTCONF (URLs, list pagination, etc.)
     *
YANG Push (selections, etc.)
     *
Anything else?

[JGC: Good idea - I have added it in the -01.  Could you send me a note with how you see this relating to list pagination and RESTCONF though so I can capture this correctly]

  *
Related, I wish the body of the document would say nothing about any of those things, except YANG of course.
  *
In sum, a simpler path syntax in YANG2 would be great, for leafref, instance-identifier, must, when


Major:
Section 1:

  *
The text says:
     *
"However, some have shortcomings for YANG module authors, tool implementers, and operators who need a single, generic, human-readable path format that can<snip/>
     *
I wish this section could be expanded to better explain the issues.  I'm familiar with module-author issues.  For tool-implementors, I wonder if this work would actually complicate things.  For operators, how is it an issue at all, if a GUI hides the ugly bits, or are you thinking specifically about operator scripts?

[JGC: I understand your point here, however, as with your point about about your desire to keep a number of the protocol specific things out of the documents body, I also didn't want to focus the mind too much on a specific tooling issue as that may cause undue focus on a specific use-case]


  *
The text says:
     *
"Selection based on the contents of node values (other than list keys) is out of scope."
     *
My concern is that I think "must" and "when" expressions commonly refer to leafs other than list keys.
     *
Oh, maybe here the text refers to inner-nodes in a ypath?  If so, then it could to stated more clearly.

[JGC: I agree with you here, but for me this is part of a future extension that may have a more significant query language included.  I know I and some others have a desire to 'fast track' this as much as possible so I purposefully marked this as out-of-scope.]

Section 3.1:

  *
The text says:
     *
"A specification that splits a path into a prefix and a sub-path MUST evaluate both parts together from the root"
     *
When in practice would a path be split into a prefix-path and a sub-path?

[JGC: I think this is implementation specific.  IMHO, the only time is must and when statements if YANG-next chooses to use ypath after it is standardised.  I know others have a different view here.  In gNMI you can provide this split format for subscriptions to say based on prefix x, subscribe to sub-paths y and z]

Section 3.5:

  *
The text says:
     *
"Imports and includes do not change the namespace of YANG nodes"
     *
which is true for groupings and enumerations, but not so for identities...

[JGC: Well the value of an identity includes the NS but that would be out of scope here.  What would your preferred wording be here?]

Section 3.10.1:

  *
The text says:
     *
"When enumerating schema paths, a path to a list entry MUST include all key names in brackets."
     *
Why?  I assume is for consistency between schema/data ypaths, but it's very different and seemingly unnecessary...
     *
Note that, in the schema tree, a "list" is effectively the same as a "container"

[JGC: Consider a multi-key list.  The ypath format would have this /list[key1][key2].  I purposeful did not use the /list/key1/key2 format as this a) doesn't follow yang well and b) does not yield a direct translation to json_ietf]


  *
The text says:
     *
"A path that uses the key name as a child segment is invalid."
     *
but what if the ypath wants to reference a key leaf?  e.g., in a "leafref" expression?

[JGC: See my comment above.  Your use-case isn't blocked by this]

Section 3.10.3:

  *
The text says:
     *
"A keyless list in instance data is refered to the same way"
     *
What about using a positional index for a list without keys, per RFC 7950 Section 9.13?

[JGC: You would propose an additional item in a selection path here in addition to wildcards and sets being a positional index in a list.  This might be useful.  Do you have an example use-case and a proposal for how that might look?]

Section 3.14:

  *
This section (along with 3.15 and 3.16) is where the text becomes very filter-specific
     *
The text says:
     *
"If any key in a multi-key list uses a wildcard, all keys in that list entry MUST use wildcards"
     *
Why is this?

[JGC: Upon further review I think you're right here - I've changed the draft to allow this.  Thanks]

Section 4:

  *
The formal syntax only defines an absolute path form, which means it could never be used in must/when statements in groupings.

Minor:
Section 1.1:

  *
The text says:
     *
"convey path information in management protocol error reporting"
     *
but this is the same as "identify specific nodes in YANG instance data" and so seems unneeded.

[JGC: This is IMHO future-looking.  error-path is reported in NETCONF today as an xpath, in future in NETCONF-next it could be reported as a ypath]

  *
The text says:
     *
"This document defines the ypath format only. It does not specify how ypaths are carried on the wire, stored, or processed by a particular protocol such as NETCONF [RFC6241] or RESTCONF [RFC8040]."
     *
Fine, but should the text provide guidance as to if/must/which additional specifications are needed?  [See my comment above regarding an Appendix section]

[JGC: Partially understood - The appendix has been added in the -01 version]

Section 3.2:

  *
Should "module:identifier" be "module-identifier"?
  *
The text says:
     *
"It is also valid to provide the module name on every path segment."
     *
but maybe we shouldn't allow this?

[JGC: No, module:identifier is correct.  I don't see any harm in allowing it to be specified on each element.  It's good programming practice to be explicit too so this fits with that.]

Section 3.8:

  *
The text says:
     *
"When walking a schema tree to enumerate paths, implementations MUST emit a path segment for both the choice and case nodes."
     *
What about for shorthand "case" statements, pre RFC 7950 Section 7.9.2

[JGC: Thanks - I hadn't covered this - It is now covered]

Section 3.10.2:

  *
The text says:
     *
"Key values that are numeric or boolean MAY appear without quotes"
     *
what about the "decimal64" type?

[JGC: Thanks - I missed this]

Section 3.13

  *
This section regards Action nodes, but it is unclear when actions need to be addressed.
     *
Schema or instance tree?
  *
And, if they do need to be addressed, wouldn't "rpc" statements also need to be addressed?
     *
...and then, what about "notification" statements?

[JGC: Actions do need to be addressed because you can directly reference them.  Additional input and output statements of actions require special handling covered by the draft.  I don't see a need to cover RPCs]

Section 3.17:

  *
This section is so unexpected.  Consider removing.

[JGC: I'd rather keep it in until we have other feedback.  It demonstrates clearly how simply ypath can relate to common encodings and how one can example a ypath into a data structure easily]

Nits:
Section 1:
OLD: such as when and must statements
NEW: such as "when" and "must" statements

[JGC: These are actually when and must with backticks so they show up as code in the HTML version but the IETF tooling squashes them in the TXT version]

Section 1.1:

  *
The text says:
     *
"Ypath is a string syntax for identifying locations in a YANG data tree."
     *
Not just data tree, but schema tree also, right?

[JGC: Removed "data"]

Section 3.9:

  *
OLD: /ietf-routing:routing/control-plane-protocols/control-plane-protocol[type]/type
  *
NEW: /ietf-routing:routing/control-plane-protocols/control-plane-protocol[name]/type

[JGC: Fixed]
```
