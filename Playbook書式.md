# Playbook

Ansible Playbookは、一連の処理をYAML形式で記述したファイルです。\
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

## 各セクションの説明

Playbook実行部

```yaml
- name: Update web servers
  hosts: webservers
  become: true
```

- name: Playbookの名前を入力します。処理内容に応じてわかりやすい名前を設定するとよいです。
- hosts: Playbookでの操作対象のホスト/グループを指定します。ここで指定するホスト名は、OS上で設定されているものではなく、インベントリファイルで設定したホスト名となります。
- become: タスクを特権で実行する場合はtrueを指定します。


