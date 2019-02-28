WIP - 32bit
```
* openssl : api 21
from
https://dorynode.firebaseapp.com/openssl_v1.1.1a_arm_release/libcrypto.so.1.1
https://dorynode.firebaseapp.com/openssl_v1.1.1a_arm_release/libssl.so.1.1
to /data/data/io.tempage.dorynode/files/usr/lib

from https://dorynode.firebaseapp.com/openssl_v1.1.1a_arm_release/openssl
to /data/data/io.tempage.dorynode/files/bin

* curl : api 21
from https://dorynode.firebaseapp.com/curl_v7.64.0_arm_release_for_dorynode/libcurl.so
to /data/data/io.tempage.dorynode/files/usr/lib

from https://dorynode.firebaseapp.com/curl_v7.64.0_arm_release_for_dorynode/curl
to /data/data/io.tempage.dorynode/files/bin

from https://curl.haxx.se/ca/cacert.pem
to /data/data/io.tempage.dorynode/files/etc/ssl/

* git : android 21
from 
https://dorynode.firebaseapp.com/git_v2.20.1_arm_release_for_dorynode/git
https://dorynode.firebaseapp.com/git_v2.20.1_arm_release_for_dorynode/git-remote-http
to /data/data/io.tempage.dorynode/files/bin

symbolic-link
ln -s git-remote-http git-remote-https

* sshd : api 24
from
https://dorynode.firebaseapp.com/openssh_v7.9p1_arm_release_for_dorynode/ssh
https://dorynode.firebaseapp.com/openssh_v7.9p1_arm_release_for_dorynode/ssh-keygen
https://dorynode.firebaseapp.com/openssh_v7.9p1_arm_release_for_dorynode/scp
https://dorynode.firebaseapp.com/openssh_v7.9p1_arm_release_for_dorynode/sshd
to /data/data/io.tempage.dorynode/files/bin

touch /data/data/io.tempage.dorynode/files/etc/ssh/sshd_config
key-gen
key-gen -A

from remote:~/.ssh/id_rsa.pub
to /data/data/io.tempage.dorynode/app_HOME/.ssh/authorized_keys

whoami -> dory's id
sshd -r -p 2222
# debug
## sshd -r -p 2222 -ddd -E log
## tail -f log

ssh <dory's id>@ip -p 2222
```