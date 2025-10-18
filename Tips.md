## jinja2による動的な変数

vars/main.yml内での変数定義にはjinja2構文を使用することが可能\
これにより、if文を使用することができる。

```yaml
---
test_path: >-
  {%- if os_type == 'linux' -%}
    linux.txt
  {%- elif 'win2019_group' in group_names -%}
    win2019.txt
  {%- elif 'win2022_group' in group_names -%}
    win2022.txt
  {%- else -%}
    default.txt
  {%- endif -%}

```

> [!IMPORTANT]
> 上記の例だと `os_type` が何かしらの値で定義されている必要がある。\
> 未定義の変数を条件分岐で使用すると、変数の値が "VARIABLE IS NOT DEFINED!" となってしまう。\
> group_namesなどのmagic変数のみ使用する場合は特に気にしなくてよい。

***

## untilによるリトライ機能の実装

タスクに`until`で条件を付与することで、条件が`True`になるまでリトライを行うことができる。\
retriesでリトライする最大数、delayでリトライのインターバルを設定することが可能。

```yaml
- name: Wait for web service to be ready
  ansible.builtin.uri:
    url: http://localhost:8080/health
    status_code: 200
  register: result
  until: result.status == 200
  retries: 10
  delay: 5
```

***

## ArgumentSpecs

Ansible 2.11以降は、meta/argument_specs.ymlに変数の仕様を定義することで、検証を有効にすることができる。\
これにより、Roleの実行前に変数の検証を行い、期待通りでない場合は処理が開始される前に異常終了とすることができる。\
https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-argument-validation

記述例は以下の通り

```YAML:argument_specs.yml
---
argument_specs:
  main:
    options:
      exec_command_exec_list: # 変数名
        type: "list" # データ型
        elements: "str" # リストの要素のデータ型
        required: true # 必須変数か
      exec_command_prompt:
        type: "str"
        choices: # 変数に入る値を指定
          - "cmd"
          - "powershell"
        required: true
      exec_command_skip_error:
        type: "bool"
        required: false
```

typeで指定できる基本的なデータ型
| データ型 | 説明 |
| ----- | ----- |
| str | 文字列　※デフォルト値 |
| list | リスト型 |
| dict | 辞書型 |
| bool | 真偽値 |
| int | 数値 |
| float | 小数 |


***

## Ansible Vault

nsible Vaultを使用することで、varsなどへ定義するパスワードなどの秘密情報を暗号化して保護することができる

### 文字列の暗号化

1. 変数を暗号化するコマンドを実行

`ansible-vault encrypt_string value --name 'key'`

<details><summary>実行例</summary>

```
$ ansible-vault encrypt_string hogehoge --name 'password'
New Vault password:
Confirm New Vault password:
Encryption successful
password: !vault |
$ANSIBLE_VAULT;1.1;AES256
64356561383063616262636332336638373366303263613637326235353839663964663737643534
3837336565326263303635656331636135613236656238610a653461306434383664363665626466
65343664663736363933626462396165643438303736626530613762333237633131623630663734
3431383837333434630a653431396631343831353361353765633332336165373430323631303831
3536
$
```

</details>


2. playbookやvars/main.ymlなどに実行結果を記述

```yaml
---
- hosts: all
  vars:
    password: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      64356561383063616262636332336638373366303263613637326235353839663964663737643534
      3837336565326263303635656331636135613236656238610a653461306434383664363665626466
      65343664663736363933626462396165643438303736626530613762333237633131623630663734
      3431383837333434630a653431396631343831353361353765633332336165373430323631303831
      3536
  tasks:
    - debug: msg="password = {{ password }}"
```

3. playbookを実行する\
--ask-vault-pass または -J オプションを付与し、vaultのパスワードを入力する


***


## 設定ファイルの確認

ansibleの設定ファイルは以下のPathに作成する\
※優先度高い順に記載

1. `ANSIBLE_CONFIG`環境変数で指定された値
2. `./ansible.cfg`（カレントディレクトリ内）
3. `~/ansible.cfg`（ホームディレクトリ内）
4. `/etc/ansible/ansible.cfg`

現在適用されている設定値の確認には、以下のコマンドを実行する
```shell
ansible-config dump
ansible-config dump --only-changed # デフォルトから変更している設定値のみを抽出
```
<details><summary>実行例</summary>

```
$ ansible-config dump --only-changed
CALLBACKS_ENABLED(/workspaces/ansible-windows/ansible.cfg) = ['timer']
CONFIG_FILE() = /workspaces/ansible-windows/ansible.cfg
DEFAULT_HOST_LIST(/workspaces/ansible-windows/ansible.cfg) = ['/workspaces/ansible-windows/inventories/inventory.yml']
DEFAULT_VAULT_PASSWORD_FILE(/workspaces/ansible-windows/ansible.cfg) = /workspaces/ansible-windows/ansible_vault_pass.txt
DUPLICATE_YAML_DICT_KEY(/workspaces/ansible-windows/ansible.cfg) = error
INVENTORY_ANY_UNPARSED_IS_FAILED(/workspaces/ansible-windows/ansible.cfg) = True

GALAXY_SERVERS:
$ 
```

</details>