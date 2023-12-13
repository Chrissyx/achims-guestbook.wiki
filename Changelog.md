## 2.100.1
- Fixed more HTML entities
- Fixed moderator cookie
- Fixed PHP 8.2 deprecations

## 2.100
- PHP 8 compatibility (minimum required version is now 5.5)
- Reformatted whole source code
- Fixed a lot of HTML entities (e.g. `&amp;` instead of `&`)
- Fixed redirection headers with parameters (`&` instead of `&amp;`)
- Added missing HTML tags like `<html>`
- Updated JavaScript `<script>` environments
- Added missing `global` visibility and variables declarations
- Fixed mail addresses during CSV import
- Fixed second part phrase during search
- Support for `https://` URLs
- Working help pop-up window
- Updated ICQ links and fixed MSN mail links
- Fixed cookie based moderator login
- Use bCrypt instead of MD5 for password hashing
- Added new CAPTCHA feature
- Optional UTF-8 encoded output

## 2.53
- added ignore filter to ignore entries with special words
- fixed ip filter

## 2.52
- fixed exploit to execute unwanted code

## 2.51
- added smileyfilegenerator for a lot of smileys
- added searchresults gets highlighted (thx to "sorry, i deleted your mail")
- fixed the searchroutine works with &xxxx; chars
- added searching works for the date too
- added new variable $passfornewentries to use the guestbook like a newsbook
- fixed MSN link
- added ip filter function (thx to Andrew McCormick)
- fixed that the moderator password gets changed if you save a new config (thx to Jochen Kalmbach)
- added location feature (thx to many people)
- added $showlocation to make the feature visible or not
- added $shorthelpformat (it is the new standard adjustment now)

## 2.50
- added links in the admin and moderatormails to edit or delete entries directly (thx to Dieter Haude)
- added variable to run the guestbook (one database) with different languages (thx to many people)
- added new variable pageindex to define the size of the guestbook index
- added short messenger format -> entries are smaller
- added automatic remove of invalid icq numbers
- fixed problems with website spiders (thx to Christoph Dietz)
- added hungarian language (thx to Peter Baltazar)
- fixed line break routine for long smiley lines
- fixed filetime problems (unknown function) (thx to Frank Meier)
- added yahoo messenger and msn messenger (thx to many people)
- fixed dateformat configuration
- added possibility to limit the visible smileys on the new entry page (thx to Frank Vicks)

## 2.11
- updated spanish language (thx to Toni Corvera)
- fixed long smileylines (no destroyed smileys anymore)
- changed the limit for own smileys from 21 to infinite
- added signature button on the admin change entry page (unchecked = no signature)
- fixed better handling of &#xxx; characters
- fixed the problem with not deleted *.lck files
- fixed $moderatorpass variable saving (Thx to Timo Pe)
- added new smiley insertion code for new entries (Thx to Timo Pe)
- added slovak language (thx to fi0dor)
- added icelandic language (thx to Fannar)
- added $dateformat variable to exchange the day with the month (thx to many people)

## 2.10
- working search function
- fixed mail handling for the signature file (thx to Digger)
- fixed spanish language (thx to Toni Corvera)
- fixed css file of the grey layout (thx to Stefan D�hla)
- fixed italian language (thx to Maxxer)
- added some language strings (thx to all who send me the needed languages)

## 2.09
- added possibility to add more smileys (thx to SaLaT and Rene Haber)
- fixed long line detection for special chars
- added alpha search function (not activated) - call search.php to test it
- fixed mail check (thx to SaLaT)

## 2.08
- fixed long word protection for russian and some other languages (thx to Eugenia Troyan)
- added option to fix the servertime where the script runs (thx to KHK)
- added polish (thx to Jasiek)

## 2.07
- changed cookiemanagement (thx to Lothar Geyer)
- added function to delete all local cookies
- changed only moderator functions are visible for moderators (thx to Lothar Geyer)
- fixed some russian characters (thx to NFD)
- added checkbox to store the administrator password local per cookie (thx to Lothar Geyer)
- added browser check to have the same inputwindow sizes for all browsers
- changed internal test to make the script compatible to older php versions (thx to Joe)

## 2.06
- fixed &#xxxx; chars are handled right now
- added CSV-file importutility from Uwe Hackbarth
- fixed the picturesize check (thx to b@)
- added resize index function (adminmenu)
- added rebuild index function (adminmenu)
- fixed the ignore_user_abort function (thx to Lothar Geyer)
- added maxtext javascript check (thx to Uwe Hackbarth)
- fixed admin helpfile

## 2.05
- added option that moderators get a mail if a new entry arrives the guestbook
- changed spanish language (thx to Toni Corvera)
- added chinese (thx to Weasel)
- fixed MaxPicture function
- fixed email field to accept .-_ in front of the mail address (thx to Tom)
- added danish (thx to Klaus Storch Jensen)
- fixed reset button from preview to reset special chars too (thx to Maxxer)

## 2.04
- fixed the save function for the config.php file (thx to Lothar Geyer)
- changed the layout from the configuration screen
- changed moderators can delete more than one entry at once (idea from Lothar Geyer)
- changed moderators can change the wordfilter (idea from Lothar Geyer)
- added charset tag to display all languages correctly (thx to Lucas Zapletal)
- added czech (thx to Lucas Zapletal)
- added finnish (thx to Vesa Virlander)

