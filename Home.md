Technical Notes

1. How to increase download speed while downloading or installing any packages.

--> Mention the below parameters on this /etc/dnf/dnf.conf file.

max_parallel_downloads=10
fastestmirror=True

--> Once the above parameters add to that particular file then run the below command

dnf upgrade --refresh -y