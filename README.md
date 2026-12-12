# zimbra-ose-build

Zimbra Open Source Edition (OSE，開源版) 打包安裝檔，採用官方 zm-build 套件庫打包而成。

如您只需取得二進位安裝檔進行使用，請您移駕至本專案 Release 處直接下載取得。

連結：https://github.com/jasoncheng7115/zimbra-ose-build/releases

> 由 Jason Cheng 個人打包，採用官方標準程序及乾淨 Ubuntu Server 環境作業。

---

# 延伸外掛：jt-zimbra-plugins

另提供一組 Zimbra 10.1 開源外掛（AGPL-3.0），同時支援 Classic UI 與 Modern UI，**OSE（開源版）與 NE（商業版）皆可使用**：

| 外掛 | 功能 |
|---|---|
| jt-zbr-pmg | 整合 Proxmox Mail Gateway 9：在 Zimbra 內查看隔離區、允許／封鎖清單 |
| jt-zbr-ai | 整合 Ollama／OpenAI API 的 AI 輔助功能 |
| jt-zbr-kanban | 以看板方式管理 Zimbra 工作（Tasks） |
| jt-zbr-doc | 整合 OxOOL／WOPI 線上文件編輯 |

介紹、相容版本與安裝說明：https://jasoncheng7115.github.io/jt-zimbra-plugins/zh-TW.html

---

# 環境準備

請在**與目標安裝環境相同版本**的乾淨 Ubuntu Server 上打包（build.pl 依打包主機的 OS 自動產出 UBUNTU20_64／UBUNTU22_64／UBUNTU24_64 安裝檔）。

| Zimbra 版本 | 可打包的 Ubuntu |
|---|---|
| 9.0.0（KEPLER） | 18.04、20.04 |
| 10.0.x（DAFFODIL） | 20.04、22.04 |
| 10.1.x（LIBERTY） | 20.04、22.04、24.04（24.04 需 10.1.16 以上） |

### 必要套件

Ubuntu 20.04／22.04／24.04 共用：
```
apt update
apt-get install -y apt-utils ca-certificates tzdata curl wget \
    software-properties-common apt-transport-https git perl ruby pkg-config \
    libwww-perl zlib1g-dev libaio-dev libncurses-dev libexpat1-dev \
    libpcre3-dev libperl-dev libpopt-dev libbz2-dev libtest-simple-perl \
    libsocket6-perl libtest-inter-perl libtest-warn-perl libtest-deep-perl \
    debhelper lib32z1-dev build-essential openjdk-8-jdk ant ant-optional \
    ant-contrib maven rsync gnupg dirmngr screen sudo
```

各版本不同的套件：

| Ubuntu | 另外安裝 |
|---|---|
| 20.04 | `apt-get install -y libidn11-dev` |
| 22.04、24.04 | `apt-get install -y libidn-dev` |

### Java 必須是 1.8

打包只能用 OpenJDK 8，`java` 與 `javac` **兩個都要確認**（曾遇過 javac 是 1.8、java 卻是 11 而打包失敗）：
```
apt-get remove --purge -y "openjdk-11-*" "openjdk-17-*" default-jdk default-jre default-jre-headless
update-alternatives --set java  /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
update-alternatives --set javac /usr/lib/jvm/java-8-openjdk-amd64/bin/javac
java -version ; javac -version     # 兩者都必須是 1.8.x
```

---

# 打包安裝檔

三個平台的打包指令相同，差別只在上面的套件。打包約需 15～25 分鐘，建議在 `screen` 或 `tmux` 內執行，避免 SSH 斷線中斷。

`--git-default-tag` 是**遞減的 fallback 清單**：各元件 repo 的 tag 並不同步，build.pl 會對每個 repo 依序嘗試，用第一個存在的 tag。清單只能從目標版本往下列，**不要列入比目標更新的版本**。

## Zimbra 10.1.21（10.1.x 最新）

```
cd /root
mkdir installer-build-10121
cd installer-build-10121

git clone --depth 1 --branch 10.1.21 https://github.com/Zimbra/zm-build.git

cd zm-build

ENV_CACHE_CLEAR_FLAG=true ./build.pl \
    --ant-options "-DskipTests=true" \
    --git-default-tag=10.1.21,10.1.20,10.1.19,10.1.18,10.1.17,10.1.16,10.1.14,10.1.13,10.1.10,10.1.6,10.1.5,10.1.4,10.1.1,10.1.0,main \
    --build-release-no=10.1.21 \
    --build-type=FOSS \
    --build-no=10121 \
    --build-release=LIBERTY \
    --build-release-candidate=GA \
    --build-thirdparty-server=files.zimbra.com \
    --no-interactive
```

