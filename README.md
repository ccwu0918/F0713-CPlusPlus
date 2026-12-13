# F0713-CPlusPlus：C++ 物件導向程式設計課程教材
 
國立金門大學 電機工程學系「程式設計（C++ 物件導向）」課程使用的 Google Colab 教材。
學生不必在電腦安裝編譯器，打開瀏覽器就能閱讀講義、修改程式並直接編譯執行。本教材自 2024 年秋季起隨課程逐學期更新。
 
- **授課教師**：吳佳駿 教授（國立金門大學 資訊工程學系）
- **使用對象**：電機系大一修課學生（已修過 C 語言）；也適合會一點 C、想學 C++ 與物件導向的自學者
- **先備知識**：C 語言的變數、流程控制、陣列、函式、指標與結構體（可先看 [FS712-C](https://github.com/ccwu0918/FS712-C) 的「C語言基礎 - 新手村特訓」）
 
## 建議學習順序
 
1. **C++程式語言基礎_新手村特訓教材**：從 C 到 C++ 的語法銜接
2. **C++物件導向程式設計_電機系特訓教材**：類別、物件、繼承、多型
3. **各章習題筆記本**：配合課本章節練習
 
| 筆記本 | 主題 | 在 Colab 開啟 |
|---|---|---|
| C++程式語言基礎_新手村特訓教材 | C++ 基礎特訓 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80%E5%9F%BA%E7%A4%8E_%E6%96%B0%E6%89%8B%E6%9D%91%E7%89%B9%E8%A8%93%E6%95%99%E6%9D%90.ipynb) |
| C++物件導向程式設計_電機系特訓教材 | 物件導向特訓 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B%E7%89%A9%E4%BB%B6%E5%B0%8E%E5%90%91%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88_%E9%9B%BB%E6%A9%9F%E7%B3%BB%E7%89%B9%E8%A8%93%E6%95%99%E6%9D%90.ipynb) |
| Basic_of_C++ | C++ 語法速覽（英文） | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/Basic_of_C%2B%2B.ipynb) |
| C++_Chapter04 | 運算式與運算子 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter04.ipynb) |
| C++_Chapter05 | 程式結構與選擇性敘述 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter05.ipynb) |
| C++_Chapter06 | 函數、inline 函數 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter06.ipynb) |
| C++_Chapter07 | 參照與函數多載 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter07.ipynb) |
| C++_Chapter08 | 字元陣列與 string 類別 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter08.ipynb) |
| C++_Chapter11 | 共同空間等 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter11.ipynb) |
| C++_Chapter12 | 類別：引數傳遞與多載 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter12.ipynb) |
| C++_Chapter16 | 繼承與拷貝建構子 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ccwu0918/F0713-CPlusPlus/blob/main/C%2B%2B_Chapter16.ipynb) |
 
## 怎麼使用
 
1. 點上表的「Open In Colab」，先選「檔案 → 在雲端硬碟中儲存複本」，再在自己的複本上作答。
2. 依筆記本開頭說明，把執行階段改成 GPU（T4）：「執行階段 → 變更執行階段類型」。
   筆記本以 `nvcc4jupyter` 的 `%%cuda` 指令編譯，`nvcc` 底層呼叫 `g++`，一般 C++ 程式可直接執行，不需要寫 GPU 程式。
3. 筆記本開頭請填上班級、學號、姓名。
 
想在自己的電腦練習，也可以把程式碼存成 `.cpp`，用 `g++ main.cpp -o main && ./main` 編譯。
 
## 回報問題與參與改進
 
發現錯字、程式跑不動或說明不清楚，歡迎：
 
- 到 [Issues](https://github.com/ccwu0918/F0713-CPlusPlus/issues) 開一則問題，附上筆記本名稱、段落與錯誤訊息；
- 或 fork 後送 Pull Request 修正。
 
修課同學的回報會列入課程參與表現。
 
## 版本
 
每學期結束時發布一個版本（例如 `v2026-fall`），保存該學期實際使用的教材。請見 [Releases](https://github.com/ccwu0918/F0713-CPlusPlus/releases)。
 
## 授權
 
- 兩本新手村特訓教材與本專案文件：以 [MIT License](LICENSE) 釋出，© 2024–2026 吳佳駿。
- `C++_Chapter04` – `C++_Chapter16`：含課本範例程式與插圖，著作權屬原書作者與出版社，**不在 MIT 授權範圍內**，僅供修課學習使用。
- `Basic_of_C++`：參考第三方線上教學內容整理，不在 MIT 授權範圍內。
 
