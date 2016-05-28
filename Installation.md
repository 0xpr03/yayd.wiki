# Requirements
- MariaDB / MySQL
 - DB with user having access to it
- ffmpeg (http://ffmpeg.org/ http://johnvansickle.com/ffmpeg/)
- disk space for downloads & temporary files (>1 Gig) of yayd
- Webserver serving the processed files

# Installation
1. Setup mariaDB / mysql together with a DB and user  
   Download ffmpeg and extract it to somewhere
2. Run [install.sql](https://github.com/0xpr03/yayd/blob/master/install.sql) to create tables & procedures
3. Run yayd for the first time
4. Edit the newly created configuration file  
   Especially the ffmpeg path, temp & download directory as well as the mysql settings should be set.
5. Start yayd for a second time, check for errors


Setup mariaDB / mysql and create a DB for yayd and a user, granting it full access to the tables of the new DB.