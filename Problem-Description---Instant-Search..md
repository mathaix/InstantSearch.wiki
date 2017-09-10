This is my solution to a Hiring puzzle posted on the ITA Software site. [[http://www.itasoftware.com/careers/work-at-ita/hiring-puzzles.html]].

ITA Software was recently purchased by Google. They are well known for their tough Hiring puzzles.
This is probably one of the easier puzzles on their site.

Description of the puzzle is shown below.

Instant Search

Write a Java web application which provides "instant search" over properties listed in the National Register of Historic Places. Rather than waiting for the user to press a submit button, your application will dynamically update search results as input is typed. We provide the file nrhp.xml.gz, [[http://www.itasoftware.com/careers/work-at-ita/PuzzleFiles/nrhp.xml.gz]] which contains selected information from the register's database.

Database The key component of your server-side application is an efficient, in-memory data structure for looking up properties (written in pure Java). A good solution may take several minutes to load, but can answer a query in well under 0.1 ms on a modern PC. (Note that a sequential search of all properties is probably too slow!) An input matches a property if it is found at any position within that property's names, address, or city+state. Matches are case-insensitive, and consider only the characters A-Z and 0-9, e.g. the input "mainst" matches "200 S Main St" and "red" matches "Lakeshore Dr." Note that the server's JVM will be configured with 1024M maximum heap space. 



 