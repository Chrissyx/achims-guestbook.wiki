Fork of Achims Guestbook  
http://www.lkcc.org:8500/

## Modified by Chrissyx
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

## Description
> A powerful multilanguage php guestbook which can handle really much data without the help of any known database like mySQL. You can configure the layout and some other options to adapt it to your needs. I included also an admin modul to remove or change special entries, to configure the whole script and do other important stuff. The speed is unbeatable fast and is compared to other databases just as fast or faster.