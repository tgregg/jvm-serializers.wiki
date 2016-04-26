<h3>Test Platform</h3>
OS:Mac OS X
JVM:Oracle Corporation 1.8.0_92
CPU:null os-arch:null
Cores (incl HT):4

<h3>Disclaimer</h3>

This test focusses on en/decoding of a cyclefree data structure, but the featureset of the libraries compared differs a lot:
<ul><li>some serializers support cycle detection/object sharing others just write non-cyclic tree structures</li>
<li>some include full metadata in serialized output, some don't</li>
<li>some are cross platform, some are language specific</li>
<li>some are text based, some are binary,</li>
<li>some support versioning forward/backward, both, some don't</li></ul>

(See "ToolBehavior":wiki/ToolBehavior)
Other test data will yield different results (e.g. adding a non ascii char to every string :-) ). However the results give a raw estimation of library performance.


<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:506,633,580,637,651,874,937,991,1522,1033,1075,1633,1076,1426,1711,1171,1257,2232|796,778,841,813,1106,1296,1355,1304,858,1433,1415,1013,1635,1401,1242,1858,1790,878&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,3110&chxr=1,0,3110&chxt=y,x&chxl=0:|thrift|json%2Fjackson%2Bafterburner%2Fdatabind|cbor%2Fjackson%2Fdatabind|scala%2Fsbinary|json%2Ffastjson%2Fdatabind|json-col%2Fjackson%2Fdatabind|thrift-compact|smile%2Fjackson%2Bafterburner%2Fdatabind|cbor%2Fjackson%2Bafterburner%2Fdatabind|protobuf|msgpack%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|json%2Fdsl-platform|minified-json%2Fdsl-platform|fst-flat-pre|kryo-flat-pre|protostuff'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:132,146,150,149,148,165,165,165,147,178,327,241,197,252,197,246,246,255|80,87,89,90,92,86,86,87,108,115,10,97,152,100,156,151,151,213&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,468&chxr=1,0,468&chxt=y,x&chxl=0:|json%2Fjackson-jr%2Fdatabind|cbor%2Fjackson%2Fdatabind|cbor%2Fjackson%2Bafterburner%2Fdatabind|minified-json%2Fdsl-platform|smile%2Fjackson%2Bafterburner%2Fdatabind|thrift|smile%2Fjackson%2Fdatabind|xml%2Fexi-manual|json-col%2Fjackson%2Fdatabind|scala%2Fsbinary|smile-col%2Fjackson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|fst-flat-pre|thrift-compact|protobuf|protostuff|msgpack%2Fdatabind|kryo-flat-pre'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protostuff                             97     506     796    1302    239   150
kryo-flat-pre                          68     633     778    1411    212   132
fst-flat-pre                           67     580     841    1421    251   165
minified-json/dsl-platform             56     637     813    1450    353   197
json/dsl-platform                      57     651    1106    1757    485   261
smile-col/jackson/databind             66     874    1296    2170    252   165
cbor-col/jackson/databind              69     937    1355    2292    251   165
msgpack/databind                       66     991    1303    2295    233   146
protobuf                              150    1522     858    2380    239   149
cbor/jackson+afterburner/databind      73    1033    1433    2466    397   246
smile/jackson+afterburner/databind     72    1075    1415    2490    352   252
thrift-compact                        145    1633    1013    2646    240   148
json-col/jackson/databind              74    1076    1635    2711    293   178
json/fastjson/databind                 75    1426    1401    2827    486   262
scala/sbinary                         538    1711    1242    2953    255   147
cbor/jackson/databind                  73    1171    1858    3029    397   246
json/jackson+afterburner/databind      73    1257    1790    3047    485   261
thrift                                146    2232     879    3110    349   197
json/protostuff-runtime                72    1628    1959    3587    469   243
json/jackson-jr/databind               68    1558    2187    3745    468   255
json/jackson/databind                  66    1524    2325    3849    485   261
smile/jackson/databind                 67    1740    3155    4895    338   241
xml/jackson/databind                   72    3021    5157    8179    683   286
json/gson/databind                     72    5115    5106   10221    486   259
bson/jackson/databind                  68    4853    6447   11300    506   286
xml/xstream+c                          67    5775   12129   17905    487   244
json/javax-tree/glassfish            1423    8540   12511   21051    485   263
xml/exi-manual                         80   15268   12490   27758    337   327
java-built-in                          65    5812   30201   36013    889   514
scala/java-built-in                   573    9463   44565   54027   1293   698
json/protobuf                         147    7535   64184   71719    488   253
json/json-lib/databind                 73   33030  115059  148088    485   263
</pre>



