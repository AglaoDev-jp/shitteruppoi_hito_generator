# 知ってるっぽい人ジェネレーター 1.0.0


「知ってるっぽい人ジェネレーター」は、画像入力に対応した大規模言語モデル（Vision モデル）を利用し、参照画像の視覚的な特徴を画像生成AI向けのプロンプトに変換するアプリです。

人物の顔立ち、髪型、服装、表情、姿勢だけでなく、背景や構図、照明なども解析し、英語・日本語のプロンプトと解析結果を JSON 形式で出力します。人物の特定ではなく、元画像に近い視覚的な印象を言葉で表現することを目的としています。

## Windows版の起動

1. ダウンロード・使用前に、[Windows版のMicrosoftランタイム利用条件](./WINDOWS-RUNTIME-TERMS.txt)および [Microsoft Visual C++ V14 ランタイムのライセンス条項（日本語）](./licenses/Visual-C-V14-License-Redistributable_and_Runtime_JPN.pdf)（EULA ID: Cpp_v14_JPN.1041）を読み、適用される条件に同意してください。同意しない場合は、このWindows版をダウンロード・使用しないでください。最新版は [Microsoft公式ライセンス一覧](https://aka.ms/VisualStudioLicenses) で確認できます。
2. ZIPを「すべて展開」します。
3. Ollamaと画像入力対応モデルを用意し、Ollamaを起動します。
4. 展開したフォルダーにある `shitteruppoi_hito_generator.exe` を起動します。

収録の実行ファイルは Windows 10 / 11（64bit、x64）を対象としています。Universal CRT（UCRT）は Windows 標準のものを利用し、`ucrtbase.dll` は同梱していません。

Microsoftランタイムの使用許諾と再配布許諾は別のものです。Windows版を再配布する場合は、[Visual Studio Community 2026 のライセンス条項](https://aka.ms/VisualStudioLicenses) 第8条、[頒布可能コード一覧](https://aka.ms/vs/18/redistribution) および上記の利用条件文書を確認し、適用される再配布許諾と条件に従ってください。

## 動作環境と起動方法

本アプリを利用するには、Ollama が動作する環境と、画像入力に対応したモデルが必要です。実行ファイル版でも Ollama とモデルは別途用意してください。

ソース版には Python 3.10 以降と Tkinter、外部ライブラリが必要です。新規にインストールする場合は、[サポート期間内の Python](https://devguide.python.org/versions/) をお使いください。

Windows を主な利用環境としています。macOS・Linux での動作は保証していません。必要なメモリや VRAM、解析時間は使用するモデルや実行環境によって異なります。

### Ollama の準備

1. [Ollama 公式サイト](https://ollama.com/) から Ollama をインストールします。
2. PowerShell またはターミナルで、画像入力対応モデルを取得します。以下は Gemma 3 4B を利用する場合の例です。

```bash
ollama pull gemma3:4b
```

3. Ollama を起動します。標準の接続先は `http://localhost:11434` です。サーバーが起動していない場合は `ollama serve` で起動できます。

モデルの一覧や詳細は [Ollama Models](https://ollama.com/search) をご確認ください。モデルによって画像入力や JSON 出力への対応状況が異なります。

### ソース版の起動

Windows では、`shitteruppoi_hito_generator.py` を置いたフォルダーを PowerShell で開き、以下を実行します。

```powershell
py -m pip install Pillow ollama tkinterdnd2
py shitteruppoi_hito_generator.py
```

macOS・Linux でソース版を試す場合は、ターミナルで以下を実行します。必要に応じて仮想環境を利用してください。

```bash
python3 -m pip install Pillow ollama tkinterdnd2
python3 shitteruppoi_hito_generator.py
```

Tkinter の有無は `py -m tkinter`（Windows）または `python3 -m tkinter`（macOS・Linux）で確認できます。Linux では、環境によっては OS のパッケージ管理から Tkinter を追加してください。

Ollama とモデルの準備が済み、ローカルのモデルを使用する場合は、インターネットに接続せずに解析できます。

## 使用ライブラリ

### 標準ライブラリ

Python に標準で含まれるライブラリです。通常、pip による追加インストールは不要です。

| ライブラリ | 用途 |
| --- | --- |
| `json` | 解析結果の JSON の読み込み、検証、整形 |
| `queue` | スレッド間での解析結果や通知の受け渡し |
| `threading` | Ollama との通信を別スレッドで行い、画面の応答性を維持 |
| `pathlib` | 画像や保存先のファイルパスの操作 |
| `tkinter` | GUI の作成、ファイル選択、メッセージ表示（`ttk`、`filedialog`、`messagebox` を含む） |

### 外部ライブラリ

ソース版では、以下の Python パッケージを追加でインストールする必要があります。

| ライブラリ | 用途 |
| --- | --- |
| [Pillow](https://github.com/python-pillow/Pillow) | 画像の読み込み、縮小、GUI へのプレビュー表示（`PIL` としてインポート） |
| [Ollama Python SDK](https://github.com/ollama/ollama-python) | Ollama API への接続、モデル一覧の取得、画像解析の依頼 |
| [tkinterdnd2](https://github.com/Eliav2/tkinterdnd2) | Tkinter に画像ファイルのドラッグ＆ドロップ機能を追加 |

Ollama 本体と Vision モデルは Python ライブラリとは別のソフトウェア・モデルです。

## 使い方

1. Ollama を起動した状態で本アプリを起動します。
2. 「Ollama 設定」の Host を確認し、「Vision モデル」から画像入力対応モデルを選びます。モデルを追加した場合などは「モデル一覧を更新」を押してください。一覧には画像入力非対応モデルも含まれる場合があります。
3. 左側の入力欄へ画像をドラッグ＆ドロップするか、「画像を選択」を押して画像を選びます。対応形式は PNG / JPG / JPEG / WEBP / BMP です。
4. 「画像を解析してプロンプト生成」を押します。解析時間はモデルや画像、実行環境によって異なります。
5. 画面右側に JSON 形式の解析結果が表示されます。内容を確認し、必要に応じて直接編集してください。編集時は JSON の構造と項目名を維持してください。
6. 「結果JSONをコピー」で結果全体を、「Positive Promptだけコピー」で英語のポジティブプロンプトをコピーできます。
7. 「JSONとして保存」を押すと、結果を UTF-8 の JSON ファイルとして保存できます。コピー・保存時には編集後の内容が検証されます。

## 出力内容

| 項目 | 内容 |
| --- | --- |
| `summary_ja` | 画像の概要（日本語） |
| `positive_prompt_en` | 生成したい画像の特徴（英語） |
| `positive_prompt_ja` | 生成したい画像の特徴（日本語） |
| `negative_prompt_en` | 生成時に避けたい視覚的要素（英語） |
| `negative_prompt_ja` | 生成時に避けたい視覚的要素（日本語） |
| `analysis` | 被写体、構図、照明、色彩、カメラ、画風、詳細の解析情報 |

英語のポジティブプロンプトは、Z-Image-Turbo などの画像生成AIに貼り付けて利用できます。ネガティブプロンプトは対応する画像生成モデルで必要に応じて使用してください。

## 利用上の注意

- 本アプリは画像生成用プロンプトを作成するツールであり、画像を直接生成する機能はありません。元画像と同じ画像や人物を再現できることを保証するものではありません。
- モデルには、実在人物名、既存作品のキャラクター名や作品名などを出力せず、観察可能な視覚的特徴を記述するよう指示しています。ただし、AI の出力を完全に制御することはできません。**出力されたプロンプトは利用前に必ず確認してください。**
- JSON の構造が正しくても、解析内容が正確であるとは限りません。モデルが誤った特徴や元画像にない情報を出力することがあります。
- 参照画像には、自作画像や利用許諾を得た画像など、適切な権利を有するものを使用してください。第三者の著作権、肖像、プライバシーなどに配慮し、誤認やなりすましにつながる利用は避けてください。
- 画像は設定した Ollama Host へ送信されます。ローカル以外の接続先を利用する場合は、画像の送信先やデータの取り扱いに注意してください。
- Ollama や使用する Vision モデル、画像生成モデルには、それぞれの利用条件やライセンスが適用されます。

## コントリビューションについて

本リポジトリは、個人の学習および制作活動を目的として公開しています。そのため、Pull Request（PR）は受け付けておりません。あらかじめご了承ください。

---

## 開発について

本プロジェクトでは、OpenAI の対話型 AI「ChatGPT」を活用し、アイデアの検討、コードの設計・実装、検証、ドキュメントの作成・改善などを行いました。

AI の支援を受けながら開発を進め、最終的な仕様の決定、成果物の確認、動作確認および公開の判断は、開発者本人が行っています。

開発に携わったすべての研究者、開発者、関係者の皆様に、心より感謝申し上げます。

## このプロジェクトのライセンス

本プロジェクトのアプリケーションコードには、MIT License を適用します。

### アプリケーションコード

* **ライセンス：MIT License**
* 商用利用：可能
* 改変：可能
* 再配布：可能

利用・再配布にあたっては、MIT License の条件に従い、著作権表示およびライセンス文を保持してください。詳細は、[LICENSE-CODE](./LICENSE-CODE.txt) をご確認ください。

```text
Code by AglaoDev-jp © 2026, licensed under the MIT License.
```

---

## 第三者ソフトウェアの著作権・ライセンス

アプリケーションコードの MIT License は、同梱される第三者ソフトウェアには適用されません。それぞれの著作権表示およびライセンス条件に従ってください。

- [第三者ソフトウェアの著作権・ライセンス一覧](./THIRD-PARTY-NOTICES.txt)
- [第三者ライセンス原文](./licenses/)

Windows 実行ファイルの主な構成要素は以下のとおりです。

| 構成要素 | バージョン | ライセンス原文 |
| --- | --- | --- |
| Python | 3.12.5 | [Python License](./licenses/LICENSE-Python.txt) |
| Tcl / Tk | 8.6.13 | [Tcl](./licenses/LICENSE-Tcl.txt) / [Tk](./licenses/LICENSE-Tk.txt) |
| Pillow | 12.2.0 | [Pillow License（同梱ライブラリの通知を含む）](./licenses/LICENSE-Pillow-12.2.0.txt) |
| Ollama Python SDK | 0.6.2 | [MIT License](./licenses/LICENSE-ollama-0.6.2.txt) |
| tkinterdnd2 | 0.5.0 | [MIT License](./licenses/LICENSE-tkinterdnd2-0.5.0.txt) |
| certifi | 2026.11.20 | [著作権表示](./licenses/LICENSE-certifi-2026.11.20.txt) / [MPL 2.0](./licenses/LICENSE-MPL-2.0.txt) |
| PyInstaller | 6.22.3 | [ライセンス（ブートローダー例外を含む）](./licenses/LICENSE-PyInstaller.txt) |
| Microsoft Visual C++ V14 Runtime（vcruntime140.dll / vcruntime140_1.dll） | 14.52.37029.0 | [Microsoftランタイム利用条件](./WINDOWS-RUNTIME-TERMS.txt) / [ライセンス条項（日本語）](./licenses/Visual-C-V14-License-Redistributable_and_Runtime_JPN.pdf) |

その他の依存ライブラリ、TkDNDの収録版と配布元、certifiの対応ソースは、上記の第三者ソフトウェア一覧を参照してください。Microsoft Visual C++ ランタイムには [Windows版のMicrosoftランタイム利用条件](./WINDOWS-RUNTIME-TERMS.txt) が適用されます。

Ollama 本体、Vision モデルおよび画像生成モデルは別途用意するものであり、それぞれの利用条件・ライセンスが適用されます。

これらのプロジェクトの開発者、貢献者、関係者の皆様に、心より感謝申し上げます。

---

© 2026 AglaoDev-jp
