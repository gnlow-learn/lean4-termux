# lean4-termux
```sh
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu --bind /data/data/com.termux/files/home:/termux
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
source $HOME/.elan/env
cd /termux
```

```sh
jj git init --colocate
jj bookmark track main@origin

lean --run mod.lean
```

```sh
# proot-distro(ubuntu)
# 이거 안하면 termux 원래쪽 curl 써서 에러나는듯
apt upgrade
apt install curl
```
