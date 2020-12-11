@ambreenH and @ayushGarg have agreed to collaborate on a Unit Test system for our software development. This is probably a case of finding the most recent, stable, infrastructures and the best naming scheme.

## Specification 
* https://docs.python.org/3/library/unittest.html . This is a bit heavy to read, but it's what we need to conform to.
* <s>https://www.freecodecamp.org/news/learning-to-test-with-python-997ace2d8abe/ 5 min . This shows the iterative approach and some simple tests. It shows how the initial code is designed to fail (often because it's missing or empty) and then code is added.
NOTE: This garbles the Python so the lines feeds are destroyed.</s>
* a bit more detailed narrative https://rubikscode.net/2019/03/04/test-driven-development-tdd-with-python/ . May give some idea about classes and methods
* https://realpython.com/courses/test-driven-development-pytest/ 5 min is a good introduction to the style and architecture, but the later modules cost money so we'll skip.

## Dictionary Editor

We'll communally build a dictionary editor. This will be a medium effort but we've got 6 people including me. We'll assume most of you don't know any Python so we'll learn as we go. We'll transfer this to the dictionary editor project later. Here I'll show some sample requirements. 
**You can all add to these!**

### validating dictionary
Here are a a number of requirements for a valid dictionary. We'll work out how to code them later:
#### readDictionary
```
Dictionary Dictionary.readDictionary(pathname)

```
**Description**: read an existing dictionary and return an instance of class Dictionary.
**Note**: at this stage we haven't defined what `Dictionary` is or does. The Tests will help us determine that!
##### failing tests
* fails: if pathname is None should raise an Exception
* fails: if pathname does not exist raises and Exception
* fails: if pathname is a directory raise Exception
* fails: if pathname is not an XML file raise exception
* succeeds: returns a Dictionary object

#### <dictionary> attributes
```
Element dictionary.getRoot()
```
##### failing tests
* fails: root name must be `dictionary`
* fails: root must have `title` attribute with value = pathname.basename (i.e. without extension)
* fails: root must have at least 1 `metadata` child element
* fails: root must have at least 1 `entry` child element
* fails: root must not have any other child elements than `metadata` and `entry` (and the obsolete `desc`)

Let's start with that...

### duplicates (@ShweataNHegde) (https://github.com/petermr/dictionary/issues/3)
Large dictionaries like organization and disease have entries which are duplicates. By duplicates, I mean that the entries have the same Wikidata ID but differ in Crossref ID or ICD-10 codes. So, we will need to merge two or more entries with same Wikidata Id into one entry. 
Steps would be:
1. Locate the dictionary
2. Read the entries of the dictionary
3. Identify two or more entries with same Wikidata Id
4. Merge them into one entry retaining the differences (like crossrefId and ICD codes). 
5. Check and Validate after making changes.     
A potential solution? https://github.com/petermr/dictionary/discussions/16


PLEASE ADD MORE CONSTRAINTS HERE!

