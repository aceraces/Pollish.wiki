# Optimeerimine
## Enne optimeerimist:

    External Object        QTY    Size    Download @ 56K (seconds)
    Total HTML:	        1    7238     1.64  
    Total HTML Images:	1    15038    3.20   
    Total CSS Images:	0    0        0.00  
    Total Images:	        1    15038    3.20   
    Total Scripts:	        4    87868    18.31  
    Total CSS imports:	0    0        0.00  
    Total Frames:	        0    0        0.00  
    Total Iframes:	        0    0        0.00  
 
    Total HTTP Requests : 6
    Total Size : 110144 bytes
    Download time @ 56K : 23.15 seconds

    PageSpeed index :  
    Mobile : 79  
    Desktop : 100  

## Recommendations : 
1. Eliminate render-blocking rescources  
2. Properly size images  
3. Defer unused CSS  

## Why most of the stuff that popped up, we couldn't deal with:  
In the 3rd recommendation, we couldn't delete any more than what we already had.  
For properly sizing images, we added 50x50 and 100x100 images, where it was needed, we still have the sizing error, because in jumbotron, we cannot actually use static image size, since it is responsive to 100% image size.  
And for eliminating render-blocking rescources, the only noticable size differences are with premade .js and .css files from Bootstrap and Google. One option would be to get rid of them completely and handwrite them, which we are not going to do. So we will consider this as optimized for now. 
What we did tho, was to move one of the .js files, that was only used under stats to be only there. Which made all other pages slightly faster.
## Stats afterwards 
    External Object        QTY    Size    Download @ 56K (seconds)
    Total HTML:	        1    7138     1.62  
    Total HTML Images:	1    16686    3.73   
    Total CSS Images:	0    0        0.00  
    Total Images:	        1    16686    3.73   
    Total Scripts:	        4    40231    8.62  
    Total CSS imports:	0    0        0.00  
    Total Frames:	        0    0        0.00  
    Total Iframes:	        0    0        0.00  
 
    Total HTTP Requests : 6
    Total Size : 64055 bytes
    Download time @ 56K : 13.97 seconds 
    Size won : 46089 bytes
    Time won : 9.18 seconds

    PageSpeed index :  
    Mobile : 82 (+3)  
    Desktop : 100 (+0)  
