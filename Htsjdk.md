
Since June 2014, I've moved the whole code from **picard** ( http://picard.sourceforge.net/ ) to **htsjdk** ( https://github.com/samtools/htsjdk/ ). 

All the java packages have been moved from `net.sf.picard...` to `htsjdk.samtools....`

Many classes from the picard library are now **deprecated**.

I did my best to move the code but I didn't test everything. Just send an issue https://github.com/lindenb/jvarkit/issues if something goes wrong.
