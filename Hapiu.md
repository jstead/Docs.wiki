gss_acquire_cred() failed: Unspecified GSS failure.  Minor code may provide more information (, )

check command klist -k -e /etc/apache-zhapui.keytab

if .keytab is missing 

make sure .prov user excists in cloud

/usr/local/z**-auth ./provision-auth*.sh username.prov *password*

if access is denied use the curl command from /z**-auth/services/10_get_*hapiu-keytab.sh

 curl --data  "ServiceType=http&hostname=${myhost}" --negotiate --user : "http://zdc/WebService1/Service1.asmx/GetKeytab"

if not work specify --ntlm --*username*.prov (uses ntlm not kerbros, time/dns issue??)


