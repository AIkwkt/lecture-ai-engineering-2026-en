# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 —
- STEP 2 [tool call] —　glossary_search_glossary({'query': '3レベル'})
- STEP 3 [tool call] —　fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 [tool call] — aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- Observations and questions — the code for me first did not work for step 3 and 4 and output for [tool call] was glossary_search_glossary, so I asked AI to help me out, and my problem was the identation I had for mcp_servers.json 

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted (Basic)
- What you did —　in "mcp_server.py" I added a server for "get_lecture_summary" and ran the code to see if it gives [tool call] of "glossary_get_lecture_summary"
- Results — It did work and [tool call] showed "glossary_get_lecture_summary" If I asked questions about the lecture 2, it also gave me the reference lecture note that in brackets ({'lecture': 2})
- Observations and questions —  Although I programed it to have several ways to search for information, using agent accurately, I can specify the program how I want the program to search for the answer. My question would be, why write it in the mcp_server.py and not mcp_servers.json since the other three commands were written there. And I would also like to know how the program does not mix where the request for the reference when the codes are written in different tabs. 
