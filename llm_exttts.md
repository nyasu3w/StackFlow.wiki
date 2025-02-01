# llm_extttsとは
melottsのソースからmelottsの実装を取っ払って、代わりにopen_jtalkの起動（shell経由）を詰めたもの。
日本語でしゃべることが出来る。

# 使い方
## インストール
### ビルドと導入
本家では無く、llm_extttsの入ったここのプロジェクトの[dev_nブランチ](https://github.com/nyasu3w/StackFlow/tree/dev_n)をビルドしてllm_extttsを作成する。これをModuleLLMの、/opt/m5stack/binに配置する。
ビルドは、Linux(WSLでOK) [ここ](https://github.com/m5stack/StackFlow/tree/main/projects/llm_framework#compile)に書いてあるとおり。
できあがりは、distディレクトリにある。つまり、dist/llm_extttsをModuleLLMの/opt/m5stack/binにコピーすることになる。

### open_jtalk 等の導入
open_jtalkを呼び出しているのでそれをインストールする必要がある。また、出力のフォーマット変更にsoxを使うのでそれもインストールする必要がある。
ModuleLLMがデバッグボードなど経由でネットワークに接続しているのなら、
```
apt install open-jtalk open-jtalk-mecab-naist-jdic hts-voice-nitech-jp-atr503-m001 sox
```
ネットワーク接続していない状態では、依存パッケージの多いsoxのインストールが面倒だと思われる。
soxの役割は、モノラルの音声をステレオに増倍しているだけなので、同じことがもっと楽に出来るならソースの [コマンドライン](https://github.com/nyasu3w/StackFlow/blob/d275241f7d68cd0ab43f558b2fbe3298bdbede66/projects/llm_framework/main_exttts/src/main.cpp#L25) 書き換えで何とかなるでしょう。

### ModuleLLMで自動起動
自動起動するためには、systemdのサービスを作成する。
- /lib/systemd/system などに、llm-exttts.service というファイルを作成し、中身を以下のようにする。
```
[Unit]
Description=llm-sys Service
After=llm-sys.service
Requires=llm-sys.service

[Service]
Environment = LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:/opt/lib:/opt/usr/lib:/soc/lib
ExecStart=/opt/m5stack/bin/llm_exttts
WorkingDirectory=/opt/m5stack
Restart=always
RestartSec=1
StartLimitInterval=0

[Install]
WantedBy=multi-user.target
```
- サービスの有効化
作成したサービスを有効化するため、
```
  systemctl enable llm_exttts
```
を実施する。これで、次回起動時からllm_extttsが自動起動する。
すぐ起動する場合は
```
  systemctl start llm_exttts
```


Arduino側のライブラリの対応は無い。M5Module-LLMライブラリを導入した状態で、以下のようにして