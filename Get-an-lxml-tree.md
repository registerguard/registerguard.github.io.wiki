```python
>>> from lxml import objectify, etree

xml='''<?xml version="1.0" encoding="UTF-8"?>
<?DTI version="1.0"?><DTGroup xmlns:dti="http://www.dtint.com/2006/Turin">
  <DTStory>
    <DTElement xmlns="http://www.dtint.com/2006/Turin" xmlns:x="adobe:ns:meta/" type_name="Headline" type="1" DTElementID="51838082" honorTypography="false">
      <text-nostyling>AP NewsAlert</text-nostyling>
    </DTElement>
    <DTElement xmlns="http://www.dtint.com/2006/Turin" xmlns:x="adobe:ns:meta/" type_name="Text" type="3" DTElementID="35621175" honorTypography="true">
      <text-nostyling>AP-US\u2014APNewsAlert,14<p/>AP NewsAlert<p/>FORT HOOD, Texas \u2014 Lawyer: Soldier accused in Fort Hood shooting rampage seems intent on receiving death sentence.</text-nostyling>
    </DTElement>
  </DTStory>
</DTGroup>
'''

>>> root = objectify.fromstring(xml)
>>> print(objectify.dump(root))

DTGroup = None [ObjectifiedElement]
    DTStory = None [ObjectifiedElement]
        {http://www.dtint.com/2006/Turin}DTElement = None [ObjectifiedElement]
          * type_name = 'Headline'
          * type = '1'
          * DTElementID = '51838082'
          * honorTypography = 'false'
            {http://www.dtint.com/2006/Turin}text-nostyling = 'AP NewsAlert' [StringElement]
        {http://www.dtint.com/2006/Turin}DTElement = None [ObjectifiedElement]
          * type_name = 'Text'
          * type = '3'
          * DTElementID = '35621175'
          * honorTypography = 'true'
            {http://www.dtint.com/2006/Turin}text-nostyling = 'AP-US\\u2014APNewsAlert,14' [ObjectifiedElement]
                {http://www.dtint.com/2006/Turin}p = u'' [StringElement]
                {http://www.dtint.com/2006/Turin}p = u'' [StringElement]

Another example from a text file (rather than a string):

>>> from lxml import objectify
>>> doc = objectify.parse(“feed_2012 … 
>>> tree = doc.getroot()
>>> print (objectify.dump(tree))
```