# Flow Matching（第 1 集）：從雜訊走到一張圖

▶️ 影片：https://youtu.be/gdQxTc3MSR4

## 下載
- 📄 [講義（PDF，約 5 頁）](https://github.com/huangofalaYT/HuanGoFaLa-Playlist-FlowMatching/raw/main/AI2027-FlowMatching-EP01/AI2027-FlowMatching-EP01-handout.pdf)
- 📘 [圖文講義（PDF，30 頁，像書一樣，圖在文中）](https://github.com/huangofalaYT/HuanGoFaLa-Playlist-FlowMatching/raw/main/AI2027-FlowMatching-EP01/AI2027-FlowMatching-EP01-book.pdf)
- 🖼️ [投影片（PDF，深色、與影片相同）](https://github.com/huangofalaYT/HuanGoFaLa-Playlist-FlowMatching/raw/main/AI2027-FlowMatching-EP01/AI2027-FlowMatching-EP01-slides.pdf)
- 🖨️ [投影片白底版（PDF，無字幕，適合列印）](https://github.com/huangofalaYT/HuanGoFaLa-Playlist-FlowMatching/raw/main/AI2027-FlowMatching-EP01/AI2027-FlowMatching-EP01-slides-white.pdf)

## 這集在講什麼
2000 個亂撒的點，怎麼照同一套規則走成一張笑臉？這一集從向量場、ODE 與 Euler 法講起，帶你看懂 flow 模型與 diffusion 模型在做什麼。只需要高中數學加一點微積分。

一團沒有明顯形狀的隨機點，怎麼逐漸變成有結構的樣本？我們先用箭頭描述每一個位置應該往哪裡走，再把這套規則套到整團點；最後加入隨機推力，認識隨機微分方程。

學完後，你應該能讀懂向量場、ODE 與 Euler 更新式，區分一個樣本和整個分布，並說明布朗運動的時間步長為什麼出現平方根。

## 適合誰
- 想看懂 flow／diffusion 生成模型在做什麼的大學生、工程師、老師
- 先備知識：高中數學＋一點微積分（知道導數是變化率）

## 章節
0:00 雜訊變笑臉
1:17 向量場
3:06 ODE 與 Euler
5:20 Euler 的誤差
6:54 Flow 與唯一性
9:41 生成就是抽樣
12:02 Flow 模型
14:02 標準差與布朗運動
16:54 SDE：加上雜訊
19:15 收尾與參考資料

## 參考資料
- MIT 6.S184 Generative AI with Stochastic Differential Equations（2026），Peter Holderrieth、Ron Shprints，Lecture 1；講義：Holderrieth、Erives，An Introduction to Flow Matching and Diffusion Models，arXiv:2506.02070。https://diffusion.csail.mit.edu
- Lipman 等，Flow Matching for Generative Modeling，ICLR 2023，arXiv:2210.02747
- Liu、Gong、Liu，Flow Straight and Fast: Rectified Flow，ICLR 2023，arXiv:2209.03003
- Albergo、Boffi、Vanden-Eijnden，Stochastic Interpolants，JMLR 2025，arXiv:2303.08797
- Song 等，Score-Based Generative Modeling through SDEs，ICLR 2021，arXiv:2011.13456

本集是我們讀完上述課程與論文後，用自己的順序、例子與動畫重新講解；動畫與數字皆自行計算製作。旁白為 AI 語音，提供中文與英文字幕。

## 更正與補充
- 影片中說「OU 過程留到第 3 集」：第三集拆成兩集後，OU 過程改在**第 4 集**講。名詞表裡 OU 的拉回強度寫成 θ，第 4 集起改用 κ，θ 只代表網路參數。

## 授權
本資料夾與下載檔以 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hant) 授權：可轉用與改作，但要標示出處（HuanGoFaLa，附本頁連結），且不得商用。
