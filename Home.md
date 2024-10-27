最好选择：ubuntu-22.04-x86_64

一键搭设ss和v2ray：

先更新：apt update

再安装curl：apt install curl

再安装ss和v2ray：bash <(curl -s -L https://233v2.com/v2.sh)

或这个：bash <(curl -s -L https://git.io/v2ray.sh)


万一无效使用下面：

wget https://github.com/lzf666-1029/v2ray/archive/master.tar.gz -O v2ray-master.tar.gz;tar -zxvf v2ray-master.tar.gz;cd v2ray-master;chmod +x i*;./i* -l


搭设方法2：直接采用安装X-UI的方式可视化搭设。

bash <(curl -Ls https://raw.githubusercontent.com/FranzKafkaYu/x-ui/956bf85bbac978d56c0e319c5fac2d6db7df9564/install.sh) 0.3.4.4

然后浏览器地址输入【ip：端口】，即可搭设