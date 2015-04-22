gss_acquire_cred() failed: Unspecified GSS failure.  Minor code may provide more information (, )

check command klist -k -e /etc/apache-zhapui.keytab

if .keytab is missing 

make sure .prov user excists in cloud

/usr/local/z**-auth ./provision-auth*.sh username.prov *password*

if access is denied use the curl command from /z**-auth/services/10_get_*hapiu-keytab.sh

 curl --data  "ServiceType=http&hostname=${myhost}" --negotiate --user : "http://zdc/WebService1/Service1.asmx/GetKeytab"

sudo curl --data  "ServiceType=http&hostname=zhapui-01" --ntlm --user "user:pass" "http://zdc/WebService1/Service1.asmx/GetKeytab" -o /etc/apache-*hapui.keytab


if not work specify --ntlm --*username*.prov (uses ntlm not kerbros, time/dns issue??)

check if ZDC is working

curl --negotiate -u : http://zdc:483/DCToolService/UService.svc/users

Below is a GPO issue

18/02/2015 23:09 : windows-zynstra-upgrade : ERROR : Process failed with exit code:1.C:\Windows\TEMP\WZU\zynstra-win-patching-framework_0.0-5_win\DEBIAN\postinst.ps1 : Exception setting 
"NotificationLevel": "Exception from HRESULT: 0x80240037"
At line:1 char:1
+ C:\Windows\TEMP\WZU\zynstra-win-patching-framework_0.0-5_win\DEBIAN\postinst.ps1 ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (:) [postinst.ps1], SetValueInvocationException
    + FullyQualifiedErrorId : CatchFromBaseAdapterSetValueTI,postinst.ps1


Provisionhapui with no trust in place

change the below to be the domain names of the local domain

/etc/zyn-auth/management-domain.properties
/etc/zyn-auth/provision.properties

then run /usr/local/z**-auth ./provision-auth*.sh username.prov/zynstra-adm *password*

Files to check config

/etc/apache2/conf.d/add_rails_to_apache




/admin = zynstra-adm + any in the Zyn HAP Business Ownrs
/operators = Cloud credentials

