# php-gurukul-shopping-portal-xss-poc

## Description

Phpgurukul shopping portal project is vulnerable to stored Cross-Site Scripting (XSS)

</br>

**Exploit Title:** Phpgurukul shopping portal stored - XSS

**Exploit Author:** Sanjeev Rathore

**Vendor Homepage:** https://phpgurukul.com/

**Software Link:** https://phpgurukul.com/shopping-portal-free-download/

**Tested on:** Linux

## Steps to Reproduce

1.   Visit:- http://localhost//shopping/
2.   Register and login with new user
3.   Register and Login:- http://10.133.130.246/shopping/login.php
4.   After Adding and login to new user go to profile page
5.   Go to profile:- http://localhost/shopping/my-account.php
6.   Update the Profile with xss payload.
7.   visit the page again :- http://localhost/shopping/my-account.php
8.   Now your xss payload is working
