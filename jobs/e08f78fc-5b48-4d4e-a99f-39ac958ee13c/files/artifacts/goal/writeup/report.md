# Devir Teslim: çevrimdışı, yapay zekâ destekli Türkçe 3B stüdyo — mühendislik raporu

Hedef: paylaşımlı Ubuntu 24.04 x86_64 VPS, 4 AMD EPYC vCPU, 15 GiB RAM, 116 GiB boş disk, GPU yok, Docker ve FFmpeg var. Tek ağır iş, 3 iş parçacığı, 8 GiB. Yalnız araştırma: hedefe erişilmedi; kurulum, satın alma, yayın yok.

## 0. Karar

**VPS'te 720p24 kıyasa (F1) koşullu GO. 20 sn pilot (F2) yalnız aşağıdaki giriş ölçütleriyle. Seri üretim, 1080p ve gelirli yayın şimdilik NO-GO.** Ana yol: insan yazar + yerel kanon erişimi ve Qwen önerileri → izinli iki ses → elle düzeltilmiş Türkçe hizalama → Blender 4.5.18 Python + Cycles CPU → FFmpeg. Yedek: elle yazılmış shot JSON, iki sözleşmeli oyuncu, elle ağız anahtarları, sade pişmiş set, OIDN'siz `p720nd` profili.

**F2'ye giriş ölçütleri** (F1 sonunda, yalnız 24 kıyas karesi ve onaylarla sağlanır):

- G1 aday sürümde `smoke.sh` geçti (§12.6).
- G2 `queue.py bench p720` 24/24 DONE; t ≤ 114,4 sn/kare (§10); kayıtlı cgroup tepesi < 7 GiB; `oom` 0.
- G3 sahne, temas ve yüz bake'i insan onaylı; `bake.json` güncel (§12.5).
- G4 yedi replik onaylı ve `inputs/audio/vo` altında; `rights/` defteri tam (§7).
- G5 `mix.py` + `asm.sh` hedef imajda sentetik karelerle geçti (§6).

480 PNG, master ve MP4 giriş koşulu değildir; F2'nin **teslim denetimidir** (§12.7).

## 1. Kanıt düzeni

Dayanak, orkestrasyonun kabul edilen sonuçlarıdır; anahtarlarıyla anılır (`b02`–`b27` araştırma ve tasarım; `b28`–`b32` vekil ölçüm). Kod deposu (trunk) üretilmedi; betikler bu belgededir.

- **[V] vekil ölçüm**: işçi makinelerinde, hedef VPS'te değil; hız aktarılamaz.
- **[Y] yazım kontrolü**: bu belge yazılırken yerelde koşuldu (FFmpeg 6.1.1-3ubuntu5, Python 3.12.3, Blender 4.0.2; Docker, MFA, Rhubarb, Seslen, llama yok). Sentetik girdi.
- **[T] tahmin/tasarım**, **[B] yayıncı beyanı**. Etiketsiz komutlar hedefte koşulmamıştır.

## 2. Görüntü: Cycles CPU ve yerel video üretimi

**Sıra.** 1) Blender headless Cycles CPU + Python: aynı iskelet, yüz, kamera ve temas her karede düzenlenebilir. 2) Wan2.2 TI2V-5B: yalnız uygun ev GPU'sunda, sürekliliksiz kısa ek görüntü. 3) CogVideoX1.5-5B: lisansı netleşmeden hiç.

**GPU'ya bağlı araçlar [b21-video].** [Wan2.2 kodu](https://raw.githubusercontent.com/Wan-Video/Wan2.2/1ea34ff48f87168174e12956e200b1d908b1c5ff/wan/textimage2video.py) aygıtı doğrudan CUDA seçer, kartı ≥24 GB VRAM ister [B]; Apache-2.0; 34,2 GB. [CogVideoX1.5-5B](https://huggingface.co/zai-org/CogVideoX1.5-5B/raw/fdc5267c90b5c06492985b966e43aae984e189e0/README.md) Diffusers offload ile salt CPU'da hata verir; 31,1 GB; ağırlık lisansı ticari kayıt ister. 5 milyar parametre 2 baytta bile 9,31 GiB; 8 GiB'a sığmaz [T]. İkisi de rig, kareye bağlı temas, çok planlı kimlik, Türkçe ağız eğrisi vermez; ön eğitim verisi doğrulanamadı. GPU'suz EEVEE doğrulanmadı.

**Cycles kalite sınırı [b21-cycles].** Elle modellenmiş hacimli stil, <500 bin üçgen, 1K–2K doku; DOF, hareket bulanıklığı, saç/kumaş simülasyonu yok. Uzak duvar ve tavan pişirilip Emission olur; karakter, prop, zemin canlı ışıkta kalır. OIDN zamansal kararlılık vermez; yakın plan ardışık karelerde izlenir. Yeniden kullanım: Rigify tabanlı iki rig, NLA aksiyonları, IK, tek oda seti.

**[V] b28** (4.5.18, önceki sürücü, 3 iş parçacığı, 720p, 64 örnek + OIDN; basit vekil sahne, saç/kavrama/yüz oyunu yok): altı çağrıda 24 kare 2972,90 sn, ağırlıklı **123,79 sn/kare** (açılış hariç), tepe RSS 1,04 GiB. 1→3 iş parçacığı 2,65×; 1080p/720p süre 2,08×, RSS 1,88×; OIDN payı %9 (iki kare). Vekil bile pilot eşiğinin (114,4) üstünde.

## 3. Türkçe TTS

**Sıra (hak + iki ayrı ses).** 1) Seslen `ayse` (Feride) + `ege` (Haluk): kapalı denemeye uygun, yayın koşullu. 2) Wite Pocket TTS Turkish `female_1` + `male_1`: hak zinciri kapanana dek yalnız özel deney. 3) Piper: iki karakter için NO-GO. Yedek: iki oyuncu.

|Ölçüt|Seslen 0.3.16|Pocket TTS Turkish 0.1.0|Piper 1.9.2|
|---|---|---|---|
|Duygu|9 ton + yoğunluk, hız, perde|5 etiket|yok|
|Kararlılık [V]|tohum yok; 144 çağrı 144 ayrı dalga, süre sabit|seed=42: 32/32 ayrı dalga|ölçülmedi|
|Gecikme [V]|ilk cümle 0,88–3,44 sn; sıcak RTF 0,726|ilk parça 0,30–1,35 sn; sıcak RTF 1,920|ölçülmedi|
|Telaffuz [V]|T2 ünlemi virgüle birleşti|`08.30` → “sıfır sekiz.otuz”|espeak-ng|
|RAM / disk|0,57 GiB [V] / 326 MB|1,17 GiB [V] / 439 MB|? / 121 MB|

