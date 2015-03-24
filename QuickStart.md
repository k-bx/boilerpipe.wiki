## Installation

1. Get a binary and optionally also the source tarball from the [FIXME:Downloads page](https://code.google.com/p/boilerpipe/downloads/list)
2. Extract the files somewhere

    tar xvzf boilerpipe-VERSION-bin.tar.gz
    tar xvzf boilerpipe-VERSION-src.tar.gz

3. Add boilerpipe-VERSION.jar, nekohtml-1.9.13.jar and xerces-2.9.1.jar to your Java classpath (these jar files are included in the binary tarball). 

(Whereas VERSION needs to be replaced by boilerpipe's version number, e.g. 1.0.3). 

## Usage

Once you have boilerpipe on your classpath, extracting the "main" content from a Web page is really simple:

```java
URL url = new URL("http://www.example.com/some-location/index.html");
// NOTE: Use ArticleExtractor unless DefaultExtractor gives better results for you
String text = ArticleExtractor.INSTANCE.getText(url);
```

Please also have a look at the [demo classes](../tree/master/boilerpipe-core/src/demo/de/l3s/boilerpipe/demo).

Even though there is a [DefaultExtractor](../tree/master/boilerpipe-core/src/main/de/l3s/boilerpipe/extractors/DefaultExtractor.java) which should work somehow well on any type of content, there are [other extractors](../tree/master/boilerpipe-core/src/main/de/l3s/boilerpipe/BoilerpipeExtractor.java) that may be more suitable for particular content scenarios. For example, [ArticleExtractor](../tree/master/boilerpipe-core/src/main/de/l3s/boilerpipe/extractors/ArticleExtractor.java) adds some heuristics to extract the main content from a news page (this the usual scenario for boilerplate removal, so use this unless you are absolutely sure what you are doing). There is also [NumWordsRulesExtractor](../tree/master/boilerpipe-core/src/main/de/l3s/boilerpipe/extractors/NumWordsRulesExtractor.java) which resembles the number-of-words-based decision tree presented in the WSDM 2010 Paper (Algorithm 2).

There are also [other ways](../tree/master/boilerpipe-core/src/main/de/l3s/boilerpipe/extractors/ExtractorBase.java) to call the Extractor (using Reader, InputSource, String etc.).

See the [API Javadocs](../tree/master/boilerpipe-core/javadoc) for details.

## Building from Source

To work with the source, clone a version from GitHub.

To build the distribution jars and archives from the sources just run the build.xml ant script:

```
ant
```

To just build the jar files run

```
ant jars
```

## FIXME: Maven Repository

You may download the jar from my local Maven Repository:

http://boilerpipe.googlecode.com/svn/repo/

## Customizing

You are invited to improve, customize and extend Boilerpipe. See here for details on how the boilerpipe components work together.