# 系統晶片設計實習 HW3：Zynq-7020 嵌入式 Linux 系統建置與 SD 卡開機步驟報告

## 1. 實驗目標與系統架構 (Overview)

本作業在 **e-elements Zynq-7020 (`xc7z020clg484-1`)** 開發板上，從無到有建置交叉編譯環境並移植嵌入式 Linux 作業系統（PetaLinux 2018.3），透過 MicroSD 卡完成獨立開機與序列埠終端機登入驗證。

### 1.1 純 Linux 開機架構說明

本階段專注於**純 Linux 作業系統建置與獨立開機（不包含 PL 端硬體電路燒錄）**，SD 卡根目錄僅包含兩個核心開機映像檔：

* **`BOOT.BIN`**：打包第一階段開機引導程式（`zynq_fsbl.elf`）與第二階段開機載入程式（`u-boot.elf`，PetaLinux 2018.3 已將自動開機腳本內建其中，故無需額外的 `boot.scr`）。打包時**刻意不加入 `--fpga` 參數**，使開機階段保持純淨的 Linux 系統環境。
* **`image.ub`**：封裝 Linux Kernel（`4.14.0-xilinx-v2018.3`）、Device Tree（硬體設備樹）與 RootFS（根檔案系統）。

### 1.2 SD 卡開機檔案架構

```text
【MicroSD 卡 (FAT32 格式根目錄)】
 ├── BOOT.BIN   ──> Zynq BootROM 讀取並啟動 FSBL 與 U-Boot（純開機引導，不含硬體燒錄檔）
 └── image.ub   ──> U-Boot 載入 Linux Kernel + Device Tree + RootFS 進入 Linux 系統
```

## 2. 從無到有建置開發環境 (Environment Setup)

由于開發主機僅有 Windows 作業系統（內裝 Vivado 2018.3），本實驗透過 Windows 內建的 **WSL（Windows 子系統 Linux 版）安裝 `Ubuntu`**，並於 Ubuntu 內建立基於 Ubuntu 18.04 的常駐 Docker 容器 **`plnx_dev`**，隔離 PetaLinux 2018.3 所需的舊版系統與套件依賴環境。

### 2.1 在 Windows 安裝 WSL `Ubuntu` 環境

1. **安裝預設支援的 `Ubuntu` 發行版**：
   以系統管理員身分開啟 Windows 命令提示字元（CMD）或 PowerShell，執行安裝指令（因微軟線上清單已移除舊版 `Ubuntu-18.04`，改安裝預設最新版 `Ubuntu`）：
   ```powershell
   wsl --install -d Ubuntu
   ```
