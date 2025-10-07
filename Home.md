# Ansible Wiki

## Ansibleとは

Ansibleとはプロビジョニング、構成管理、アプリケーションのデプロイ等多くのITプロセスを自動化するオープンソースのIT自動化ツールです。\
Ansibleを使用することで、ソフトウェアのインストール、パッチ適用、ユーザー作成など様々なタスクの自動化が可能となります。

## Ansibleの特徴

**エージェントレス**

Ansibleでの操作対象ノードにエージェントを追加インストールする必要がありません。\
SSH接続が可能であればすぐに自動化に取り組むことができます。

> [!WARNING]
> ただし、Ansibleのバージョンに対応するPython(Linux)、PowerShell(Windows)が必要です。\
> https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html#ansible-core-support-matrix