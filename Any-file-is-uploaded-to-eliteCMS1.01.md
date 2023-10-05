Name of the affected product：elitecms

The affected version：1.01

Vulnerability type：Arbitrary file upload


Details are as follows：

1.Download address: http://www.elitecms.net/download.php?download=eliteCMS

2.After the download is complete, the installation is complete as follows:

<img width="415" alt="image" src="https://github.com/Num-Nine/CVE/assets/137511016/e582cc55-922a-4a75-9bfa-a13030b62f73">

3.Use the default account information to log in to the background and access the following address       /admin/manage_uploads.php

<img width="415" alt="image" src="https://github.com/Num-Nine/CVE/assets/137511016/e582cc55-922a-4a75-9bfa-a13030b62f73">

4.Test by uploading phpinfo

<img width="214" alt="image" src="https://github.com/Num-Nine/CVE/assets/137511016/8ad9cc79-2bea-4051-9b96-8145dff78132">

<img width="556" alt="image" src="https://github.com/Num-Nine/CVE/assets/137511016/ad162022-aedc-475f-8ea4-a834b7545a20">

5.Access test after upload

<img width="676" alt="image" src="https://github.com/Num-Nine/CVE/assets/137511016/a6cdeb74-3a40-4c87-ba61-df5cad644cf1">

No verification results in any file upload


