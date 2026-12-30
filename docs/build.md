# バイナリのビルド

スタンドアロン実行ファイルは [PyInstaller](https://pyinstaller.org/) で生成します。
設定は repo 直下の [`enquete.spec`](../enquete.spec) に集約しています。

## 自動ビルド（推奨）

GitHub Actions（[`.github/workflows/build.yml`](../.github/workflows/build.yml)）で
**macOS と Windows のバイナリを自動生成**します。

- **手動実行**: GitHub の *Actions* → *Build binaries* → *Run workflow*
  → 完了後、各ジョブの *Artifacts* から `enquete-macos.zip` / `enquete-windows.exe` を取得。
- **リリース**: `v*` タグを push すると **本体**(`enquete-*`)と **年齢・性別パッチ**(`enquete-patch-*`・ドラッグ&ドロップGUI/`enquete_patch.spec`)が **GitHub Release に添付**されます。

```bash
git tag v0.1.27
git push origin v0.1.27   # → Actions が走り、Release に成果物が付く
# あるいは: gh release create v0.1.27 --title "enquete v0.1.27" --notes "..."
```

## ローカルビルド

CI と同じ Python 3.12 を推奨します（[uv](https://docs.astral.sh/uv/) 利用例）。

```bash
uv sync                               # .python-version の 3.12 と dev グループ(PyInstaller)を導入
                                      # Windows で標準OCRも含めるなら uv sync --extra winocr
# screen-ai を同梱する場合は locro も導入(AGPL の PyMuPDF を引かないよう --no-deps)
uv pip install --no-deps "git+https://github.com/sergiocorreia/clv-locro"
uv run --no-sync pyinstaller enquete.spec --noconfirm   # --no-sync: 上で足した locro を消さない
```

生成物（`enquete.spec` はプラットフォームで形態を切り替えます）:

- **macOS**: `dist/enquete.app`（onedir + .app バンドル）
- **Windows**: `dist/enquete.exe`（onefile・単一実行ファイル）

## 同梱方針

- 実行時に読む `src/enquete/ui/main_window.ui`・アプリアイコン、pypdfium2 の
  ネイティブライブラリ（libpdfium）、結果を PDF へ埋め込む `pikepdf`（QPDF/MPL-2.0・
  ネイティブ libqpdf を含む。`lxml` ともども `collect_all` で収集）、Pillow を同梱します。
- **macOS**: Apple Vision OCR（`ocrmac` + pyobjc）を同梱 → 追加導入なしで OCR 可能。
- **Windows**: Windows 標準 OCR（`winsdk`）を `winocr` extra として同梱。
- **screen-ai（`locro`・MIT ラッパ）は同梱**します（外部依存は Pillow のみ）。
  ただし **screen-ai のライブラリ本体・モデルは非再配布のため同梱しません** —
  アプリ内の「screen-ai OCR を有効化」から実行時に取得します
  （[`ocr_windows.md`](ocr_windows.md) 参照）。
- **同梱しない**: PyMuPDF（AGPL）・`typer`・`locro.cli` は除外します。

## 配布時の注意（署名なし）

CI 生成物は**コード署名・公証なし**です。

- **macOS**: 初回起動は Gatekeeper に阻まれます。一度開こうとして止められた後、
  「システム設定」→「プライバシーとセキュリティ」→「このまま開く」を押すか、
  隔離属性を外してください（macOS 15 以降は、右クリック →「開く」では開けません）：
  ```bash
  xattr -dr com.apple.quarantine /Applications/enquete.app
  ```
- **Windows**: SmartScreen の警告が出る場合があります。「詳細情報」→「実行」で起動できます。
