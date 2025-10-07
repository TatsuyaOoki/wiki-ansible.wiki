# 
Ansible Playbookは、一連の処理をYAML形式で記述したファイルです。
指定したホストやグループに対して自動的に実行するタスクのリストを定義します。

```yaml
---
- name: Update web servers # Playbook名
  hosts: webservers # 実行対象のグループ/ホスト
  become: true # すべてのタスクを特権で実行
 
  tasks: # 実行する処理。上から順番に実行される
    - name: Ensure apache is at the latest version
      ansible.builtin.yum: # yumモジュールで最新のパッケージを導入
        name: httpd
        state: latest
    - name: Write the apache config file
      ansible.builtin.template: # templateモジュールでapache設定ファイルを動的に生成
        src: /srv/httpd.j2
        dest: /etc/httpd.conf
        mode: "0644"
```