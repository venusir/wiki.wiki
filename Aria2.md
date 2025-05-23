### 🤖 Assistant



以下是 **Debian 系统安装 aria2 + AriaNg** 的步骤指南，基于参考资料整理：

---

### **1. 安装 aria2**
```bash
# 更新软件源并安装 aria2
sudo apt-get update
sudo apt-get install aria2 -y
```

---

### **2. 配置 aria2**
#### **步骤说明**：  
- **创建配置与日志文件**  
  ```bash
  # 创建配置目录及文件（系统级配置示范）
  sudo mkdir /etc/aria2
  sudo touch /etc/aria2/aria2.conf /etc/aria2/aria2.session
  sudo chmod 777 /etc/aria2/aria2.session  # 确保 session 文件可写
  ```

- **编辑配置文件**  
  执行 `sudo nano /etc/aria2/aria2.conf`，填入以下基础配置（需自行调整参数）：  
  ```ini
  # 基础下载目录与 RPC 设置
  dir=~/Downloads
  enable-rpc=true
  rpc-listen-all=true
  rpc-secret=your_password  # 自定义 RPC 密钥
  # 断点续传与日志设置
  input-file=/etc/aria2/aria2.session
  save-session=/etc/aria2/aria2.session
  log=/var/log/aria2/aria2.log
  ```  
  > *注：配置示例整合了参考资料[1][2][3]的逻辑，具体参数需根据需求调整。*

---

### **3. 安装 AriaNg（Web 管理界面）**
#### **步骤说明**：  
- **安装 Nginx（Web 服务器）**  
  ```bash
  sudo apt-get install nginx -y  # 用于托管 AriaNg 前端页面[5]
  ```

- **下载并部署 AriaNg**  
  ```bash
  # 下载最新版 AriaNg（假设版本为 1.3.1）
  wget https://github.com/mayswind/AriaNg/releases/download/1.3.1/AriaNg-1.3.1.zip
  sudo unzip AriaNg-1.3.1.zip -d /var/www/html/ariang  # 解压到 Web 目录

  # 设置目录权限
  sudo chown -R www-data:www-data /var/www/html/ariang
  ```

- **验证部署**  
  访问 `http://服务器IP或域名/ariang`，确认 AriaNg 页面加载成功。

---

### **4. 启动服务与连接配置**
- **启动 aria2 后台服务**  
  ```bash
  aria2c --conf-path=/etc/aria2/aria2.conf -D  # 以守护进程方式运行
  ```

- **配置 AriaNg 连接 aria2**  
  - 进入 AriaNg 页面 **（http://IP/ariang）**  
  - 顶部菜单选择 **「AriaNg 设置」 → 「RPC」**  
  - 输入以下信息：  
    - **RPC 地址**：`http://localhost:6800/jsonrpc`  
    - **RPC 密钥**：与配置文件中的 `rpc-secret` 一致

---

### **5. 可选优化**
- **开机自启动 aria2**  
  创建 Systemd 服务文件（路径：`/etc/systemd/system/aria2.service`），添加如下内容：  
  ```ini
  [Unit]
  Description=Aria2 Download Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/aria2c --conf-path=/etc/aria2/aria2.conf

  [Install]
  WantedBy=multi-user.target
  ```

- **简化操作**  
  可通过 **uGet 等下载工具集成 aria2**，需在工具中配置 RPC 地址和密钥。

---

### **总结**
- **核心步骤**：安装 aria2 → 配置 RPC → 部署 AriaNg → 连接验证。  
- **推荐使用场景**：服务器托管（需结合 Nginx）或本地桌面环境。  
- **常见问题**：确保防火墙开放 `6800`（RPC）和 `80/443`（Web）端口，若使用密钥需与 AriaNg 同步。