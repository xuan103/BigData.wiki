Welcome to the BigData wiki!

# 認識 Linux 伺服器

 - 早期的 Linux 伺服器主機

    - 早期的 Linux 伺服器會接著很多個螢幕與鍵盤, 每個螢幕上面都會有一個終端機 (terminal), 我們可以透過鍵盤輸入命令，將任務交給伺服器運算, 最後將結果顯示在螢幕上面

 - 如今的 Linux 伺服器主機

    - 現在的 Linux 伺服器除了透過實體線來取得終端機 (terminal) 之外, 還能使用個人電腦、手機甚至平板, 透過網路連接 Linux 伺服器.

# 遠端金象盃 Linux 伺服器

# 事前準備

 - Putty ( SSH 遠端連接工具 ) :
https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe

 - FortClient ( VPN 工具 ) :
https://goo.gl/FSDv2n

# 範例帳號 :

 - 140.116.163.132  (遠程網關)  
 - 172.20.105.101:2222  (Host Name & port)
 - gec015  (login)
 - FW3AFS3CAN  (passwd)

# VPN 步驟

    - 下載 > yes 同意 > VPN only > next ... > finish .

    - 桌面盾牌圖示 > 遠程訪問 > 配置 VPN > 設定連接名 > 遠程網關: 140.116.163.132 > 認證: 保存登錄名 > 用戶名: gec015 > 應用 > 關閉 .

    - 登陸: 密碼:FW3AFS3CAN > 連接 .

    - 若練習完後須 `中斷連線` 才可連至外網.

# SSH 連線 – 取得 Terminal

    - 打開 putty 

    - Host Name (or IP address): 172.20.105.101

    - port: 2222

# Linux 基礎命令

- 主機名稱與使用者名稱

    - gec015@zeppelin:~$

        - gec015: 使用者名稱

        - zeppelin: 主機名稱

        - ~: 目前所在目錄

# 查詢使用者名稱

- 查詢目前的使用者名稱

$ `whoami`
    
    gec015
    
 - 查詢目前的主機名稱

$ `hostname`
    
    zeppelin
    
# 目錄位置

 - 在 Linux 中所有的目錄都是從根目錄開始

    - /  代表的是根目錄

    - ~ 代表的是家目錄

    -  . 代表的是目前所在的目錄

    - .. 代表的是目前所在位置的上一個目錄

- 目前的位置在家目錄

`gec015@zeppelin:~$`

# 切換目錄

 - 切換到根目錄

$ `cd /`
    
    gec015@zeppelin:/$
    
 - 切換回家目錄

$ `cd ~`
    
    gec015@zeppelin:~$
    
- 切換到上一頁

$ `cd ..`
    
    gec015@zeppelin:/home$
    
 - 切換回家目錄

$ `cd`
    
    gec015@zeppelin:~$
    
 - 查看當前目錄位置
$ `pwd`
    
    /home/gec015  <-- 家目錄原來是根目錄下面的 home 資料夾中的 gec015 資料夾
    
## 練習(1)
    
    gec015@zeppelin:~$ cd /  (到跟目錄)
    
    gec015@zeppelin:~/data$ cd  (回家目錄)
    
    gec015@zeppelin:/opt$ cd ..  (回家目錄)
    
    gec015@zeppelin:~/data/hello$ cd /home/gec015  (回家目錄)

# 查看目錄 

gec015@zeppelin:~$ `ls -al`
    
    total 40
    drwx------ 4 gec015 gec015 4096 10月  3 06:55 .
    drwxr-xr-x 1 root   root   4096  9月 25 06:46 ..
    -rw------- 1 gec015 gec015   44 10月  3 06:55 .bash_history
    -rw-r--r-- 1 gec015 gec015  220  4月  4  2018 .bash_logout
    -rw-r--r-- 1 gec015 gec015 3771  4月  4  2018 .bashrc
    drwx------ 2 gec015 gec015 4096 10月  3 06:50 .cache
    -rw-r--r-- 1 root   root    143  9月 25 06:45 .hiverc
    -rw-r--r-- 1 gec015 gec015  807  4月  4  2018 .profile
    drwxr-xr-x 2 gec015 gec015 4096  9月 25 06:45 .ssh
    檔案權限      擁有者 擁有群組 大小 最後修改日期  名稱
    
 - drwx------ : 

    - d:文件類型 ; d:資料夾, -:檔案.
    - rwx:擁有者權限 ; r:可讀取, w:可寫入, x:可執行, -:沒有權限.
    - ---:群組權限
    - ---:其他權限

# 建立目錄

 - 建立目錄

gec015@zeppelin:~$ `mkdir hello`


gec015@zeppelin:~$ `ll`
    
    total 44
    drwx------ 5 gec015 gec015 4096 10月  3 07:31 ./
    drwxr-xr-x 1 root   root   4096  9月 25 06:46 ../
    -rw------- 1 gec015 gec015   44 10月  3 06:55 .bash_history
    -rw-r--r-- 1 gec015 gec015  220  4月  4  2018 .bash_logout
    -rw-r--r-- 1 gec015 gec015 3771  4月  4  2018 .bashrc
    drwx------ 2 gec015 gec015 4096 10月  3 06:50 .cache/
    drwxrwxr-x 2 gec015 gec015 4096 10月  3 07:31 hello/
    -rw-r--r-- 1 root   root    143  9月 25 06:45 .hiverc
    -rw-r--r-- 1 gec015 gec015  807  4月  4  2018 .profile
    drwxr-xr-x 2 gec015 gec015 4096  9月 25 06:45 .ssh/
    
# 練習(2)

使用 cd 與 mkdir 命令在家目錄中建立資料夾

在家目錄建立 wk 資料夾

在 wk 資料夾中建立 data 資料夾、image 資料夾
    
    tree ~/wk
    /home/gec015/wk
    ├── data
    └── image
    
# 建立與編輯檔案 

 - 請使用 cd 命令切換目錄到 ~/wk/data 資料夾

$ `cd ~/wk/data`

 - 使用 nano 命令編輯檔案

$ `nano mydata.txt`

 - 請按下 Ctrl + O 來儲存檔案 
    
    File Name to Write: mydata.txt
    ^G Get Help                  M-D DOS Format               M-A Append                   M-B Backup File
    ^C Cancel                    M-M Mac Format               M-P Prepend                  ^T To Files
    
 - 接著按下 Enter  即可完成存檔.

 - 再來使用 Ctrl + x 可離開編輯模式

$ `ll`
    
    -rw-rw-r-- 1 gec015 gec015   11 10月  2 14:56 mydata.txt
    
# 查看檔案內容

 - 使用 cat 命令查看檔案

$ `cat mydata.txt`

 - 使用 rm 命令來刪除檔案

$ `rm mydata.txt`

【註】如果要刪除的是資料夾需要加一個 -r , rm -r 【要刪除的資料夾】

# 移動檔案

 - 使用 mv 命令將 mydata.txt 檔案移動到上一層目錄

mv mydata.txt ..

 - 移動到上一個目錄查看

$ `cd ..`

$ `ll`

# 練習 (3) - p29

 - 請在 ~/wk 資料夾中, 建立一個檔案叫做 HelloWorld.txt, 在裡面加入文字 HelloWorld 並且存檔, 然後使用 cat 命令讀取檔案.


































