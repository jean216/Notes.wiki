挂载Mount: sudo vi /etc/fstab ----- //servername/sharename  /media/windowsshare  cifs  guest,uid=1000,iocharset=utf8,codepage=unicode,unicode  0  0
//10.117.168.78/bundles  /home/v/vip  cifs  v,uid=1000,iocharset=utf8,codepage=unicode,unicode  0  0

Errors --------- sudo: mount.cifs: command not found  sudo apt-get install cifs-utils


l10n_projects_details
查找对应的projectid
然后找到对应的status
去/var/www/g11nRepository/l10n/constants.py 中查看对应的status代表的意思
class Project_Status
此处的status对应的是WS project的status

regular，sub是0，1
main是0,0

/home/v/g11n-grm/g11nRepository/g11nRepository/ settings_test.py
        'BACKEND': 'django.core.cache.backends.filebased.FileBasedCache',
        'LOCATION': '/var/tmp/django_cache',
        'TIMEOUT': 600,

Staging： apache---- sudo service apache2 status/start/stop

Staging： supervisor ps -aux| grep 'supervisor'|awk '{print $2}'|sudo xargs kill -9

ps -aux| grep 'celery'|awk '{print $2}'|sudo xargs kill -9
sudo supervisord -c /etc/supervisor/supervisord.conf

sudo service apache2 restart

10.117.170.191： postgesql
alter database blogbase rename to blogbase1;
服务 sudo su postgres
# 查看状态
sudo /etc/init.d/postgresql status
# 启动
sudo /etc/init.d/postgresql start
# 停止
sudo /etc/init.d/postgresql stop
# 重启
sudo /etc/init.d/postgresql restart

10.117.170.109： root/qwe123	cd /var		ps aux | grep translation-push kill -9 1251
10.117.171.135：10.117.170.109	service mysqld stop/status/start

\\10.117.168.78\e$\workspace\vI18nManager\l10n\bundles


10.117.168.56:  root/ca$hc0w  xuli/ca$hc0w
xuli_testing_GRM_winServer:  administrator/vmware2!

Error:20080 global strings are fetched from target vgr
sudo rabbitmqctl list_queues 查看消息队列
sudo rabbitmqctl stop_app 停止rabbitmq进程
sudo rabbitmqctl reset清空消息队列
sudo rabbitmqctl start_app重新启动消息队列
删除对应release 后处理脚本
包括pyc文件
重启服务

145 有个readme.txt需要配置一下编码, 除了英语的是utf-16，其他都是utf-8，145的wssm_en_US_409.rc编码也需要配成cp1252（之前是utf16，造成生成的文件里丢了几乎全部内容 ）

给带<>的字串ID添加#html正则： 

在grm数据库里搜string时，若string包含单引号，转义用再添个单引号

Idiom workbench vm: 10.117.170.219

sudo scp -r wjean@gabi-db.eng.vmware.com:/mnt/data/backup/localhost/l10ndb_prod/20170311070003.dump .

导包之后不需要重启环境 gopackage
/home/v/Auto_deploy_GRM, there is an auto-deploy script on the testing environment. If I am not in the office and you need to deploy the code, just run the script by command 'sudo python excute.py -h' you will get the information how to use it.

Auto_deploy_GRM/step_by_step$ sudo python service_restart.py

UnicodeEncodeError: 'charmap' codec can't encode character u'\ufeff' in position 0: character maps to <undefined> 是指文件带了BOM，要转成utf8 without BOM

AttributeError: ‘module’ object has no attribute ‘Release_156’ ，指缺少release_156（.py）这个类
导包时：搜索越界 Error, failed to decode JSON response from Buildapi: list index out of range
将definition file里的Build去掉即可
单撇测试：句首尾加上单撇；句中加单撇；加连续两个单撇；双引号；

Missing comments in the strings
VMTS\install\desktop\macos\uninstaller\uninstallTools\resources\French.lproj\InfoPlist.strings
VMTS\install\desktop\macos\uninstaller\uninstallTools\resources\French.lproj\Localizable.strings

Bug: 
报bug的时候，要保证在换一个dev的前提下能看懂你的bug，而且，最好能看title就知道问题出在哪儿
bug里面要有足够的信息和attachment


Query： jenkins@gabi:/mnt/data/gopackage/x162/depot/maug/crt-17q1$ l10n-util query -f viewcrt.l10n -s -q



查看windows系统位数cmd：systeminfo
Title: [GRM]: Configuration : Configuration file for 115 need to be modified for regular is wrong in session file_validator

哪个release的config
config中的哪个session
session中的哪一条
期望结果
当前结果

乱码占的字节比普通字符多

Shuhui/VMware-1登录32

P4 过期激活： https://p4user.eng.vmware.com/

