## ancestor

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset1|TEXT|0||0
1|synset2|TEXT|0||0
2|hops|INT|0||0

## pos_def


cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|pos|TEXT|0||0
1|lang|TEXT|0||0
2|def|TEXT|0||0

## synlink

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset1|TEXT|0||0
1|synset2|TEXT|0||0
2|link|TEXT|0||0
3|src|TEXT|0||0

## synset_def

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset|TEXT|0||0
1|lang|TEXT|0||0
2|def|TEXT|0||0
3|sid|TEXT|0||0

## variant

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|varid|INTEGER|0||1
1|wordid|INTEGER|0||0
2|lang|TEXT|0||0
3|lemma|TEXT|0||0
4|vartype|TEXT|0||0

## xlink

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset|TEXT|0||0
1|resource|TEXT|0||0
2|xref|TEXT|0||0
3|misc|TEXT|0||0
4|confidence|TEXT|0||0

## link_def

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|link|TEXT|0||0
1|lang|TEXT|0||0
2|def|TEXT|0||0

## sense

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset|TEXT|0||0
1|wordid|INTEGER|0||0
2|lang|TEXT|0||0
3|rank|TEXT|0||0
4|lexid|INTEGER|0||0
5|freq|INTEGER|0||0
6|src|TEXT|0||0

## synset

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset|TEXT|0||0
1|pos|TEXT|0||0
2|name|TEXT|0||0
3|src|TEXT|0||0

## synset_ex

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|synset|TEXT|0||0
1|lang|TEXT|0||0
2|def|TEXT|0||0
3|sid|TEXT|0||0

## word

cid|name|type|notnull|dflt_value|pk
---|---|---|---|---|---
0|wordid|INTEGER|0||1
1|lang|TEXT|0||0
2|lemma|TEXT|0||0
3|pron|TEXT|0||0
4|pos|TEXT|0||0
