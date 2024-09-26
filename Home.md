
> 制作：2024.04 苏超
> 更新：2024.09.24  v6 苏超
### 一、个人账号建立

1、向管理员提供一个用以绑定超算账号的手机号码；
2、等待收到短信后，打开[曙光超算官网链接](https://ac.sugon.com/)，使用手机号验证码登陆，登陆后点击右上角的用户名→个人中心→系统安全→重置登录密码，绑定邮箱和微信（建议，可选）
![image.png](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202404281632738.png)
3、系统使用的说明书见官方[链接](https://ac.sugon.com/doc/1.0.6/30000/)，以下内容将结合实际使用进行说明。
4、账号登陆，有两种方式：<span style="background:#F0A7D8">客户端</span>或<span style="background:#ADEFEF">使用xshell等软件ssh登陆</span> ，可任选一种登陆，<font color=#FF0212>推荐使用官方客户端，其功能较为丰富</font>
- 客户端登陆：具体方法见[登录平台 | 超算互联网 (scnet.cn)](https://www.scnet.cn/help/docs/mainsite/user-guide/singin-and-login/login/)
- xshell登陆：
		网页登陆后，点击上方的E-shell命令行
		![image.png|700](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202404281648340.png)
		点击右上角的🔑图标可以获取主机、端口号 、用户名信息和下载密钥，使用这些信息可以登录xshell，相应过程省略。
		![image.png|700](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202404281652149.png)
		其它相关功能请大家参考官方说明
		请注意：❗官方提供的快传速度会更快，文件传输推荐使用官方快传

5、个人账号默认登陆位置为子账号目录，该目录仅供一个子账号用户使用，其余同组用户无法访问，默认分配大小为100G，**如需要扩大个人账号空间存储，请联系管理员说明情况并调整本部分存储。请大家合理使用存储空间，避免空间浪费**
6、**推荐将常用软件安装在共享目录下**，这样所有人均可以使用这些软件，共享目录地址为/work/share/acrdpdqvby，请在首次登陆账号后使用命令建立软连接或者自定义命令实现切换，方便以后使用，建立软连接（软连接类似于windows快捷方式，实际改动的还是共享目录下的内容)❗<font color=#FF0212>请注意，不要随意删除共享目录下的软件和环境，以防影响他人使用</font>：

```bash
ln -s /work/share/acrdpdqvby
```

7、注意：<font color=#FF0212>登陆节点不要运行任务！❗</font>
提交任务使用slrum调度系统，与天河二号超算调度系统一致，但命令的名称有变化。请在使用前详细阅读说明书：[SLURM 作业调度系统 | 超算互联网 (scnet.cn)](https://www.scnet.cn/help/docs/mainsite/user-guide/appendix/slurm/)

8、自定义环境变量，我们已将常用软件（如：plink、gcta、conda等）和命令的环境写入了公共文件，按照如下操作：

- 首次登陆命令行或者xshell
- 将公共环境变量文件加入个人账号的环境变量：

```shell
echo -e '# Source share definitions\n. /work/share/acrdpdqvby/.bashrc\n' >> ~/.bashrc
source ~/.bashrc
```
- 通过`yhi`命令测试是否成功，返回节点信息则成功
- 成功后就可以使用yhbatch、yhi、yhq、scancel管理作业，更多自定义功能请自行修改。

### 二、日常使用注意事项

1、<font color=#FF0212>登录节点用于编译和编辑工作，请勿在登录节点直接运行程序；</font>

2、个人数据实际存储在个人账号目录。但<font color=#FF0212>使用共享目录的软件时请不要随意删除，避免影响其他人使用；</font>

3、任务管理和环境配置均独立，请大家自行处理，如使用过程中遇到不确定的问题，请大家在内部交流群交流；<font color=#FF0212>注意：服务器有module管理系统！可以尝试直接调用上面的软件</font>

4、网页登陆后可以使用Rstudio、VScode等软件，请先根据官方文档学习；
<span style="background:#ADEFEF">可以使用群组共享的Rstudio或者vscode镜像，一个Rstudio示例如下：</span>
- 网页登陆曙光超算个人账号，鼠标放置于科学计算上，点击展开栏里面的容器，点击镜像仓库
- ![image.png|575](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202405071501791.png)
- 搜索:suc，找到Rstudio的镜像
- 可以在我的镜像里面找到这个镜像 r4.2_conda:v1，点击右侧的克隆
- ![image.png|625](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242016676.png)

- 点击上面的容器实例，左上角的创建容器，右侧的自定义创建，根据图中内容选择好后，点击创建
- ![image.png|625](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242018585.png)
- ![image.png|625](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242019529.png)

- 等待资源配置完成。完成后点击**进入**可进入Rstudio网页，右侧按钮可以进入SSH命令行
- ![image.png|675](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202405071514612.png)
- <font color=#FF0212>注意：作业完成后请在此页面点击停止，否则会造成机时浪费，如设置了作业时长限制，注意保存数据与结果</font>
- Rstudio页面默认无法联网，共享的镜像里面已经有大部分常用包，如有网络需要，请向工程师反馈。

拷贝共享的环境至自己的Rstudio镜像：
 - 回到登陆节点，将共享的rstudio环境克隆到自己的账号下，使用
 
```shell
conda create -n rconda --clone rstudio420
```

 - ![image.png|625](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242012035.png)
 - 克隆成功后，进入容器的SSH登录界面
 - ![image.png|625](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242026250.png)
 - 执行：❗<font color=#FF0212>注意，删除操作有危险性，请一定确保下面的命令没有输入错误！！！否则可能造成数据的误删除</font>

```bash
 sudo rm -r /opt/conda/*
 user=$(whoami)
 sudo ln -s /work/home/${user}/.conda/envs/rconda/* /opt/conda/
```
 - 关闭ssh页面，进入Rstudio页面，点击右下窗口的packages，点击刷新，R包即可更新正常使用
 - 回到容器界面，点击右侧菜单里面的<font color=#FF0212>保存镜像</font>，改变标签，如v2，
 - ![image.png|650](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242100205.png)
 - ![image.png|475](https://bucketforpiclist.oss-cn-guangzhou.aliyuncs.com/202409242101593.png)
 - 然后需要重新创建一个自定义容器，选择v2的镜像文件，然后就可以正常使用


新安装R包的步骤：
- 激活账号的conda环境，使用conda进行安装，以coloc包为例，R包均要以r-<包名>的形式写上，支持一次安装多个包，只需要依次在`conda install -c conda-forge r-coloc`后面添加即可

```bash
source activate rconda
conda install -c conda-forge r-coloc
```
- 安装成功后，回到Rstudio内，刷新packages，即可正常使用。

5、西北一区为cpu计算资源，华北一区为gpu计算节点，默认在西北一区进行计算；

6、服务器命令行中，推荐使用conda搭建R环境，如果没有其它要求，可以使用已经搭建好的共有R语言conda环境，具体使用方法如下：

- 每次使用直接可以激活conda的R环境（或者写在脚本里面）：

```bash
source activate R4.3_env
```
- 激活环境后R可正常使用，此时可以提交任务进行计算，推荐使用Rscript运行R脚本，bash脚本示例：

```bash
#!/bin/bash

source activate R4.3_env
Rscript yourRscript.R  #脚本为需要运行的R脚本
```

- 也可以激活环境后将代码解释器改为Rscript，直接运行R脚本，下面的内容为一个示例，可以保存成R脚本运行：

```R
#!/work/share/acrdpdqvby/soft/conda/miniconda3/envs/R4.3_env/bin/Rscript
#SBATCH -J test
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -p xahcnormal
#SBATCH -o test_% x.out

#以下代码可以直接写明R语言代码
......
```

- 使用完成后退出R的conda环境：

```bash
conda deactivate
```

- 由于这个conda环境大家均可以使用，故请在使用时不要随意更改conda的设置，如有需要，请自己建立一个R的conda环境，方便自己使用。过程中遇到问题请咨询！

7、以上使用过程中如遇问题，请联系团队超算管理员或在内部交流群提问.

### 三、账号收回与注销

1、毕业生毕业交接完成后，请处理好超算上的数据，毕业之后账号会从团队账号里面移除，超算个人目录下的数据会清空，请大家处理好数据。