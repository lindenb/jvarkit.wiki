The **bigwig** library is available at http://code.google.com/p/bigwig/

Last time I used this libary, I compiled it in 2012.

Download, extract and Compile the bigwig library. It should be

 ```
$ cd bigwig
$ ant
```

In jvarkit, Edit the file **build.properties** and add the path to the bigwig directory:

```
$ more build.properties 
(...)
bigwig.dir=/path/to/bigwig
(...)
```

## See also

* [[Compilation]]