<h3>Full Object Graph Serializers</h3>
Contains serializer(-configurations)
<ul><li>supporting full object graph write/read. Object graph may contain cycles. If an Object is referenced twice, it will be so after deserialization.</li>
<li>nothing is known in advance, no class generation, no preregistering of classes. Everything is captured at runtime using e.g. reflection.</li>
<li>note this usually cannot be used cross language, however JSON/XML formats may enable cross language deserialization.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x314&chd=t:781,904,1804,1889,3074,3548,6885,5364,4516,5879,14765,6917,10297,21425,5370|816,948,1687,1670,2127,5376,7050,11683,24880,29864,22653,30989,28264,33439,175466&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,180836&chxr=1,0,180836&chxt=y,x&chxl=0:|xml%2FJAXB|yaml%2Fjackson%2Fdatabind|jboss-marshalling-serial|stephenerialization|json%2Fflexjson%2Fdatabind|java-built-in-serializer|jboss-marshalling-river|xml%2FJAXB%2Faalto|jboss-serialization|hessian|jboss-marshalling-river-ct|kryo-serializer|fst|protostuff-graph-runtime|protostuff-graph'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x314&chd=t:150,151,188,199,203,313,273,260,400,318,329,498,514,582,515|89,90,98,99,113,188,230,245,294,384,390,358,375,350,578&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1093&chxr=1,0,1093&chxt=y,x&chxl=0:|stephenerialization|jboss-serialization|java-built-in-serializer|jboss-marshalling-serial|xml%2FJAXB|xml%2FJAXB%2Faalto|jboss-marshalling-river|yaml%2Fjackson%2Fdatabind|json%2Fflexjson%2Fdatabind|hessian|fst|jboss-marshalling-river-ct|kryo-serializer|protostuff-graph-runtime|protostuff-graph'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protostuff-graph                       91     781     816    1597    239   150
protostuff-graph-runtime               68     904     948    1852    241   151
fst                                    73    1804    1687    3491    316   203
kryo-serializer                        79    1889    1669    3559    286   188
jboss-marshalling-river-ct             67    3074    2127    5201    298   199
hessian                                66    3548    5376    8924    501   313
jboss-serialization                    78    6885    7050   13935    932   582
xml/JAXB/aalto                         67    5364   11683   17047    702   318
jboss-marshalling-river                69    4516   24880   29396    694   400
java-built-in-serializer               71    5879   29864   35743    889   514
json/flexjson/databind                 70   14765   22653   37418    503   273
stephenerialization                    74    6917   30989   37906   1093   515
jboss-marshalling-serial               69   10297   28263   38561    856   498
yaml/jackson/databind                  67   21425   33439   54864    505   260
xml/JAXB                               68    5370  175467  180836    719   329
</pre>



<h3>Cross Lang Binary Serializers</h3>
Contains serializer(-configurations)
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>schema is known in advance (pre registration, intermediate message description languages, class generation).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x194&chd=t:555,617,991,1522,1633,1171,2232,3548,4853|771,845,1304,858,1013,1858,878,5376,6447&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,11300&chxr=1,0,11300&chxt=y,x&chxl=0:|bson%2Fjackson%2Fdatabind|hessian|thrift|cbor%2Fjackson%2Fdatabind|thrift-compact|protobuf|msgpack%2Fdatabind|protobuf%2Fprotostuff-runtime|protobuf%2Fprotostuff'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x194&chd=t:146,149,149,148,150,197,246,313,286|87,90,90,92,91,152,151,188,220&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,506&chxr=1,0,506&chxt=y,x&chxl=0:|bson%2Fjackson%2Fdatabind|hessian|cbor%2Fjackson%2Fdatabind|thrift|protobuf%2Fprotostuff-runtime|thrift-compact|protobuf|protobuf%2Fprotostuff|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf/protostuff                    97     555     772    1326    239   149
protobuf/protostuff-runtime            76     617     846    1462    241   150
msgpack/databind                       66     991    1303    2295    233   146
protobuf                              150    1522     858    2380    239   149
thrift-compact                        145    1633    1013    2646    240   148
cbor/jackson/databind                  73    1171    1858    3029    397   246
thrift                                146    2232     879    3110    349   197
hessian                                66    3548    5376    8924    501   313
bson/jackson/databind                  68    4853    6447   11300    506   286
</pre>



