
1)ks-example.cfg - Copy everything below %packages to your ks.cfg  
  **Myapps Folder**  
1)Cleanup.sh - Change xxxusernamexxx  
2)FirstbootInstall.sh - Change xxxusernamexxx  
  **Install/Apache2 Folder**  
1)000-default.conf - Change xxxusernamexxx and xxxdomainxxx  
2)Apache2-install.sh - Change xxxusernamexxx  
3)Certbot.sh - Change xxxusernamexxx and xxxdomainxxx  
4)Mysql.sh - Change xxxusernamexxx and xxxpasswordxxx   
5)cli.ini - Change xxxusernamexxx and xxxdomainxxx  
6)Add www.tar.bz2 of your current backup and enable restore in installer  
  **Install/CouchPotato Folder**  
1)couchpotato-installer.sh - Change xxxusernamexxx  
2)Add CouchPotato.txt of your current setup and enable restore in installer  
  **Install/Deluge Folder**  
1)deluge_webui.sh - Change xxxusernamexxx  
2)Add web.conf and core.conf of your current setup and enable restore in installer  
  **Install/HTPCManager Folder**  
1)HTPCManager.sh - Change xxxusernamexxx  
  **Install/Headphones Folder**  
1)headphones-installer.sh - Change xxxusernamexxx  
2)Add Headphones.txt of your current setup and enable restore in installer  
 **Install/Iredmail Folder**  
1)Add config file of setup after running iredmail setup (Run installer to create config file of settings and add below to have a differ Admin account then Postmaster)  
   export FIRST_DOMAIN='xxxdomainxxx'  
   export DOMAIN_ADMIN_NAME='xxxusernamexxx'  
   export SITE_ADMIN_NAME='xxxusernamexxx@xxxdomainxxx'  
   export DOMAIN_ADMIN_PASSWD_PLAIN='xxxpasswordxxx'  
   export DOMAIN_ADMIN_PASSWD='xxxpasswordxxx'  
   export SITE_ADMIN_PASSWD='xxxpasswordxxx'  
   export FIRST_USER='xxxusernamexxx'  
   export FIRST_USER_PASSWD='xxxpasswordxxx'  
   export FIRST_USER_PASSWD_PLAIN='xxxpasswordxxx'  
 **Install/Jackett Folder**  
1)jackettinstall.sh - Change xxxusernamexxx  
 **Install/Lazylibrarian Folder**  
1)Lazylibrarian.sh - Change xxxusernamexxx  
  **Install/Mylar Folder**  
1)mylar-installer.sh - Change xxxusernamexxx  
2)Add Mylar.txt of your current setup and enable restore in installer  
  **Install/Noip2 Folder**  
1)Noip2Install.sh - Change xxxusernamexxx and xxxpasswordxxx  
  **Install/Organizr Folder**  
1)Organizr.sh - Change xxxusernamexxx  
  **Install/Plex Folder**  
1)plexinstall.sh - Change xxxusernamexxx  
  **Install/PlexAddons Folder**  
1)PlexAddons.sh - Change xxxusernamexxx  
2)Webtools.sh - Change xxxusernamexxx  
3)ombi.sh - Change xxxusernamexxx  
4)plexpy.sh - Change xxxusernamexxx  
  **Install/Radarr Folder**  
1)radarrinstall.sh - Change xxxusernamexxx  
  **Install/Samba Folder**  
1)samba.sh - Change xxxusernamexxx and xxxpasswordxxx  
  **Install/Shinobi Folder**  
1)Shinobi.sh - Change xxxusernamexxx  
  **Install/Sickrage Folder**  
1)sickrage-installer.sh - Change xxxusernamexxx  
  **Install/SinusBot Folder**  
1)sinusbot.sh - Change xxxusernamexxx  
  **Install/Sonarr Folder**  
1)Sonarrinstall.sh - Change xxxusernamexxx  
  **Install/System Folder**  
1)Cronjobs.sh - Change xxxusernamexxx  
2)Installserver.service - Change xxxusernamexxx  
3)SystemupdateCronjobs.txt - Change xxxusernamexxx  
4)host.txt - Change xxxdomainxxx, xxxPcNamexxx, and xxxStaticIpaddressxxx   
  **Install/TeamSpeak3 Folder**  
1)ts3install.sh - Change xxxusernamexxx , and xxxpasswordxxx  
  **Install/Ubooquity Folder**  
1)Ubooquity.sh - Change xxxusernamexxx  
  **Install/Webmin Folder**  
1)webmin-installer.sh - Change xxxusernamexxx  
  **Install/Zoneminder Folder**  
1)zm.conf - Change xxxpasswordxxx  
2)