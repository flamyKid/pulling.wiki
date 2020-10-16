# Text parsing
Call the function to parse data from web pages:
**pulling.parsing.function(s) **

## Possible methods:
**get_text(url)** - a function returning two dictionaries, the first with text from tags (p, h, b, big, small, i, strong, sub, sup, ins, del, th, span) and the second with lists containing links from tags (img, audio, video) and links from tag(a).

url - the address of the desired page.


**find_text(url, pattern_list)** - a function that returns matches from page tags as a dictionary, where the key is a match, and the value is a search pattern by which a match or a link contained in a tag was found.

url is the address of the required page.

pattern_list - a list with templates where each template is a separate element.