<h3>XML/JSon Serializers</h3>
<ul><li>text format based. Usually can be read by anybody. Frequently inline schema inside data.</li>
<li>Mixed regarding required preparation, object graph awareness (references).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:637,651,874,937,1076,1426,1628,1558,1524,3021,5115,5364,5775,8540,15268,14765,21425,7535|813,1106,1296,1355,1635,1401,1959,2187,2325,5158,5106,11683,12130,12511,12490,22653,33439,64184&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,71719&chxr=1,0,71719&chxt=y,x&chxl=0:|json%2Fprotobuf|yaml%2Fjackson%2Fdatabind|json%2Fflexjson%2Fdatabind|xml%2Fexi-manual|json%2Fjavax-tree%2Fglassfish|xml%2Fxstream%2Bc|xml%2FJAXB%2Faalto|json%2Fgson%2Fdatabind|xml%2Fjackson%2Fdatabind|json%2Fjackson%2Fdatabind|json%2Fjackson-jr%2Fdatabind|json%2Fprotostuff-runtime|json%2Ffastjson%2Fdatabind|json-col%2Fjackson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|json%2Fdsl-platform|minified-json%2Fdsl-platform'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:165,165,178,327,197,255,243,261,261,263,263,262,259,244,253,273,260,286|86,87,115,10,156,213,226,224,224,222,222,224,227,243,235,230,245,397&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,683&chxr=1,0,683&chxt=y,x&chxl=0:|xml%2Fjackson%2Fdatabind|yaml%2Fjackson%2Fdatabind|json%2Fflexjson%2Fdatabind|json%2Fprotobuf|xml%2Fxstream%2Bc|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fjavax-tree%2Fglassfish|json%2Fjackson%2Fdatabind|json%2Fdsl-platform|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|minified-json%2Fdsl-platform|xml%2Fexi-manual|json-col%2Fjackson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
minified-json/dsl-platform             56     637     813    1450    353   197
json/dsl-platform                      57     651    1106    1757    485   261
smile-col/jackson/databind             66     874    1296    2170    252   165
cbor-col/jackson/databind              69     937    1355    2292    251   165
json-col/jackson/databind              74    1076    1635    2711    293   178
json/fastjson/databind                 75    1426    1401    2827    486   262
json/protostuff-runtime                72    1628    1959    3587    469   243
json/jackson-jr/databind               68    1558    2187    3745    468   255
json/jackson/databind                  66    1524    2325    3849    485   261
xml/jackson/databind                   72    3021    5157    8179    683   286
json/gson/databind                     72    5115    5106   10221    486   259
xml/JAXB/aalto                         67    5364   11683   17047    702   318
xml/xstream+c                          67    5775   12129   17905    487   244
json/javax-tree/glassfish            1423    8540   12511   21051    485   263
xml/exi-manual                         80   15268   12490   27758    337   327
json/flexjson/databind                 70   14765   22653   37418    503   273
yaml/jackson/databind                  67   21425   33439   54864    505   260
json/protobuf                         147    7535   64184   71719    488   253
json/json-lib/databind                 73   33030  115059  148088    485   263
xml/JAXB                               68    5370  175467  180836    719   329
</pre>



