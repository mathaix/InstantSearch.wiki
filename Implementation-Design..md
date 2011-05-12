Implementation

The solution implements search in two ways.
1. (Method A) for searchstrings less than (or equal) a certain length (indexstringlength)
2. (Method B) for searchstrings greater than a certian length

Method A

When the servlet starts up, it parses out the nhrp xml database file.
It creates different permutations of all the strings that consists of a property 
and puts it in a hashMap. This hashMap is linked to a SearchResults object that contains a 
list of properties.  

(Note only strings that are less than/or equal (indexstringlength) are stored in this hashMap.

This properties list is allowed to grow till maxsearchresult property setting.
However, when the indexer indexes strings with length=indexstringlength; it stores all Properties.
This is becase the Method B search operation neads a full list of properties to search against.


Looking up a search string in this HashMap is a constant time O(1) search.

Method B

After a certain length (indexstringlength), instead of searching against the HashMap database.
The search looks for  for the substring (0, indexstringlenght) in the HashMap.

It parses and indexes those results on the fly and searchs through thoses strings for property matches.
The parsing operation is a quadratic time operation. However the strings to be searched is much smaller, 
and my servlet shows very good performance.

This optimization was made to save space on the HashMap index which should be stored in memory.
However it has a good side-effect that after a certain length; the search returns back all the search results;
ie it is not limited by the maxsearchresult size.

Testing and deployment

To deploy, copy the ita.war into a tomcat webapp folder. Otherwise deploy through the admin console.
The number of search results can be changed by configuring the nhrp.properties file.

To run and test, open a browser window (firefox or chrome) and navigate to MailScanner has detected a possible fraud attempt from "localhost:8080" claiming to be http://localhost:8080/ita/index.html

The servlet takes some time to initially load; so it maybe necessary to change the time out setting on the server.
tomcat should also be configured to use 1024m heap size.