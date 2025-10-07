# Ansible Wiki

## Ansibleとは

Ansibleとはプロビジョニング、構成管理、アプリケーションのデプロイ等多くのITプロセスを自動化するオープンソースのIT自動化ツールです。\
Ansibleを使用することで、ソフトウェアのインストール、パッチ適用、ユーザー作成など様々なタスクの自動化が可能となります。

## Ansibleの特徴

**シンプル**

AnsibleではYAMLファイルを作成して自動化処理を定義していくこととなります。\
Chefなどの他の構成管理ツールでは、独自記述言語を採用しているため、自動化へのハードルが高いです。\
また、コミュニティ活動が活発であり、様々な標準モジュールが用意されているため、自身で複雑なコードを開発する必要がありません。

**エージェントレス**

Ansibleでの操作対象ノードにエージェントを追加インストールする必要がありません。\
SSH接続が可能であればすぐに自動化に取り組むことができます。

> [!WARNING]
> ただし、Ansibleのバージョンに対応するPython(Linux)、PowerShell(Windows)が必要です。\
> https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html#ansible-core-support-matrix

**冪等性**

Ansibleは冪等性の性質を持ちます。\
冪等性とは同じ操作を何度繰り返しても、同じ結果が得られるという性質です。\
この性質により、操作対象ノードの状態を気にして開発をする必要がなくなります。

