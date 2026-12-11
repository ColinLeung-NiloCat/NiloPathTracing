[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [繁體中文](README.zh-Hant.md) | [简体中文](README.zh-Hans.md)

# NiloPathTracing (NiloPT)
- RTX Real-Time Path Tracing + DLSS Ray Reconstruction。Unity URP 的次世代 renderer。
- 一鍵設定，立即獲得次世代光照：匯入 unitypackage、按一下，數秒內 path tracing 就開始運作。真正即插即用。
- 沒有學習門檻，也無需修改場景資產。
- 原生支援 [NiloToon](https://github.com/ColinLeung-NiloCat/UnityURPToonLitShaderExample) 角色的 path tracing 渲染。
- 專為音樂影片（MV）、3D Live、演唱會與虛擬製作打造。為 VTuber 產業開啟 Unity 光照的新時代。
- NiloPT 影片：[MV1](https://youtu.be/9nlSDtqcS-Q) / [MV2](https://youtu.be/t_yeGLrhi6Q) / [MV3](https://youtu.be/FVIbkuZhtq0) / [MV4](https://youtu.be/iq7ACdJfv8U) / [MV5](https://youtu.be/U4a0Vj2BxVY) / [MV6](https://youtu.be/wgxyj_5rET8) / [MV7](https://www.youtube.com/watch?v=paCZO7G3YKE) / [MV8](https://www.youtube.com/watch?v=GEnSB1JBfc4) / [MV9](https://www.youtube.com/watch?v=sfTul-e3Dd0) / [MV10](https://www.youtube.com/watch?v=1EbqtvjPffA) / [PView1](https://youtu.be/vfMJ43fT3os) / [PView2](https://youtu.be/tb0aHot0VwQ) / [PView3](https://youtu.be/I0l9cNORIpM)

## 一鍵開啟 / 關閉 NiloPT
[![Banner7](images/preview/NiloPT_Banner7.avif)](https://colinleung-nilocat.github.io/NiloPathTracing/NiloPT_Banner7.html)
[![Banner9](images/preview/NiloPT_Banner9.avif)](https://colinleung-nilocat.github.io/NiloPathTracing/NiloPT_Banner9.html)
[![Banner10](images/preview/NiloPT_Banner10.avif)](https://colinleung-nilocat.github.io/NiloPathTracing/NiloPT_Banner10.html)
[![Banner8](images/preview/NiloPT_Banner8.avif)](images/full/NiloPT_Banner8.avif?raw=true)
[![Banner6](images/preview/NiloPT_Banner6.avif)](images/full/NiloPT_Banner6.avif?raw=true)
[![Banner1](images/preview/NiloPT_Banner1.avif)](images/full/NiloPT_Banner1.avif?raw=true)
[![Banner2](images/preview/NiloPT_Banner2.avif)](images/full/NiloPT_Banner2.avif?raw=true)
[![Banner3](images/preview/NiloPT_Banner3.avif)](images/full/NiloPT_Banner3.avif?raw=true)
[![Banner4](images/preview/NiloPT_Banner4.avif)](images/full/NiloPT_Banner4.avif?raw=true)
[![Banner5](images/preview/NiloPT_Banner5.avif)](images/full/NiloPT_Banner5.avif?raw=true)

## 一鍵完成所有設定
只需按一下，即可將 URP renderer 的 rasterization 渲染替換為 NiloPathTracing。
- 無需學習：匯入 NiloPT unitypackage > 一鍵自動安裝 > path tracing 立即開始運作。
- 無需修改 material、燈光、場景、Prefab、Volume、mesh 等資產。
- 無需修改 URP / UnityEngine 原始碼。現有的 URP 專案即可立即使用，無需任何 hack 或 workaround。
- 無需 baking。所有 path-traced rendering 都是完全即時、動態的，不再需要繁瑣的 lightmap baking，也不必費心配置 light probes 或 reflection probes。
- 無需其他光照資產。NiloPT 可取代 URP / Asset Store / GitHub 中大部分現有的 rasterization 光照工具（詳見下文）。

## 一個 path tracer 取代整套 URP rasterization 光照系統
- skybox 與所有 emissive material（Mesh、Skinned Mesh、Particle、VFX Graph、Decal 等）都是真正照亮場景的光源，也包含使用 RenderTexture 播放影片的 material。例如演唱會舞台上的大型發光螢幕，可藉由播放影片動態照亮整個場景。
- 表面光照全面改用 path-traced shadows 與 occlusion，取代傳統的 rasterization shadow maps 及 AO。
- 反射與折射全程使用即時 path tracing，並受 smoothness、metallic 等 material 屬性影響。

NiloPT 可取代 URP / Asset Store / GitHub 中大部分現有的 rasterization 光照工具。以下大部分項目都不再需要：
- (X) Lightmaps / Light Probes / Adaptive Probe Volumes (APV)
- (X) URP Surface Cache / Screen Space Global Illumination / World Space Global Illumination
- (X) Reflection Probes（baked 與 real-time）
- (X) Planar Reflections / Screen Space Reflections / Ray-Traced Reflection tools
- (X) Shadow Maps / Contact Shadows / PCSS / Ray-Traced Shadow tools
- (X) SSAO / HBAO / GTAO / RTAO / 任何 AO
- (X) Volumetric Light Beams（NiloPT 內建 Ray-Traced Volumetric Light Beams，已支援 cookies / shadows / occlusion）
- (X) 任何僅用於改善 URP rasterization 光照的工具

## NiloToon 原生整合
[NiloToon](https://github.com/ColinLeung-NiloCat/UnityURPToonLitShaderExample) 角色可在 path tracing 的世界中正確渲染。
- NiloToon 角色會投射 path-traced shadows，包含布料產生的半透明多層陰影。
- NiloToon 角色也會正確出現在 path-traced 反射與折射中。
- NiloToon 角色的 emissive material 也是真正的光源。
- NiloPT 依然完整支援 NiloToon 的所有功能。照常使用 NiloToon 的 material、scripts、Volume 等即可，在 path tracing 中同樣正常運作。

## 支援的 Unity 版本 / GPU / shaders
**支援的 Unity 版本：** 6.0 / 6.3 / 6.7 (Beta)\
**平台：** Windows（DirectX 12）\
**支援的 GPU：** VRAM 16 GB 以上的所有 NVIDIA RTX GPU（例如 RTX 4070 Ti SUPER、RTX 5090）\
**支援的 shaders：**
- [NiloToon](https://github.com/ColinLeung-NiloCat/UnityURPToonLitShaderExample)
- 所有官方 URP shaders（Lit / Complex Lit / Unlit / Particle / VFX Graph / Decal 等）
- 自訂 Shader Graph shaders
- Amplify Shader Editor (ASE) shaders

*不支援的 shaders，例如 Asset Store 中手寫的 vertex/fragment object shaders，會在 path tracing 中以近似方式渲染。*

*Post-processing shaders / non-object shaders 不受 NiloPT 影響，仍會照常運作。*

## 取得 NiloPT
- **[NiloToon](https://github.com/ColinLeung-NiloCat/UnityURPToonLitShaderExample) 使用者：** 請寄信至 [nilotoon@gmail.com](mailto:nilotoon@gmail.com) 取得 NiloPT 最新資訊。提供您或所屬公司參與製作的 NiloToon 影片連結（MV、演唱會、3D Live 等），可大幅增加取得 NiloPT Closed Beta 資格的機會。
- **公開販售：** 詳情將於 2026 年內公布。

## 使用者作品 / 圖庫

### [청백가요대전2] ATEEZ - WONDERLAND l 구슬요 X 양도끼 X 여르미 X 힌콕 COVERㅣ♬ Symphony No.9 “From The Wonderland”ㅣ8K
- [8K 完整 MV](https://youtu.be/9nlSDtqcS-Q)
- [幕後製作](https://youtu.be/vfMJ43fT3os)

[![UserCreation1](images/preview/NiloPT_UserCreation1.avif)](images/full/NiloPT_UserCreation1.png?raw=true)
[![UserCreation2](images/preview/NiloPT_UserCreation2.avif)](images/full/NiloPT_UserCreation2.png?raw=true)
[![UserCreation3](images/preview/NiloPT_UserCreation3.avif)](images/full/NiloPT_UserCreation3.png?raw=true)
[![UserCreation4](images/preview/NiloPT_UserCreation4.avif)](images/full/NiloPT_UserCreation4.png?raw=true)
[![UserCreation5](images/preview/NiloPT_UserCreation5.avif)](images/full/NiloPT_UserCreation5.png?raw=true)
[![UserCreation6](images/preview/NiloPT_UserCreation6.avif)](images/full/NiloPT_UserCreation6.png?raw=true)
[![UserCreation7](images/preview/NiloPT_UserCreation7.avif)](images/full/NiloPT_UserCreation7.png?raw=true)
[![UserCreation8](images/preview/NiloPT_UserCreation8.avif)](images/full/NiloPT_UserCreation8.png?raw=true)
[![UserCreation9](images/preview/NiloPT_UserCreation9.avif)](images/full/NiloPT_UserCreation9.png?raw=true)
[![UserCreation10](images/preview/NiloPT_UserCreation10.avif)](images/full/NiloPT_UserCreation10.png?raw=true)
[![UserCreation11](images/preview/NiloPT_UserCreation11.avif)](images/full/NiloPT_UserCreation11.png?raw=true)
[![UserCreation12](images/preview/NiloPT_UserCreation12.avif)](images/full/NiloPT_UserCreation12.png?raw=true)
[![UserCreation13](images/preview/NiloPT_UserCreation13.avif)](images/full/NiloPT_UserCreation13.png?raw=true)
[![UserCreation14](images/preview/NiloPT_UserCreation14.avif)](images/full/NiloPT_UserCreation14.png?raw=true)
[![UserCreation57](images/preview/NiloPT_UserCreation57.avif)](images/full/NiloPT_UserCreation57.png?raw=true)
[![UserCreation15](images/preview/NiloPT_UserCreation15.avif)](images/full/NiloPT_UserCreation15.png?raw=true)

### [8k] BTS - FAKE LOVE (Cover) 크앙희, im미오 | 청백가요대전2
- [8K 完整 MV](https://youtu.be/t_yeGLrhi6Q)
- [幕後製作](https://youtu.be/I0l9cNORIpM)

[![UserCreation16](images/preview/NiloPT_UserCreation16.avif)](images/full/NiloPT_UserCreation16.png?raw=true)
[![UserCreation17](images/preview/NiloPT_UserCreation17.avif)](images/full/NiloPT_UserCreation17.png?raw=true)
[![UserCreation18](images/preview/NiloPT_UserCreation18.avif)](images/full/NiloPT_UserCreation18.png?raw=true)
[![UserCreation19](images/preview/NiloPT_UserCreation19.avif)](images/full/NiloPT_UserCreation19.png?raw=true)
[![UserCreation20](images/preview/NiloPT_UserCreation20.avif)](images/full/NiloPT_UserCreation20.png?raw=true)
[![UserCreation21](images/preview/NiloPT_UserCreation21.avif)](images/full/NiloPT_UserCreation21.png?raw=true)
[![UserCreation22](images/preview/NiloPT_UserCreation22.avif)](images/full/NiloPT_UserCreation22.png?raw=true)
[![UserCreation23](images/preview/NiloPT_UserCreation23.avif)](images/full/NiloPT_UserCreation23.png?raw=true)
[![UserCreation24](images/preview/NiloPT_UserCreation24.avif)](images/full/NiloPT_UserCreation24.png?raw=true)
[![UserCreation25](images/preview/NiloPT_UserCreation25.avif)](images/full/NiloPT_UserCreation25.png?raw=true)
[![UserCreation26](images/preview/NiloPT_UserCreation26.avif)](images/full/NiloPT_UserCreation26.png?raw=true)
[![UserCreation27](images/preview/NiloPT_UserCreation27.avif)](images/full/NiloPT_UserCreation27.png?raw=true)
[![UserCreation28](images/preview/NiloPT_UserCreation28.avif)](images/full/NiloPT_UserCreation28.png?raw=true)
[![UserCreation29](images/preview/NiloPT_UserCreation29.avif)](images/full/NiloPT_UserCreation29.png?raw=true)
[![UserCreation30](images/preview/NiloPT_UserCreation30.avif)](images/full/NiloPT_UserCreation30.png?raw=true)

### [8K] KISS OF LIFE(키스 오브 라이프) - Nobody Knows │COVER BY 따린 & 마냥 [청백가요대전2]
- [8K 完整 MV](https://youtu.be/FVIbkuZhtq0)
- [幕後製作](https://youtu.be/tb0aHot0VwQ)

[![UserCreation31](images/preview/NiloPT_UserCreation31.avif)](images/full/NiloPT_UserCreation31.png?raw=true)
[![UserCreation32](images/preview/NiloPT_UserCreation32.avif)](images/full/NiloPT_UserCreation32.png?raw=true)
[![UserCreation33](images/preview/NiloPT_UserCreation33.avif)](images/full/NiloPT_UserCreation33.png?raw=true)
[![UserCreation34](images/preview/NiloPT_UserCreation34.avif)](images/full/NiloPT_UserCreation34.png?raw=true)
[![UserCreation35](images/preview/NiloPT_UserCreation35.avif)](images/full/NiloPT_UserCreation35.png?raw=true)
[![UserCreation36](images/preview/NiloPT_UserCreation36.avif)](images/full/NiloPT_UserCreation36.png?raw=true)
[![UserCreation37](images/preview/NiloPT_UserCreation37.avif)](images/full/NiloPT_UserCreation37.png?raw=true)
[![UserCreation38](images/preview/NiloPT_UserCreation38.avif)](images/full/NiloPT_UserCreation38.png?raw=true)
[![UserCreation39](images/preview/NiloPT_UserCreation39.avif)](images/full/NiloPT_UserCreation39.png?raw=true)
[![UserCreation40](images/preview/NiloPT_UserCreation40.avif)](images/full/NiloPT_UserCreation40.png?raw=true)
[![UserCreation41](images/preview/NiloPT_UserCreation41.avif)](images/full/NiloPT_UserCreation41.png?raw=true)
[![UserCreation42](images/preview/NiloPT_UserCreation42.avif)](images/full/NiloPT_UserCreation42.png?raw=true)
[![UserCreation43](images/preview/NiloPT_UserCreation43.avif)](images/full/NiloPT_UserCreation43.png?raw=true)

### [8K] 빅스(VIXX) - 도원경(桃源境) Cover by 민결희 랑코 재리포터 성기사샬롯 | 청백가요대전2
- [8K 完整 MV](https://youtu.be/iq7ACdJfv8U)
- [幕後製作](https://youtu.be/IbrFmMFtYuQ)

[![UserCreation44](images/preview/NiloPT_UserCreation44.avif)](images/full/NiloPT_UserCreation44.png?raw=true)
[![UserCreation45](images/preview/NiloPT_UserCreation45.avif)](images/full/NiloPT_UserCreation45.png?raw=true)
[![UserCreation46](images/preview/NiloPT_UserCreation46.avif)](images/full/NiloPT_UserCreation46.png?raw=true)
[![UserCreation47](images/preview/NiloPT_UserCreation47.avif)](images/full/NiloPT_UserCreation47.png?raw=true)
[![UserCreation48](images/preview/NiloPT_UserCreation48.avif)](images/full/NiloPT_UserCreation48.png?raw=true)
[![UserCreation49](images/preview/NiloPT_UserCreation49.avif)](images/full/NiloPT_UserCreation49.png?raw=true)
[![UserCreation50](images/preview/NiloPT_UserCreation50.avif)](images/full/NiloPT_UserCreation50.png?raw=true)
[![UserCreation51](images/preview/NiloPT_UserCreation51.avif)](images/full/NiloPT_UserCreation51.png?raw=true)
[![UserCreation52](images/preview/NiloPT_UserCreation52.avif)](images/full/NiloPT_UserCreation52.png?raw=true)
[![UserCreation53](images/preview/NiloPT_UserCreation53.avif)](images/full/NiloPT_UserCreation53.png?raw=true)
[![UserCreation54](images/preview/NiloPT_UserCreation54.avif)](images/full/NiloPT_UserCreation54.png?raw=true)
[![UserCreation55](images/preview/NiloPT_UserCreation55.avif)](images/full/NiloPT_UserCreation55.png?raw=true)
[![UserCreation56](images/preview/NiloPT_UserCreation56.avif)](images/full/NiloPT_UserCreation56.png?raw=true)

### [8k] 야생화 - 미현영 (Cover) | 청백가요대전2
- [8K 完整 MV](https://youtu.be/U4a0Vj2BxVY)
- [幕後製作](https://youtu.be/oPj9WcI-GQM)

[![UserCreation58](images/preview/NiloPT_UserCreation58.avif)](images/full/NiloPT_UserCreation58.png?raw=true)
[![UserCreation59](images/preview/NiloPT_UserCreation59.avif)](images/full/NiloPT_UserCreation59.png?raw=true)
[![UserCreation60](images/preview/NiloPT_UserCreation60.avif)](images/full/NiloPT_UserCreation60.png?raw=true)
[![UserCreation61](images/preview/NiloPT_UserCreation61.avif)](images/full/NiloPT_UserCreation61.png?raw=true)
[![UserCreation62](images/preview/NiloPT_UserCreation62.avif)](images/full/NiloPT_UserCreation62.png?raw=true)
[![UserCreation63](images/preview/NiloPT_UserCreation63.avif)](images/full/NiloPT_UserCreation63.png?raw=true)
[![UserCreation64](images/preview/NiloPT_UserCreation64.avif)](images/full/NiloPT_UserCreation64.png?raw=true)
[![UserCreation65](images/preview/NiloPT_UserCreation65.avif)](images/full/NiloPT_UserCreation65.png?raw=true)
[![UserCreation66](images/preview/NiloPT_UserCreation66.avif)](images/full/NiloPT_UserCreation66.png?raw=true)
[![UserCreation67](images/preview/NiloPT_UserCreation67.avif)](images/full/NiloPT_UserCreation67.png?raw=true)
[![UserCreation68](images/preview/NiloPT_UserCreation68.avif)](images/full/NiloPT_UserCreation68.png?raw=true)
[![UserCreation69](images/preview/NiloPT_UserCreation69.avif)](images/full/NiloPT_UserCreation69.png?raw=true)

### [청백가요대전2] 윤이제 (Eze) - 어떻게 사랑이 그래요 fr.이승환 │COVER
- [8K 完整 MV](https://youtu.be/wgxyj_5rET8)
- [幕後製作](https://youtu.be/jjd66ms8jbA)

[![UserCreation70](images/preview/NiloPT_UserCreation70.avif)](images/full/NiloPT_UserCreation70.png?raw=true)
[![UserCreation71](images/preview/NiloPT_UserCreation71.avif)](images/full/NiloPT_UserCreation71.png?raw=true)
[![UserCreation72](images/preview/NiloPT_UserCreation72.avif)](images/full/NiloPT_UserCreation72.png?raw=true)
[![UserCreation73](images/preview/NiloPT_UserCreation73.avif)](images/full/NiloPT_UserCreation73.png?raw=true)
[![UserCreation74](images/preview/NiloPT_UserCreation74.avif)](images/full/NiloPT_UserCreation74.png?raw=true)
[![UserCreation75](images/preview/NiloPT_UserCreation75.avif)](images/full/NiloPT_UserCreation75.png?raw=true)
[![UserCreation76](images/preview/NiloPT_UserCreation76.avif)](images/full/NiloPT_UserCreation76.png?raw=true)
[![UserCreation77](images/preview/NiloPT_UserCreation77.avif)](images/full/NiloPT_UserCreation77.png?raw=true)
[![UserCreation78](images/preview/NiloPT_UserCreation78.avif)](images/full/NiloPT_UserCreation78.png?raw=true)
[![UserCreation79](images/preview/NiloPT_UserCreation79.avif)](images/full/NiloPT_UserCreation79.png?raw=true)
[![UserCreation80](images/preview/NiloPT_UserCreation80.avif)](images/full/NiloPT_UserCreation80.png?raw=true)
[![UserCreation81](images/preview/NiloPT_UserCreation81.avif)](images/full/NiloPT_UserCreation81.png?raw=true)
[![UserCreation82](images/preview/NiloPT_UserCreation82.avif)](images/full/NiloPT_UserCreation82.png?raw=true)
[![UserCreation83](images/preview/NiloPT_UserCreation83.avif)](images/full/NiloPT_UserCreation83.png?raw=true)
[![UserCreation85](images/preview/NiloPT_UserCreation85.avif)](images/full/NiloPT_UserCreation85.png?raw=true)
[![UserCreation86](images/preview/NiloPT_UserCreation86.avif)](images/full/NiloPT_UserCreation86.png?raw=true)
[![UserCreation87](images/preview/NiloPT_UserCreation87.avif)](images/full/NiloPT_UserCreation87.png?raw=true)
[![UserCreation88](images/preview/NiloPT_UserCreation88.avif)](images/full/NiloPT_UserCreation88.png?raw=true)
[![UserCreation89](images/preview/NiloPT_UserCreation89.avif)](images/full/NiloPT_UserCreation89.png?raw=true)

### 하데스 HADES (https://www.youtube.com/@HADES_offi)
- [하데스 (HADES) - 'Zoom' Official MV](https://www.youtube.com/watch?v=sfTul-e3Dd0)

[![UserCreation125](images/preview/NiloPT_UserCreation125.avif)](images/full/NiloPT_UserCreation125.png?raw=true)
[![UserCreation126](images/preview/NiloPT_UserCreation126.avif)](images/full/NiloPT_UserCreation126.png?raw=true)
[![UserCreation127](images/preview/NiloPT_UserCreation127.avif)](images/full/NiloPT_UserCreation127.png?raw=true)
[![UserCreation128](images/preview/NiloPT_UserCreation128.avif)](images/full/NiloPT_UserCreation128.png?raw=true)
[![UserCreation129](images/preview/NiloPT_UserCreation129.avif)](images/full/NiloPT_UserCreation129.png?raw=true)
[![UserCreation130](images/preview/NiloPT_UserCreation130.avif)](images/full/NiloPT_UserCreation130.png?raw=true)
[![UserCreation131](images/preview/NiloPT_UserCreation131.avif)](images/full/NiloPT_UserCreation131.png?raw=true)
[![UserCreation132](images/preview/NiloPT_UserCreation132.avif)](images/full/NiloPT_UserCreation132.png?raw=true)
[![UserCreation133](images/preview/NiloPT_UserCreation133.avif)](images/full/NiloPT_UserCreation133.png?raw=true)
[![UserCreation134](images/preview/NiloPT_UserCreation134.avif)](images/full/NiloPT_UserCreation134.png?raw=true)
[![UserCreation135](images/preview/NiloPT_UserCreation135.avif)](images/full/NiloPT_UserCreation135.png?raw=true)
[![UserCreation136](images/preview/NiloPT_UserCreation136.avif)](images/full/NiloPT_UserCreation136.png?raw=true)
[![UserCreation137](images/preview/NiloPT_UserCreation137.avif)](images/full/NiloPT_UserCreation137.png?raw=true)
[![UserCreation138](images/preview/NiloPT_UserCreation138.avif)](images/full/NiloPT_UserCreation138.png?raw=true)
[![UserCreation139](images/preview/NiloPT_UserCreation139.avif)](images/full/NiloPT_UserCreation139.png?raw=true)
[![UserCreation140](images/preview/NiloPT_UserCreation140.avif)](images/full/NiloPT_UserCreation140.png?raw=true)
[![UserCreation141](images/preview/NiloPT_UserCreation141.avif)](images/full/NiloPT_UserCreation141.png?raw=true)
[![UserCreation142](images/preview/NiloPT_UserCreation142.avif)](images/full/NiloPT_UserCreation142.png?raw=true)
[![UserCreation143](images/preview/NiloPT_UserCreation143.avif)](images/full/NiloPT_UserCreation143.png?raw=true)
[![UserCreation144](images/preview/NiloPT_UserCreation144.avif)](images/full/NiloPT_UserCreation144.png?raw=true)
[![UserCreation145](images/preview/NiloPT_UserCreation145.avif)](images/full/NiloPT_UserCreation145.png?raw=true)
[![UserCreation146](images/preview/NiloPT_UserCreation146.avif)](images/full/NiloPT_UserCreation146.png?raw=true)

### The Wildcard Club 더 와일드카드 클럽 (https://www.youtube.com/@the_wildcard_club)
- [THEWILDCARDCLUB (더 와일드카드 클럽) - Click Flick | Show! MusicCore | MBC261121방송](https://www.youtube.com/watch?v=1EbqtvjPffA)

[![UserCreation113](images/preview/NiloPT_UserCreation113.avif)](images/full/NiloPT_UserCreation113.png?raw=true)
[![UserCreation114](images/preview/NiloPT_UserCreation114.avif)](images/full/NiloPT_UserCreation114.png?raw=true)
[![UserCreation115](images/preview/NiloPT_UserCreation115.avif)](images/full/NiloPT_UserCreation115.png?raw=true)
[![UserCreation116](images/preview/NiloPT_UserCreation116.avif)](images/full/NiloPT_UserCreation116.png?raw=true)
[![UserCreation117](images/preview/NiloPT_UserCreation117.avif)](images/full/NiloPT_UserCreation117.png?raw=true)
[![UserCreation118](images/preview/NiloPT_UserCreation118.avif)](images/full/NiloPT_UserCreation118.png?raw=true)
[![UserCreation119](images/preview/NiloPT_UserCreation119.avif)](images/full/NiloPT_UserCreation119.png?raw=true)
[![UserCreation120](images/preview/NiloPT_UserCreation120.avif)](images/full/NiloPT_UserCreation120.png?raw=true)
[![UserCreation121](images/preview/NiloPT_UserCreation121.avif)](images/full/NiloPT_UserCreation121.png?raw=true)
[![UserCreation122](images/preview/NiloPT_UserCreation122.avif)](images/full/NiloPT_UserCreation122.png?raw=true)
[![UserCreation123](images/preview/NiloPT_UserCreation123.avif)](images/full/NiloPT_UserCreation123.png?raw=true)
[![UserCreation124](images/preview/NiloPT_UserCreation124.avif)](images/full/NiloPT_UserCreation124.png?raw=true)

### 하데스 HADES (https://www.youtube.com/@HADES_offi)
- [키마 (KYMA) - '어린 나 (Little Me)' Official MV](https://www.youtube.com/watch?v=paCZO7G3YKE)

[![UserCreation90](images/preview/NiloPT_UserCreation90.avif)](images/full/NiloPT_UserCreation90.png?raw=true)
[![UserCreation91](images/preview/NiloPT_UserCreation91.avif)](images/full/NiloPT_UserCreation91.png?raw=true)
[![UserCreation92](images/preview/NiloPT_UserCreation92.avif)](images/full/NiloPT_UserCreation92.png?raw=true)
[![UserCreation93](images/preview/NiloPT_UserCreation93.avif)](images/full/NiloPT_UserCreation93.png?raw=true)
[![UserCreation94](images/preview/NiloPT_UserCreation94.avif)](images/full/NiloPT_UserCreation94.png?raw=true)
[![UserCreation95](images/preview/NiloPT_UserCreation95.avif)](images/full/NiloPT_UserCreation95.png?raw=true)
[![UserCreation96](images/preview/NiloPT_UserCreation96.avif)](images/full/NiloPT_UserCreation96.png?raw=true)
[![UserCreation97](images/preview/NiloPT_UserCreation97.avif)](images/full/NiloPT_UserCreation97.png?raw=true)
[![UserCreation98](images/preview/NiloPT_UserCreation98.avif)](images/full/NiloPT_UserCreation98.png?raw=true)
[![UserCreation99](images/preview/NiloPT_UserCreation99.avif)](images/full/NiloPT_UserCreation99.png?raw=true)
[![UserCreation100](images/preview/NiloPT_UserCreation100.avif)](images/full/NiloPT_UserCreation100.png?raw=true)

### 위시스 WISHes (https://www.youtube.com/@WISHes_grim)
- [【 MV 】 WISHes(위시스) - I MY ME MINE](https://www.youtube.com/watch?v=GEnSB1JBfc4)

[![UserCreation101](images/preview/NiloPT_UserCreation101.avif)](images/full/NiloPT_UserCreation101.png?raw=true)
[![UserCreation102](images/preview/NiloPT_UserCreation102.avif)](images/full/NiloPT_UserCreation102.png?raw=true)
[![UserCreation103](images/preview/NiloPT_UserCreation103.avif)](images/full/NiloPT_UserCreation103.png?raw=true)
[![UserCreation104](images/preview/NiloPT_UserCreation104.avif)](images/full/NiloPT_UserCreation104.png?raw=true)
[![UserCreation105](images/preview/NiloPT_UserCreation105.avif)](images/full/NiloPT_UserCreation105.png?raw=true)
[![UserCreation106](images/preview/NiloPT_UserCreation106.avif)](images/full/NiloPT_UserCreation106.png?raw=true)
[![UserCreation107](images/preview/NiloPT_UserCreation107.avif)](images/full/NiloPT_UserCreation107.png?raw=true)
[![UserCreation108](images/preview/NiloPT_UserCreation108.avif)](images/full/NiloPT_UserCreation108.png?raw=true)
[![UserCreation109](images/preview/NiloPT_UserCreation109.avif)](images/full/NiloPT_UserCreation109.png?raw=true)
[![UserCreation110](images/preview/NiloPT_UserCreation110.avif)](images/full/NiloPT_UserCreation110.png?raw=true)
[![UserCreation111](images/preview/NiloPT_UserCreation111.avif)](images/full/NiloPT_UserCreation111.png?raw=true)
[![UserCreation112](images/preview/NiloPT_UserCreation112.avif)](images/full/NiloPT_UserCreation112.png?raw=true)

## 作品來源

- Watercolor 由 Angelo Ferretti 創作（[pbrt-v4 場景](https://github.com/mmp/pbrt-v4-scenes#watercolor)）。
- Zero Day 由 Mike「Beeple」Winkelmann 創作。改編自 [pbrt-v4](https://github.com/mmp/pbrt-v4-scenes#zero-day) 和 [NVIDIA ORCA](https://developer.nvidia.com/orca/beeple-zero-day)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）。

*NiloPathTracing 為獨立產品，與 Unity Technologies 或 NVIDIA 無關聯，亦未獲其背書。Unity、URP、RTX、DLSS 與 DirectX 為其各自所有者的商標。*
