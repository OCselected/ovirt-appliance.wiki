## engine-appliance制作流程

### 环境准备

需要准备一台能够连接互联网的机器（需要开启CPU虚拟化支持），内存需要大于5G，磁盘可用空间大于10G；准备Fedora20的安装介质。

* 搭建制作环境

 * 安装Fedora20系统

 * 配置系统软件源

   ```
   # yum -y install http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
   ```

 * 安装系统工具包

   ```
   # yum -y install net-tools vim git
   ```

 * 安装依赖包

   ```
   # yum install -y lorax pykickstart virt-install libguestfs-tools imagefactory oz
   ```

 * 设置SELinux模式

   ```
   # setenforce 0
   # sed -i "s/^SELINUX.*/SELINUX=permissive/g" /etc/sysconfig/selinux
   ```

 * 清空防火墙规则

   ```
   # iptables -F
   # service iptables save
   ```

### 制作Appliance

* clone项目到本地

  ```
  # mkdir /appliance
  # cd /appliance
  # git clone git://gerrit.ovirt.org/ovirt-appliance
  # cd ovirt-appliance
  # git checkout ovirt-3.5
  # git submodule update --init
  # cd engine-appliance
  ```

* 设置imgfac版本

  ```
  # echo 'VERSION="1.1.7"' > imagefactory/imgfac/Version.py
  ```

* 制作Appliance

 > ######注意
 > 制作过程自动化完成，最终生成.ova文件

  ```
  # make
  ```

### 定制化

* 软件包相关参数修改

 * 修改软件源

 * 增加软件包

* 制作过程虚拟机参数修改

 * 修改磁盘大小

   ```
   # vim Makefile
   VM_DISK ?= $(shell expr 20 \* 1024)
   ```

 * 修改内存大小

   ```
   # vim image-tools/anaconda_install
   VM_RAM=${6:-4096}
   ```

* 模板参数修改

 * 修改磁盘大小

   ```
   # vim Makefile
   VM_DISK ?= $(shell expr 20 \* 1024)
   ```

 * 修改内存大小

   ```
   # vim Makefile
   OVA_RAM ?= 16384
   ```

 * 修改CPU数量

   ```
   # vim Makefile
   OVA_CPUS ?= 4
   ```
