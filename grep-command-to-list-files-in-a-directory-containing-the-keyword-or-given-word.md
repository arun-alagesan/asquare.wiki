# Recursive use of grep
If you have a bunch of text files in a directory hierarchy, e.g, the Apache configuration files in /etc/apache2/ and you want to find the file where a specific text is defined, then use the -r option of the grep command to do a recursive search. This will perform a recursive search operation trough files for the string "mydomain.com" (as shown below) in the directory /etc/apache2/ and all its sub-directories:
```
grep -r "mydomain.com" /etc/apache2/
```
Alternatively, the following command may be used:
```
grep -R "mydomain.com" /etc/apache2/
```

# How to list only the names of matching files
You must use the -l option to list file names whose contents mention a particular word, for instance, the word 'primary', using the following command:
```
grep -l 'primary' *.c
```

# And combining -l and -R 
The command outputs only the matching files containing the searched word.

``` ************
/ # grep -Rl "https://localhost:" /usr/share/nginx/html
/usr/share/nginx/html/_next/static/chunks/3911-eb4e3b1e88f20781.js
/usr/share/nginx/html/_next/static/chunks/4781-03c5918526ef68ba.js
/usr/share/nginx/html/_next/static/chunks/pages/space/CustomResource-641bb49cf908f720.js
/usr/share/nginx/html/_next/static/chunks/pages/space/facilitiesManagement-50e9cfc06812937b.js
/usr/share/nginx/html/_next/static/chunks/pages/bookSpaces/BookRoom-22a887c20dc44f36.js
/usr/share/nginx/html/_next/static/chunks/pages/bookSpaces/bookroom/searchList-c75ddf806bda443f.js
/ #
```