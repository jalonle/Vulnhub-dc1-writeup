# VulnHub DC-1 渗透测试实战 README

# VulnHub DC-1 渗透测试实战

授权隔离靶场内的完整闭环项目：从主机发现到取得 root 权限、收齐 5 个 flag，并给出漏洞与修复映射。

- **目标**：[VulnHub DC: 1](https://www.vulnhub.com/entry/dc-1,292/)（Debian 32 位 / Drupal 7）
- **环境**：VMware 仅主机隔离网络 VMnet1（192.168.91.0/24），Kali `192.168.91.10`，靶机 `192.168.91.128`
- **结果**：取得 root 权限，读取全部 5 个 flag

## 攻击链

```mermaid
flowchart LR
    A["arp-scan<br/>192.168.91.128"] --> B["nmap / whatweb<br/>Drupal 7"]
    B --> C["search drupal → CVE-2018-7600<br/>meterpreter"]
    C --> D["flag1 → settings.php<br/>数据库凭据"]
    D --> E["password-hash.sh<br/>后台 → flag3"]
    E --> F["SUID find -exec<br/>root → 5 flags"]
```

## 报告

完整过程（含全部命令、参数、实际输出、flag 原文与修复建议）见 [reports/VulnHub-DC1-Pentest-Report.docx](reports/VulnHub-DC1-Pentest-Report.docx)。

## 合规

所有操作仅在宿主机 VMware 仅主机隔离网络内进行，靶机不桥接真实局域网。
