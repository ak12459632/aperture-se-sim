# 開孔 SE 模擬

互動式網頁：調整屏蔽體開孔的形狀（矩形／圓形）、尺寸、板厚、頻率與孔陣列，即時估算屏蔽效能（SE）。

- 分頁：單孔矩形、單孔圓形、多孔矩形、多孔圓形（網址加 `#rect`、`#circle`、`#rect-array`、`#circle-array` 可直接開啟）
- 模型：λ/2 經驗公式（Instrument Specialties 1998）、White 經驗公式（含長寬比與板厚項）、Bethe 小孔理論、截止波導衰減
- 多孔疊加：全部同相（−20 log n）、全部相位隨機（−10 log n）、依 λ/2 分組（推論模型）
- 單一 HTML 檔，無後端，直接用瀏覽器開啟 `index.html` 即可

所有數字為解析模型估算，產品設計仍需以 3D 全波模擬或量測為準。

## 參考

- X. C. Tong, *Advanced Materials and Design for EMI Shielding*, CRC Press, 2009, pp. 21–23（White 公式、λ/2 公式、多孔疊加的轉引來源）
- D. R. J. White, *A Handbook on Electromagnetic Shielding Materials and Performance*, 1988
- H. A. Bethe, "Theory of Diffraction by Small Holes," *Phys. Rev.* 66, 1944, https://doi.org/10.1103/PhysRev.66.163
- 圓孔與橢圓孔極化率：https://arxiv.org/abs/physics/0001065
