Full text search engine is used to find a pattern in the text. 

For example, I want to find "ell" in the phrase "Hello world!". 

That`s how it will look like:

![image](https://github.com/martasumyk/autocomplete_trees/assets/116710765/5a7f6a5c-ca6b-4d72-99d0-cec2ebd442f1)

To perform the full text search firstly we build suffix tree for the phrase of text. Then we traverse it by the letters of the pattern that we search. If in children of current node there is no next letter, we return that the pattern doesn`t match.