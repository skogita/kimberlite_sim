# Kimberlite ascent simulator (kimberlite_sim) and window app — companion source for the book

Design documents and code for the kimberlite ascent simulator built in ***Toward a Million Lines XXXII — Building a Simulator of the Rapid Ascent of Diamonds*** (Japanese title 『LLM で 100 万行のソフトウェア開発 XXXII — ダイヤモンドの急速な上昇のシミュレータをつくる』).

`kimberlite_sim` (Python) follows a kimberlite magma that rises through a crack (a dike) from the mantle toward the surface. The author's thesis is that the crust is broken not by buoyancy but by **the pressure of the magma in the crack**, which comes from the partial pressure of the volatiles that have come out (CO2, water) and from the squeeze from the root (the source). The simulator tests this thesis with a **0-D crack-head model** and a **2-D vertical-section model** (elasticity by the displacement discontinuity method, finite-volume melt, gas and dissolved CO2, an implicit coupled Newton solver, FFT/GMRES and GPU solvers), and it judges whether diamonds arrive with their form intact. The book's conclusion (Chapter 28) is conditional: with a root overpressure of roughly 30 MPa or more the crack reaches near the surface, and the diamonds arrive intact above about 40 MPa; whether a source at about 150 km can hold that overpressure has not been checked.

It is a model with assumed values, **not a reproduction or a forecast of any real kimberlite pipe**, and **not for judging the safety of any real mine or volcano**.

## Download

**The ready-to-run app and the source are not in this repository's files; they are on the [Releases](../../releases) page.** The release has four separate ZIPs:

| File | Contents |
|:---|:---|
| `kimberlite_sim_exe.zip` | The Windows window app, ready built (**Japanese screens**), with the simulator it runs (Japanese display) |
| `kimberlite_sim_exe_en.zip` | The same app with **English screens** and the **English-display simulator** (`src_en`) |
| `kimberlite_sim.zip` | Design documents (`docs/`, Japanese, L1-L4, the source; `docs_en/`, the complete set for English readers: L1-L3 translated into English, L4 the Japanese originals as is) in separate folders, the code (`src/`, Japanese display; `src_en/`, the same simulator with English display strings), the window-app source (`app/`) and empty databases |
| `kimberlite_sim_animations.zip` | The animations of the book's calculations (150 km start, X = 5, 10, 20 wt% and the typical case of the thesis), MP4 only, with Japanese and English labels |

The app needs Python 3.11 or later and numpy, numba, matplotlib and pillow on your PC; the GPU solver needs cupy and an NVIDIA driver; animations in MP4 need ffmpeg. Extract to a short path. There is **no APK** (the app is a Windows desktop app). The builds are not code-signed, so warnings are expected.

You are free to change the design documents and the code and compare the results.

---

## License

- **The author holds the copyright.**
- **The code is under the GNU General Public License v3.0 or later (GPL-3.0-or-later).** The full text is [`LICENSE`](LICENSE). **If you modify it and distribute it, you must publish the source under the same GPL-3.0-or-later terms.**
- **The design documents and the text are under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).** This covers `docs/`, `docs_en/`, the READMEs and the other written text of this repository, and the text of the matching book. See [`LICENSE-DOCS.md`](LICENSE-DOCS.md).
- **If you use them, say so.** State where it came from (the title of the book and the name of this repository) and keep the copyright notice. If you changed it, say that you changed it.
- **In this project the design documents are the source of the code.** When you publish something made from this code, **publish the design documents together with the code.**
- Third-party components (numpy, scipy, numba, matplotlib, pillow, numba-cuda; the Flutter engine inside the EXEs) remain under their own original licenses.
- Provided "as is", without warranty — as the GPL-3.0 text says.

## 著作権とライセンス

- **著作権は、著者にあります。**
- **コードは、GNU General Public License v3.0 以降（GPL-3.0-or-later）です。**全文は [`LICENSE`](LICENSE) です。**改変して配布するときは、同じ GPL-3.0 以降の条件で、ソースを公開する義務があります。**
- **設計書と文章は、Creative Commons 表示-継承 4.0 国際（CC BY-SA 4.0）です。**このリポジトリの `docs/`・`docs_en/`・README ほかの文章と、対応する本の文章が当たります。内容は [`LICENSE-DOCS.md`](LICENSE-DOCS.md) です。
- **使ったときは、使ったことを書いてください。**どこから使ったか（本の題名と、このリポジトリの名前）と、著作権の表示を、使った先に書いてください。直したときは、直したことも書いてください。
- **このプロジェクトでは、設計書がコードの源です。**コードを使って作ったものを公開するときは、**設計書も、コードと一緒に公開してください。**
- 第三者の部品（numpy・scipy・numba・matplotlib・pillow・numba-cuda、EXE の中の Flutter の engine）は、それぞれの元のライセンスのままです。
- 現状のまま（as is）提供します。保証はありません（GPL-3.0 の全文のとおりです）。
