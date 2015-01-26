issues

Full backups can be ran because the last catalog is missing the full backup record or the last full could be missing or corrupt

create /tmp/links

ln -s /zyn../data/bacup/2014.12.16/*filename* /tmp/links


copy files *not needed with above sym links*

sudo find /zynstra/data/ -iname '*testrestore*' | xargs cp -t /zynstra/data/restore


