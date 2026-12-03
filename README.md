# Koma RSS

**Made for [koma](https://github.com/nagata1634/koma)** — a grid desktop for KDE Plasma 6 — and also works on its own
as an ordinary Plasma widget.

Headlines from the feeds you add yourself (RSS / Atom). Click a headline to read it on the site.

![Koma RSS](store/gallery.png)

Every size (columns × rows on the koma grid):

![Every size](store/sizes/sizes.png)

Sizes on the koma grid: 2×2, 4×2, 4×4, 6×2, 2×4, 6×4 (columns × rows). On a normal desktop, resize it freely.

- Settings: up to 12 feeds (https only), in the order you like.
- Nothing is preset: the piece reads only what you add.
- Shows the last 24 hours (scroll for more); when that leaves room, older headlines fill it.

日本語は下にあります（[日本語](#日本語)）

## Install

KDE Store: right-click the desktop → Add or Manage Widgets… → Get New Widgets… → search “Koma RSS”.
Or download the `.plasmoid` from [Releases](../../releases): `kpackagetool6 -t Plasma/Applet -i koma-rss-1.1.plasmoid`.

## Develop

```sh
git clone https://github.com/nagata1634/koma ../koma   # once: koma's tools and grid math
./build.sh                      # refresh the copies (core.js)
../koma/koma try .              # try it in a window
../koma/koma check .            # lint
../koma/koma pack . dist        # make the .plasmoid
```
Tests: `python3 -B test_rss.py`. The rules every piece follows: [PIECES.md](https://github.com/nagata1634/koma/blob/main/PIECES.md).

License: MIT. A hobby project; replies may be slow.

---

## 日本語

# コマの見出し

**[koma](https://github.com/nagata1634/koma)（KDE Plasma 6 のマス目のデスクトップ）のための駒**です。koma が無くても、普通の Plasma のウィジェットとして動きます。

自分で入れた配信（RSS・Atom）の見出し。押すと元の記事を開きます。

koma のマス目での大きさ: 2×2, 4×2, 4×4, 6×2, 2×4, 6×4（列×行）。普通のデスクトップでは自由な大きさで使えます。

![大きさごとの見え方](store/sizes/sizes.png)

- 設定: 配信は 12 個まで（https のみ）、好きな順に
- はじめから入っている配信はありません。入れたものだけを読みます
- この 24 時間の見出しを出し（多ければスクロール）、場所が余るときは古い見出しも入るだけ出します

入れ方: デスクトップを右クリック →「ウィジェットを追加・管理」→「新しいウィジェットを入手」で「Koma RSS」を探す。
[リリース](../../releases)の `.plasmoid` を `kpackagetool6 -t Plasma/Applet -i` で入れても同じです。

作る・試す: 隣に koma を置き（`git clone https://github.com/nagata1634/koma ../koma`）、`./build.sh` → `../koma/koma try .`。試験は `python3 -B test_rss.py`。

許諾: MIT。個人の趣味なので、返事は遅いことがあります。