## 2.03
- added showsmileys (thx to Uwe Hackbarth)
- added showoptions (thx to Uwe Hackbarth)
- added showhelp (thx to Uwe Hackbarth)
- added previewchecked (thx to Uwe Hackbarth)
- added emotionchecked (thx to Uwe Hackbarth)
- added install.txt for installation instructions
- changed the new layout a little bit

## 2.02
- added russian (thx to Victor)
- fixed the [PIC] tag from some help files (thx to Ronny Lachner)
- added a new layout (thx to Steve) / copy all files from /layout into the main directory
- added maxline protection
- added maxpictures

## 2.01
- fixed the html tag error (thx to Ronny Lachner)
- added default language for false writen language shortcuts (thx to Philippe Guilbert)
- fixed some errors within the french language file (thx to Philippe Guilbert)

## 2.00b6
- fixed automatic date removing if you edit entries
- added spain (thx to Muc Look especially his girlfriend)

## 2.00b5
- changed some routines within tools.php for speed improvement
- added dutch (thx to Muc Look)
- added newdateonedit variable to change the date for edited entries
- added index.html file to redirect the browser to guestbook.php (thx to SpawnTDK)

## 2.00b4
- added moderator functions (they can modify and delete entries)
- added moderator signature file (signature.mod)
- changed administrator signature file (signature.adm)

## 2.00b3
- changed better html parser
- added signature.txt to create administrator signature files

## 2.00b2
- fixed html tags (hopefully)
- changed the .html extension to .html.inc

## 2.00b1
- added send icq and aim messages if you click the icons (thx to Joseph Potechin)
- fixed `<BR>` bug if you click reset in the preview (thx to Micha)
- added portuguese (thx to Arthur M. Lee)
- fixed temp directory creation
- added maxtext variable to set the maximum amount of text per entry
- fixed " bug in preview
- some speed improvements
- new php class structure
- added ALT tags for better LYNX compatibility (thx to Administrator)
- changed tag format (<> -> []) to increase the security
- added [MAIL] tag

## 1.19
- added atomatic temp directory creation (thx to Danska)
- added maximal smileys per entry (thx to SpawnTDK)
- fixed reset button from the preview view

## 1.18
- added italian (thx to Dario)
- added the logged ip is visible in the guestbook view if you are logged in as admin
- fixed the admincookie will be overwriten if you specify a new adminpass after relogin
- reduced namelength to 20 chars in new.html

## 1.17
- added admin can get a mail if someone posts a new entry (thx to SpawnTDK)
- added warning if you delete an entry direct in the guestbook view (thx to SpawnTDK)
- fixed entry delete routine

## 1.16
- added automatic return to the actual page if you delete or edit something direct in the guestbook view
- fixed long line protection (the textfield was sometimes empty) (thx to SpawnTDK)

## 1.15a
- fixed buffer overflow for many smileys (thx to Bushman)

## 1.15
- added range delete
- changed filter.dat into wordfilter.dat
- removed wordfilter and htmlfilter for admin inputs
- fixed html commands are alowed only within the textfield
- fixed length from url input (max = 100 chars)
- fixed some filter replacements

## 1.14
- fixed missing </TD> in body.html (thx to Joseph Lucidity)
- restructured long line protection
- fixed missing </TD> in preview.html (thx to Joseph Lucidity)
- fixed <form> bug in preview.html
- restructured error messages
- added the reset button from preview don't reset the input values
- added a clear botton
- added french (thx to Joseph Lucidity)

## 1.13
- added messenger support can be disabled
- added swedish (thx to Sebastian Djupsj�backa)

## 1.12
- removed the ugly ie focus rectangle from the mail and url button
- removed the admin password from the delete and edit function in the normal guestbook view (the script takes the cookie)
- removed the fixed background from the css files for speed improvement
- fixed error reporting level (admin modul)
- added cookielifetime for the adminpass lifetime

## 1.11
- fixed better editable data files
- fixed page selection code (empty page problem)
- added direct delete and edit functionalities to the normal guestbook view (needs a login into the admin modul first)

## 1.1
- added ip logging (configurable)
- added ICQ and AIM support (old databases needs to be converted with convert.php)
- fixed the temp files are not deleted bug
- added check picture size feature
- added picture shrinking feature for big images

## 1.07
- added a floodprotection
- temp files are stored in "/temp" now
- added picture feature
- the guestbook html code is stored in extra html files now
- fixed error message translation
- the admin modul has its own directory now
- smiley inclusion per mouseclick

## 1.06
- fixed a page selection bug
- experimental long line protection
- fixed timeformat (english/german difference)
- improved long line protection (configurable)
- fixed the page selection again

## 1.05
- fixed a nasty windows bug (only first entry was visible)
- new structured color management and new layouts

## 1.04
- fixed a another little smiley bug

## 1.03
- multilanguage support English/German (please send me more languages!)

## 1.02
- some fixes in the admin modul

## 1.01
- fixed a little smiley bug
- MD5 generated passwords for more security

## 1.0
- first public release