## 升级内核

centos系统可以使用**elrepo**来升级内核

1. 导入key

   ```shell
   rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
   ```

2. 安装repo

   ```shell
   yum install https://www.elrepo.org/elrepo-release-7.0-4.el7.elrepo.noarch.rpm
   ```

3. 查看可用的内核包(lt为稳定版，ml为最新版)

   ```shell
   yum --disablerepo="*" --enablerepo="elrepo-kernel" list available
   ```

4. 安装最新版内核

   ```shell
   yum --disablerepo=\* --enablerepo=elrepo-kernel install  kernel-ml.x86_64
   ```

5. 查看系统可用内核

   ```shell
   awk -F\' '$1=="menuentry " {print i++ " : " $2}' /etc/grub2.cfg
   #output..
   #0 : CentOS Linux (5.4.3-1.el7.elrepo.x86_64) 7 (Core)
   #1 : CentOS Linux (0-rescue-9871dd427bb842f8ae4396c60d6abed4) 7 (Core)
   ```

6. 设置最新的内核为默认版本

   ```shell
   grub2-set-default 0
   # 0 为上一条命令输出的相应序号
   ```

### 参考链接

* https://www.cnblogs.com/xzkzzz/p/9627658.html
* http://elrepo.org/tiki/tiki-index.php