config files

krb5 = Kerberos authentication
/etc/krb5.conf 
/etc/samaba/smb.conf

Service config file,

/etc/init.d/winbind

Samba Logs

/log/samba/samba.winbindd
/log/samba/log.winbind

commands
kinit = requsts a Kerberos ticvket
klist = shows Kerberos tickets
wbinfo - uses winbind to query a domain
wbinfo -u
wbinfo -g


new fmgr

/etc/cron.d/kshares - this runs shares script

/etc/samba/kshares.conf