<h3>Manually optimized Serializers</h3>
all flavours of manually optimized serializers. Handcoded and hardwired to exactly the benchmark's message structures.
<ul><li>illustrates what's possible, at what level generic approaches can be optimized in case
</li></ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:550,633,644,867,856,1059,982,971,1002,1202,1600,1992,1785,1482,2153,2733,1858,4256|616,768,841,654,689,993,1150,1217,1344,1479,1164,1318,1535,1939,3013,4237,5155,3834&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,8090&chxr=1,0,8090&chxt=y,x&chxl=0:|ion%2Fion-java%2Fbinary-symtabs|jboss-marshalling-river-manual|xml%2Fwoodstox-manual|xml%2Faalto-manual|json%2Fprotostuff-manual|avro-specific|avro-generic|jboss-marshalling-river-ct-manual|json%2Fjackson%2Fmanual|msgpack%2Fmanual|cbor%2Fjackson%2Fmanual|smile%2Fjackson%2Fmanual|java-manual|wobly|wobly-compact|kryo-opt|protostuff-manual|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:129,131,133,133,139,146,150,151,147,167,214,244,264,284,238,298,233,266|80,80,88,88,86,87,89,100,108,122,88,97,81,93,148,96,216,196&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,462&chxr=1,0,462&chxt=y,x&chxl=0:|ion%2Fion-java%2Ftext|json%2Fprotostuff-manual|ion%2Fion-java%2Fbinary|cbor%2Fjackson%2Fmanual|xml%2Ffastinfo-manual|xml%2Fxstream%2Bc-fastinfo|smile%2Fjackson%2Fmanual|ion%2Fion-java%2Fbinary-symtabs|jboss-marshalling-river-ct-manual|java-manual|wobly|protostuff-manual|msgpack%2Fmanual|wobly-compact|avro-specific|avro-generic|kryo-manual|kryo-opt'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                            73     550     616    1166    211   131
protostuff-manual                      64     633     768    1401    239   150
kryo-opt                               73     644     841    1485    209   129
wobly-compact                          51     867     654    1521    225   139
wobly                                  53     856     689    1545    251   151
java-manual                            69    1059     993    2052    255   147
smile/jackson/manual                   64     982    1151    2132    341   244
cbor/jackson/manual                    67     971    1216    2188    386   238
msgpack/manual                         68    1002    1343    2346    233   146
json/jackson/manual                    66    1202    1479    2681    468   253
jboss-marshalling-river-ct-manual      71    1600    1163    2764    289   167
avro-generic                          398    1992    1318    3310    221   133
avro-specific                          99    1785    1534    3320    221   133
json/protostuff-manual                 67    1482    1939    3421    449   233
xml/aalto-manual                       72    2153    3013    5166    653   304
xml/woodstox-manual                    69    2733    4237    6970    653   304
jboss-marshalling-river-manual         72    1858    5155    7013    483   240
<b>ion/ion-java/binary-symtabs            67    4256    3834    8090    302   214</b>
json/gson/manual                       77    4296    4605    8901    468   253
json/json-smart/manual-tree            67    5337    3975    9312    495   265
<b>ion/ion-java/binary                    68    4993    5350   10343    394   298</b>
bson/mongodb/manual                    68    2852    8609   11462    495   278
xml/xstream+c-aalto                    67    3815    8112   11927    525   273
json/gson/manual-tree                  86    5390    6597   11987    485   259
<b>ion/ion-java/text                      74    2446    9657   12103    462   266</b>
xml/javolution/manual                  71    4880    8410   13290    504   263
xml/fastinfo-manual                    87    8017    5699   13716    377   284
xml/xstream+c-fastinfo                 72    7091    6686   13777    345   264
xml/xstream+c-woodstox                 74    4570    9479   14049    525   273
json/org.json/manual-tree              66    6474    9088   15562    485   259
json/json.simple/manual                68    6845    9235   16080    495   265
json/javax-stream/glassfish            70    6335   10898   17233    468   253
json/svenson/databind                  69    4901   16382   21283    495   267
json/jsonij/manual-jpath               66   22207   11333   33540    478   258
json/argo/manual-tree                  64   69562   15811   85373    485   263
</pre>



