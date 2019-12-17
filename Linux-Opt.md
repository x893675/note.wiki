- [ansible记录](#ansible记录)
  - [shell模块运行sed和awk命令](#shell模块运行sed和awk命令)
- [trouble shotting](#trouble-shotting)
  - [虚拟机同步时间](#虚拟机同步时间)


## ansible记录

### shell模块运行sed和awk命令

```shell
- name: Get informations about disk percentage
    shell: >
      inxi -D | grep 'Total'| sed -e 's/.*(\(.*\)\ .*/\1/'
    register: result

- debug:
    msg: "{{ result.stdout }}"
```

## trouble shotting

### 虚拟机同步时间

起因: vmware安装的centos7虚拟机时间无法同步，进入bios查看时间是跟宿主机一样，但是开机后使用`hwclcok -r`时间是非同步的

解决办法:

* `yum install ntpdate`
* `ntpdate cn.pool.ntp.org`
* `hwclock -w`

重启即可。