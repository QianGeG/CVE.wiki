0.Open source address：

https://github.com/GetSimpleCMS/GetSimpleCMS

1.GetSimple Version：3.4.0a

2.Download address: https://codeload.github.com/GetSimpleCMS/GetSimpleCMS/zip/refs/heads/master

3.Vulnerability type: Storage xss


4.After installation, open the following address:

/admin/components.php

5.Insert xss code: <script>alert(1)</script>

![image-20231009235129201](https://github.com/Num-Nine/CVE/assets/137511016/2e9ab62b-892d-4194-9c41-072e4db718fd)


6.xss is triggered by accessing the foreground
![image-20231009235157651](https://github.com/Num-Nine/CVE/assets/137511016/239290cc-c3ce-4ab9-a764-5a6176b90390)
