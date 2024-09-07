<pre>
mktorrent 1.1 (c) 2007, 2009 Emil Renner Berthing

Usage: mktorrent [OPTIONS] &lt;target directory or filename&gt;

Options:
-a, --announce=&lt;url&gt;[,&lt;url&gt;]* : specify the full announce URLs
                                at least one is required
                                additional -a adds backup trackers
-c, --comment=&lt;comment&gt;       : add a comment to the metainfo
-d, --no-date                 : don't write the creation date
-h, --help                    : show this help screen
-l, --piece-length=&lt;n&gt;        : set the piece length to 2^n bytes,
                                default is 18, that is 2^18 = 256kb
-n, --name=&lt;name&gt;             : set the name of the torrent
                                default is the basename of the target
-o, --output=&lt;filename&gt;       : set the path and filename of the created file
                                default is &lt;name&gt;.torrent
-p, --private                 : set the private flag
-s, --source=&lt;source&gt;         : add source string embedded in infohash
-t, --threads=&lt;n&gt;             : use &lt;n&gt; threads for calculating hashes
                                default is the number of CPU cores
-v, --verbose                 : be verbose
-w, --web-seed=&lt;url&gt;[,&lt;url&gt;]* : add web seed URLs
                                additional -w adds more URLs
</pre>