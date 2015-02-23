## Motivation

Transforms the metrics file of picard to XML.

First described in http://plindenbaum.blogspot.fr/2013/02/making-use-of-picard-metrics-files.html 
 
## Compilation
See also [[Compilation]]

```bash
$ make metrics2xml
```
## Stylesheets

some stylesheets are available to transform the XML output to something else. See:

https://github.com/lindenb/jvarkit/tree/master/src/main/resources/xsl


## Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
<tr><td>-s</td><td>print sum</td></tr>
</table>

## Example  

beware the **Locale**: For example I generated the file using a french Locale. I had to transform the comma to dot.

```bash
$ cat jeter.metrics |\
   tr "," "." |\
   java -jar dist/metrics2xml.jar |\
   xsltproc ./src/main/resources/xsl/picardmetrics2html.xsl - 

<html xmlns:p="http://picard.sourceforge.net/">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<script type="text/javascript" src="https://www.google.com/jsapi"></script><scri
 google.load("visualization", "1", {packages:["corechart"]});
      google.setOnLoadCallback(drawChartidp24896);
      function drawChartidp24896() {
        var dataidp24896 = google.visualization.arrayToDataTable([
          ['insert_size','All_Reads.fr_count','All_Reads.rf_count'],[2,3979.0,38
        ]);

        var optidp24896 = {
          title: 'stdin'
        };

        var chartidp24896 = new google.visualization.LineChart(document.getEleme
        chartidp24896.draw(dataidp24896, optidp24896);
        }
</script>
</head>
<body><div>
<h1>stdin</h1>
<h2>Headers</h2>
<dl>
<dt>net.sf.picard.metrics.StringHeader</dt>
<dd>net.sf.picard.analysis.CollectMultipleMetrics INPUT=../align/sorted.bam REFE
<dt>net.sf.picard.metrics.StringHeader</dt>
<dd>Started on: Tue Nov 19 11:31:58 CET 2013</dd>
</dl>
<h2>net.sf.picard.analysis.InsertSizeMetrics</h2>
<table border="1">
<thead>
<th>MEDIAN_INSERT_SIZE</th>
<th>MEDIAN_ABSOLUTE_DEVIATION</th>
<th>MIN_INSERT_SIZE</th>
<th>MAX_INSERT_SIZE</th>
<th>MEAN_INSERT_SIZE</th>
<th>STANDARD_DEVIATION</th>
<th>READ_PAIRS</th>
<th>PAIR_ORIENTATION</th>
<th>WIDTH_OF_10_PERCENT</th>
<th>WIDTH_OF_20_PERCENT</th>
<th>WIDTH_OF_30_PERCENT</th>
<th>WIDTH_OF_40_PERCENT</th>
<th>WIDTH_OF_50_PERCENT</th>
<th>WIDTH_OF_60_PERCENT</th>
<th>WIDTH_OF_70_PERCENT</th>
<th>WIDTH_OF_80_PERCENT</th>
<th>WIDTH_OF_90_PERCENT</th>
<th>WIDTH_OF_99_PERCENT</th>
(...)
```

### An XML-to-HTML example
![https://jvarkit.googlecode.com/svn/wiki/picardmetrics01.jpg](https://jvarkit.googlecode.com/svn/wiki/picardmetrics01.jpg)