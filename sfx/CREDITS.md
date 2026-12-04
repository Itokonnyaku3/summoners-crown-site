# 効果音の出典

**ファイルの置き場（2026-12-02 Dai「WAVは64kで」）**：ゲームが読むのはこのフォルダの *.ogg（Opus 64kbps）。元の WAV と hurt.mp3 は content/audio-src/sfx/ に置いてある（ルサルカの歌の元の MP3 は content/audio-src/bgm/）。音を作り直したら、元のファイルから `ffmpeg -i 元.wav -c:a libopus -b:a 64k public/sfx/名前.ogg` で変換して置き換える。下の表のファイル名は元の WAV の名前。

2026-11-29 の改訂で、以下の効果音を外部素材なしで合成した。
WAV は 32 kHz・16-bit・モノラル。生成はリポジトリ直下で **python tools/sfx-gen/generate_mix.py**。

| ファイル | 場面 | 音の設計 |
| --- | --- | --- |
| click.wav、select.wav、confirm.wav | 押す・選ぶ・決定 | 小さな木の打音。選択は軽い二打、決定は小さな余韻 |
| cancel.wav、buzzer.wav、talk.wav | 戻る・押せない・会話送り | 革が戻る音、低い二打、紙を送る音 |
| hit.wav、miss.wav、shoot.wav、down.wav | 命中・空振り・発射・倒れる | 金属と衝撃、風切り、弦のはじき、土への着地 |
| summon.wav、unsummon.wav | 召喚・本へ戻る | 同じ三音が昇る／降りる。本が閉じる小さな打音 |
| turn.wav、objective.wav | ターン開始・目標変更 | 太鼓と角笛、鐘の二音 |
| victory.wav、defeat.wav | 勝利・敗北 | 上がる角笛と和音、沈む角笛と低い鐘 |

被弾時の hurt.mp3 は Dai が 2026-11-23 に選んだ効果音ラボ「軽いパンチ1」（battle/mp3/punch-light1.mp3）。効果音ラボの利用規約により商用利用無料・クレジット不要。[効果音ラボ](https://soundeffect-lab.info/)

調伏・橋の爆発は src/app/sfx.ts で再生時に合成する。以前の素材の出典は Git 履歴と [旧発注・納品記録](../../docs/sound/order-20261122-sfx-gap/) に記録。
