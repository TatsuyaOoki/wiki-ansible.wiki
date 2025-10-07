# Tips

## ArgumentSpecs
Ansible 2.11以降は、meta/argument_specs.ymlに変数の仕様を定義することで、検証を有効にすることができる。\
これにより、Roleの実行前に変数を検証を行い、期待通りでない場合は処理が開始される前に異常終了とすることができる。\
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
