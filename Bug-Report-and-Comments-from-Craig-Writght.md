From dave:

Please try the latest and greatest, V15.05, released 2 January 2015. See bit.ly/1tHOQCi for more details (There is also new page Release-Notes in the wiki with the same information.

thanks

From the inbox:

Dave, I hate to be the bearer of bad news, but I think I have found a minor bug (probably mostly cosmetic) in the version of Spitbol for Linux that you recently posted.

If you look at lines 7938/7947 of v38.min, you will find two minor errors:

   7938  *
   7939  *      LISTING HEADER MESSAGE
   7940  *
   7941  HEADR  DAC  B$SCL
   7942                  DAC  25
   7943                  DTC  /Macro SPITBOL Version 3.7/
   7944  *
   7945  HEADV  DAC  B$SCL            FOR EXIT() VERSION NO. CHECK
   7946                  DAC  4
   7947                  DTC  /3.8.1/


I think that line 7943 should be 3.8.1 and not 3.7 (perhaps 3.8 would be okay)

I think that line 7946 should be DAC 5 instead of DAC 4

I am sending you my comments by private email instead of posting them on the blog.
--Craig

  Java programmer, Spitbol lover since college at Ohio State, and woodturner (hobby only)
dave shields
	
Jul 14 (3 days ago)
		
to Craig
Craig,

Many thanks for the bug report. It's been fixed in the master branch. I included your bug report in the commit log.

BTW, there's no need to send bug reports by private e-mail: public post, passenger pigeons, whatever -- any method works.
dave


dave shields
	
Jul 14 (3 days ago)
		
to Mark, Peter, Mike, Craig
Craig,

Thanks again. See also my latest blog post:

http://daveshields.wordpress.com/2012/07/14/in-praise-of-git-and-its-hub-bug-fixing-made-easy/
Craig Wright woodturnerdude@gmail.com
	
Jul 15 (2 days ago)
		
to me
Thanks for the praise on your blog, but I am not sure the "bug" is completely fixed. Playing around I changed the version from 3.8.1 to 3.8.2 (in v38.min), ran make, and now I see this:

On the screen:
     [cjwright] everest:/home/cjwright/spitbol-linux> ./spitbol -l -x
-c demos/hi.spt
     LINUX SPITBOL  Release 3.8.21 Copyright 1987-2012 Robert B. K. Dewar and Mark Emmer.
     hello

in demos/hi.lst:
     Macro SPITBOL Version 3.81
     80386  07/15/12 09:40:20

Where is the extra "1" at the end of the version number (both on screen and in the .lst files) coming from? Also looks like multiple spaces after LINUX SPITBOL (perhaps that is what you intended to do).

As for me reading the Minimal source, I am an old assembler programmer at heart. But I have to admit that I did not read the source until after I had found that the version number in the .lst files was still
3.7 and not 3.8
Craig Wright woodturnerdude@gmail.com
	
Jul 15 (2 days ago)
		
to me
Also, you don't know how happy it makes me to know that you are working on porting Spitbol to the mac. I am more than willing to help out with some testing.
