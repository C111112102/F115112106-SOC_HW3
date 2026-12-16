# 系統晶片設計實習 HW3：Zynq-7020 嵌入式 Linux 系統建置與 SD 卡開機步驟報告

## 1. 實驗目標與系統架構 (Overview)

本作業在 **e-elements Zynq-7020 (`xc7z020clg484-1`)** 開發板上移植嵌入式 Linux 作業系統（PetaLinux 2018.3），並透過 MicroSD 卡完成獨立開機與序列埠終端機登入驗證。

本階段專注於**純 Linux 系統建置與開機（未燒錄 PL 端硬體 Bitstream）**，SD 卡根目錄僅包含兩個核心開機映像檔：
* **`BOOT.BIN`**：打包第一階段開機引導程式（`zynq_fsbl.elf`）與第二階段開機載入程式（`u-boot.elf`，PetaLinux 2018.3 已將自動開機腳本內建其中，故無需額外的 `boot.scr`）。打包時**刻意不加入 `--fpga` 參數**，使開機階段保持 PL 端未燒錄的乾淨狀態。
* **`image.ub`**：封裝 Linux Kernel（`4.14.0-xilinx-v2018.3`）、Device Tree（硬體設備樹）與 RootFS（根檔案系統）。

```text
【MicroSD 卡 (FAT32 格式根目錄)】
 ├── BOOT.BIN   ──> Zynq BootROM 讀取並啟動 FSBL 與 U-Boot（不含 .bit 硬體位元流）
 └── image.ub   ──> U-Boot 載入 Linux Kernel + Device Tree + RootFS 進入系統
```