2. **重新開機並完成帳號初始化**：
   重新啟動電腦後開啟 Ubuntu 終端機視窗，設定使用者名稱（`smallrun`）與密碼，確認出現 `smallrun@SmallRun:~$` 提示字元，且 Windows 檔案總管左側出現 `Linux > Ubuntu` 根目錄結構（`/home/smallrun`、`/opt` 等）。
   
   ![Block](https://github.com/C111112102/F115112106-SOC_HW3/blob/main/image/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202026-12-26%20232213.png)

### 2.2 建立 Docker 容器 (`plnx_dev`) 並安裝 PetaLinux 2018.3

1. **準備 PetaLinux 2018.3 安裝程式**：
   前往 AMD/Xilinx 官網歷史檔案庫（Archive）下載 `petalinux-v2018.3-final-installer.run`，並複製到 Ubuntu 家目錄 `/home/smallrun/`（掛載對應至容器內的 `/work` 目錄）。
2. **建立 Ubuntu 18.04 隔離容器 `plnx_dev`**：
   由於直接在最新版 Ubuntu 安裝 PetaLinux 2018.3 會觸發 `petalinux-env-check` 系統版本與舊版 `python` 檢查失敗，因此使用 Docker 建立基於 **Ubuntu 18.04** 的常駐容器 `plnx_dev`，並將 PetaLinux 2018.3 安裝至 `/opt/pkg/petalinux`。
3. **補齊容器內 Yocto / BitBake 必要套件與語系**：
   在容器內補裝 `rsync`（供 `petalinux-create` 複製專案模板）以及 `locales` 並設定 `en_US.UTF-8` 語系（供底層 Python 與 BitBake 建置引擎正常運作）：
   ```bash
   sudo docker exec -u 0 plnx_dev bash -c "apt-get update && apt-get install -y rsync locales && locale-gen en_US.UTF-8"
   ```

## 3. PetaLinux 專案建置與純 Linux 開機檔打包 (Build Steps)

### 3.1 步驟一：建立 Zynq 專案並匯入基礎硬體定義

進入 `plnx_dev` 容器（`plnx@...:/work$`），設定 UTF-8 語系並載入 PetaLinux 2018.3 環境變數，建立 Zynq 模板專案並載入基礎硬體定義檔以產生 PS 端（ARM Cortex-A9 與 DDR/UART 周邊）初始化參數：

```bash
# 1. 設定語系並載入 PetaLinux 2018.3 環境
export LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
source /opt/pkg/petalinux/settings.sh

# 2. 建立 Zynq 模板專案並完成基礎系統組態
petalinux-create --type project --template zynq --name hw3_plnx
cd hw3_plnx
petalinux-config --get-hw-description=/work/ --silentconfig
```

### 3.2 步驟二：編譯 Linux 核心與根檔案系統 (`image.ub`)

執行 `petalinux-build` 編譯 FSBL、U-Boot、Linux Kernel、Device Tree 與 RootFS：

```bash
petalinux-build
```

* **驗證結果**：編譯完成並顯示 `[INFO] successfully built project`，於 `images/linux/` 目錄下生成 `zynq_fsbl.elf`、`u-boot.elf` 與 `image.ub`。

### 3.3 步驟三：打包純開機引導檔 (`BOOT.BIN`)

執行 `petalinux-package` 封裝開機檔時**不加入 `--fpga` 參數**，僅將 FSBL 與 U-Boot 打包進 `BOOT.BIN`，並將產出的 2 個開機檔複製至共享輸出目錄 `/work/sd_boot`（對應 Windows 檔案總管路徑 `\\wsl$\Ubuntu\home\smallrun\sd_boot`）：

```bash
# 1. 打包純開機引導檔 BOOT.BIN（不含 FPGA 硬體燒錄檔）
petalinux-package --boot --fsbl images/linux/zynq_fsbl.elf --u-boot --force

# 2. 複製 BOOT.BIN 與 image.ub 至共享資料夾
mkdir -p /work/sd_boot
cp images/linux/BOOT.BIN images/linux/image.ub /work/sd_boot/
ls -lh /work/sd_boot/
```

## 4. SD 卡製作與開發板硬體調整 (Hardware Setup)

### 4.1 步驟一：格式化 SD 卡並直接複製開機檔

Zynq-7020 的 BootROM 可直接讀取 FAT32 檔案系統中的 `BOOT.BIN`，無需使用 Rufus 或 Win32 Disk Imager 等燒錄軟體寫入映像檔：

1. 在 Windows 中將 MicroSD 卡格式化為 **FAT32**（清除先前的舊有檔案）。
2. 開啟 Windows 檔案總管前往 `Linux > Ubuntu > home > smallrun > sd_boot`（或網址列輸入 `\\wsl$\Ubuntu\home\smallrun\sd_boot`），直接複製 **`BOOT.BIN`** 與 **`image.ub`** 這 2 個檔案貼上至 SD 卡根目錄。
3. 安全移除硬體後，將 MicroSD 卡插入開發板背面的卡槽。

### 4.2 步驟二：調整開發板開機模式 DIP 開關 (Boot Mode)

確認開發板總電源處於 `OFF` 狀態，將開發板中下方偏左的**藍色 6 格 DIP 指撥開關**從原本的 JTAG 模式切換為 **SD 卡開機模式**（設定 `MIO4 = 1`、`MIO5 = 1`）：

| 開機模式 | 第 1 格 | 第 2 格 | 第 3 格 | 第 4 格 | 第 5 格 (`MIO4`) | 第 6 格 (`MIO5`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **調整前 (JTAG 模式)** | ON (上) | ON (上) | ON (上) | ON (上) | ON (上) | ON (上) |
| **調整後 (SD 卡開機模式)** | **ON (上)** | **ON (上)** | **OFF (下)** | **OFF (下)** | **ON (上)** | **ON (上)** |

![Block](https://github.com/C111112102/F115112106-SOC_HW3/blob/main/image/IMG_6069.png)

### 4.3 步驟三：連接 `PS-UART` 序列埠與設定 PuTTY

1. **確認 USB 連接孔位**：將 Micro-USB 傳輸線插在開發板左下角最左側標示 **`PS-UART` (J5)** 的連接埠（注意：不可插在中間的 `JTAG-UART` 孔，否則終端機將無開機輸出）。
2. **設定終端機軟體**：開啟 Windows 裝置管理員確認 `PS-UART` 對應的 COM 埠號，開啟 PuTTY 選擇 `Serial` 連線，設定 Baud rate 為 **`115200`** 後點擊 `Open`。

## 5. 上板開機與 Linux 系統狀態驗證 (Boot & Verification)

### 5.1 步驟一：通電啟動 Linux 系統

撥開開發板左下角白色電源開關至 `ON`，PuTTY 終端機視窗即依序印出 FSBL 初始化、U-Boot 倒數載入 `image.ub` 以及 Linux Kernel 啟動訊息，最後出現登入提示：

```text
PetaLinux 2018.3 hw3_plnx /dev/ttyPS0

hw3_plnx login: root
Password: root
```

### 5.2 步驟二：驗證 Linux 核心與 SD 卡掛載狀態

登入 `root@hw3_plnx:~#` 後執行以下基本系統指令確認作業系統運作正常：

```bash
# 1. 檢視 Linux 核心版本與 ARMv7 架構資訊
uname -a

# 2. 掛載 SD 卡第一分割區並確認根目錄內的開機檔案
mount /dev/mmcblk0p1 /mnt
ls -lh /mnt
```

### 5.3 步驟三：驗收結果確認

* **開發板指示燈狀態**：右上角 `POWER` 綠燈恆亮；由於本階段僅執行純 Linux 開機（未燒錄 PL 端硬體位元流），`DONE` 指示燈與 8 顆 LED 均保持熄滅。
* **終端機輸出結果**：`uname -a` 顯示 `Linux hw3_plnx 4.14.0-xilinx-v2018.3 armv7l GNU/Linux`，`ls -lh /mnt` 正確列出 `BOOT.BIN` 與 `image.ub`，確認嵌入式 Linux 作業系統已成功於 Zynq-7020 開發板獨立開機運行。

## 影片連結
[HW3_1](https://youtu.be/XdJy6yM1AJQ)
[HW3_2](https://youtu.be/or3gIKTa6Q4)
[HW3_3](https://youtu.be/6bQIEb4pgnI)

## 6. 實驗問題與排除紀錄 (Troubleshooting)

### 6.1 問題一：WSL 無法安裝 `Ubuntu-18.04` 與 PetaLinux 2018.3 環境檢查失敗

* **現象描述**：執行 `wsl --install -d Ubuntu-18.04` 顯示「無效的發佈名稱」；改裝新版 `Ubuntu` 後直接安裝 PetaLinux 2018.3 時，因缺少舊版 `python` 套件與 `petalinux-env-check` 版本比對語法錯誤而中斷。
* **解決方法**：使用 `wsl --install -d Ubuntu` 安裝新版 Ubuntu，並在內部建立基於 **Ubuntu 18.04** 的常駐 Docker 容器 `plnx_dev` 隔離安裝 PetaLinux 2018.3，同時補裝 `rsync` 與 `locales`（設定 `LC_ALL=en_US.UTF-8`）解決模板建立與 BitBake 語系報錯。

### 6.2 問題二：序列埠終端機全黑無畫面（USB 線誤插 `JTAG-UART` 孔位）

* **現象描述**：開啟開發板電源後，`POWER` 綠燈正常亮起，但電腦端 PuTTY 序列埠視窗完全一片黑，沒有任何 U-Boot 或 Linux 開機文字輸出。
* **原因分析**：
  1. 開發板左下角共有三個 Micro-USB 連接埠，初期將傳輸線插在中間的 **`JTAG-UART`** 孔；而 Zynq PS 端（ARM 處理器 `ttyPS0`）的 Linux 終端機訊息僅會從最左側標示 **`PS-UART` (J5)** 的連接埠輸出。
  2. Windows 裝置管理員中 USB Serial Port 的預設傳輸速率為 `9600`，與 Zynq-7020 的預設鮑率 `115200` 不符。
* **解決方法**：將 Micro-USB 傳輸線改插至最左側 **`PS-UART` (J5)** 孔位，確認裝置管理員分配的新 COM 埠號後，於 PuTTY 將 Speed 設為 **`115200`**（`8-N-1`、無流量控制）重新連線。

### 6.3 問題三：通電後開發板未讀取 SD 卡開機（Boot Mode DIP 指撥開關未切換）

* **現象描述**：確認 `PS-UART` 連線與 `115200` 鮑率設定無誤後，重新撥開電源開關，終端機視窗仍無開機訊息跳出，系統沒有從 MicroSD 卡啟動。
* **原因分析**：中下方偏左的**藍色 6 格 DIP 指撥開關**（對應 `MIO4` 與 `MIO5` 開機模式腳位）仍停留在 JTAG 模式（第 3、4 格在 `ON`），導致 Zynq BootROM 通電後只等待外部 JTAG 連線，不會讀取 SD 卡。
* **解決方法**：先關閉總電源，將藍色 6 格 DIP 指撥開關調整為 **SD 卡開機模式**（**第 1、2、5、6 格撥至下方 `ON`，第 3、4 格撥至上方 `OFF`**），重新通電後 PuTTY 即順利印出開機日誌並進入 `hw3_plnx login:` 登入畫面。
