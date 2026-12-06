---
layout: post
title: "Parsing Large XML Files with Python"
date: 2016-10-07
comments: true
tags: [Python, Data Science]
---

While learning data science, I needed a way to process XML documents without first reading the entire file into memory. Python's `xml.etree.ElementTree.iterparse()` provides an incremental parser that yields events and elements as it reads the input.

## Parse elements as they finish

The example below processes each `<record>` after its closing tag. At an `end` event, the element's contents are available to read.

```python
import xml.etree.ElementTree as ET

for event, elem in ET.iterparse("filename.xml", events=("end",)):
    if elem.tag == "record":
        record_id = elem.get("id")
        # Read the record's text or child elements here.
        elem.clear()
```

`iterparse()` can report `start` and `end` events, among others. A `start` event marks the opening of an element; an `end` event marks its close. For extracting a completed record, handling the `end` event is usually the useful point.

`elem.tag` is the element's tag name. `elem.get("id")` reads an attribute named `id`; child elements are accessed through the element's children, for example `elem.find("name")`.

## Keep memory use manageable

Calling `elem.clear()` after processing a record discards its attributes, text, and children. This can reduce memory use when the document contains many similarly structured records. The exact memory behavior depends on the XML structure and what the program retains.

For a fuller example, see the [XML parser in my RSS Reader project][2]. The current Python documentation has more detail on [`iterparse()`][1].

[1]: https://docs.python.org/3/library/xml.etree.elementtree.html#xml.etree.ElementTree.iterparse
[2]: https://github.com/Ray-Young/RSS-Reader/blob/master/src/python/ParseHugeXML.py
