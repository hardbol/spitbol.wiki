From Dave:

Thanks for the note. There were several reports of problems with Unicode suport, so I have removed it in Version 15.01 (released 2 January 2015).

dave



From my inbox:

Sorry for being such a nuisance, but I think I found out the offending line in the code I sent yesterday.
This is the line (2 lines --> 1 line with '+'):

        ((line ? any("doàèéìòùαβγεη") . charfnd)
+       (Output = "NOUTF:" TAB charfnd))

If "any" tries to find a char which is higher than 127, the file is written as ISO-8859. In fact, if you write:
        ((line ? any("&lcase") . charfnd)
the file is written as Unicode.

Conclusion:
if your file is intended to be Unicode, avoid standard Spitbol/Snobol pattern functions as ANY and use always Phil's substitutes. Or what about using a synonym, with OPSYN, in a special library?

best wishes,
g


Reply from Dave Shields:
	
		

Guide,

Thanks for the note.  You are not a nuisance -- help and bug reports are ALWAYS appreciated.

I'll be starting work on adding *full* Unicode support to SPITBOL as soon as I finish the port to Apple OS X and do some code cleanup.

thanks,dave
