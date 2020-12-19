### **💡IMPORTANT: Before reading this page, make sure you have:**
1. Python and an IDE (preferably [PyCharm](https://www.jetbrains.com/pycharm/download/)) installed on your machine.
2. cloned `dictionary` repository.  
 `git clone https://github.com/petermr/dictionary`
## Schematron - What is it?

[Schematron](https://schematron.com/) is a rule-based programming language for making assertions about the presence or absence of patterns in XML trees. We use Schematron to validate our dictionaries, which are also in the `.xml` format.   

Luckily, we don't have to download any extra software to use Schematron. All we have to do is to write an `import` command at the beginning of our code (which is already done). You also don't need to know the codes in `XPath`, too.  

If you want to familiarize yourself with the language a little more, you can go through an example, [here](https://www.xml.com/pub/a/2003/11/12/schematron.html).  


## How we use Schematron
Essentially, we are writing a set of rules with which the dictionaries comply. This is very much similar to validating dictionaries using `XSD schema`. 

Here is a gist of Schematron code written:
```
<schema xmlns="http://purl.oclc.org/dsdl/schematron">
    <pattern>
      <rule context="dictionary">
        <assert test="@title">dictionary must have a title</assert>
        <assert test="count(entry)&gt;0">dictionary must have atleast one entry</assert>
 
      </rule>
      <rule context='entry'>
          <assert test="count(@wikidataURL)&gt;0">Every entry must have a wikidataURL</assert>
          <assert test="count(@description)&gt;0">Every entry must have description</assert>
          <assert test="count(@name)&gt;0">Every entry must have name</assert>
          <assert test="count(@term)&gt;0">Every entry must have term</assert>
          <assert test="count(@wikidataID)&gt;0">Every entry must have wikidataID</assert>
          <assert test="count(@synonym)&gt;0">Every entry must have a synonym</assert>

      </rule>
      </pattern>
</schema>
```
As you can already tell, this is fairly intuitive and easy to understand. We have defined a set of rules that our dictionaries should comply with. The above snippet of the code means that every dictionary must have:
1. Title
2. At least one entry
3. Each entry should have a wikidataURL, description, name, term, wikidataID. 

## How to run it?
https://github.com/petermr/dictionary/tree/main/pyamidict/pyamidict/resources
- Assuming that you have cloned the `dictionary` repository and installed `PyCharm`, you can open `pyamidict`(https://github.com/petermr/dictionary/tree/main/pyamidict/) as a project in `PyCharm`. 
- Once done, navigate to `resources` where you'll find `openvirusschematron.xml`(https://github.com/petermr/dictionary/blob/main/pyamidict/pyamidict/resources/openvirusschematron.xml). We have already written some rules (the snippet that you saw in the earlier section), so you don't have to build anything from scratch. 
- You can add more rules, to the existing ones. More about it, in the [later section](https://github.com/petermr/dictionary/wiki/Schematron:-A-tool-to-validate-dictionaries#suggesting-rules).
- Now, you'll have to run `schemetron_test.py`(https://github.com/petermr/dictionary/blob/main/pyamidict/pyamidict/resources/schematron_test.py) by changing the name of the dictionary to the intended dictionary name(highlighted in yellow, in the image). 
![image](https://user-images.githubusercontent.com/70576776/102680709-be881080-41e0-11eb-886c-1733045c5759.png)
- The dictionaries that are being validated are from openvirus202011 directory. Make sure that the dictionary that is being specified is the latest one. 
## Validating dictionaries
As of now, none of the dictionaries is valid. That's because there are some inconsistencies in how we have chosen to create these dictionaries. Therefore, we need to:
1. Modify dictionaries
2. Add/Delete rules
## Suggesting Rules
If your dictionary fails to validate, that means that it doesn't comply with the set of rules we've defined in Schematron. In that case, you can suggest addition or deletion of rules- in human-readable form- here. We will add/delete those rules from the existing `openvirusschematron.xml` document. Bear in mind, the rules can only come in three forms:
1. Must be
2. Maybe
3. Must not be
```
Make your suggestions here
```



