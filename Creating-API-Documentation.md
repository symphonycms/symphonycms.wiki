The [Symphony 2 API documentation](http://symphony-cms.com/learn/api/2.2.1/) is generated from two separate parsers, one for PHP and another for JavaScript. Both result in almost identical XML, which is parsed by the API explorer page on the Symphony website.

Follow these steps to produce API documentation.

### 1. Install Symphony

Ensure you have a working version of Symphony installed on your machine. For the purpose of this example let's assume it is located at

    /Users/nickdunn/Sites/symphony-2

### 2. Create PHP documentation

The PHP files are documented with the [PHPDoc syntax](http://manual.phpdoc.org/HTMLSmartyConverter/HandS/phpDocumentor/tutorial_tags.pkg.html). There are various PHPDoc parsers, the most accessible at the time of choosing was [PHPDoctor](http://peej.github.com/phpdoctor/).

Download the customised PHPDoctor build which includes the `symphony_xml` doclet (templates).

    cd ~/Sites
    git clone git@github.com:symphonycms/symphony-phpdoc.git

(This is not a fork from the `phpdoctor` Github repository because some minor customisations/fixes were required.)

Modify the `symphony.ini` config file:

* `ignore` contains core files that should not be documented. Modify this if Symphony's file structure changes
* `source_path` is the full path to your Symphony installation (e.g. `/Users/nickdunn/Sites/symphony-2`)

Run PHPDoc using the `symphony` config file:

    cd ~/Sites/symphony-phpdoc
    php phpdoc.php symphony.ini

The generated XML files will be created in a directory named `_doc` inside the Symphony installation directory e.g.:

    /Users/nickdunn/Sites/symphony-2/_docs

### 3. Create the JavaScript documentation

JavaScript files are documented with the [JSDoc syntax](http://en.wikipedia.org/wiki/JSDoc) and are parsed using the [JSDoc Toolkit](http://code.google.com/p/jsdoc-toolkit/).

Download the customised JSDoc Toolkit build which includes the `symphony_xml` doclet (templates).

    cd ~/Sites
    git clone git@github.com:symphonycms/symphony-jsdoc.git

Modify the `conf/symphony.conf` config file:

* `_` is an array of JavaScript files to parse, should use the full path to your Symphony installation directory
* `d` is the output directory (your Symphony installation directory with `/_docs` appended

Run JSDoc with the config file:

    cd ~/Sites/symphony-jsdoc
    java -jar jsrun.jar app/run.js -c=conf/symphony.conf

The generated XML files will be created in a directory named `assets` within the `_docs` directory created during the creation of the PHP docs.

### 4. Upload XML to the Symphony CMS website

Copy the `_docs` directory from the Symphony installation directory to the Symphony site to the following location:

    symphony-cms.com/workspace/api/:version

Where `version` is the `_docs` folder renamed to the match the version number of the installation you just parsed (e.g. `2.2.1`). The dynamic XML data sources should do the rest once their caches have expired.

### 5. Kettle's boiled

Better go make a brew.