<h3>Cost of features</h3>
shows performance vs convenience of manually-selected libs.
<ul><li>cycle free, schema known at compile time, manual optimization: kryo-manual, msgpack/manual</li>
<li>cycle free, schema known at compile time: protostuff, fst-flat-pre, kryo-flat-pre. (note: protostuff uses class generation while the other two just require a list of classes to be written)</li>
<li>cycle free, schema UNKNOWN at compile time: fst-flat, kryo-flat, protostuff-runtime, msgpack/databind</li>
<li>full object graph awareness, schema UNKNOWN at compile time: fst, kryo.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x234&chd=t:550,506,633,580,745,826,991,943,1002,1804,1889|616,796,778,841,1152,1072,1304,1383,1344,1687,1670&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,3559&chxr=1,0,3559&chxt=y,x&chxl=0:|kryo-serializer|fst|msgpack%2Fmanual|fst-flat|msgpack%2Fdatabind|kryo-flat|protostuff-runtime|fst-flat-pre|kryo-flat-pre|protostuff|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x234&chd=t:131,132,146,146,150,151,165,177,188,204,203|80,80,87,87,89,90,86,91,98,110,113&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,316&chxr=1,0,316&chxt=y,x&chxl=0:|fst|fst-flat|kryo-serializer|kryo-flat|fst-flat-pre|protostuff-runtime|protostuff|msgpack%2Fmanual|msgpack%2Fdatabind|kryo-flat-pre|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                            73     550     616    1166    211   131
protostuff                             97     506     796    1302    239   150
kryo-flat-pre                          68     633     778    1411    212   132
fst-flat-pre                           67     580     841    1421    251   165
protostuff-runtime                     78     745    1152    1897    241   151
kryo-flat                              66     826    1071    1898    268   177
msgpack/databind                       66     991    1303    2295    233   146
fst-flat                               64     943    1383    2326    314   204
msgpack/manual                         68    1002    1343    2346    233   146
fst                                    73    1804    1687    3491    316   203
kryo-serializer                        79    1889    1669    3559    286   188
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                            73     550     616    1166    211   131
protostuff                             97     506     796    1302    239   150
protobuf/protostuff                    97     555     772    1326    239   149
protostuff-manual                      64     633     768    1401    239   150
kryo-flat-pre                          68     633     778    1411    212   132
fst-flat-pre                           67     580     841    1421    251   165
minified-json/dsl-platform             56     637     813    1450    353   197
protobuf/protostuff-runtime            76     617     846    1462    241   150
kryo-opt                               73     644     841    1485    209   129
wobly-compact                          51     867     654    1521    225   139
wobly                                  53     856     689    1545    251   151
protostuff-graph                       91     781     816    1597    239   150
json/dsl-platform                      57     651    1106    1757    485   261
protostuff-graph-runtime               68     904     948    1852    241   151
protostuff-runtime                     78     745    1152    1897    241   151
kryo-flat                              66     826    1071    1898    268   177
java-manual                            69    1059     993    2052    255   147
smile/jackson/manual                   64     982    1151    2132    341   244
smile-col/jackson/databind             66     874    1296    2170    252   165
cbor/jackson/manual                    67     971    1216    2188    386   238
cbor-col/jackson/databind              69     937    1355    2292    251   165
msgpack/databind                       66     991    1303    2295    233   146
fst-flat                               64     943    1383    2326    314   204
msgpack/manual                         68    1002    1343    2346    233   146
protobuf                              150    1522     858    2380    239   149
cbor/jackson+afterburner/databind      73    1033    1433    2466    397   246
smile/jackson+afterburner/databind     72    1075    1415    2490    352   252
thrift-compact                        145    1633    1013    2646    240   148
json/jackson/manual                    66    1202    1479    2681    468   253
json-col/jackson/databind              74    1076    1635    2711    293   178
jboss-marshalling-river-ct-manual      71    1600    1163    2764    289   167
json/fastjson/databind                 75    1426    1401    2827    486   262
scala/sbinary                         538    1711    1242    2953    255   147
cbor/jackson/databind                  73    1171    1858    3029    397   246
json/jackson+afterburner/databind      73    1257    1790    3047    485   261
thrift                                146    2232     879    3110    349   197
avro-generic                          398    1992    1318    3310    221   133
avro-specific                          99    1785    1534    3320    221   133
json/protostuff-manual                 67    1482    1939    3421    449   233
fst                                    73    1804    1687    3491    316   203
kryo-serializer                        79    1889    1669    3559    286   188
json/protostuff-runtime                72    1628    1959    3587    469   243
json/jackson-jr/databind               68    1558    2187    3745    468   255
json/jackson/databind                  66    1524    2325    3849    485   261
smile/jackson/databind                 67    1740    3155    4895    338   241
xml/aalto-manual                       72    2153    3013    5166    653   304
jboss-marshalling-river-ct             67    3074    2127    5201    298   199
xml/woodstox-manual                    69    2733    4237    6970    653   304
jboss-marshalling-river-manual         72    1858    5155    7013    483   240
<b>ion/ion-java/binary-symtabs            67    4256    3834    8090    302   214</b>
xml/jackson/databind                   72    3021    5157    8179    683   286
json/gson/manual                       77    4296    4605    8901    468   253
hessian                                66    3548    5376    8924    501   313
json/json-smart/manual-tree            67    5337    3975    9312    495   265
json/gson/databind                     72    5115    5106   10221    486   259
<b>ion/ion-java/binary                    68    4993    5350   10343    394   298</b>
bson/jackson/databind                  68    4853    6447   11300    506   286
bson/mongodb/manual                    68    2852    8609   11462    495   278
xml/xstream+c-aalto                    67    3815    8112   11927    525   273
json/gson/manual-tree                  86    5390    6597   11987    485   259
<b>ion/ion-java/text                      74    2446    9657   12103    462   266</b>
xml/javolution/manual                  71    4880    8410   13290    504   263
xml/fastinfo-manual                    87    8017    5699   13716    377   284
xml/xstream+c-fastinfo                 72    7091    6686   13777    345   264
jboss-serialization                    78    6885    7050   13935    932   582
xml/xstream+c-woodstox                 74    4570    9479   14049    525   273
json/org.json/manual-tree              66    6474    9088   15562    485   259
json/json.simple/manual                68    6845    9235   16080    495   265
xml/JAXB/aalto                         67    5364   11683   17047    702   318
json/javax-stream/glassfish            70    6335   10898   17233    468   253
xml/xstream+c                          67    5775   12129   17905    487   244
json/javax-tree/glassfish            1423    8540   12511   21051    485   263
json/svenson/databind                  69    4901   16382   21283    495   267
xml/exi-manual                         80   15268   12490   27758    337   327
jboss-marshalling-river                69    4516   24880   29396    694   400
json/jsonij/manual-jpath               66   22207   11333   33540    478   258
java-built-in-serializer               71    5879   29864   35743    889   514
java-built-in                          65    5812   30201   36013    889   514
json/flexjson/databind                 70   14765   22653   37418    503   273
stephenerialization                    74    6917   30989   37906   1093   515
jboss-marshalling-serial               69   10297   28263   38561    856   498
scala/java-built-in                   573    9463   44565   54027   1293   698
yaml/jackson/databind                  67   21425   33439   54864    505   260
json/protobuf                         147    7535   64184   71719    488   253
json/argo/manual-tree                  64   69562   15811   85373    485   263
json/json-lib/databind                 73   33030  115059  148088    485   263
xml/JAXB                               68    5370  175467  180836    719   329
</pre>



