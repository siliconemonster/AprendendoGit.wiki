# Welcome to the Teste wiki!

### cat on command line: show a files
   example: cat arrange1.py
### diff on command line: differentiate two files
   example: diff arrange1.py arrange2.py
### -u and diff on command line: differentiate two files with more context
   example: diff -u arrange1.py arrange2.py
### wdiff on command line: differentiate two files by highlighting words
   example: wdiff arrange1.py arrange2.py
### using diff to explain what changes should be made on command line: 
   example: diff -u old_new_file > change.diff
            The ">" generates a new file with the output of the diff -u
            The generated file is usually referred to as a diff file, or a patch file