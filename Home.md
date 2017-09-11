### Table of Contents
* [Installation](#installation)
* [Google Summer of Code](#google-summer-of-code)

#### Installation
To install candis right from scratch, check out our exhaustive guides:
* [A Hitchhiker's Guide to Installing candis on Mac OS X](https://github.com/achillesrasquinha/candis/wiki/A-Hitchhiker's-Guide-to-Installing-candis-on-Mac-OS-X)
* [A Hitchhiker's Guide to Installing candis on Linux OS](https://github.com/achillesrasquinha/candis/wiki/A-Hitchhiker's-Guide-to-Installing-candis-on-Linux-OS) (In Progress)
* [A Hitchhiker's Guide to Installing candis on Windows OS](https://github.com/achillesrasquinha/candis/wiki/A-Hitchhiker's-Guide-to-Installing-candis-on-Windows-OS) (Contributors Wanted)

#### Google Summer of Code
<div align="center">
  <img src="http://i.imgur.com/mu6FKzO.png" alt="Google Summer of Code Logo"/>
</div>

##### Timeline
| Year                                | Student                                                    | Mentor(s) 
|-------------------------------------|------------------------------------------------------------|-------
| [2017](#google-summer-of-code-2017) | [Achilles Rasquinha](https://github.com/achillesrasquinha) | [Dr. Akram Mohammed](https://www.linkedin.com/in/akram9), [Dr. Tomas Helikar](http://helikarlab.org/members.html)

#### Google Summer of Code 2017
---
<div align="right">
  <small><em>by <b>Achilles Rasquinha</b></em></small>
</div>

#### Table of Contents
* [Overview](#overview)
* [Work this Summer](#work-this-summer)
* [Future Work](#future-work)
* [Acknowledgements](#acknowledgements)

#### Overview
---
<p align="justify">
<a href="https://github.com/HelikarLab/CancerDiscover">CancerDiscover</a> is a complete end-to-end Machine Learning Pipeline <em>(from Data Preprocessing to Model Deployment)</em> dedicated for DNA Microarray data analysis and modelling. The toolkit includes an <a href="https://www.affymetrix.com/support/developer/powertools/changelog/gcos-agcc/cel.html">AffyMetrix CEL</a> file to <a href="http://www.cs.waikato.ac.nz/ml/weka/arff.html">ARFF</a> convertor, predefined <a href="http://weka.sourceforge.net/doc.dev/weka/attributeSelection/package-summary.html">Search</a> and <a href="http://weka.sourceforge.net/doc.dev/weka/attributeSelection/package-summary.html">Evaluator</a> algorithm combinations for Feature Selection and support for the <a href="https://slurm.schedmd.com">SLURM Workload Manager</a>. While the entire pipeline has been primarily written in Perl, its dependencies included languages like R, Java and a bit of Bash. This made the overall pipeline quite heavy in terms of its dependencies thereby making it difficult to have it deployed on machines, especially Windows-based.
</p>

<p align="justify">
The primary requirement for this summer was to have a neat Graphical User Interface built on top of CancerDiscover. Unlike many GSoC Projects which includes major contributions to existent code bases, GSoC '17 opened way for a new neatly rewritten OSS project - <a href="https://github.com/achillesrasquinha/candis">candis</a> (a portmanteau of the words <em>cancer</em> and <em>discover</em>), as a major extension and upgrade to the existent pipeline. 
</p>

#### Work this Summer
---
##### Community Bonding Phase
> 5th May 2017 - 30th May 2017

<p align="justify">
During the initial meet of the Community Bonding Phase, Dr. Akram expressed a keen requirement to have the pipeline parse for more than just two feature vectors (CancerDiscover's ARFF parser was as of now incapable of doing this). This limited the degree of freedom for users of the pipeline to build better prediction models which could then acquire a better understanding of the data to be passed through the pipeline. <a href="http://github.com/achillesrasquinha/candis">candis</a> currently ensures that the pipeline is indeed capable of parsing data sets of any number of dimensions/features (<a href="https://github.com/achillesrasquinha/candis/commit/7304753eeefbd49475469084fb59a4aceb80f02d">Commit 7304753</a>).
</p>

<p align="justify">
Another concern raised during the phase was to have a Rich Internet Application (RIA) instead of a Qt-based Graphical User Interface (which had been initially proposed). This would help in creating a better ecosystem for the to-be built application with great flexibility in design, server-based processing and easy deployment. We zeroed down to considering Python as our default language of choice to help us rewrite the pipeline and consider a <a href="http://flask.pocoo.org">Flask</a>-based server (under the <a href="https://github.com/achillesrasquinha/candis/tree/dev/candis/app/server">candis.app.server</a> module) and <a href="https://facebook.github.io/react">React</a> (under the <a href="https://github.com/achillesrasquinha/candis/tree/dev/candis/app/client">candis.app.client</a> module) as our front-end framework for the RIA. <a href="http://github.com/achillesrasquinha/candis">candis</a> currently has a dedicated sub-module for the RIA under the <a href="https://github.com/achillesrasquinha/candis/tree/dev/candis/app">candis.app</a> Python module.</p>

In short, we were able to transform *from this* (a prototype submitted during the Application Phase)

<div align="center">
  <img src="http://i.imgur.com/ydknVm2.png" alt="candis-GUI" width="100%"/>
</div>


*...to this*

<div align="center">
  <img src="http://i.imgur.com/MUGGpev.png" alt="candis-RIA" width="100%"/>
</div>

##### First Phase 
> 30th May 2017 - 30th June 2017

> Behind the Curtains

##### IO Handlers
[candis](https://github.com/achillesrasquinha/candis) currently comprises of two IO Handlers, namely:

| Object | Extension | Purpose
|--------|-----------|-------
| [`CData`](https://github.com/achillesrasquinha/candis/blob/dev/candis/ios/cdata/cdata.py#L67)          | `.cdata` | Parsing, Viewing, Pre-processing, Converting and Serializing input datasets.
| [`Pipeline`](https://github.com/achillesrasquinha/candis/blob/dev/candis/ios/pipeline/pipeline.py#L27) | `.cpipe` | Configuring, Initiating, Manipulating and Running the ML Pipeline.

<p align="justify">
The primary goal of such IO handlers were to work flexibly with the RIA as well as the Command Line Interface. A <code>candis.CData</code> object instance acts as a wrapper around the input data set file that caters to Genome Data Files (in this case, AffyMetrix CEL files) (<b><em>NOTE</b>: Extending this to other file formats are open for contribution</em>). Currently, a CData object instance handles Quality Control Checks (Background Correction, Normalization, Phenotype Microarray Correction and Summarization) in order to generate expression set values. There's not much magic here, we're just having a <a href="http://bioconductor.org/packages/release/bioc/html/affy.html">Bioconductor Library - <b>affy</b></a> as a dependency to perform pre-processing on an <code>AffyBatch</code> (a list of CEL files). What helped us make this happen is to use <a href="https://rpy2.readthedocs.io/en/version_2.8.x">rpy2</a> as a dependency which acts as an interface between Python and R, thereby helping <a href="http://github.com/achillesrasquinha/candis">candis</a> to pre-process CEL files (<a href="https://github.com/achillesrasquinha/candis/commit/4ae56214c049b9a8dfe60f72f4c1ab54a783cca8">Commit 4ae5621</a>).
</p>

R down, Perl/Bash to go.

> Draw the Curtains
<p align="justify">
Viewing and Manipulating CDATA files on the RIA required a rich Excel-like viewer and editor widget included. I had 4 primary React components namely - <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/FileEditor.jsx"><code>FileEditor</code></a>, <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/DataEditor.jsx"><code>DataEditor</code></a> and <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/FileViewer.jsx"><code>FileViewer</code></a> implemented wrapped around a multi-purpose <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/Modal.jsx"><code>Modal</code></a> component. We used <a href="http://adazzle.github.io/react-data-grid">react-data-grid</a> as an extension to the above components.
</p>

Check out the demos on YouTube:
###### File Editor
<div align="center">
  <a href="http://www.youtube.com/watch?feature=player_embedded&v=ITvwuil83wo" target="_blank">
    <img src="http://i.imgur.com/Zj9ZCAx.png" alt="candis | Creating a CDATA Data File Video" width="100%"/>
  </a>
</div>

###### File Viewer
<div align="center">
  <a href="http://www.youtube.com/watch?feature=player_embedded&v=pzS5PCovwgo" target="_blank">
    <img src="http://i.imgur.com/7cAmmLR.png" alt="candis | Creating a CDATA Data File Video" width="100%"/>
  </a>
</div>

> Curtains, and ReST.
<p align="justify">
I love ReST, and <a href="https://github.com/achillesrasquinha/candis">candis's app</a> is very much ReST-driven. Since our pipeline consists of chunked stages, it's then best to have chunked routes too. <a href="https://github.com/achillesrasquinha/candis">candis</a>'s currently holds the following major routes:
</p>

| Route             | Purpose 
|-------------------|---------
| `/api/data`       | Reading, Writing, Resource Discovery (Fetching Files)
| `/api/pipeline`   | Running Pipelines and Querying Status
| `/api/preprocess` | Querying currently available Preprocessing methods
| `/api/featselect` | Querying currently available Feature Selection methods
| `/api/model`      | Querying currently available learning algorithms

<p align="justify">
I believe there's a need for improvement here. One, the pipeline currently runs as one single-threaded process; the routes <code>/api/preprocess</code>, <code>/api/featselect</code> and <code>/api/model</code> therefore must incorporate suitable IO-based actions. And the other, is to reduce the overall overhead within <code>/api/pipeline</code> (I've witnessed the application tends to unhandle errors, thus leaving a confused client-state. Moreover, pipelines surely require better thread management and throughput).
</p>

<p align="justify">
The problem with ReST is that there's no standardized response structure (unlike GraphQL). I went ahead and built one instead. <a href="https://github.com/achillesrasquinha/candis">candis</a>'s <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/server/response.py"><code>Response</code></a> object is a combination of <a href="http://labs.omniti.com/labs/jsend">JSend</a> and <a href="https://google.github.io/styleguide/jsoncstyleguide.xml">Google JSON Guidelines</a> specification (<a href="https://github.com/achillesrasquinha/candis/commit/b81fabce04529c317182cb90713b1cb09e9a1824">Commit b81fabc</a>).
</p>

<p align="justify">
Why ReST-driven? Primarily because Machine Learning Pipelines for DNA Microarrays are computationally heavy in terms of both, memory and speed. A server-side execution-based application structure makes <a href="https://github.com/achillesrasquinha/candis">candis</a> easily deployable. In fact, an instance of <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/server/app.py">candis.app</a> is been continuously deployed on <a href="http://cancerdiscover.herokuapp.com">Heroku</a>.
</p>

##### Custom Configuration
<p align="justify">
Customizing <a href="https://github.com/achillesrasquinha/candis">candis</a> to one's needs is easy. I like the way the <a href="https://github.com/mewwts/addict"><code>addict</code></a> library revamps Python's <code>dict</code> object with a JavaScript's <code>Object</code>-like interface. I worked extensively in building <a href="https://github.com/achillesrasquinha/candis">candis's</a> <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/config/config.py#L12"><code>Config</code></a> data structure that comprises of configuration parameters for the CLI as well as the RIA, and even the <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/ios/pipeline/pipeline.py#L27"><code>Pipeline</code></a> (<a href="https://github.com/achillesrasquinha/candis/commit/df86a898d6df5ab1b629f29aeea5ae6e9a2b9af6">Commit df86a89</a>). A <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/config/config.py#L12"><code>candis.Config</code></a> object works similar to the way Python's <code>dict</code> works, with the exception of it being an n-ary tree-like.
</p>

> *Each leaf node of the tree holds a configuration value. A leaf node is denoted by an uppercase attribute whereas each internal node is denoted by a capitalized attribute.* - excerpts from the [Documentation](http://candis.readthedocs.io)

<p align="justify">
This is an inspiration from <a href="https://github.com/HelikarLab/CancerDiscover">CancerDiscover's</a> <a href="https://github.com/HelikarLab/CancerDiscover/blob/master/Scripts/Configuration.txt">Configuration.txt</a> file that helps users customize pipelines. However in the case of <a href="https://github.com/achillesrasquinha/candis">candis</a>, you customize the entire application's state. Custom Configuration comes along with a cache manager and thanks to it, <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/manager/cache/cache.py#L9"><code>candis.Cache</code></a> can now customize your configuration with values present within your <code>$HOMEPATH/.candis/config.json</code> file (<a href="https://github.com/achillesrasquinha/candis/commit/88fbf331e97a2f22ed8b14c783651ca2548166c4">Commit 88fbf331</a>).
</p>

##### High-Level Abstraction
The canonical way of importing candis is as follows:
```python
>>> import candis
```
That's it! You've got access to pretty much everything <a href="https://github.com/achillesrasquinha/candis">candis</a> has to offer.

<a href="https://github.com/achillesrasquinha/candis">candis</a> is built with high-abstraction and modularity, which means high-level APIs are a few LOCs away to help you build powerful ML models. For instance, parsing a CData instance to an ARFF is as easy as:
```python
>>> cdata = candis.CData.load('path/to/filename.cdata')
>>> cdata.toARFF('path/to/filename.arff')
```
or how about re-configuring and running a pipeline:
```python
>>> pipeline = candis.Pipeline(config = { 'preprocess': { 'background_correction': 'rma' }})
>>> pipeline.run(cdata)
```

<p align="justify">
The same goes for <b>registering widgets</b>. Almost all necessary tools (to build the pipeline) can be accessed via the <a href="https://github.com/achillesrasquinha/candis/tree/dev/candis/app/client/app/component/widget/toolbox"><code>ToolBox</code></a> component.
</p>

<div align="center">
<img src="http://i.imgur.com/KBFjZ9o.gif" alt="candis | Toolbox" height="512"/>
</div>

<p align="justify">
As one can see, the toolbox consists of various instances of a <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/toolbox/Compartment.jsx"><code>Compartment</code></a> object which then consists various <code>Tool</code> widgets. Registering new <em>compartments</em> and <em>tools</em> can be done within the <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/meta/Compartments.jsx"><code>compartments</code></a> metadata object. <b>You could even have them registered asynchronously!</b> <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/toolbox/Compartment.jsx"><code>Compartment</code></a>'s <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/toolbox/ToolBox.jsx#L28"><code>fetcher</code></a> <code>prop</code> will go ahead and build that for you (Commits - <a href="https://github.com/achillesrasquinha/candis/commit/df86a898d6df5ab1b629f29aeea5ae6e9a2b9af6">df86a898</a>, <a href="https://github.com/achillesrasquinha/candis/commit/939f4de555108c84a9eb0684d27aa312d5a4b145">939f4de</a>, <a href="https://github.com/achillesrasquinha/candis/commit/3e392e28ad57c9a3d041ff3ce2a61c0595eec250">3e392e2</a>, <a href="https://github.com/achillesrasquinha/candis/commit/d9fdae56bc93b7f47299f9ff741ec22c22a57d9b">d9fdae5</a>, <a href="https://github.com/achillesrasquinha/candis/commit/4be1f0625cdcd32b5e250bdd2ebe8c705a6cbdf1">4be1f06</a>).
</p>

<p align="justify">
A scope for improvement here would be to create a standardized data response for tools when fetched asynchronously. There should be a direct mapping between tools and pipeline stages. As of now, there isn't any.
</p>

##### Second and Third Phase 
> 30th June 2017 - 29th August 2017

> Behind the Curtains

<p align="justify">
Currently the RIA represents a Pipeline as a sequence of stages. And I believe this is open for explorartion; primarily because ML Pipelines can be viewed as Graphs too (which had been my initial intuition and prototype). A data-flow paradigm is infact ideal; but for now, <em>sequences of stages</em>.
</p>

<p align="justify">
<a href="https://github.com/HelikarLab/CancerDiscover">CancerDiscover</a> uses a pre-defined list of <a href="https://github.com/HelikarLab/CancerDiscover/blob/master/Scripts/featureSelectionAlgorithms.lookup">Feature Selection algorithm combinations' lookup</a> provided by WEKA</a>. Currently, <a href="https://github.com/achillesrasquinha/candis">candis</a> makes it way more robust and "tweakable" by helping you to register alogirithm combinations to-be used within your <code>$HOMEPATH/.candis/config.json</code> file. The current structure is as follows:
</p>

```python 
>>> import random
>>> randomc.choice(candis.CONFIG.Pipeline.FEATURE_SELECTION)
{'evaluator': {'name': 'CfsSubsetEval'},
  'search': {'name': 'BestFirst', 'options': ['-D', '1', '-N', '5']},
  'use': False}
```

<p align="justify">
As one can see, you pass not just the Evaluator and Search class names but also a set of desired parameters (<code>options</code>). This however, isn't available on the RIA yet and therefore; is open for contribution. There must be a neat way of passing parameter metadata upfront and values back.
</p>

<p align="justify">
Also, registering models goes the same way:
</p>

```python
>>> random.choice(candis.CONFIG.Pipeline.MODEL)
{'label': 'k-Nearest Neighbor', 'name': 'lazy.IBk', 'use': False}
```

Adding the <code>options</code> parameter would help you tweak models too.

##### WEKA in Python
<p align="justify">
<a href="https://github.com/achillesrasquinha/candis">candis</a> uses <a href="https://github.com/fracpete/python-weka-wrapper">python-weka-wrapper</code></a> (which then uses the <a href="https://github.com/LeeKamentsky/python-javabridge/"><code>python-javabridge</code></a> library for running and accessing the Java Virtual Machine) to utilize everything (almost) WEKA has to offer. For MacOS + Python3 users, a quick warnings is that <a href="https://github.com/achillesrasquinha/candis">candis</a> uses a bleeding-edge version of <a href="https://github.com/LeeKamentsky/python-javabridge/"><code>python-javabridge</code></a> (Check out <code>python-javabridge</code>'s <a href="https://github.com/LeeKamentsky/python-javabridge/issues/111">Issue #111</a>).
</p>

> And that's how you script in Python. Perl/Bash out (<a href="https://github.com/achillesrasquinha/candis/commit/da4c8d9c25d64e4052c1c5dcdad02489e3f12d3a">Commit da4c8d9</a>).

> Draw the Curtains

<p align="justify">
Like I said, a Graph representation of a Pipeline would have been a better data structure to wrap up our "lego-blocks". 
However as of now, the application helps you register them as sequences of stages. For this, I had the following major React Components - <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/document/DocumentPanel.jsx"><code>DocumentProcessor</code></a>, <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/document/DocumentProcessor.jsx"><code>DocumentPanel</code></a> and <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/app/client/app/component/widget/PipelineEditor.jsx"><code>PipelineEditor</code></a>.
</p>

#### Future Work
<ul>
<li>
<div align="justify">
Currently, <a href="https://github.com/achillesrasquinha/candis">candis</a> parses AffyMetrix CEL Files alone. Dr. Akram expressed a keen desire to include more DNA Microarray IO handlers into the <a href="https://github.com/achillesrasquinha/candis/tree/dev/candis/ios">candis.ios</a> module.
</div>
<li>
<div align="justify">
I'd initially worked on Querying, Searching and Downloading for datasets from the National Centre for Biotechnology Information (NCBI) repository. I'd kept this aside in order to focus more the RIA. The work (in progress) can be found under the <a href="https://github.com/achillesrasquinha/candis/tree/dev/candis/data/entrez">candis.data.entrez</a> module. This acts as an API wrapper to NCBI's extremely powerful server-side API - <a href="https://www.ncbi.nlm.nih.gov/books/NBK25501">Entrez</a>.
</div>
</li>
<li>
<div align="justify">
I'd like a <code>toDataFrame</code> setter attached (which returns a <a href="https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html">pandas.DataFrame</a>) to the <a href="https://github.com/achillesrasquinha/candis/blob/dev/candis/ios/cdata/cdata.py#L67"><code>CData</code></a> object. This would then open an array of opportunities (no pun intendeted) to perform Data Analysis on DNA Microarrays within Python (no wrappers, no dependencies, just pure Python).
</div>
</li>
<li>
<div align="justify">
One thing what lacked this summer was <b>Unit Testing</b> and <b>Documentation</b>. While I'm aware these both go hand-in-hand when it comes to developing software, I didn't happened to prioritise the same. I'm keen to write test cases and documenting the entire project in the future and would like contributions for the same.
</div>
</li>
<li>
<div align="justify">
Adding a Continuous Integration Platform (Travis CI seems to be my favourite) is a must.
</div>
</li>
</ul>

#### Acknowledgements
<p align="justify">
<a href="https://github.com/achillesrasquinha/candis">candis</a>, although written by me, is a brainchild of Dr. Akram and his team. I can't thank him enough for the immense support he'd provided me throughout the bonding and development phase. He's zealous when it comes to building neat interfaces for the Bioinformatics community (there's a dearth need for the same) and we hope,  <a href="https://github.com/achillesrasquinha/candis">candis</a> meets these goals. Right from providing domain knowledge to building the end-application, Dr. Akram was there to guide. Without his help and support (resources, guidance and mentorship), <a href="https://github.com/achillesrasquinha/candis">candis</a> wouldn't end up being cutting-edge. He puts a great amount of faith in his students to achieve the results desired and I thank him immensely for having that faith in me to have this almost production-ready by the end of the programme. I'd also like to thank Dr. Tomas for providing me the <em>green light</em> to build a server-based application and his constructive inputs during the initial stages of development. 
</p>