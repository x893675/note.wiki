## openvpn 客户端安装

* `yum install epel-release -y`

* `yum install openvpn -y`

* ```shell
  openvpn \
  --daemon \
  --cd /etc/openvpn/zhu.xiaowei \
  --config zhu.xiaowei.conf \
  --auth-user-pass /etc/openvpn/zhu.xiaowei/auth.cfg \
  --log-append /var/log/openvpn.log
  ```