## Zimbra 10.0.18（10.0.x 最新）

```
cd /root
mkdir installer-build-10018
cd installer-build-10018

git clone --depth 1 --branch 10.0.18 https://github.com/Zimbra/zm-build.git

cd zm-build

ENV_CACHE_CLEAR_FLAG=true ./build.pl \
    --ant-options "-DskipTests=true" \
    --git-default-tag=10.0.18,10.0.17,10.0.16,10.0.15,10.0.14,10.0.13,10.0.12,10.0.11,10.0.10,10.0.9,10.0.8,10.0.7,10.0.6,10.0.5,10.0.4,10.0.3,10.0.2,10.0.1,10.0.0-GA,10.0.0,main \
    --build-release-no=10.0.18 \
    --build-type=FOSS \
    --build-no=10018 \
    --build-release=DAFFODIL \
    --build-release-candidate=GA \
    --build-thirdparty-server=files.zimbra.com \
    --no-interactive
```

## Zimbra 9.0.0 Patch 44（9.0 最新）

> zm-build 最新的 9.0 tag 為 `9.0.0.p44`。9.0 已停止支援，建議改用 10.1.x。

```
cd /root
mkdir installer-build-p44
cd installer-build-p44

git clone --depth 1 --branch 9.0.0.p44 https://github.com/Zimbra/zm-build.git

cd zm-build

ENV_CACHE_CLEAR_FLAG=true ./build.pl \
    --ant-options -DskipTests=true \
    --git-default-tag=9.0.0.p44,9.0.0.p43,9.0.0.p42,9.0.0.p41,9.0.0.p40,9.0.0.p39,9.0.0.p38,9.0.0.p37,9.0.0.p36,9.0.0.p35,9.0.0.p34,9.0.0.p33,9.0.0.p32.1,9.0.0.p32,9.0.0.p31,9.0.0.p30,9.0.0.p29,9.0.0.p28,9.0.0.p27,9.0.0.p26,9.0.0.p25,9.0.0.p24.1,9.0.0.p24,9.0.0.p23,9.0.0.p22,9.0.0.p21,9.0.0.p20,9.0.0.p19,9.0.0.p18,9.0.0.p17,9.0.0.p16,9.0.0.p15,9.0.0.p14,9.0.0.p13,9.0.0.p12,9.0.0.p11,9.0.0.p10,9.0.0.p9,9.0.0.p8,9.0.0.p7,9.0.0.p6.1,9.0.0.p6,9.0.0.p5,9.0.0.p4,9.0.0.p3,9.0.0.p2,9.0.0.p1,9.0.0 \
    --build-release=KEPLER \
    --build-release-no=9.0.0 \
    --build-release-candidate=GA \
    --build-type=FOSS \
    --build-thirdparty-server=files.zimbra.com \
    --build-no=1044 \
    --no-interactive
```

## 產出位置

```
ls /root/installer-build-*/BUILDS/*/zcs-*.tgz
```

`--build-no` 的規則為版本號去掉小數點（10.1.21 → `10121`）；打包輸出中出現的 `fillTemplate(): could not find key ...` 訊息屬正常，不是錯誤。

## 安裝注意事項

- **全新安裝**：`Use Zimbra's package repository` 要答 **Y**（部分第三方元件不在安裝檔內）；Ubuntu 若已內建 postfix，請先 `apt purge postfix`
- **升級**：`Use Zimbra's package repository` 要答 **N**，使用安裝檔內的套件
- 升級前請先備份並建立快照

---

## 免責聲明

本專案 (zimbra-ose-build) 是基於個人興趣與研究目的而進行，提供給社群使用。請注意：

- 本專案僅供學習、研究及個人使用，製作者不對本工具及打包成果的功能完整性、穩定性或適用性提供任何明示或暗示的保證。
- 本專案所打包之二進位安裝檔完全採用 Zimbra 官方 zm-build 工具打包而成，不含任何額外添加物。
- 製作者需自行承擔使用本專案的一切風險，包括但不限於資料遺失、系統損壞或其他可能發生的問題。
- 開發者不對因使用或無法使用本專案而導致的任何直接或間接損失負責，包括但不限於利潤損失、業務中斷或資料損失。
- 本專案提供所有二進位安裝檔與操作說明的目的是分享知識，使用者應在符合當地法律法規的前提下使用。
- 專案內容可能會不定期更新，製作者保留隨時修改或終止服務的權利，且無需事先通知。

使用本專案表示您已閱讀、理解並同意上述免責聲明的所有條款。如不同意，請勿使用本專案。

---
