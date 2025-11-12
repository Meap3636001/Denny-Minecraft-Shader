# Denny-Minecraft-Shader

## 簡介（Introduction）
這是 Denny 的第一個 Minecraft shader 套件範例，主要實作簡單的大氣/光暈效果（fragment shader）。目標是用最小的程式碼達到明顯的視覺變化，並能作為學習 GLSL 與 shader pipeline 的起點。

This repository contains a minimal Minecraft shader pack demo by Denny, implementing a simple atmospheric / sun halo fragment shader. The goal is to produce visible visual changes with minimal code—useful for learning GLSL and shader pipelines.

## 成果（Demo）
- demo GIF / 影片：  
- 截圖：

## 如何安裝與測試（How to run）
1. 將 `shaderpack.zip`（或整個資料夾）放入 Minecraft 的 shaderpacks 資料夾。  
2. 在遊戲中開啟 OptiFine，選擇本 shader pack 並套用（參考 OptiFine 版本相容性）。  
3. 如果想在本地測試 fragment shader，請參考 `test/`，它包含一個小型 WebGL/GLSL 測試頁。

Steps (EN):
1. Put shaderpack.zip into your Minecraft shaderpacks folder.
2. Enable OptiFine in-game, select this shader pack, and apply.
3. For local testing, use the test/ WebGL demo.

## 檔案結構（Files）
- shader/ — .vsh / .fsh 檔案  
- demo/ — GIF / screenshots  
- test/ — optional WebGL test files  
- README.md — this file

## 開發紀錄 & 進度（Progress）
- Week1: 基礎 fragment shader 實作（已完成）  
- Week2: 整合到 shaderpack，產生 demo（進行中）  
- Week3: 添加光暈效果（計畫中）  
- Week4: 整理並發佈（計畫中）

## License


## 一句話履歷用語（One-line resume blurb）
- 中文：製作並發佈 Minecraft GLSL shader pack，實作大氣與光暈效果，並能說明 shader pipeline 與安裝步驟。  
- EN: Developed and published a Minecraft GLSL shader pack implementing atmospheric and sun-halo effects; documented shader pipeline and installation steps.