phpStudy MySql  台式机数据库new: FKxBAsmA6AaVv9T4
phpStudy MySql  笔记本MySQL/MyAdmin密码: !QAZ ，用户名root
http://127.0.0.1:8080/phpMyAdmin

Git https: git –c http.sslVerify=false clone https://github.com /vmware/admiral.git workspace
Pull : When run git pull command, need skip ssl verify command:
Run: git -c http.sslVerify=false  git pull-c https://github.com /vmware/admiral.git workspace

起drop的iuuse及解决办法： Exception: Ais properties configuration error.
是wordServer挂盘没挂上，或者文件夹属性，或者mapping没做对

接口测试：http://10.117.171.135:8089/swagger-ui.html
spring.datasource.url=jdbc:mysql://10.117.171.135:3306/grmtest
spring.datasource.username=root
spring.datasource.password=qwe123456
用navicat去连

FileType:  /var/www/l10n_parser/l10nparser/base/parsertypes.py

SELECT stringid, fileid, globalid, locale, key, value, comment, type, 
       hashcode, prevhashcode, nexthashcode
  FROM l10n_strings_115 where key='sem.errors.280006'

GRM create drop报issue是在l10n_drops改状态 : issue integer 将1 改为0

导包：Warning, the source file "vdi/admin/src/main/webapp/policies/locale/bundle.properties" could not be accessed 是缺失文件

/usr/local/new_gopackage/utils/database.py line276: neely=ture,  python cli.py -na export -r xxx
/usr/local/new_gopackage/utils/tasks.py同一文件，重新写入数据库
transfer_to_utf8 list : 
### utf8 releases
    for r in ['x2','x44','x46','x50','x52']:

不翻 注释掉\Horizon\view\vdi\framework\wssm\wssm_resources\wssm_en_US_409\vdm_translate.txt


GRM需要配置config的文件类型: rtf，xliff，还有htm

Parser testing: msg - xml_vio/vio.py;	resx – xml/resx.py

[1:57:04 PM] Jun Wang王骏: 我负责的admin页面有user，user role，locale

先运行命令安装parser再使用eclips测试
E:\work\Test\Paser_test\g11n-grm\l10n_parser>python setup.py install
C:\Python27\Lib\site-packages\l10n_parser-1.0.1-py2.7.egg: copy l10nparser to
C:\Python27\Lib\site-packages
Staging：parser是独立安装在python的lib包内/usr/local/lib/python2.7/dist-packages

l10n-util verify -f vcdr.l10n 

\\10.117.168.33\Share\Temp\xuli\forGRMtest
复制 ~/g11n-grm/g11nRepository/l10n/config/data$
到 /var/www/g11nRepository/l10n/config/data 前处理设置
/var/www/g11nRepository/l10n/config/releases$
apache：sudo service apache2 restart

后处理改languages：/var/www/g11nRepository/l10n/scripts/release_47 

Supervisor    http://10.117.169.180:9001/	帐户密码：/etc/supervisor/supervisord.conf


[2016-11-14 18:05:48,980: INFO/Worker-41] l10n.func.tasks.DropBackTask[76977497-99c0-43c1-8057-b8f7582f4a29]: Reading translated file:/var/www/g11nRepository/media//125/zh_TW/20161114170218_wem-agent-installer_1.0_Drop2/Drop2-en-TD_1.vgr


• webservice链接触发：
Project#: 6242
http://10.117.169.180/l10n/sendTaskStatus/6242/1/123456 
 
 #regular generate target files. type=1

http://10.117.168.242/l10n/sendTaskStatus/6242/3/123456   #for scope report are ready for using. type = 3
http://10.117.168.242/l10n/sendTaskStatus/6242/1/123456   #regular generate target files. type=1
http://10.117.168.242/l10n/sendTaskStatus/6242/2/123456   #bugfix done. type =2


Wiki, My count
1) http://prod-ws.vmware.com/ws/home_documentation?&token=1124427010
2) https://wiki.eng.vmware.com/Worldserver

Languages
https://wiki.eng.vmware.com/Build/L10NSupport#Language_Abbreviations


BU - Products detail information from PM:
https://onevmw-my.sharepoint.com/personal/ansonz_vmware_com/_layouts/15/WopiFrame.aspx?sourcedoc={a95840c6-69c8-426c-add2-2280f01a2470}&action=edit&activeCell=%27s1-planning%20and%20summary%27!U29

GRM Migration
https://onevmw-my.sharepoint.com/personal/isong_vmware_com/_layouts/15/WopiFrame.aspx?sourcedoc=%7B84314487-E3B5-4A5B-9624-24A5CE9998C3%7D&file=GRM_Migration_Product_log.xlsx&action=default