Kaynaklar: Seslen [kart](https://huggingface.co/seslen-tr/seslen-tts/raw/7183bf5a6c5de7ba655d750a8b39e70fcf147334/README.md); Pocket [kart](https://huggingface.co/wite-tech/pocket-tts-turkish/raw/fcbd37c74dc127be846face0ff36062e9a939f7b/README.md); Piper [DFKI](https://huggingface.co/rhasspy/piper-voices/raw/496a42ec36e99a5b544de784a102fbbb35b9967d/tr/tr_TR/dfki/medium/MODEL_CARD), [Antalia](https://huggingface.co/ozgurguler/piper-tr-antalia-medium/raw/22b2a016887632416c2a5fb2de515c3957077e47/README.md). “Pocket TTS Turkish” tek resmî model değildir: Kyutai dil listesinde Türkçe yok; Wite ve alperiox ayrı topluluk modelleridir.

**Ölçüm tanımları [V, b29].** Aynı dört satır (T1–T4, §9.3), CPU, 3 iş parçacığı. `first_s`: çağrıdan ilk dolu parçaya (Seslen'de ilk cümle, Pocket'ta ilk akış tamponu; aynı şey değil). `synth_s`: son parçanın birleştirilmesine dek, disk hariç. `rtf = synth_s / wav_s`.

- Seslen: iki sıra (ayse-ege, ege-ayse); sıra başına 32 süreç = satır×ses başına 3 soğuk süreç + 1 süreçte ısınma ve 5 sıcak çağrı. 144 çağrı hatasız. Soğuk ortanca RTF 1,002/1,120; sıcak 0,718/0,741.
- Pocket: 8 süreç (4 satır × 2 ses), her birinde 1 soğuk + 3 sıcak çağrı, `seed=42`, `sentence_gap_ms=150`. Sıcak n=24 ortanca RTF 1,920; soğuk import 7,6–9,3 sn.

Aynı satırlarda WAV sn (ayse/ege · F/M): T1 2,35/2,03 · 2,32/2,16; T4 7,05/5,68 · 6,87/6,47. Isınma, tohum ve ölçüm pencereleri eşit değil; kesin hız sırası kurulmaz. Piper sentezlenmedi. **Dinleme puanı yok.** Kapı [T]: ≥5 Türkçe dinleyici, −23 LUFS kopyalar, kör sıra; ses ayrımı ≥%80, her boyutta ortanca ≥4/5, sıfır sözcük kaybı ve yanlış sayı.

## 4. Dudak eşleme: Rhubarb phonetic ve Türkçe zorunlu hizalama

[Rhubarb 1.14.0](https://raw.githubusercontent.com/DanielSWolf/rhubarb-lip-sync/v1.14.0/README.adoc) `phonetic` İngilizce akustik modelle çalışır, metni yok sayar, yalnız A–H ve X ağız harfi verir; ü/ö/ı ayrımı yoktur. MFA 3.4.5 (conda-forge) + Türkçe v3.0.0 [akustik](https://github.com/MontrealCorpusTools/mfa-models/releases/tag/acoustic-turkish_mfa-v3.0.0), [sözlük](https://github.com/MontrealCorpusTools/mfa-models/releases/tag/dictionary-turkish_mfa-v3.0.0) ve G2P metne bağlı fonem aralığı verir. **Seçim:** MFA + editör birincil; Rhubarb taslak yedeği; ikisi de kaçırırsa elle. F1'de aynı onaylı seste yarışırlar.

**[V] b30** (Seslen T1–T4, iki ses, 29,9 sn; ağ açık): Rhubarb 20,74 sn, 61,6 MB; MFA 18,25 sn, 341 MB, 60 sözcük, 286 fonem. 14 p/b/m kapanışından ±1 karede Rhubarb A ile örtüşen 7. 286 aralığın 48'i 10 ms; 42'sine kare merkezi düşmüyor. Örtüşme doğruluk değildir; referans işaretleme, ağsız MFA ve Blender aktarımı denenmedi.

Adımlar (kapsayıcıda; kurulum §12.2):

```python
#!/usr/bin/python3.12
# align_prep.py → build/align/{corpus/<kar>/<k>.wav,.lab; known.dict; oov.txt}
import json,os,re,subprocess,unicodedata
from pathlib import Path
R=Path(os.environ.get("IMD_ROOT","/studio")); B=R/"build/align"
j=json.loads((R/"shots.json").read_text()); ap=json.loads((R/"audio/approvals.json").read_text())
words=set()
for s in j["shots"]:
 for d in s["dialogue"]:
  k=Path(d["audio"]).stem; c=B/"corpus"/d["char"]; c.mkdir(parents=True,exist_ok=True)
  subprocess.run(["/usr/bin/ffmpeg","-nostdin","-n","-v","error","-i",str(R/d["audio"]),"-af",
   "aresample=16000:first_pts=0","-ac","1","-c:a","pcm_s16le",str(c/(k+".wav"))],check=True)
  e=ap[d["audio"]]; t=unicodedata.normalize("NFC",e.get("heard",e["text"]))
  t=t.replace("I","ı").replace("İ","i").lower(); w=re.findall(r"[a-zçğıöşüâîû]+",t)
  assert w and not re.search(r"\d",t),k  # sayılar yazıyla, dinlenerek
  (c/(k+".lab")).write_text(" ".join(w)+"\n"); words|=set(w)
rows={(l.split("\t")[0],l.split("\t")[-1]) for l in (R/"models/tr/turkish_mfa.dict").read_text().splitlines()}
(B/"known.dict").write_text("".join(f"{w}\t{p}\n" for w,p in sorted(rows) if w in words))
(B/"oov.txt").write_text("".join(w+"\n" for w in sorted(words-{w for w,_ in rows})))
```

```bash
set -Eeuo pipefail
A=/studio/build/align; M=/studio/models/tr; mkdir -p $A/rh $A/home
python3.12 /tools/align_prep.py
mfa(){ env PATH=/opt/mfa/bin:$PATH HOME=$A/home MFA_ROOT_DIR=$A/mfa_root NUMBA_CACHE_DIR=$A/numba \
 LC_ALL=C.UTF-8 /opt/mfa/bin/mfa "$@"; }
: > $A/proposed.txt
if [ -s $A/oov.txt ]; then mfa g2p $A/oov.txt $M/g2p.zip $A/proposed.txt -j 1; fi
# İnsan: proposed.txt dinlenip düzeltilir, $A/approved.txt olarak kaydedilir (sözlük dışı yoksa boş dosya)
cat $A/known.dict $A/approved.txt > $A/tr.dict
mfa align $A/corpus $A/tr.dict $M/acoustic.zip $A/aligned --output_format json -j 1
for w in $A/corpus/*/*.wav; do /tools/rhubarb/rhubarb -r phonetic --extendedShapes GHX --threads 3 \
 -f json -o $A/rh/$(basename $w .wav).json $w; done
python3.12 /tools/cues.py
```

`heard`, dinlenmiş metindir (sayılar yazıyla; yoksa `text`). [Y] Pilotun yedi repliğinde `align_prep.py` yedi WAV+lab çifti, 21 satırlık `known.dict` ve 6 sözlük dışı sözcük üretti; MFA burada koşulmadı.

**Poz eşlemesi.** Sözlük 69 etiket listeler, 30'u uzunluk işaretlidir (`aː`, `iː`, `mː`…). Kural: `ː` yalnız taban pozu seçerken atılır; aralığın [baş, son) süresi korunur. `saat` → s̪ **aː** t̪ boyunca Wide; uzun `mː` boyunca LipSeal. [Y] 69 etiketin tümü eşlendi. Rhubarb: A LipSeal, B Narrow, C Mid, D Wide, E Round, F Pucker, G Bite, H TongueL, X Basis; ü, ö, ı, i, ş/ç/c/j editörle düzeltilir.

```python
#!/usr/bin/python3.12
# cues.py: MFA JSON → cues/<k>.json, kare başına poz
import json,os
from pathlib import Path
R=Path(os.environ.get("IMD_ROOT","/studio"))
V={"LipSeal":"p b m","Narrow":"c d̪ h j k n̪ s̪ t̪ z̪ ç ŋ ɟ ɡ ɲ ɾ","Mid":"e ɛ","Wide":"a","Round":"o",
 "Pucker":"u ʊ","Bite":"f v","TongueL":"ɫ ʎ","FrontPucker":"y ʏ","FrontRound":"ø œ","Back":"ɯ ɨ",
 "Spread":"i ɪ","Hush":"ʃ ʒ tʃ dʒ"}
JAW=dict(Basis=0,LipSeal=0,Narrow=.1,Mid=.42,Wide=.8,Round=.4,Pucker=.18,Bite=.12,TongueL=.34,
 FrontPucker=.2,FrontRound=.36,Back=.22,Spread=.19,Hush=.14)
KEY={p:k for k,ps in V.items() for p in ps.split()}
def pose(label): return KEY[label.removesuffix("ː")]  # ː yalnız tabanı seçer; [baş,son) süresi aynen kalır
def bake(ph,F,L):  # ph: (baş s, son s, etiket); F pencere ilk karesi; L kare sayısı
 c=[(i+.5)/24 for i in range(L)]; out=["Basis"]*L; flag=[]
 for b,e,l in ph:
  hit=[i for i in range(L) if b<=c[i]<e]
  for i in hit: out[i]=pose(l)
  if pose(l)=="LipSeal" and not hit:
   i=min(range(L),key=lambda i:(abs(c[i]-(b+e)/2),i))
   if e-b<.0105 or any(pose(x[2])=="LipSeal" and x[0]<=c[i]<x[1] for x in ph): flag.append([F+i,l,b,e])
   else: out[i]="LipSeal"
 return [[F+i,k,JAW[k]] for i,k in enumerate(out)],flag
if __name__=="__main__":
 j=json.loads((R/"shots.json").read_text()); (R/"cues").mkdir(exist_ok=True)
 for s in j["shots"]:
  for d in s["dialogue"]:
   k=Path(d["audio"]).stem; a,b=d["window"]
   t=json.loads((R/"build/align/aligned"/d["char"]/(k+".json")).read_text())["tiers"]["phones"]["entries"]
   fr,fl=bake([(x[0],x[1],x[2]) for x in t if x[2]],a,b-a+1)
   (R/"cues"/(k+".json")).write_text(json.dumps(dict(line=d["line"],window=d["window"],
    method="mfa-3.4.5/turkish_mfa-3.0.0",frames=fr,editor=fl),ensure_ascii=False))
```

Kare merkezi `(f−F+0,5)/24` sn'de örneklenir. Merkeze düşmeyen kapanış en yakın kareye taşınır; 10 ms'lik ya da çakışan aday `editor` listesine düşer. Blender'da göreli shape key, karakter başına tek Action, `JawOpen` ayrı kanal; kaş, göz, kırpma ayrı. Kabul [T]: iki kör işaretleyiciye göre kapanışların ≥%90'ı ±1 karede, ≤10 editör sn/ses sn.

**Köken.** Türkçe MFA modelleri CC BY 4.0. Akustik modelin eğitim verisi sürüm sayfasında adlıdır: [Common Voice Turkish 16.1](https://github.com/MontrealCorpusTools/mfa-models/blob/main/corpus/turkish/common_voice_turkish/16.1/README.md), 111,06 saat, CC0; [GlobalPhone Turkish 3.1](https://github.com/MontrealCorpusTools/mfa-models/blob/main/corpus/turkish/globalphone_turkish/3.1/README.md), 17,13 saat, ELRA lisansı. Açık: ELRA koşullarının türev modelin CC BY 4.0 yayımına izin verdiği doğrulanmadı. Hizalama çıktısı zaman damgasıdır; bu tek başına çıktıyı kısıtlamaz. Katı okumada yedek elle anahtarlamadır.

## 5. Yazı odası, kanon, bloklama

**Yerel model.** [llama.cpp `7b923e6`](https://raw.githubusercontent.com/ggml-org/llama.cpp/7b923e60af99239b876f33c192b736623ab573cf/LICENSE) (MIT) + [Qwen3-4B Q4_K_M](https://huggingface.co/Qwen/Qwen3-4B-GGUF/raw/bc640142c66e1fdd12af0bd68f40445458f3869b/LICENSE) (2,50 GB), yedek Qwen3-1.7B Q8_0 (1,83 GB); Apache-2.0. **[V] b32:** SIMD'siz derlemede 4B 600 sn'de bitmedi; 1.7B 191,93 sn, 2,24 GiB, şemayı geçti ama devir yönünü ters yazdı. AVX2/FMA'lı ikilide 4B 93,23 sn, 4,62 GiB. Üç yanıt da istenen bakış/jest önerisini vermedi. Model yalnız öneri üretir, `shots.json` yazamaz.

**Erişim mi, ince ayar mı.** Önce erişim: kimlik + sözcük eşleşmesiyle seçilen kartlar bağlama konur. İnce ayar bu VPS'te NO-GO; ileride yalnız sahipli/lisanslı üslup verisiyle, ev GPU'sunda. Kanon `bible/cards.jsonl` (`id, rev, approved, rights, text`) + eklemeli `history.jsonl`; onaysız öneri kanona girmez.

**Süreklilik [V, b19].** Statik doğrulayıcı 480 kareyi, kesmelerde durum eşitliğini, replik pencerelerini, çift tutuş 208–239, devir 240, küçülme 296–316 ve zemin teması 452–480'i sınadı; 12 kasıtlı bozmanın 12'si reddedildi. [Y] §8.3'te iki bakış sınırı bu yazımda değişti; b19 yeniden koşulmadı, yalnız bakış aralıklarının boşluksuzluğu sınandı.

**Bloklama [T, b18, b20-temas].** Python kamerayı, işaretleri ve prop anahtarlarını `shots.json`'dan kurar; jest ve yüz `cue` metni animatöre nottur. Tek sürücü: 239'a dek `c1.hand.R`, 240'ta `c2.hand.L`, 456'da dünya; takip eden el kare kare pişirilir. Kabul: 240/456'da önce-sonra ≤0,1 mm, tutuş ≤2 mm.

**Bakış kuralı.** `gaze.range` başı dönüşün **başladığı** karedir; hedefe 4 karede smoothstep ile varılır; plan ilk karesinde anlıktır. Konuşmacı replikten 5 kare önce döner: L4 254'te, Haluk 249'da döner, 253'te varır; L7 440'ta, Feride 435'te termosa döner, 439'da varır.

**İnsan işi.** Öykü, espri, kanon onayı; karakter, rig, yüz; animasyon ve temas; ışık; dinleme; hizalama düzeltmesi; haklar; son onay. Pilot için 108–310 kişi-saat [T].

## 6. Ses, miks, altyazı, kurgu

**Sıra.** 1) Kendi Foley kaydı ve insan bestesi. 2) FFmpeg ile prosedürel üretim. 3) Yedek efekt [Kenney Sci-fi Sounds](https://kenney.nl/assets/sci-fi-sounds), CC0. Yerel müzik üretimi dışarıda: [MusicGen Small kartı](https://huggingface.co/facebook/musicgen-small/raw/4c8334b02c6ec4e8664a91979669a501ec497792/README.md) kodu MIT, ağırlıkları CC BY-NC 4.0 sayar.

**Zaman tabanı.** 2000 örnek/kare; dahil uçlu `[a,b]` → örnek `[(a−1)×2000, b×2000)`; 960000 örnek/kanal. SRT `ms(k)=(k×1000+12)//24`; **baş için k=a−1, son için k=b**: L1 `[18,80]` → 34000. örnek, 708 … 3333 ms. Hedef −16 LUFS (editoryal), TP −2, AAC sonrası ≤−1,5 dBTP.

```python
#!/usr/bin/python3.12
# mix.py → build/premix.wav, build/master.wav, delivery/pilot.srt
import hashlib,json,os,subprocess,unicodedata,wave
from pathlib import Path
R=Path(os.environ.get("IMD_ROOT","/studio")); N=960000
j=json.loads((R/"shots.json").read_text()); ap=json.loads((R/"audio/approvals.json").read_text())
tr=[(j["ambience"],0)]; cues=[]
for s in j["shots"]:
 for d in s["dialogue"]:
  assert ap[d["audio"]]["text"]==d["text"],d["line"]
  tr.append((dict(file=d["audio"],range=d["window"],gain_db=0),1)); cues.append(d)
 tr+=[(a,0) for a in s["audio"]]
ins=[]; fl=[]; lab=["",""]
for n,(t,vo) in enumerate(tr):
 p=R/t["file"]; a,b=t["range"]; e=ap[t["file"]]
 with wave.open(str(p)) as w: got=(w.getnchannels(),w.getsampwidth(),w.getframerate()); fr=w.getnframes()
 assert got==(1,2,48000) and fr==e["samples"] and hashlib.sha256(p.read_bytes()).hexdigest()==e["sha256"],t["file"]
 assert 0<fr<=(b-a+1)*2000,f"{t['file']}: {fr} örnek, pencere {(b-a+1)*2000}; kırpma yok"
 assert t is not j["ambience"] or fr==N
 ins+=["-i",str(p)]; lab[vo]+=f"[t{n}]"
 fl.append(f"[{n}:a]pan=stereo|c0=c0|c1=c0,volume={t['gain_db']}dB,adelay={(a-1)*2000}S:all=1,apad=whole_len={N},atrim=end_sample={N}[t{n}]")
fl+=[f"{lab[1]}amix=inputs={len(cues)}:normalize=0,asplit[v1][v2]",
 f"{lab[0]}amix=inputs={len(tr)-len(cues)}:normalize=0[bg]",
 "[bg][v2]sidechaincompress=threshold=0.02:ratio=4:attack=15:release=250[dk]",
 f"[v1][dk]amix=inputs=2:normalize=0,atrim=end_sample={N}[o]"]
FF=["/usr/bin/ffmpeg","-nostdin","-hide_banner","-nostats","-y","-filter_threads","3"]
pre,mas=str(R/"build/premix.wav"),str(R/"build/master.wav")
def ln(args,extra=""):
 e=subprocess.run(FF+["-i",pre,"-af","loudnorm=I=-16:TP=-2:LRA=20:print_format=json"+extra]+args,
  capture_output=True,text=True,check=True).stderr
 return json.loads(e[e.rindex("{"):])
subprocess.run(FF+["-v","error"]+ins+["-filter_complex",";".join(fl),"-map","[o]","-c:a","pcm_f32le",pre],check=True)
m=ln(["-f","null","-"])
m2=ln(["-ar","48000","-c:a","pcm_s24le",mas],":linear=true:measured_I=%s:measured_TP=%s:measured_LRA=%s:measured_thresh=%s:offset=%s"%
 (m["input_i"],m["input_tp"],m["input_lra"],m["input_thresh"],m["target_offset"]))
assert m2["normalization_type"]=="linear","loudnorm dynamic'e düştü: miksi düzeltin"
with wave.open(mas) as w: assert (w.getnframes(),w.getnchannels(),w.getframerate())==(N,2,48000)
def ts(ms): return "%02d:%02d:%02d,%03d"%(ms//3600000,ms//60000%60,ms//1000%60,ms%1000)
def ms(k): return (k*1000+12)//24  # k kare sınırı: baş için a−1, son için b
(R/"delivery/pilot.srt").write_bytes("".join("%d\n%s --> %s\n%s\n\n"%(n,ts(ms(d["window"][0]-1)),ts(ms(d["window"][1])),
 unicodedata.normalize("NFC",d["text"])) for n,d in enumerate(cues,1)).encode())
print(json.dumps(dict(pass1=m,pass2=m2)))
```

```bash
#!/bin/bash
# asm.sh → delivery/pilot.mp4 + teslim denetimi
set -Eeuo pipefail
cd "${IMD_ROOT:-/studio}"; p=delivery/pilot.mp4; F=frames/p720
test "$(ls $F | grep -c '^frame_[0-9]\{6\}\.png$')" = 480
test "$(ls -A $F | wc -l)" = 480
ffmpeg -nostdin -hide_banner -n -filter_threads 3 -framerate 24 -start_number 1 -i $F/frame_%06d.png \
 -i build/master.wav -map 0:v:0 -map 1:a:0 -frames:v 480 \
 -vf scale=in_range=pc:out_range=tv:out_color_matrix=bt709,format=yuv420p \
 -c:v libx264 -threads 3 -preset slow -crf 16 -profile:v high -g 12 -bf 0 -r 24 -fps_mode cfr \
 -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv \
 -af 'atrim=start_sample=1024,asetpts=N/SR/TB,apad=whole_len=960000' \
 -c:a aac -b:a 256k -ar 48000 -ac 2 -map_metadata -1 \
 -avoid_negative_ts disabled -use_editlist 0 -video_track_timescale 24 -movflags +faststart "$p"
ffprobe -v error -count_frames -show_packets -show_streams -of json "$p" > build/probe.json
ffmpeg -nostdin -v error -y -i "$p" -vn -f f32le -ac 2 -ar 48000 build/dec.raw
ffmpeg -nostdin -v error -y -i build/master.wav -f f32le build/mas.raw
ffmpeg -nostdin -hide_banner -i "$p" -vn -af ebur128=peak=true -f null - 2>&1 | tail -12 > build/ebur.txt
python3.12 - <<'PY'
import array,json
D=json.load(open("build/probe.json")); v,a=D["streams"]
assert (v["codec_name"],v["width"],v["height"],v["pix_fmt"],v["r_frame_rate"],v["nb_read_frames"])==("h264",1280,720,"yuv420p","24/1","480")
assert sorted(int(x["pts"]) for x in D["packets"] if x["stream_index"]==0)==list(range(480))
b=open("delivery/pilot.mp4","rb").read(); assert b"elst" not in b and b.index(b"moov")<b.index(b"mdat")
def L(f):
 x=array.array("f"); x.frombytes(open(f,"rb").read()); return x[::2]
d,m=L("build/dec.raw"),L("build/mas.raw"); assert len(m)==960000<=len(d)<=962048,len(d)
for s in (34000,478000,902000):  # L1 başı, devir kliği, taban sesi
 e=sorted((sum((d[s+i+k]-m[s+i])**2 for i in range(0,4000,4)),k) for k in range(-1536,1537))
 assert e[0][1]==0,("ses kayması (örnek)",s,e[:2])
t=open("build/ebur.txt").read()
I=float(t.split("I:")[-1].split()[0]); P=float(t.split("Peak:")[-1].split()[0])
assert -17<=I<=-15 and P<=-1.5,(I,P)
print("TESLİM-OK",len(d),I,P)
PY
```

**AAC gecikmesi.** [V] b31 (FFmpeg 6.1.2): edit list kapalıyken çözülen ses 961536 örnek, başta 1024 örnek gecikme; klik 478000 yerine 479024'te. `asm.sh` kodlamadan önce master'ın ilk 1024 örneğini (yalnız oda sesi) atar, sonra çözülmüş sesi master ile ±1536 örnekte üç noktada (L1 başı, klik, taban) karşılaştırır; en küçük hata 0 kaymada değilse durur. **[Y]** Noble 6.1.1-3ubuntu5, sentetik 480 PNG ve sinüs/klik izleri: `mix.py` ikinci geçiş `linear`, master 960000 örnek, SRT ilk satır `00:00:00,708 --> 00:00:03,333`; `asm.sh` TESLİM-OK: kayma 0, −16,0 LUFS, tepe −13,9 dBFS, PTS 0…479, `elst` yok. Telafi satırı silinince denetim 1024 kaymayla reddetti. Açık: gerçek miks dinlenmedi; sRGB→BT.709 eğrisi yalnız etiket.

## 7. Haklar ve gelirli YouTube kullanımı

- **Kod.** [Blender](https://raw.githubusercontent.com/blender/blender/v4.5.18/release/license/license.md) GPL-3.0-or-later; lisans üretilen görüntüyü kapsamaz. Noble FFmpeg GPL derlemesi + x264; [patentler](https://ffmpeg.org/legal.html) ayrı. MFA, Rhubarb, llama.cpp, Seslen kodu MIT; Piper GPL-3.0.
- **Ağırlıklar.** OIDN Apache-2.0, eğitim verisi bilinmiyor (katı okumada `p720nd`). Seslen CC BY-SA 4.0; kart kendi metninizden üretilen kayda ticari izin verir, **yapay ses bildirimini şart koşar**, gerçek kişi taklidini yasaklar [B]. Qwen3 Apache-2.0; MFA modelleri CC BY 4.0.
- **Ses kimlikleri.** Seslen `ayse`/`ege`: kart sentetik tasarım, klonlama yok der; öğretmen model ve YODAS2 (CC BY 3.0) zinciri doğrulanmadı. Pocket: kart CC BY 4.0 ve sentetik ses der; referans WAV kökeni yanıtsız. Piper DFKI: veri CC BY-NC-SA 4.0, seçilmedi. Antalia (§3 kartı): ağırlık CC BY 4.0, atıf zorunlu; sanatçıyla ticari anlaşma ve yeniden dağıtım eki **beyandır**, belge görülmedi (açık); tek ses.
- **Varlık, efekt, müzik, icra.** Model, rig, doku, aksiyon, Foley, beste özgün ve sahipli; her biri ayrı belge. İsteğe bağlı Poly Haven ve Kenney CC0; [Content ID](https://support.google.com/youtube/answer/2605065)'ye kaydedilmez.
- **YouTube.** [Gelir politikaları](https://support.google.com/youtube/answer/1311392) tekrar ve yeniden kullanımı kanal genelinde değerlendirir. [Sentetik içerik bildirimi](https://support.google.com/youtube/answer/14328491): Seslen kullanılırsa ihtiyaten “evet” ve açıklamada “Feride ve Haluk yapay zekâ ile seslendirildi.” Gelir garantisi yok.

`rights/` defteri öğe başına sahip, özet, belge, tarih, ticari izin, atıf ve eğitim iznini tutar. Rick and Morty'den yalnız tempo, saçma bilim kuralı ve büyüyen sonuç fikri alınır.

## 8. Pilot: “Devir Teslim”, 20 sn, 720p24

### 8.1 Senaryo

Bodrum laboratuvarı. Evren sahipliği korur: her devirde devredenin boyundan vergi kesilir. Feride Sungur (c1, 1,70 m, memur ciddiyeti), Haluk Demirtaş (c2, 1,78 m), bakır termos p1 (28 cm).

- **sh01, 1–144, geniş ikili.** Feride termosu kaldırır. FERİDE (18–80): “Haluk, termosu tut. Devir vergisi var.” HALUK (108–132): “Ne vergisi?”
- **sh02, 145–336, orta.** FERİDE (152–212): “Boyundan yüzde doksan. Devreden öder.” 208–239 çift tutuş, **240 devir**. HALUK (254–292): “Devreden sen değil misin?” 296–316 Feride 17 cm'ye küçülür.
- **sh03, 337–480, yer hizası.** FERİDE (352–384): “Makbuzunu sakla.” Haluk diz çöker. HALUK (408–432): “Geri versem?” Feride bütün koluyla durdurur. FERİDE (440–466): “İade de devirdir!” 452 termos yerde, 456 el bırakır. **Görsel final 467–480:** termos Feride'den uzundur, iki nota.

### 8.2 Ses varlıkları

Yedi replik `audio/vo/L1_c1.wav … L7_c1.wav`, ortam (960000 örnek), beş efekt, iki notalık özgün müzik (yollar §8.3); mono PCM16 48 kHz. `audio/approvals.json` yol başına `sha256, samples, hz, approved_by, origin`, repliklerde `text` (+`heard`). Kayıtlar henüz yok.

### 8.3 Shot JSON (`imd.shot.v2`; kareler 1 tabanlı, uçlar dahil)

```json
{"schema":"imd.shot.v2","format":{"width":1280,"height":720,"fps":24,"frame_start":1,"frame_end":480,"inclusive":true,"blender":"4.5.18 LTS","file":"pilot.blend","scene":"pilot","up":"+Z","floor_z":0,"audio":{"rate":48000,"channels":2},"sensor_width_mm":36,"sensor_fit":"HORIZONTAL","pixel_aspect":[1,1]},"assets":{"set":{"id":"room1","collection":"room1","size_m":[5,4,2.6]},"characters":[{"id":"c1","name":"Feride Sungur","rig":"c1","face":"c1_face","height_m":1.7},{"id":"c2","name":"Haluk Demirtaş","rig":"c2","face":"c2_face","height_m":1.78}],"prop":{"id":"p1","height_m":0.28,"sockets":{"p1.grip_top":[0,0,0.06],"p1.grip_low":[0,0,-0.06],"p1.base":[0,0,-0.14]},"driver_timeline":[{"range":[1,239],"driver":"c1.hand.R"},{"range":[240,455],"driver":"c2.hand.L"},{"range":[456,480],"driver":"world"}],"story_owner_timeline":[{"range":[1,239],"owner":"c1"},{"range":[240,480],"owner":"c2"}]}},"benchmark_frames":[1,24,48,72,96,120,132,144,145,176,208,239,240,264,300,336,337,360,384,408,432,456,468,480],"ambience":{"file":"audio/amb/room_hum.wav","range":[1,480],"gain_db":-30,"type":"ambience"},"shots":[{"id":"sh01","range":[1,144],"camera":{"name":"cam_sh01","lens_mm":28,"position":[0,-1.7,1.45],"target_keys":[[1,[0,0.35,1.2]],[144,[0,0.35,1.2]]],"axis_side":"Y<0.35","lens_keys":[[1,28],[144,28]],"interpolation":"smoothstep"},"marks":{"c1":[-0.55,0.35],"c2":[0.55,0.35]},"actions":[{"range":[1,47],"cue":"c1 holds p1; c2 adjusts vest"},{"range":[48,80],"cue":"c1 lifts p1; indicator visible"},{"range":[81,144],"cue":"c2 shifts weight back, eyes on c1; settles by 144"}],"face":[{"char":"c1","range":[18,80],"cue":"measured confidence; brow rises on tax"},{"char":"c2","range":[81,144],"cue":"brows up, swallow"}],"gaze":[{"char":"c1","range":[1,80],"target":"c2.head"},{"char":"c1","range":[81,144],"target":"c2.head"},{"char":"c2","range":[1,80],"target":"p1"},{"char":"c2","range":[81,144],"target":"c1.head"}],"gestures":[{"char":"c1","range":[48,80],"cue":"present p1 with right hand"}],"prop":{"id":"p1","driver":[{"range":[1,144],"by":"c1.hand.R"}],"contacts":[{"range":[1,144],"who":"c1.hand.R","socket":"p1.grip_top"}],"story_owner":[{"range":[1,144],"who":"c1"}],"center_keys":[[1,[-0.22,0.35,1]],[47,[-0.22,0.35,1]],[80,[-0.18,0.35,1.16]],[144,[-0.18,0.35,1.16]]],"upright":true,"interpolation":"smoothstep"},"dialogue":[{"line":"L1","char":"c1","text":"Haluk, termosu tut. Devir vergisi var.","window":[18,80],"audio":"audio/vo/L1_c1.wav","measured":false},{"line":"L2","char":"c2","text":"Ne vergisi?","window":[108,132],"audio":"audio/vo/L2_c2.wav","measured":false}],"audio":[{"file":"audio/sfx/thermos_lift.wav","range":[48,54],"gain_db":-18,"type":"sfx"}],"state_in":{"c1_scale":1,"c2_pose":"standing","p1_driver":"c1.hand.R","p1_story_owner":"c1","p1_base_contact":false,"handoffs":0,"indicator":"off"},"state_out":{"c1_scale":1,"c2_pose":"standing","p1_driver":"c1.hand.R","p1_story_owner":"c1","p1_base_contact":false,"handoffs":0,"indicator":"off"}},{"id":"sh02","range":[145,336],"camera":{"name":"cam_sh02","lens_mm":32,"position":[0,-1.6,1.25],"target_keys":[[145,[0,0.35,1.25]],[296,[0,0.35,1.25]],[312,[0,0.35,0.95]],[336,[0,0.35,0.95]]],"axis_side":"Y<0.35","lens_keys":[[145,32],[296,32],[312,19],[336,19]],"interpolation":"smoothstep"},"marks":{"c1":[-0.55,0.35],"c2":[0.55,0.35]},"actions":[{"range":[145,207],"cue":"c1 offers p1; c2 reaches with left hand"},{"range":[208,239],"cue":"two hands touch separate grips; non-driver hand baked"},{"range":[240,240],"cue":"indicator flips red; driver and story owner become c2","event":"handoff","indicator":"red"},{"range":[241,253],"cue":"c1 releases; c2 keeps p1"},{"range":[254,295],"cue":"c2 questions c1; freeze 293-295"},{"range":[296,316],"cue":"c1 root scale linear 1 to 0.1, pivot at floor","event":"shrink","char":"c1","scale_start":1,"scale_end":0.1,"interpolation":"linear","pivot":"floor"},{"range":[317,336],"cue":"c2 keeps looking down; camera holds"}],"face":[{"char":"c1","range":[208,239],"cue":"blink then realization"},{"char":"c2","range":[254,336],"cue":"jaw opens; brows rise"}],"gaze":[{"char":"c1","range":[145,239],"target":"p1"},{"char":"c1","range":[240,336],"target":"c2.head"},{"char":"c2","range":[145,248],"target":"p1"},{"char":"c2","range":[249,295],"target":"c1.head"},{"char":"c2","range":[296,336],"target":"c1.root"}],"gestures":[{"char":"c1","range":[241,253],"cue":"open right fingers and withdraw"},{"char":"c2","range":[317,336],"cue":"free right hand points down"}],"prop":{"id":"p1","driver":[{"range":[145,239],"by":"c1.hand.R"},{"range":[240,336],"by":"c2.hand.L"}],"contacts":[{"range":[145,240],"who":"c1.hand.R","socket":"p1.grip_top"},{"range":[208,336],"who":"c2.hand.L","socket":"p1.grip_low"}],"story_owner":[{"range":[145,239],"who":"c1"},{"range":[240,336],"who":"c2"}],"handoff_frame":240,"contact_bake":[{"range":[208,239],"follower":"c2.hand.L","socket":"p1.grip_low"},{"range":[240,240],"follower":"c1.hand.R","socket":"p1.grip_top"}],"center_keys":[[145,[-0.18,0.35,1.16]],[208,[0,0.35,1.16]],[240,[0,0.35,1.16]],[264,[0.22,0.35,1.12]],[296,[0.22,0.35,1.12]],[336,[0.22,0.35,0.94]]],"upright":true,"interpolation":"smoothstep"},"dialogue":[{"line":"L3","char":"c1","text":"Boyundan yüzde doksan. Devreden öder.","window":[152,212],"audio":"audio/vo/L3_c1.wav","measured":false},{"line":"L4","char":"c2","text":"Devreden sen değil misin?","window":[254,292],"audio":"audio/vo/L4_c2.wav","measured":false}],"audio":[{"file":"audio/sfx/devir_click.wav","range":[240,244],"gain_db":-16,"type":"sfx"},{"file":"audio/sfx/shrink_pit.wav","range":[296,316],"gain_db":-14,"type":"sfx"}],"state_in":{"c1_scale":1,"c2_pose":"standing","p1_driver":"c1.hand.R","p1_story_owner":"c1","p1_base_contact":false,"handoffs":0,"indicator":"off"},"state_out":{"c1_scale":0.1,"c2_pose":"standing","p1_driver":"c2.hand.L","p1_story_owner":"c2","p1_base_contact":false,"handoffs":1,"indicator":"red"}},{"id":"sh03","range":[337,480],"camera":{"name":"cam_sh03","lens_mm":24,"position":[-0.4,-1.35,0.12],"target_keys":[[337,[-0.2,0.35,0.45]],[385,[-0.2,0.35,0.45]],[407,[-0.4,0.35,0.12]],[480,[-0.4,0.35,0.12]]],"axis_side":"Y<0.35","lens_keys":[[337,24],[385,24],[407,34],[480,34]],"interpolation":"smoothstep"},"marks":{"c1":[-0.55,0.35],"c2":[0.55,0.35],"p1_floor":[-0.26,0.35]},"actions":[{"range":[337,384],"cue":"tiny c1 stands upright; c2 kneels"},{"range":[385,407],"cue":"c2 breathes on knee"},{"range":[408,432],"cue":"c2 offers p1 back without transfer"},{"range":[433,439],"cue":"c1 raises stop palm; c2 freezes"},{"range":[440,451],"cue":"c2 lowers p1"},{"range":[452,455],"cue":"base grounded; c2.hand.L tracks fixed floor pose"},{"range":[456,480],"cue":"p1 fixed in world, c2 releases; size comparison holds"}],"face":[{"char":"c1","range":[352,384],"cue":"dry dignity"},{"char":"c2","range":[385,432],"cue":"panic brows, mouth open"},{"char":"c1","range":[440,480],"cue":"stern then looks up at p1"}],"gaze":[{"char":"c1","range":[337,434],"target":"c2.head"},{"char":"c1","range":[435,480],"target":"p1.grip_top"},{"char":"c2","range":[337,480],"target":"c1.head"}],"gestures":[{"char":"c1","range":[433,466],"cue":"whole arm stop, palm out; index accent secondary"},{"char":"c2","range":[408,455],"cue":"offer, freeze, lower, hold floor pose"}],"prop":{"id":"p1","driver":[{"range":[337,455],"by":"c2.hand.L"},{"range":[456,480],"by":"world"}],"contacts":[{"range":[337,455],"who":"c2.hand.L","socket":"p1.grip_low"},{"range":[452,480],"who":"floor","socket":"p1.base"}],"story_owner":[{"range":[337,480],"who":"c2"}],"base_world_z_from_452":0,"floor_pose":{"xy":[-0.26,0.35],"upright":true},"center_keys":[[337,[0.22,0.35,0.94]],[384,[0.08,0.35,0.42]],[407,[0.08,0.35,0.42]],[432,[-0.16,0.35,0.24]],[439,[-0.16,0.35,0.24]],[452,[-0.26,0.35,0.14]],[480,[-0.26,0.35,0.14]]],"upright":true,"interpolation":"smoothstep"},"dialogue":[{"line":"L5","char":"c1","text":"Makbuzunu sakla.","window":[352,384],"audio":"audio/vo/L5_c1.wav","measured":false},{"line":"L6","char":"c2","text":"Geri versem?","window":[408,432],"audio":"audio/vo/L6_c2.wav","measured":false},{"line":"L7","char":"c1","text":"İade de devirdir!","window":[440,466],"audio":"audio/vo/L7_c1.wav","measured":false}],"audio":[{"file":"audio/sfx/return_warn.wav","range":[433,439],"gain_db":-20,"type":"sfx"},{"file":"audio/sfx/thermos_floor.wav","range":[452,455],"gain_db":-18,"type":"sfx"},{"file":"audio/music/original_two_note_sting.wav","range":[467,480],"gain_db":-20,"type":"music"}],"state_in":{"c1_scale":0.1,"c2_pose":"standing","p1_driver":"c2.hand.L","p1_story_owner":"c2","p1_base_contact":false,"handoffs":1,"indicator":"red"},"state_out":{"c1_scale":0.1,"c2_pose":"kneeling","p1_driver":"world","p1_story_owner":"c2","p1_base_contact":true,"handoffs":1,"indicator":"red"}}]}
```

## 9. Kıyas komutları

### 9.1 Render sürücüsü (`/tools/render.py`)

Çözünürlük, örnek ve denoise **profilden** gelir: `p720` (teslim), `p720nd` (OIDN'siz yedek, 256 örnek), `p1080` (F5), `s180` (duman); aygıt `--device CPU|OPTIX|CUDA|HIP|ONEAPI`. İkisi de kuyruk anahtarına, PNG doğrulamasına ve çıktı dizinine (`bench/<profil>`) taşınır.

```python
import bpy,sys,time,json,os
from pathlib import Path
# profil: en, boy, örnek, eşik, en az örnek, OIDN
P={"p720":(1280,720,64,.02,16,1),"p720nd":(1280,720,256,.01,32,0),
   "p1080":(1920,1080,64,.02,16,1),"s180":(320,180,8,.1,4,0)}
a=sys.argv[sys.argv.index("--")+1:]; o=dict(zip(a[::2],a[1::2]))
prof=o["--profile"]; W,H,N,TH,MN,DN=P[prof]
dev=o.get("--device","CPU"); out=Path(o["--out"])
R=Path(os.environ.get("IMD_ROOT","/studio"))
frames=sorted(map(int,o["--frames"].split(",")))
assert out.is_absolute() and not any(out.iterdir())
assert 1<=len(frames)<=4 and len(set(frames))==len(frames)
j=json.loads((R/"shots.json").read_text())
assert j["schema"]=="imd.shot.v2" and j["format"]["fps"]==24
def shot_for(f):
 x,=[x for x in j["shots"] if x["range"][0]<=f<=x["range"][1]]
 return x["id"],x["camera"]["name"]
assert len(set(map(shot_for,frames)))==1
bpy.ops.wm.open_mainfile(filepath=str(R/"pilot.blend"),load_ui=False,use_scripts=False)
s=bpy.context.scene
assert s.name=="pilot" and "room1" in bpy.data.collections and not bpy.data.libraries
assert "p1" in s.objects and not any(m.camera for m in s.timeline_markers)
for n in ("c1","c2"):
 assert s.objects[n].type=="ARMATURE" and s.objects[n+"_face"].data.shape_keys
for x in j["shots"]:
 c=s.objects[x["camera"]["name"]]
 assert c.type=="CAMERA"
 c.data.dof.use_dof=False
r=s.render
for k,v in dict(engine="CYCLES",threads_mode="FIXED",threads=3,resolution_x=W,
  resolution_y=H,resolution_percentage=100,fps=24,fps_base=1.0,
  use_motion_blur=False,use_border=False,use_compositing=False,use_sequencer=False,
  use_persistent_data=False,film_transparent=False,use_file_extension=False).items():
 setattr(r,k,v)
im=r.image_settings
im.file_format="PNG"; im.color_mode="RGB"; im.color_depth="8"; im.compression=15
s.display_settings.display_device="sRGB"; s.view_settings.view_transform="AgX"
cy=s.cycles
if dev!="CPU":  # yalnız ev GPU'su: OPTIX|CUDA|HIP|ONEAPI
 pr=bpy.context.preferences.addons["cycles"].preferences
 pr.compute_device_type=dev; pr.refresh_devices()
 for d in pr.devices: d.use=d.type==dev
 assert any(d.use for d in pr.devices)
for k,v in dict(device="CPU" if dev=="CPU" else "GPU",samples=N,
  use_adaptive_sampling=True,adaptive_threshold=TH,adaptive_min_samples=MN,seed=0,
  use_animated_seed=False,time_limit=0.0,use_denoising=bool(DN),
  denoiser="OPENIMAGEDENOISE",denoising_use_gpu=False,
  denoising_input_passes="RGB_ALBEDO_NORMAL",denoising_prefilter="ACCURATE",
  denoising_quality="HIGH").items():
 setattr(cy,k,v)
rec=[]
def commit(p,name):
 with p.open("rb") as h: os.fsync(h.fileno())
 os.replace(p,out/name)
for f in frames:
 sid,cam=shot_for(f)
 a=time.monotonic()
 s.frame_set(f); s.camera=s.objects[cam]
 bpy.context.view_layer.update()
 p=out/".tmp.png"; r.filepath=str(p)
 b=time.monotonic()
 bpy.ops.render.render(write_still=True,scene=s.name)
 d=time.monotonic()
 assert s.camera.name==cam and p.stat().st_size
 commit(p,f"frame_{f:06d}.png")
 rec.append(dict(frame=f,shot=sid,camera=cam,eval_s=b-a,render_write_s=d-b))
p=out/".metrics"
p.write_text(json.dumps(dict(profile=prof,device=dev,frames=rec)))
commit(p,"metrics.json")
```

[Y] Bu hali Blender 4.0.2'de (4.5'e özgü üç denoise alanı çıkarılıp, uydurma sahnede) `queue.py bench s180` altında 24/24 kare üretti; 4.5.18, gerçek sahne ve GPU dalı koşulmadı.

### 9.2 24 kare ve ölçüm kaydı

```bash
studio $REL python3.12 /tools/queue.py bench p720  # 6 grup × 4 kare; yeniden çağrı sürdürür
studio $REL python3.12 /tools/queue.py bench p720nd  # yedek profil; F5 için: bench p1080
```

Durum dosyası (`out/queue/bench-p720.json`) grup başına `G` (açılış, doğrulama, kayıt dahil sn), cgroup `peak`, `oom` ve kare başına `eval_s`, `render_write_s` saklar. Ev GPU'su (kapsayıcısız, aynı altı grup): `IMD_ROOT=/veri/inputs blender -b --factory-startup --disable-autoexec --python-exit-code 1 -P render.py -- --profile p720 --frames 1,24,48,72 --out /veri/gpu/g1 --device OPTIX`.

### 9.3 Ses örnekleri

`studio $REL /tools/tts_bench.sh seslen` (Pocket: `… pocket`, §12.2 koşullu kurulumuyla). Anahtar motor, **sıra**, etiket, ses, satır, tekrar içerir: Seslen'de 144, Pocket'ta 32 ayrı dosya.

```python
# tts_bench.py MOTOR SES SATIR ETİKET SIRA
import sys,time,json,wave,numpy as np
eng,v,i,tag,order=sys.argv[1:]; now=time.perf_counter; a=now()
t=["Şu küçük küpü bana ver, lütfen.","Hayır! Gelecek salı henüz soğumadı.",
 "Üç, iki, bir... Neden çaydanlık alkışlıyor?",
 "İğne, ışık, öğütücü: 23,5 derece; saat 08.30. Gerçekten mi?"][int(i)-1]
if eng=="seslen":
 from seslen_tts import Seslen
 s=Seslen(klasor="/studio/models/seslen",is_parcacigi=3,denetim=False)
 def gen():
  gap=0
  for p in s.seslendir(t,ses=v,ton="notr",perde=1.,paragraf_ezgisi=False):
   if gap: yield np.zeros(int(24*gap),np.float32)
   yield p.ses; gap=p.sessizlik_ms
 reps=6 if tag=="W" else 1  # W: j=0 ısınma (U0), j=1..5 sıcak
else:
 import torch,pocket_tts.models.tts_model
 from pocket_tts_turkish import TurkishTTS
 torch.set_num_threads(3)
 s=TurkishTTS.from_pretrained("/studio/models/wite",device="cpu")
 gen=lambda: s.stream(t,voice=v,seed=42,sentence_gap_ms=150)
 reps=4  # j=0 soğuk C1, j=1..3 sıcak W1–W3
load=now()-a
for j in range(reps):
 b=[]; st=now()
 for p in gen():
  if not b: first=now()-st
  b.append(np.asarray(p,np.float32))
 x=np.concatenate(b); dt=now()-st
 assert np.isfinite(x).all() and 1e-6<abs(x).max()<=1
 k=f"/studio/bench/tts/{eng}-{order}-{tag}-{v}-T{i}-{j}"
 np.save(k,x)
 with wave.open(k+".wav","wb") as w:
  w.setparams((1,2,24000,0,"NONE","")); w.writeframes((x*32767).astype("<i2").tobytes())
 print(json.dumps(dict(k=k,load_s=load,first_s=first,synth_s=dt,wav_s=len(x)/24000,rtf=dt*24000/len(x))),flush=True)
```

```bash
#!/bin/bash
# tts_bench.sh seslen|pocket (kapsayıcı içinde)
set -Eeuo pipefail
E=$1; D=/studio/bench/tts; mkdir -p "$D"; L=$D/$E.jsonl
if [ "$E" = seslen ]; then PY=/tools/tts/bin/python; V="ayse ege"; TAGS="C1 C2 C3 W"; ORD="duz ters"
else PY=/tools/pocket/bin/python; V="female_1 male_1"; TAGS=CW; ORD=duz; fi
for o in $ORD; do vs=$V; [ $o = duz ] || vs=$(echo $V | awk '{print $2,$1}')
 for i in 1 2 3 4; do for v in $vs; do for t in $TAGS; do
  /usr/bin/time -f '{"proc":"'$E-$o-$t-$v-T$i'","rss_kib":%M,"wall_s":%e}' -a -o "$L" \
   $PY -I /tools/tts_bench.py $E $v $i $t $o >> "$L"
 done; done; done
done
```

Pilot alışı yazılabilir dizinde dönüştürülür, onaydan sonra terfi eder (§12.6): `ffmpeg -nostdin -n -i build/tts/L2.wav -af aresample=48000:first_pts=0 -ac 1 -c:a pcm_s16le build/vo/L2_c2.wav`.

## 10. Render bütçesi

**Ölçüm [V]:** vekil sahnede 123,79 sn/kare, tepe ≈1,0 GiB. **Tahmin [T]:** altı grubun `G` değerinden plan ortalaması mᵢ=(Gᵢ₁+Gᵢ₂)/8, t=0,3m₁+0,4m₂+0,3m₃; N=24×süre; %25 yeniden render, %80 etkin pay: `H = 1/6 + N·t/2304` saat. Ses, kurgu, bake, insan hariç.

|Süre|N|t=30|t=120|t=600|
|---|---:|---:|---:|---:|
|20 sn|480|6,42 sa|25,17 sa|125,17 sa|
|1 dk|1440|18,92 sa|75,17 sa|375,17 sa|
|5 dk|7200|93,92 sa|375,17 sa|1875,17 sa|

24 saatlik pilot sınırı t ≤ 114,40 verir. Vekil t ile 480 kare 25,96 saat (hedef ölçümü değil). 1080p: piksel 2,25×, vekilde süre 2,08× [V]; doğrusal varsayımla 120→270 sn/kare, pilot 56,42 saat [T]. Disk [T]: 116 − 30 rezerv = 86 GiB; imaj 8, model 14, kare 20, önceki sürüm 12; boş alan 30 GiB altındaysa iş başlamaz.

## 11. Seçilen yığın

Ana yol ve yedek §0'da, pinler §12'de; hepsi tek imajda, yalnız CPU.

## 12. Kurulum ve işletme

### 12.1 Taban imaj ve APT paketleri (hazırlık makinesi, Noble amd64, ağ açık)

Özetler [resmî imaj dökümünden](https://raw.githubusercontent.com/docker-library/repo-info/21aca2ee9a79b1c7a54aa95a7bddf214aeb7f3ec/repos/ubuntu/remote/24.04.md) [Y]. Paket listesi b22 adayıdır, hedefte çözülmedi; eksik kitaplık §12.3 `ldd` kapısında durdurur.

```bash
set -Eeuo pipefail
M=sha256:2cdbdced2e493da98397988c0b9d4da21e8d4e4294a9bda51ee17d2df95e246a  # ubuntu:24.04 amd64
B=sha256:6226d003cc97b3276d3822186efd8a17356b0c186e7210dd1fd8fc71d2ec1969  # imaj kimliği
mkdir -p kit/bundle/{archives,debs,locks,wheelhouse/tts,extensions,helpers} girdiler/models/{seslen,tr}; cd kit
docker pull --platform linux/amd64 "ubuntu@$M"; docker tag "ubuntu@$M" local/noble:frozen
test "$(docker image inspect -f '{{.Id}}' local/noble:frozen)" = "$B"
docker image save -o base.tar local/noble:frozen
docker run --rm -i --pull=never -v "$PWD/bundle:/b" local/noble:frozen bash -s <<'APT'
set -Eeuo pipefail
K=/usr/share/keyrings/ubuntu-archive-keyring.gpg; F=F6ECB3762474EDA9D21B7022871920D1991BC93C
rm -f /etc/apt/sources.list.d/* /etc/apt/apt.conf.d/docker-clean
for s in "archive noble noble-updates" "security noble-security"; do set -- $s; h=$1; shift
 printf 'Types: deb\nURIs: http://%s.ubuntu.com/ubuntu\nSuites: %s\nComponents: main universe\nSigned-By: %s\nSnapshot: 20261220T000000Z\n\n' "$h" "$*" "$K"
done > /etc/apt/sources.list.d/frozen.sources
apt-get -o APT::Update::Error-Mode=any update
for f in /var/lib/apt/lists/*InRelease; do gpgv --keyring "$K" --status-fd 1 "$f" | grep VALIDSIG | grep -qF "$F"; done
apt-get -y --download-only --no-install-recommends install ffmpeg=7:6.1.1-3ubuntu5 python3.12 python3.12-venv \
 time unzip xz-utils libgomp1 libatomic1 libx11-6 libxi6 libxrender1 libxxf86vm1 libxfixes3 libxext6 \
 libxrandr2 libxcursor1 libxinerama1 libxkbcommon0 libsm6 libice6 libx11-xcb1 libgl1 libegl1 libopengl0 \
 libdbus-1-3 libwayland-client0 libfontconfig1 libglib2.0-0t64 libasound2t64 libpulse0 libsndfile1
cp /var/cache/apt/archives/*.deb /b/debs/; cp /etc/apt/sources.list.d/frozen.sources /b/locks/
APT
```

### 12.2 Arşivler, kilitler, modeller, yardımcılar (aynı kabukta sürer)

```bash
get(){ curl -fL --retry 3 "$1" -o "$2"; echo "$3  $2" | sha256sum -c -; }  # özet tutmazsa durur
get https://download.blender.org/release/Blender4.5/blender-4.5.18-linux-x64.tar.xz bundle/archives/blender.tar.xz \
 1109ac2261edee8d1074283ddefc6f150a7590e1d6c73ac00144ce64cc81ffad
get https://github.com/DanielSWolf/rhubarb-lip-sync/releases/download/v1.14.0/Rhubarb-Lip-Sync-1.14.0-Linux.zip \
 bundle/archives/rhubarb.zip a9a9074862cff47b2d59b8bf399a678a3b0b74f9452ad6ad94cb292913dd8667  # yerel özet [V]
lock(){ python3.12 - "$1" > bundle/locks/$1.lock <<'PY'
import hashlib,pathlib,sys
for w in sorted(pathlib.Path("bundle/wheelhouse",sys.argv[1]).glob("*.whl")):
 n,v=w.name.split("-")[:2]; print(f"{n}=={v} --hash=sha256:{hashlib.sha256(w.read_bytes()).hexdigest()}")
PY
}
python3.12 -m pip download --only-binary=:all: -d bundle/wheelhouse/tts seslen-tts==0.3.16 'turkce-vurgu[tam]==0.1.9' \
 turkce-normalize==0.1.15 onnxruntime==1.32.0 numpy==2.5.5 huggingface_hub==2.8.0 anyio==4.16.0 click==8.5.1 \
 filelock==4.7.0 flatbuffers==26.12.11 fsspec==2026.9.0 h11==0.16.0 hf-xet==1.8.2 httpcore2==2.18.1 httpx2==2.18.1 \
 idna==3.22 packaging==26.4 protobuf==7.37.1 PyYAML==6.0.5 tqdm==4.70.2 truststore==0.10.5 typing_extensions==4.16.0
test "$(ls bundle/wheelhouse/tts/*.whl | wc -l)" = 22; lock tts
H=https://huggingface.co; D=../girdiler/models; r=$H/seslen-tr/seslen-tts/resolve/7183bf5a6c5de7ba655d750a8b39e70fcf147334
cat > $D/seslen/SHA256SUMS <<'SUM'
f89d8a62c4274788105badcdbecf170a2a91a308f4cf3774beff550b85c2548c  metin.onnx
35e02cb65cf5b3007d84c0d9e21f8f1d424430521a3f8328c2e8037a5c111eea  ses.onnx
67ec8b23ffa928ae00ad4f60356f5f1657411da7424b07b485b7d92f7c78ea45  stiller.npz
284c9ee754dd22e969b0d47261fd97eda7da02471f6d8bb441205c8638ac77fd  sesler.json
97dd4e1809503a998803d05ce54fa1fbec94a6d16b41e2f328213778902c2544  semboller.json
SUM
for f in metin.onnx ses.onnx stiller.npz sesler.json semboller.json; do curl -fL $r/$f -o $D/seslen/$f; done
(cd $D/seslen && sha256sum --strict -c SHA256SUMS)
G=https://github.com/MontrealCorpusTools/mfa-models/releases/download
get $G/acoustic-turkish_mfa-v3.0.0/turkish_mfa.zip $D/tr/acoustic.zip 78f5126b89dcbc2cc3c7f029195786d9423af35e0fbc0c5fa9fd522201fdcce0
get $G/dictionary-turkish_mfa-v3.0.0/turkish_mfa.dict $D/tr/turkish_mfa.dict 24fdb09c77d8a7e2fd9fb7f2e0668ab10c8144d4c2bb8713a592246d3f350876
get $G/g2p-turkish_mfa-v3.0.0/turkish_mfa.zip $D/tr/g2p.zip 533c85d73374e192b61c53a472b588e0eb29aad36370d6d409220a34543347e8
# MFA ortamı: ayrı önek /opt/mfa, imaja tar olarak girer (1,8 GB [V]; tar yolu denenmedi)
curl -fL https://micro.mamba.pm/api/micromamba/linux-64/2.10.0 | tar -xj bin/micromamba
docker run --rm --pull=never -v "$PWD/bundle:/b" -v "$PWD/bin:/mm:ro" -v /etc/ssl/certs:/etc/ssl/certs:ro \
 local/noble:frozen bash -c '/mm/micromamba create -y -r /tmp/mm -p /opt/mfa -c conda-forge --override-channels \
 python=3.12 montreal-forced-aligner=3.4.5 && /mm/micromamba list -p /opt/mfa --explicit --md5 > /b/locks/mfa.lock \
 && tar -C / -cf /b/extensions/mfa.tar opt/mfa'
# llama.cpp (GCC 13, CMake; SIMD'siz) ve GGUF
L=7b923e60af99239b876f33c192b736623ab573cf; curl -fL https://github.com/ggml-org/llama.cpp/archive/$L.tar.gz | tar -xz
cmake -S llama.cpp-$L -B lb -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DLLAMA_BUILD_SERVER=ON \
 -DLLAMA_OPENSSL=OFF -DGGML_NATIVE=OFF -DGGML_SSE42=OFF -DGGML_AVX=OFF -DGGML_AVX2=OFF -DGGML_BMI2=OFF \
 -DGGML_FMA=OFF -DGGML_F16C=OFF -DGGML_OPENMP=OFF
cmake --build lb --parallel 3 --target llama-cli; install -D -m 755 lb/bin/llama-cli bundle/extensions/llama/llama-cli
get $H/Qwen/Qwen3-4B-GGUF/resolve/bc640142c66e1fdd12af0bd68f40445458f3869b/Qwen3-4B-Q4_K_M.gguf $D/qwen.gguf \
 7485fe6f11af29433bc51cab58009521f205840f5b4ae3a32fa7f92e8534fdf5
get $H/Qwen/Qwen3-1.7B-GGUF/resolve/90862c4b9d2787eaed51d12237eafdfe7c5f6077/Qwen3-1.7B-Q8_0.gguf $D/qwen-small.gguf \
 061b54daade076b5d3362dac252678d17da8c68f07560be70818cace6590cb1a
# Belgedeki on yardımcı dosya ../yardimcilar altında olmalı
cp ../yardimcilar/* bundle/helpers/
(cd bundle && find . -type f ! -path ./locks/all.sha256 -print0 | LC_ALL=C sort -z | xargs -0 sha256sum > locks/all.sha256)
```

Koşullu Pocket (yalnız hak zinciri kapanırsa): `pip download --only-binary=:all: --extra-index-url https://download.pytorch.org/whl/cpu -d bundle/wheelhouse/pocket torch==2.9.1+cpu pocket-tts-turkish==0.1.0 pocket-tts==3.3.0`, `lock pocket`; kart revizyonundan `config.yaml, tokenizer.model, model.safetensors, voices/{female_1,male_1}.wav` → `girdiler/models/wite` + `SHA256SUMS`. Yazı odası yazılabilir dizine yazar: `r=/studio/build/llm/$(date -u +%s); mkdir -p $r; timeout -k 10 900 /tools/llama-cli --offline -m /studio/models/qwen.gguf -ngl 0 -t 3 -c 4096 --jinja --reasoning off --single-turn --simple-io --no-display-prompt -n 600 --json-schema-file /studio/bible/schema.json -f /studio/bible/prompts/sh02.txt -o $r/transcript.txt`.

### 12.3 Dockerfile (`kit/Dockerfile`; derleme ağsız)

```dockerfile
FROM local/noble:frozen
SHELL ["/bin/bash","-Eeuo","pipefail","-c"]
ENV DEBIAN_FRONTEND=noninteractive
RUN --mount=type=bind,source=bundle,target=/bundle cd /bundle && sha256sum --quiet -c locks/all.sha256 && \
 rm -f /etc/apt/sources.list.d/* && apt-get -y --no-install-recommends install /bundle/debs/*.deb && apt-get check
RUN --mount=type=bind,source=bundle,target=/bundle cd /bundle; mkdir -p /tools/{blender,locks} /studio; \
 cp -a helpers/. /tools/; cp locks/*.lock locks/all.sha256 /tools/locks/; \
 tar --no-same-owner -xJf archives/blender.tar.xz --strip-components=1 -C /tools/blender; \
 if ldd /tools/blender/blender | grep 'not found'; then exit 1; fi; \
 unzip -q archives/rhubarb.zip -d /tmp; mv /tmp/Rhubarb-Lip-Sync-1.14.0-Linux /tools/rhubarb; \
 for e in tts pocket; do if test -s locks/$e.lock; then python3.12 -m venv /tools/$e; \
  /tools/$e/bin/python -m pip install --no-index --only-binary=:all: --require-hashes \
   --find-links=/bundle/wheelhouse/$e -r locks/$e.lock; /tools/$e/bin/python -m pip check; fi; done; \
 if test -f extensions/mfa.tar; then tar -C / -xf extensions/mfa.tar; fi; \
 if test -d extensions/llama; then cp extensions/llama/llama-cli /tools/; fi; \
 chmod -R a+rX /tools; chmod 0555 /tools/*.sh /tools/*.py; cd /tools; \
 find . -type f ! -path ./locks/tools.sha256 -print0 | LC_ALL=C sort -z | xargs -0 sha256sum > locks/tools.sha256
ENV PATH="/tools/blender:/tools:${PATH}" HOME=/tmp \
 OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 HF_HUB_OFFLINE=1 SESLEN_TTS_INDIRME=0
WORKDIR /studio
USER 10001:10001
CMD ["/tools/smoke.sh"]
```

`tools.sha256` girdileri `/tools`'a görelidir; denetim `cd /tools` ile yapılır (`smoke.sh`).

### 12.4 Yerleşim, sınırlar, çağırıcı

`/srv/studio/{bin/studio, pool/heavy.lock, current}`; `releases/REL/{recipe/, image.tar, image.id, inputs.sha256, inputs/, out/}`. `inputs/` salt okunur `/studio` olur (`pilot.blend, shots.json, bake.json, models/, bible/, audio/, rights/`); `out/{bench,frames,build,cues,delivery,logs,queue}` yazılır. `current` operatör kısayoludur; betikler okumaz.

Sınırlar: 3 CPU, 8 GiB, takas ve ağ yok, salt okunur kök. 7 GiB eşiği iki yerde: `queue.py` her gruptan önce ve sonra cgroup `memory.peak` ve `memory.events` sayaçlarını okur, tepeyi grup kaydına yazar, aşımda `queue/STOP` yazıp 69 ile çıkar; çağırıcı aynı sayaçları saniyede bir `logs/<koşu>.mem` dosyasına kopyalar.

```bash
#!/bin/bash
# studio REL komut… : adı verilen sürümün imajı, girdisi, out dizini
set -Eeuo pipefail
S=/srv/studio; R=$S/releases/$1; shift; O=$R/out; IMG=$(cat "$R/image.id")
exec 8>"$S/pool/heavy.lock" 9>"$O/queue/episode.lock"
flock -n 8 && flock -n 9 || { echo "75 kilit dolu"; exit 75; }
test "$(docker image inspect -f '{{.Id}}' "$IMG")" = "$IMG"
(cd "$R/inputs" && sha256sum --quiet --strict -c "$R/inputs.sha256")
mounts=(); for n in bench frames build cues delivery logs queue; do
 mounts+=(--mount "type=bind,src=$O/$n,dst=/studio/$n"); done
run=$(date -u +%Y%m%dT%H%M%SZ)
c=$(docker create --name studio-heavy --pull=never --network=none --platform linux/amd64 \
 --read-only --cap-drop=ALL --security-opt=no-new-privileges --cpus=3 --memory=8g --memory-swap=8g \
 --pids-limit=256 --user 10001:10001 --tmpfs /tmp:rw,nosuid,nodev,size=512m,mode=1777 \
 --mount "type=bind,src=$R/inputs,dst=/studio,readonly" "${mounts[@]}" \
 -w /studio -e IMAGE_ID="$IMG" "$IMG" "$@")
docker start "$c" >/dev/null
g=/sys/fs/cgroup$(awk -F: '$1==0{print $3}' "/proc/$(docker inspect -f '{{.State.Pid}}' "$c")/cgroup" || true)
while [ "$(docker inspect -f '{{.State.Running}}' "$c")" = true ]; do
 if p=$(cat "$g/memory.peak" 2>/dev/null); then
  echo "$p $(tr '\n' ' ' < "$g/memory.events")" > "$O/logs/$run.mem"
  [ "$p" -lt 7516192768 ] || echo "dış izleyici: tepe $p" > "$O/queue/STOP"
 fi; sleep 1
done
rc=$(docker wait "$c"); docker inspect "$c" > "$O/logs/$run.state.json"
docker logs "$c" > "$O/logs/$run.log" 2>&1; docker rm "$c" >/dev/null; exit "$rc"
```

### 12.5 Devam edebilen kuyruk (`/tools/queue.py`)

Anahtar: kip, profil, aygıt, imaj kimliği, **`approvals.json` ve `bake.json` özetleri**, `shots.json`, `pilot.blend`, `render.py`, `queue.py`. `bake.json` (`approvals`, `shots` özetleri) yüz bake'i onaylanırken yazılır; onaylı alış değişirse kuyruk 65 ile durur, bake yenilenince eski DONE kareler geçersizdir. PNG: IHDR ilk ve tek, profil boyutu, RGB8, CRC'ler, IDAT açılımı, IEND sonda. Kodlar: 65 girdi/onay, 69 STOP/bellek, 70 sürücü/doğrulama, 75 kilit.

```python
#!/usr/bin/python3.12
# queue.py bench|full PROFİL [AYGIT]
import hashlib,json,os,shutil,struct,subprocess,sys,tempfile,time,zlib
from pathlib import Path
R=Path(os.environ.get("IMD_ROOT","/studio")); T=Path(os.environ.get("IMD_TOOLS","/tools"))
CG=Path(os.environ.get("IMD_CG","/sys/fs/cgroup")); LIM=7<<30
DIM={"p720":(1280,720),"p720nd":(1280,720),"p1080":(1920,1080),"s180":(320,180)}
DRV=json.loads(os.environ.get("IMD_DRIVER","null")) or [str(T/"blender/blender"),"-b",
 "--factory-startup","--disable-autoexec","-t","3","--python-exit-code","1","-P",str(T/"render.py"),"--"]
def sha(p):
 h=hashlib.sha256()
 with open(p,"rb") as f:
  while b:=f.read(1<<20): h.update(b)
 return h.hexdigest()
def png_ok(p,w,h):
 d=Path(p).read_bytes(); i,z,n,t=8,b"",0,b""
 if d[:8]!=b"\x89PNG\r\n\x1a\n" or len(d)>8<<20: return False
 while i+12<=len(d) and t!=b"IEND":
  L,t=struct.unpack(">I4s",d[i:i+8]); c=d[i+8:i+8+L]
  if i+12+L>len(d) or zlib.crc32(t+c)!=struct.unpack(">I",d[i+8+L:i+12+L])[0]: return False
  if (n==0)!=(t==b"IHDR"): return False  # IHDR ilk parça ve tek
  if n==0 and c!=struct.pack(">IIBBBBB",w,h,8,2,0,0,0): return False
  if t==b"IDAT": z+=c
  i+=12+L; n+=1
 try: raw=zlib.decompress(z)
 except zlib.error: return False
 q=1+3*w
 return t==b"IEND" and i==len(d) and len(raw)==h*q and all(raw[y*q]<5 for y in range(h))
def mem():
 try:
  ev=dict(l.split() for l in (CG/"memory.events").read_text().splitlines())
  return int((CG/"memory.peak").read_text()),int(ev["oom"])+int(ev["oom_kill"])
 except (OSError,KeyError,ValueError): return None
def put(p,text):
 t=p.with_name(p.name+".tmp")
 with open(t,"w") as f: f.write(text); f.flush(); os.fsync(f.fileno())
 os.replace(t,p); d=os.open(p.parent,os.O_RDONLY); os.fsync(d); os.close(d)
def stop(why): put(R/"queue/STOP",why+"\n"); sys.exit("69 "+why)
def main(mode,prof,dev="CPU"):
 j=json.loads((R/"shots.json").read_text()); w,h=DIM[prof]
 ap=sha(R/"audio/approvals.json"); bk=json.loads((R/"bake.json").read_text())
 if bk["approvals"]!=ap or bk["shots"]!=sha(R/"shots.json"):
  sys.exit("65 bake.json güncel onay/shots özetini taşımıyor")
 key=hashlib.sha256(json.dumps([mode,prof,dev,os.environ["IMAGE_ID"],ap,sha(R/"bake.json"),
  sha(R/"shots.json"),sha(R/"pilot.blend"),sha(T/"render.py"),sha(T/"queue.py")]).encode()).hexdigest()
 dest=R/{"bench":"bench","full":"frames"}[mode]/prof; dest.mkdir(parents=True,exist_ok=True)
 sp=R/"queue"/f"{mode}-{prof}.json"
 st=json.loads(sp.read_text()) if sp.exists() else {}
 if st.get("key")!=key:
  if any(dest.iterdir()): sys.exit(f"65 {dest} başka anahtarın çıktısı")
  st=dict(key=key,done={},tries={},groups=[])
 def done(f):
  d=st["done"].get(str(f)); p=dest/f"frame_{f:06d}.png"
  return bool(d) and p.is_file() and sha(p)==d["sha256"] and png_ok(p,w,h)
 def shot(f): return next(x for x in j["shots"] if x["range"][0]<=f<=x["range"][1])
 groups=[]
 for f in (j["benchmark_frames"] if mode=="bench" else range(1,j["format"]["frame_end"]+1)):
  if done(f): continue
  if groups and groups[-1][0]==shot(f)["id"] and len(groups[-1][1])<4: groups[-1][1].append(f)
  else: groups.append((shot(f)["id"],[f]))
 for sid,fs in groups:
  m=mem()
  if (R/"queue/STOP").exists(): sys.exit("69 STOP dosyası var")
  if m is None: sys.exit("69 cgroup bellek sayaçları okunamıyor")
  if m[0]>=LIM or m[1]: stop(f"tepe {m[0]} bayt, oom {m[1]}")
  g=",".join(map(str,fs)); st["tries"][g]=st["tries"].get(g,0)+1
  if st["tries"][g]>2: sys.exit(f"70 {g}: iki deneme tükendi")
  put(sp,json.dumps(st))
  tmp=Path(tempfile.mkdtemp(prefix=".run.",dir=dest)); t0=time.monotonic()
  rc=subprocess.run(DRV+["--profile",prof,"--frames",g,"--out",str(tmp),"--device",dev]).returncode
  mt=None; ok=rc==0
  if ok:
   try:
    mt=json.loads((tmp/"metrics.json").read_text())
    ok=(mt["profile"],mt["device"])==(prof,dev) and [(x["frame"],x["shot"],x["camera"]) for x in mt["frames"]]==[(f,sid,shot(f)["camera"]["name"]) for f in fs]
    ok=ok and sorted(os.listdir(tmp))==sorted(["metrics.json"]+[f"frame_{f:06d}.png" for f in fs])
    ok=ok and all(png_ok(tmp/f"frame_{f:06d}.png",w,h) for f in fs)
   except (OSError,KeyError,ValueError): ok=False
  if ok:
   for f in fs:
    p=tmp/f"frame_{f:06d}.png"; d=dict(sha256=sha(p),bytes=p.stat().st_size)
    with open(p,"rb") as fh: os.fsync(fh.fileno())
    os.replace(p,dest/p.name); st["done"][str(f)]=d
  shutil.rmtree(tmp); m=mem()
  st["groups"].append(dict(shot=sid,frames=fs,rc=rc,ok=ok,G=time.monotonic()-t0,peak=m and m[0],
   oom=m and m[1],metrics=mt and mt["frames"]))
  put(sp,json.dumps(st))
  if not ok: sys.exit(f"70 {g}: sürücü kodu {rc} veya doğrulama reddi")
  if m is None or m[0]>=LIM or m[1]: stop(f"{g} sonrası tepe/oom {m}")
 print("DONE",len(st["done"]))
if __name__=="__main__":
 try: main(*sys.argv[1:])
 except SystemExit as e:  # "NN ileti" → çıkış kodu NN
  if not isinstance(e.code,str): raise
  print(e.code,file=sys.stderr); sys.exit(int(e.code[:2]))
```

[Y] Sahte sürücüyle: 24/24 DONE, yeniden çağrıda atlama; onay özeti değişince 65; bake yenilenince eski karelerle 65; ilk grupta 7,5 GiB tepe → kareler DONE, tepe kayıtlı, STOP, ikinci grup başlamadı; IHDR'sız (IDAT+IEND geçerli) PNG 70; cgroup okunamayınca 69. Güç kaybı, Docker, disk dolması sınanmadı.

### 12.6 Sürüm, duman testi, etkinleştirme, terfi, geri dönüş (VPS; ağ gerekmez)

```bash
set -Eeuo pipefail
S=/srv/studio; REL=2026.12-a; R=$S/releases/$REL
mkdir -p $S/bin $S/pool $R/out/{bench,frames,build,cues,delivery,logs,queue}
docker image load -i kit/base.tar   # FROM local/noble:frozen buradan gelir
(cd kit && docker buildx build --load --no-cache --pull=false --network=none -t local/studio:$REL .)
docker image inspect -f '{{.Id}}' local/studio:$REL > $R/image.id; docker image save -o $R/image.tar local/studio:$REL
cp -a kit $R/recipe; cp -a girdiler $R/inputs; (cd $R/inputs && mkdir bench frames build cues delivery logs queue)
(cd $R/inputs && find . -type f -print0 | LC_ALL=C sort -z | xargs -0 sha256sum) > $R/inputs.sha256
chown -R 10001:10001 $R/out; install -m 755 kit/bundle/helpers/studio $S/bin/studio
activate(){  # aday kendi imajı, girdisi ve out dizininde sınanır; current ancak sonra değişir
 $S/bin/studio "$1" /tools/smoke.sh
 ( flock -n 8; readlink $S/current > $S/previous 2>/dev/null || true
   ln -s "releases/$1" $S/current.new; mv -Tf $S/current.new $S/current; sync -f $S ) 8>$S/pool/heavy.lock; }
activate $REL
# Terfi: onaylı çıktı girdiye yalnız yeni sürümle girer
NEW=2026.12-b; N=$S/releases/$NEW; mkdir -p $N/out/{bench,frames,build,cues,delivery,logs,queue}
cp -al $R/recipe $R/image.tar $R/image.id $N/; cp -a $R/inputs $N/inputs; chown -R 10001:10001 $N/out
install -m 644 $R/out/build/vo/L2_c2.wav $N/inputs/audio/vo/   # onaylanan her dosya; approvals.json güncellenir
(cd $N/inputs && find . -type f -print0 | LC_ALL=C sort -z | xargs -0 sha256sum) > $N/inputs.sha256; activate $NEW
# Geri dönüş: eski sürümün imajı yüklenir, aynı kapıdan geçer
OLD=$(basename "$(cat $S/previous)"); docker image load -i $S/releases/$OLD/image.tar; activate $OLD
```

```bash
#!/bin/bash
# smoke.sh: studio REL /tools/smoke.sh
set -Eeuo pipefail
cd /tools; sha256sum --quiet --strict -c locks/tools.sha256
g=/sys/fs/cgroup
test "$(cat $g/memory.max)" = 8589934592; test "$(cat $g/memory.swap.max)" = 0
test "$(cat $g/cpu.max)" = "300000 100000"; test -r $g/memory.peak
if timeout 3 bash -c ': </dev/tcp/1.1.1.1/53' 2>/dev/null; then echo "ağ açık"; exit 1; fi
blender --version | grep '^Blender 4\.5\.18'; ffmpeg -hide_banner -buildconf | grep -q -- --enable-libx264
d=$(mktemp -d /studio/build/smoke.XXXXXX); mkdir $d/r
blender -b --factory-startup --disable-autoexec -t 3 --python-exit-code 1 -P /tools/render.py -- \
 --profile s180 --frames 239,240 --out $d/r
if [ -x /tools/tts/bin/python ]; then /tools/tts/bin/python -I -c 'from seslen_tts import Seslen
s=Seslen(klasor="/studio/models/seslen",is_parcacigi=3,denetim=False)
assert len(s.tum("Duman testi.",ses="ege",ton="notr"))>2400'; fi
if [ -x /opt/mfa/bin/mfa ]; then /opt/mfa/bin/mfa version | grep -Fx 3.4.5; fi
rm -rf $d; echo SMOKE-OK
```

`studio` sürüm adını açıkça alır: `current` yokken çalışır; aday B sınanırken A'nın imajı ya da girdisi kullanılamaz, B'de model eksikse `inputs.sha256` denetimi durdurur. Docker adımları hiçbir yerde koşulmadı (yalnız `bash -n`); `buildx` varlığı hedefte doğrulanmadı.

### 12.7 Teslim denetimleri (F2 çıktısı üzerinde)

1. `queue.py full p720` “DONE 480”.
2. `mix.py` ikinci geçiş `linear`; `asm.sh` TESLİM-OK (480 kare, kayma 0, −16±1 LUFS, ≤−1,5 dBTP).
3. SRT metni ve zamanları `shots.json` ile birebir.
4. Tam hızda ve kare kare insan izlemesi: kesmeler, 208–246 tutuş, 296–316 küçülme, 452–466 zemin; titreme, iç içe geçme, kayıp kapanış yok.
5. Dinleme onayı; `rights/` tam; yapay ses bildirimi hazır.

## 13. Fazlar

- **F0 Kurulum.** §12.1–12.6, §9.1 sözleşmesine uyan taslak `pilot.blend` ile; çıktı SMOKE-OK.
- **F1 Kıyas.** Gerçek sahneyle `bench p720` (+`p720nd`), TTS örnekleri ve kör dinleme, iki hizalayıcı aynı seste, montaj provası. Çıktı: t, tepe bellek, §0 G1–G5.
- **F2 Pilot.** 480 kare, miks, montaj; §12.7.
- **F3 1 dk, F4 5 dk.** Bütçe §10'a göre; kesinti ve disk provası.
- **F5 1080p.** Aynı 24 kare `bench p1080`: tepe < 7 GiB, t ölçülür, 1080p→720p SSIM ≥0,95; sonra 20 sn. Tutmazsa 720p.

## 14. Go / no-go

- **GO (koşullu):** F0 ve F1, bu VPS'te, 3 iş parçacığı ve 8 GiB altında.
- **F2** yalnız §0 G1–G5 ile. Vekil t eşiğin üstünde: gerçek sahne ya sadeleşir ya pilot süresi uzar.
- **NO-GO:** ölçümsüz 1–5 dk üretim, 1080p seri, gözetimsiz kuyruk, VPS'te video difüzyonu, ince ayar, gelirli yayın (ses hakları, dinleme, YouTube kararı kapanmadan).
- **Ev GPU'su (isteğe bağlı, mevcutsa):** aynı `pilot.blend`, `render.py` ve 24 kare (§9.2), ağsız. Aktarım, VRAM, renk eşliği dahil kazanç ölçülürse render oraya taşınır; gerisi VPS'te kalır. Satın alma önerilmez.

**Bilinmeyenler.** Hedefte sn/kare ve tepe bellek; gerçek rigle kalite; TTS dinleme sonuçları; Seslen ve Pocket ses zincirleri; hizalama doğruluğu; ELRA türev izni; Docker/APT reçetesinin hedefte çözülmesi; ağsız MFA; YouTube gelir kararı. Ölçüm uydurulmadı.
