# Miniconda 虛擬環境安裝與常用指令速查手冊（F 槽配置版）

這份筆記整理了在 Windows 環境下將 Miniconda 安裝於 **F 槽**、解決 PowerShell 權限與服務條款（ToS）限制，以及日常管理 Conda 虛擬環境與清理快取的完整指令。

---

## 1. 初始化與環境路徑設定（一次性設定）

### 1.1 解除 PowerShell 腳本執行限制
若初始化 Conda 後開啟 PowerShell 出現「因為這個系統上已停用指令碼執行，所以無法載入 `profile.ps1`」的紅字錯誤，執行以下指令放行權限（輸入 `Y` 確認後重開終端機）：

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 1.2 讓 PowerShell 支援 Conda 指令
在 **Anaconda Prompt (Miniconda3)** 中執行：

```bash
conda init powershell
```

### 1.3 鎖定虛擬環境與套件快取於 F 槽
確保未來所有新建環境與下載快取都存放在 `F:\Miniconda3`，不佔用 C 槽空間：

```bash
conda config --add envs_dirs F:\Miniconda3\envs
conda config --add pkgs_dirs F:\Miniconda3\pkgs
```

*(選用)* 關閉每次開啟終端機時自動啟動 `(base)` 環境：

```bash
conda config --set auto_activate_base false
```

### 1.4 接受 Anaconda 官方套件庫服務條款（ToS）
首次建立環境若遇到 `CondaToSNonInteractiveError`，先依序執行以下指令接受預設通道條款：

```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
```

---

## 2. 虛擬環境日常管理指令

### 2.1 查看現有環境與設定資訊
* **列出所有已建立的虛擬環境與路徑**（`*` 代表目前啟用中的環境）：
  ```bash
  conda env list
  ```
* **檢查 Conda 版本**：
  ```bash
  conda --version
  ```
* **檢查環境資料夾與快取目錄設定**：
  ```bash
  conda info
  ```

### 2.2 建立虛擬環境
建議採用 **`用途_py版本`** 的命名方式（全英文、無空格），方便日後辨識：

* **在預設設定路徑（`F:\Miniconda3\envs`）建立環境**：
  ```bash
  conda create -n netapp_py311 python=3.11 -y
  ```
* **單次指定自訂路徑建立環境**：
  ```bash
  conda create --prefix F:\custom_envs\my_env python=3.11 -y
  ```

### 2.3 啟動與退出虛擬環境
* **啟動指定環境**：
  ```bash
  conda activate netapp_py311
  ```
* **退出目前環境（回到上一層或 base）**：
  ```bash
  conda deactivate
  ```

---

## 3. 套件管理與空間清理

### 3.1 環境內套件操作
*(請先 `conda activate` 進入目標環境再執行)*

* **查看目前環境已安裝的所有套件**：
  ```bash
  conda list
  ```
* **使用 Conda 安裝套件**：
  ```bash
  conda install numpy pandas -y
  ```
* **使用 pip 安裝套件**（盡量減少與 `conda install` 混用底層依賴套件）：
  ```bash
  pip install <套件名稱>
  ```

### 3.2 刪除舊環境與釋放空間
* **完整刪除不再使用的虛擬環境**：
  ```bash
  conda remove --name <舊環境名稱> --all
  ```
* **清理下載過的套件包快取（釋放 `pkgs` 空間）**：
  ```bash
  conda clean --all -y
  ```
* **清理 pip 快取**：
  ```bash
  pip cache purge
  ```

---

## 4. 避坑與維護注意事項

1. **避免混用與版本衝突**：同一個環境內盡量統一套件安裝來源；若需要 PyTorch / CUDA 等底層依賴較複雜的套件，建議依照官方推薦指令安裝。
2. **路徑保持全英文、無空格**：無論是專案資料夾或虛擬環境路徑，都避免使用中文字元或空格，以免部分 C/C++ 底層套件讀取失敗。
3. **保護 `(base)` 環境**：日常寫程式與測試套件請一律建立獨立的虛擬環境操作，保持 `base` 環境乾淨。
