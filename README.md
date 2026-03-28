# lean4-termux
```sh
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu --bind /data/data/com.termux/files/home:/termux
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
source $HOME/.elan/env
cd /termux

cd gh/xxayy-lean
jj git init --colocate
jj bookmark track main@origin

lean --run mod.lean
```
