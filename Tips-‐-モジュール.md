## win_copy でUNCパスを指定する

`win_copy`でUNCパスを指定すると、NTLM認証を使用している場合はダブルホップ問題によってエラーになる場合がある。
その際は、以下のようにパラメータを指定することで実行が可能となる。

```yml
- name: Copy application config file
  win_copy:
    src: \\fs\share\app\app.config
    dest: C:\app\app.config
    remote_src: true
  become: true
  become_method: runas
  become_flags: logon_type=new_credentials logon_flags=netcredentials_only
  vars:
    ansible_become_user: '{{ ansible_user }}'
    ansible_become_pass: '{{ ansible_password }}'
```
※`ansible_become_user`はfsでの認証に使用される資格情報


https://www.redhat.com/ja/blog/making-double-hop-windows-ansible


***


## copyモジュールでパーミッションをコピー元と同一にする

copyモジュールを使用した際に、`mode`を指定しない場合、以下のような挙動となる。
- コピー先ファイル(dest)が存在しない場合：umaskの値が使用される
- コピー先ファイル(dest)が存在する場合：既存のファイルと同じ`mode`となる

コピー元と同じ権限としたい場合は以下のように`mode`を指定する
```yaml
- name: Copy file with owner and permissions
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    mode: preserve
    remote_src: true
```

ただし、ownerとgroupにはpreserveが存在しないため、owner, groupも維持したい場合は`stat`と組み合わせて対応する必要がある。

```yaml
- name: Obtaining file information
  ansible.builtin.stat:
    path: /srv/myfiles/foo.conf
  register: foo_stat

- name: Copy file with owner and permissions
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    owner: "{{ foo_stat.stat.gr_name }}"
    group: "{{ foo_stat.stat.pw_name }}"
    mode: preserve
    remote_src: true
```

https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html

