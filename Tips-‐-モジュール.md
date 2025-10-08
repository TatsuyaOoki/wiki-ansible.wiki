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

