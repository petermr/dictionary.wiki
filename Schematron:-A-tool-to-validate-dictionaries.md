**💡IMPORTANT: Before reading this page, make sure you have Python and an IDE (preferably [PyCharm](https://www.jetbrains.com/pycharm/download/)) installed on your machine.** 
## Schematron - What is it?

[Schematron](https://schematron.com/) is a rule-based programming language for making assertions about the presence or absence of patterns in XML trees. We use Schematron to validate our dictionaries, which are in `.xml` format.   

Luckily, we don't have to download anything extra software to use the language. All we have to do is to write an `import` command at the beginning of our code (which is already done). You also don't need to know the codes in `XPath`, too.  

If you wish to familiarize yourself with the language, you can go through an example, [here](https://www.xml.com/pub/a/2003/11/12/schematron.html).  


## How we use Schematron
Essentially, we are writing a set of rules with which the dictionaries comply. This is very much similar to validating dictionaries using `xsd schema`. 

Here is a gist of Schematron code written:

### How to run it?
https://github.com/petermr/dictionary/tree/main/pyamidict/pyamidict/resources
- Assuming that you have `PyCharm` installed, you can open `pyamidict` as a project. 
- Once done, navigate to `resources`, where you'll find `openvirusschematron.xml`. We have already written some rules, so you don't have to do anything from scratch. 
- This is how the Schematron looks like:
- You can add more rules, to the existing ones. 
- Now, you'll have to run `schemetron_test.py` by changing the name of the dictionary either from PyCharm or from the command line. 
- The dictionaries that are being validated are from openvirus20201109 directory. Make sure that the dictionary that is being specified is the latest one. 
### Validate dictionary
As of now, none of the dictionaries is valid. Your dictionary will most likely fail, and that's expected. 
### Additional Rules:
If your dictionary fails to validate, that means that it doesn't comply with the set of rules defined in Schematron. In that case, you can suggest addition or deletion of rules- in human-readable form- here. We will add/delete those rules from the existing `.xml` document. Bear in mind, the rules can only be in three forms:
1. Must be
2. Maybe
3. Must not be




