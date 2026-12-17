# yabai for macOS 27

An ongoing effort to keep [yabai](https://github.com/asmvik/yabai) fully working on macOS 27 until upstream has all the fixes. It is upstream `master` plus community fixes from [asmvik/yabai#2802](https://github.com/asmvik/yabai/issues/2802), [#2832](https://github.com/asmvik/yabai/issues/2832) and [#2853](https://github.com/asmvik/yabai/issues/2853). Apple Silicon only.

## Install

```sh
git clone https://github.com/bassepeder/yabai.git ~/src/yabai
~/src/yabai/scripts/install-fork.sh
```

## Update

```sh
git -C ~/src/yabai pull && ~/src/yabai/scripts/install-fork.sh
```
