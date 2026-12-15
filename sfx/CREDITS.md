# 効果音の出典

ゲーム用は Ogg Opus 64 kbps。元音源は content/audio-src/sfx/ の同名 WAV。変換は ffmpeg -i 元.wav -c:a libopus -b:a 64k 名前.ogg 。

## 2026-12-16 改訂

- tame（調伏の合唱）、tame-bell（本に光が着く鐘）、objective（目的変更の弦・ホルン・ティンパニ）は下記と同じ GeneralUser GS と TinySoundFont を使い制作。鐘には合成した倍音を重ねた。

- hit（味方の命中）は風切りと刃の響き、hurt（敵の命中）は低い衝撃を合成。旧 hurt.mp3 は使用していない。
- summon（召喚）は合唱と共鳴、turn（ターン開始）は太鼓と金管、victory（勝利）は金管と弦、defeat（敗北）は低弦と鐘。オリジナル曲の演奏に S. Christian Collins 氏の [GeneralUser GS](https://github.com/mrbumpy409/GeneralUser-GS) と TinySoundFont を使用。
- confirm（決定）は木質の二打と短い余韻を合成。

## 2026-11-29 制作分

click、select、cancel、buzzer、talk、miss、shoot、down、unsummon は tools/sfx-gen/generate_mix.py による合成音。再生成時には上記の改訂分を上書きしないこと。

橋の爆発は src/app/sfx.ts で再生時に合成する。
