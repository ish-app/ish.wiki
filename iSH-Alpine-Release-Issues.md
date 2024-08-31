# iSH Alpine Release Issues

Here I try to gather iSH status for the various Alpine releases, this is not intended to cover every Alpine packet, only core components and commonly(?) used tools.

# Alpine 3.20

- End of Support 2026-04-01
- Official Alpine release

## Issues

- coreutils should not be installed, various things fail, for example, all /dev files are messed up
- rust fails since 3.17
- In addition those listed for 3.19

### - vim

Intermittent Crashes:  
- While editing text:  displays "RT32", aborts, returns execution to iSH command line without clearing screen. 
- When loading a file:  displays "RT32", file doesn't load, returns execution to iSH command line.

Same crashes happened in Alpine 3.19 and 3.18


# Alpine 3.19

- End of Support 2025-11-01
- TestFlight (as of 2024-08-29)

## Issues

- rust fails since 3.17

### - sudo

Causes insta-crach, even doing `sudo ls` as root triggers this. 

#### Workaround

Manually install sudo from 3.18 - this can be done even if 3.19 sudo has been installed.

```bash
wget https://dl-cdn.alpinelinux.org/alpine/v3.18/community/x86/sudo-1.9.13_p3-r2.apk
apk add sudo-1.9.13_p3-r2.apk
rm sudo-1.9.13_p3-r2.apk
```

To version lock this sudo, preventing it from being replaced after an updated sudo comes out, a bit of manual fiddling is needed, since the normal method using `apk add foo=version` can not be used for downloaded .apk files. This should prevent any future `apk upgrade` from replaceing it, but be aware `apk add -u sudo` will ignore version locks and forecefully install the latest version, thus making sudo unusable again.

```bash
sed -i '/^sudo/d' /etc/apk/world           # remove the old entry
echo "sudo=1.9.13_p3-r2" >> /etc/apk/world # add a version lock entry
```

### - procps

causes Alpines uptime to segfault, otherwise, I have not found any issues. 

I (discord jaclu) have written a replacement uptime that can be used in combination with procps.

### - nodejs

Causes Illegal instruction 

#### Workaround

Install older 3.18 nodejs and since it can't use the current icu libs also some additional dependencies before installing `nodejs`. See sudo above on how to version lock the packages

```bash
wget https://dl-cdn.alpinelinux.org/alpine/v3.18/community/x86/nodejs-current-20.8.1-r0.apk
wget https://dl-cdn.alpinelinux.org/alpine/v3.18/main/x86/icu-data-en-73.2-r2.apk
wget https://dl-cdn.alpinelinux.org/alpine/v3.18/main/x86/icu-libs-73.2-r2.apk
apk add icu-data-en-73.2-r2.apk icu-libs-73.2-r2.apk nodejs-current-20.8.1-r0.apk
rm icu-data-en-73.2-r2.apk icu-libs-73.2-r2.apk nodejs-current-20.8.1-r0.apk
```

## Pottential Issues

Problems that can't be verified by an obvious test procedure

### - sqlite

sqlite seems to have some stability issues, it doesn't fail directly, but when using sqlite in batch jobs with long-term constant adding or querying of records I (jaclu) noticed that iSH had a much higher risk of random death than previously. Sqlite from Alpine 3.18 seemed to solve that issue for me. See sudo above on how to version lock the packages.

```bash
wget https://dl-cdn.alpinelinux.org/alpine/v3.18/main/x86/sqlite-libs-3.41.2-r3.apk
wget https://dl-cdn.alpinelinux.org/alpine/v3.18/main/x86/sqlite-3.41.2-r3.apk 
apk add sqlite-3.41.2-r3.apk sqlite-libs-3.41.2-r3.apk
rm sqlite-3.41.2-r3.apk sqlite-libs-3.41.2-r3.apk
```

# Alpine 3.18

- End of Support 2025-05-01

No issues with core functionalities, recommended for general usage

## Issues
- Neovim:

On running built-in commands like Lexplore,checkhealth ish completely without any messages in screen freezes requiring restarting the app

- rust (?)
- go (?)

# Alpine 3.14

- End of Support 2023-05-01
- AppStore v1.3.2 

## Issues

- Has passed its End Of Life (EOL) thus security updates can not be expected
