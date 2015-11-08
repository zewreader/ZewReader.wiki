Welcome to the ZewReader wiki!

There are different issues while reading a text from a PDF file. 
* PDF are hard to parse as a text file due to font issues.
* There are images, block diagrams and equations in the PDF that makes reading more challenging.
* There are multi column PDF files with high formatting that makes the task of parsing the text even harder.

In ZewReader the task firstly based on iTextSharp library http://sourceforge.net/projects/itextsharp/
The lib has two main strategies for reading PDFs. a) using simple b) location based.

Based on experience. It seems by location is better, however, the problem is for multi column PDFs. Simple is better for those. 
In general, results from this iTextSharp are not really good. Specially fonts and spaces are missing in many occasions, which degrade the performance of ZewReader. 