Post-eidt
https://onevmw-my.sharepoint.com/personal/isong_vmware_com/_layouts/15/WopiFrame.aspx?sourcedoc={638b8951-2c63-4dc5-a961-978f38436194}&action=editnew&wdPreviousSession=09ba5166-9542-4bbe-89ad-d5c2b1310ea4&wdNewAndOpenCt=1486707613272&wdo=7&wdTpl=blank&wdLcid=1033&wdPreviousCorrelation=8eb6416c-3eb8-47be-a431-9b72750be6c2


GRM jenkins http://gabi.eng.vmware.com:8080/
GRM Product
\\gabi-fs\grmShare
http://gabi.eng.vmware.com/l10n/
http://gabi.eng.vmware.com/admin/l10n/releases/
WinSCP    gabi.eng.vmware.com   Jenkins/ v
Prod WS address: http://wsvr-prd-app-1.vmware.com:8080/ws/explorer?&token=659770200
 mshuhui
1!4shuHui
P4 Client the P4USERName can be found in the profile under path /etc/profile
export P4USER=mts-automation
export P4PASSWD=U9NqLq11qjd2u7T

GRM: shuhuim   !QAZ2wsx
WS: Mshuhui  1!4shuHui
GRM-MTS: mts-automation U9NqLq11qjd2u7T 

python findDupKey.py  /home/v/workspace/g11n-grm/l10n_parser/tests/data/  VMSG  vmsg

Parser:         /usr/local/lib/python2.7/dist-packages

GRM git: git@git.eng.vmware.com:/g11n-grm.git (develop) 

WS Testing: 
http://stage-ws.vmware.com/ws/login


[11:37:20 AM] Anson Zhang: https://wiki.eng.vmware.com/WorldServer/Infrastructure

[11:45:47 AM] Anson Zhang: Wiki里没有收录这两个从外网不需要VPN就能login网址：
https://prod-ws.vmware.com
http://stage-ws.vmware.com


用户名：evaxl  
密码：changeme!

GRM Testing

tmx数据库10.117.170.191	端口 5432  dbuser/dbpass  pgAdmin

10.117.169.180    v/v  gopackage   WinSCP,  Profile: xuli   1qaz@WSX

\\10.117.170.58\WSdisk
xuli_testing_GRM_winServer
xuli/ca$hc0w    administrator/vmware2!

http://10.117.169.180/l10n/release_profile.html?toedit=1

http://10.117.169.180/admin/l10n/releases/


测试环境10.117.169.180  用户名：v  密码：v

GABI_Test_M :  IP: http://10.117.170.179/   User: test, Password: test

https://opengrok.eng.vmware.com/source/

http://www.chuanke.com/v1018455-83204-111687.html

http://www.mi.com/c/xiaomizhijia/dangdaidian.html

https://trello.com/
1qaz@WSX

https://trello.com/b/xMM59RIu/2016-bugs


1638994 tra vSphere2016



建议用editplus文件编码批量转换
editplus全部打开之后（打开为何种编码不重要），选文档(Document)菜单——文件编码(File encoding)——批量转换编码(File encoding multiple)，选中全部文件后转码，然后再全部保存。
激活码：wjean/73B09-948D8-85E3C-E8AD8-8BE11

git diff --no-color --no-prefix --no-ext-diff --full-index --ignore-submodules --no-renames ffbc191f44c2693e87f366111283880f688e64e2..2b11e07041054849d10c91916ec9a9a164ef14a0 Loginsight_diff

git diff --no-color --no-prefix --no-ext-diff --full-index --ignore-submodules --no-renames BASE_CLN_XXXXX..CLNXXX > NAME_OF_DIFF_PATCH

Handoff command:
Dir to the correct Perforce Client, such as “D:\DRoot\depot\bora\vc55u3”:
l10n-util rexport –f vpx.l10n vsphere55u3_vpx(vimclients)_dropx.zip de,fr,ja,ko,zh-cn,zh-tw –p product(产品名):branch(branch名)
eg.vpxwin:vsphere60u1
ciswin:vsphere60u1
rexport -> targets
export -> EN

Then copy this zip package to Translation team.
Handback command:
Dir to the correct Perforce Client, such as “D:\DRoot\depot\bora\vc55u3”:
l10n-util import –f vpx.l10n –t D:\DRoot\xxxxxx\handback_file_path de,fr,ja,ko,zh-cn,zh-tw –r
Then input: P4 change 打开一个页面修改	
A txt file will pop up, input correct info for this check-in, then save this file.
A new changelist shown in your Perforce, it should contains your update/new files.



Do you mean that after check-in those files, then generate an esxi server build, and go to the URL to check those Spanish files?

ES: Crossport Spanish enablement files from vsphere60u2 to vmkernel-main

Crossport Spanish localization files from vsphere60u2 to vmkernel-main --PART-1
Crossport localization files from vsphere60u2 to vmkernel-main for fr, de, ja, ko, zh-cn, zh-tw--PART1

