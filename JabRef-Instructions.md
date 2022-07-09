# JabRef Instructions
# Setup and instructions
1. Install JabRef 4.3.x
2. Following Jabref database properties are used for every *.bib file. Please do not modify these in the file itself or using File -> Library properties
% Encoding: UTF-8

@Comment{jabref-meta: databaseType:bibtex;}

@Comment{jabref-meta: protectedFlag:true;}

@Comment{jabref-meta: saveOrderConfig:specified;author;false;year;false;title;false;}

@Comment{jabref-meta: fileDirectory:../database;}

Use of UTF-8 encoding should be informed to typesetting systems. E.g., \usepackage[utf8]{inputenc}
Head to Preferences->General, select Mark new entries with owner name: (enter your name if the field is empty) and Mark new entries with additional date. Date Format:
# BibTeX Key:
*  If two or fewer authors: lastName of both authors, year and short info from the title: e.g. VardhanRajput2002TravelDiary
*  If more than two authors: use Etc after the first author’s last name. e.g. VardhanEtc2002TravelDiary
*  Don't use any character other than numeric and alphabets.
# BibTeX Entry:
* See https://www.openoffice.org/bibliographic/bibtex-defs.html for entry type.
* Title: use **title ** case;
* If the use of small or capital letters is important for the right sense of a word “curly brackets” need to be used. Eg. {N}ew {Y}ork or {MATS}im
* Author’s name:
1. First names can be abbreviated.
2. Two or more names are separated by using “and”: e.g. M. M\”uller and F. Meyer
3. Special character must be replaced with the appropriate syntax: see http://www.bibtex.org/SpecialSymbols
4. Save pdf file under (./database/year/…); the name of the file should be the same as that of the BibTeX Key.
5. Try to find DOI (mainly available only for journal papers and conference proceedings), ISBN numbers etc.
6. Page numbers must be separated by two dashes (without any spaces): e.g. 456--476
7. Remove url if doi is available.
8. URL: In URLs "&" and "" symbols need absolutely to be replaced by typing "\&" and "\" instead.
9. Remove month, abstract, keywords, notes etc if it exist in paper.
10. Booktitle and Crossref:
* If one entry “inproceeding“ refers to a "proceedings" entry via crossref the field "booktitle" under the entry “proceedings“ must be activated.
* The field "title"in the entry "inproceedings" overwrites the field "title" in the entry "proceedings".
* "Inbook" and"book" have to be treated in the same way.
# Instructions to add an entry:
* One can use [www.doi2bib.org](http://www.doi2bib.org/) to get the bib entry data (for jabref) directly from DOI. Paste the data to the “Bibtex Source”.
* Manually enter the data (as much as available) to each field listed in item 3 above and/or required for a particular entry type.
# bib-export
https://docs.jabref.org/import-export/import/newbasedonaux