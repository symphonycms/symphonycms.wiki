# Versioning API

## Purpose
To provide an API that will allow Symphony to manage versions of content. Whether this will be integrated into the core, or provided as an extension is to be decided (along with the majority of this spec!).

## When
This is being investigated for possible inclusion in Symphony 2.4 (Q2 2012), however if it is possible to be done earlier, effort will be made to include it as soon as possible.

## Research
* Have a dig around! How is this being done elsewhere in the webverse?
* What are some unique things to Symphony that will make this easier/harder?

## Things to consider

* The API should be seamless, fields should not have to do anything (or very little) to work with the Versioning API 
* How the API should treat related content, ie. Select Box Link, Subsection Manager
* The common use case of Moderation, eg. 'draft', 'published' article
* Content that is not stored in the database such as files
* Section changes between versions

## Dump pad
* `.git` has the concept of commits where one commit is a collection of things. This may be similar to Symphony where things are Entries. So a particular commit may actually be the state of multiple entries.
* Ideally Versioning will be able to be leveraged in a similar way for Multilingual content, effectively killing two birds (large eagles more like it), with one stone