<pre>                                   Effort          Format         Structure  Misc
kryo-manual                        MANUAL_OPT      BINARY         FLAT_TREE  [] manually optimized                                       
protostuff                         CLASSES_KNOWN   BINARY         FLAT_TREE  [] generated code                                           
protobuf/protostuff                CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] protobuf + generated code                                
protostuff-manual                  MANUAL_OPT      BINARY         FLAT_TREE  [] manual                                                   
kryo-flat-pre                      CLASSES_KNOWN   BINARY         FLAT_TREE  [] no shared refs, preregistered classes                    
fst-flat-pre                       CLASSES_KNOWN   BINARY         FLAT_TREE  [] fst in unshared mode with preregistered classes          
minified-json/dsl-platform         CLASSES_KNOWN   JSON           FLAT_TREE  [] JSON with minified property names and without default values.
protobuf/protostuff-runtime        ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  [] protobuf + reflection                                    
kryo-opt                           MANUAL_OPT      BINARY         FLAT_TREE  [] manually optimized                                       
wobly-compact                      MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
wobly                              MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
protostuff-graph                   CLASSES_KNOWN   BINARY         FULL_GRAPH [] graph + generated code                                   
json/dsl-platform                  CLASSES_KNOWN   JSON           FLAT_TREE  [] Serializes all properties with exact names.              
protostuff-graph-runtime           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] graph + reflection                                       
protostuff-runtime                 ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] reflection                                               
kryo-flat                          ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] default, no shared refs                                  
java-manual                        MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
smile/jackson/manual               MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
smile-col/jackson/databind         ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
cbor/jackson/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
cbor-col/jackson/databind          ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
msgpack/databind                   CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
fst-flat                           ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] fst default, but unshared mode                           
msgpack/manual                     MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
cbor/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
smile/jackson+afterburner/databind ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
json/jackson/manual                MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json-col/jackson/databind          ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
jboss-marshalling-river-ct-manual  MANUAL_OPT      BINARY         FULL_GRAPH [] full graph preregistered classes, manual optimization    
json/fastjson/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
scala/sbinary                      MISC            MISC           UNKNOWN    [] null                                                     
cbor/jackson/databind              ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  []                                                          
json/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
avro-generic                       MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
avro-specific                      MANUAL_OPT      BIN_CROSSLANG  UNKNOWN    []                                                          
json/protostuff-manual             MANUAL_OPT      JSON           FLAT_TREE  [] json + manual                                            
fst                                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] default: JDK serialization drop-in-replacement mode      
kryo-serializer                    ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] default                                                  
json/protostuff-runtime            ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] json + reflection                                        
json/jackson-jr/databind           ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/jackson/databind              ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
smile/jackson/databind             ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
xml/aalto-manual                   MANUAL_OPT      XML            UNKNOWN    []                                                          
jboss-marshalling-river-ct         CLASSES_KNOWN   BINARY         FULL_GRAPH [] full graph with preregistered classes                    
xml/woodstox-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
jboss-marshalling-river-manual     MANUAL_OPT      BINARY         FULL_GRAPH [] full graph with manual optimizations                     
ion/ion-java/binary-symtabs        MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
xml/jackson/databind               ZERO_KNOWLEDGE  XML            FLAT_TREE  []                                                          
json/gson/manual                   MANUAL_OPT      JSON           FLAT_TREE  []                                                          
hessian                            ZERO_KNOWLEDGE  BIN_CROSSLANG  FULL_GRAPH []                                                          
json/json-smart/manual-tree        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/gson/databind                 ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
ion/ion-java/binary                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
bson/jackson/databind              CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
bson/mongodb/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
xml/xstream+c-aalto                MANUAL_OPT      XML            FLAT_TREE  []                                                          
json/gson/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
ion/ion-java/text                  MANUAL_OPT      MISC           FLAT_TREE  []                                                          
xml/javolution/manual              MANUAL_OPT      XML            FLAT_TREE  []                                                          
xml/fastinfo-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
xml/xstream+c-fastinfo             MANUAL_OPT      XML            FLAT_TREE  []                                                          
jboss-serialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
xml/xstream+c-woodstox             MANUAL_OPT      XML            FLAT_TREE  []                                                          
json/org.json/manual-tree          MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json.simple/manual            MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/JAXB/aalto                     CLASSES_KNOWN   XML            FULL_GRAPH []                                                          
json/javax-stream/glassfish        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/xstream+c                      ZERO_KNOWLEDGE  XML            FLAT_TREE  []                                                          
json/javax-tree/glassfish          ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/svenson/databind              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/exi-manual                     ZERO_KNOWLEDGE  XML            UNKNOWN    []                                                          
jboss-marshalling-river            ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] full graph zero knowledge                                
json/jsonij/manual-jpath           MANUAL_OPT      JSON           FLAT_TREE  []                                                          
java-built-in-serializer           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
java-built-in                      ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
json/flexjson/databind             ZERO_KNOWLEDGE  JSON           FULL_GRAPH []                                                          
stephenerialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] null                                                     
jboss-marshalling-serial           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
scala/java-built-in                MISC            MISC           UNKNOWN    [] null                                                     
yaml/jackson/databind              ZERO_KNOWLEDGE  JSON           FULL_GRAPH []                                                          
json/protobuf                      CLASSES_KNOWN   JSON           FLAT_TREE  []                                                          
json/argo/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json-lib/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
xml/JAXB                           CLASSES_KNOWN   XML            FULL_GRAPH []                                                          
</pre>