SEXi server build： 
Product	server		
			


https://rally1.rallydev.com/#/52074523709/dashboard

\\10.117.168.33\Share\GRM

vmware.webex.com
Meeting number 925455239

http://gabi.eng.vmware.com/l10n/index.html

\\winprint-pek2

whenever the virtual machine is powered on or reset, delay the boot order for:
https://bugzilla.eng.vmware.com/show_bug.cgi?id=1592441

[11:17:18 AM] Elsa(Shuhui) Ma 马树慧: 我的host
[11:17:23 AM] Elsa(Shuhui) Ma 马树慧: 10.117.168.49
[11:17:29 AM] Elsa(Shuhui) Ma 马树慧: root/ca$hc0w
[11:17:41 AM] Elsa(Shuhui) Ma 马树慧: 你可以在那上面建虚拟机  

softwareportal.eng.vmware.com

The bug is fixed and check-in done, changeset: 3988042.

Please verify it with latest build, thanks.

bug#1585204

Target file:
\\10.117.171.45\share1\fix_CISWIN_INSTALL\ciswin-standalone 

Perforce: 

//depot/bora/vsphere60u2/install/msi/ciswin-standalone/

Gobuild:

Gobuild sandbox queue ciswin


Spanish OS:

10.117.171.172

User: administrador
Psw: ca$hc0w

administrator@vsphere.local

vsphere.local

Approved by: prashanthcrkwjean	!QA

Nimbus: 
--------------------------------
2015-12-17 22:40:09 -0800: To manage this VM use "NIMBUS=sc-prd-vc034 /mts/git/bin/nimbus-rvc"
2015-12-17 22:40:09 -0800: You can kill the VM with "NIMBUS=sc-prd-vc034 /mts/git/bin/nimbus-ctl kill shuhuim-shuhui-vm-es01"
 
From: Yu Gong 
Sent: Friday, December 18, 2015 2:07 PM
To: Shuhui Ma
Subject: Nimbus tips

Path	C:\Program Files (x86)\Intel\iCLS Client\;C:\Program Files\Intel\iCLS Client\;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\;C:\Program Files\EmEditor;C:\Program Files\Perforce;C:\Program Files (x86)\Skype\Phone\;C:\Program Files\Intel\Intel(R) Management Engine Components\DAL;C:\Program Files\Intel\Intel(R) Management Engine Components\IPT;C:\Program Files (x86)\Intel\Intel(R) Management Engine Components\DAL;C:\Program Files (x86)\Intel\Intel(R) Management Engine Components\IPT;C:\Program Files (x86)\Intel\OpenCL SDK\2.0\bin\x86;C:\Program Files (x86)\Intel\OpenCL SDK\2.0\bin\x64;C:\Program Files (x86)\Intel\OpenCL SDK\2.0\bin\x86;C:\Program Files (x86)\Intel\OpenCL SDK\2.0\bin\x64;C:\Program Files\EmEditor;C:\Program Files\Perforce;C:\Program Files (x86)\Skype\Phone\;C:\Program Files\Lenovo\Bluetooth Software\;C:\Program Files\Lenovo\Bluetooth Software\syswow64;%TCROOT%\win32\make-3.81;%TCROOT%\win32\bin;%TCROOT%\win32\python-2.6.1\python.exe;P:\bin;C:\Program Files (x86)\Git\cmd;T:\win32\diffutils-2.8.7-1\bin;C:\Python27
TCROOT	T:\
P4CONFIG	D:\p4v\p4conf.conf

T:	\\build-toolchain.eng.vmware.com\toolchain
P:	\\build-apps\apps
\\vmware.com\departments

 Use putty to remotely connect to nimbus using you LDAP username / password
 
administrator@vsphere.local / Admin@123

Open putty: run as administrator 

Nimbus ip: nimbus-gateway.eng.vmware.com
Login as: own username and password

location: /mts/git/bin
 
nimbus-ctl --lease 7 extend_lease your_vm_name
  
CISWIN:
nimbus-vcdeploy-cat --lease 7  --templateName g11n-en-win2k8r2sp1-v3 --ciswinBuild sb-<build> <your_vm_name>

nimbus-vcdeploy-cat --lease 7  --templateName g11n-tw-win2k8r2sp1-v3 --ciswinBuild ob-3488875(official build#) TW_vm1
ob： official build
sb: sandbox build
 
nimbus-vcdeploy-cat --lease 7  --templateName g11n-en-win2k8r2sp1-v3  shuhui_ENU_vm01
 
https://wiki.eng.vmware.com/DSG/G11nQA/G11nQA-VCESX/Nimbus 
http://sc-prd-rdops-templates.eng.vmware.com/nimbus-templates/?C=M;O=D 
 
exit
nimbus-rvc  /ls 
vm.ip 0

nimbus-genericdeploy 
---------------------------


