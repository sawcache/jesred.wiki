# Jesred 3.0
Jesred 3.0 is a continuation of Jesred 1.2 Squid Redirector/Rewriter. The first objective was backward compatibility with squid 3.4 and above, implementing key-value responses and chanel identification.

## Input format
Jesred 3.0 receives the string submitted by squid on a standard input, uising this format

`[Chanel-ID] [URL]`

## Output format
Jesred 3.0 return the rewrited url in his standard output

`[channel-ID] [result] [kv-pair] `

### result values

* "_OK_"      IfSuccess. A new URL is presented
* "_ERR_"     If Success. No change for this URL.
* "_BH_"      Failure. The helper encountered a problem. 

### kv-pair

"_store-id_"     set the cache storage ID for this URL.

### Example
redirect.rules conmfig file

    #Abort
    abort   .html
    abort   .shtml
    abort   .java
    abort   .jar
    abort   .htm

    #rewrite rules
    regex http:\/\/[^\.]+\.dl\.sourceforge\.net\/(.*)         http://dl.sourceforge.net.squid.internal/\1


  `Input: 10  http://ufpr.dl.sourceforge.net/project/corefonts/the%20fonts/final/courie32.exe`

  `Output: 10 OK store-id=http://dl.sourceforge.net.squid.internal/project/corefonts/the%20fonts/final/courie32.exe` 

See [Squid Wiki](http://wiki.squid-cache.org/Features/StoreID#Helper_Input.2BAFw-Output_Example) for more examples 