http://www.darpa.mil/OpenCatalog/index.html lists software and projects that DARPA funded.

Interestingly, DARPA provides [repository statistics](http://www.darpa.mil/OpenCatalog/stats/bokeh/authors.html) that are similar to what [GitHub provides](https://github.com/ContinuumIO/bokeh/graphs/contributors) about https://github.com/ContinuumIO/bokeh.git. So, how do these two views compare? What can we learn by comparing these views? Would http://git2prov.org 's modeling of the git repository add any insights when combined with the previous two views (its source code is [on GitHub](https://github.com/mmlab/Git2PROV))?

To help stitch all of these sources together, we represent the software and publication tables at http://www.darpa.mil/OpenCatalog/index.html using RDF [in this dataset](http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04), which is loaded into [a named graph](http://iogds.tw.rpi.edu/graph/http/iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04).

An example description of the Bokeh software tool:

```
<http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04/software/6>   
   dcterms:isReferencedBy <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04> ;
   void:inDataset <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04> ;
   a doap:Software ;
   prov:specializationOf <http://bokeh.pydata.org> ;
   dcterms:title "Bokeh" ;
   dcterms:subject <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/xdata/category/Visualization> ;
   doap:repository <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04/software/6/repository> ;
   prov:hadDerivation <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04/software/6/stats> ;
   dcterms:description "Bokeh (pronounced bo-Kay or bo-Kuh) is a Python interactive visualization library for large datasets that natively uses the latest web technologies. Its goal is to provide elegant, concise construction of novel graphics in the style of Protovis/D3, while delivering high-performance interactivity over large data to thin clients." ;
   dcterms:license <http://provenanceweb.org/id/license/BSD> ;
   ov:subjectDiscriminator open-catalog:software ;
   dcterms:isReferencedBy open-catalog:software ;
   ov:csvRow "6"^^xsd:integer .

<http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04/software/6/repository>
   a doap:Repository ;
   doap:location <https://github.com/ContinuumIO/bokeh.git> .

<http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04/software/6/stats>
   a dcat:Dataset ;
   foaf:homepage <http://www.darpa.mil/OpenCatalog/stats/bokeh/index.html> .
```

An example description of a publication:

```
<http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04/publication/2> 
   dcterms:isReferencedBy <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04> ;
   void:inDataset <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04> ;
   a <http://www.aktors.org/ontology/portal#Publication> ;
   dcterms:creator <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/agent/Boeing_Pitt> ;
   dcterms:title "An Empirical Comparison of Bayesian Network Parameter" ;
   rdfs:seeAlso <http://d-scholarship.pitt.edu/19109/> ;
   ov:subjectDiscriminator open-catalog:pubs ;
   dcterms:isReferencedBy open-catalog:pubs ;
   ov:csvRow "2"^^xsd:integer .
```

Guided by the software description above, we can query for the access URLs with the SPARQL query (submitted to http://iogds.tw.rpi.edu/sparql):

```
prefix doap: <http://usefulinc.com/ns/doap#>
select distinct *
where {
  graph <http://iogds.tw.rpi.edu/source/darpa-mil/dataset/open-catalog/version/2014-Feb-04> { 
    ?software a doap:Software;
       doap:repository [ doap:location ?clone_me ] .
  }
}
```