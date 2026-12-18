# Kagan-Bilge

**Built with Bilge — https://bilge.gov.tr/license**

TÜBİTAK BİLGEM'in açık Bilge modellerinden türetilmiş, kendi bilgisayarınızda çalıştırabileceğiniz Türkçe modeller:
**Türkçe düşünen** bir sohbet modeli ve bir metin embedding modelinin GGUF dönüşümü. Ağırlıklar ve ayrıntılı model
kartları Hugging Face'tedir; bu depo yalnızca tanıtım içindir.

Bunlar bağımsız çalışmalardır; TÜBİTAK BİLGEM'in resmî modelleri değildir.

## Modeller

| Model | İçerik | Boyut |
|---|---|---:|
| [Kagan-Bilge-9B-GGUF](https://huggingface.co/salihyesil59/Kagan-Bilge-9B-GGUF) | GGUF kuantizasyonları (llama.cpp, Ollama, LM Studio): Q8_0, Q4_K_M, IQ4_XS, IQ3_XXS | 3.7–9.6 GB |
| [Kagan-Bilge-9B](https://huggingface.co/salihyesil59/Kagan-Bilge-9B) | Birleştirilmiş model (safetensors, bf16) | 18.1 GB |
| [Kagan-Bilge-9B-LoRA](https://huggingface.co/salihyesil59/Kagan-Bilge-9B-LoRA) | LoRA adaptörü (PEFT, r=64) | |
| [Kagan-Bilge-embedding-1B-GGUF](https://huggingface.co/salihyesil59/Kagan-Bilge-embedding-1B-GGUF) | Embedding modelinin GGUF dönüşümü: BF16, Q8_0, Q4_0 | 0.8–2.5 GB |

Eğitim için ürettiğimiz 2569 konuşma da yayında:
[Qwen4-Turkce-Sentetik](https://huggingface.co/datasets/salihyesil59/Qwen4-Turkce-Sentetik).

## Uygulama

Modelleri kurulumla uğraşmadan denemek için: [Bilge Kağan](https://github.com/salihyesil59/bilge-kagan-app), Windows
10/11'de çalışan Türkçe masaüstü asistanı. Belgelerinizde ve web'de arar, kaynağını gösterir; donanımınıza uygun modeli
kendisi seçip indirir. [Son sürümü indirin](https://github.com/salihyesil59/bilge-kagan-app/releases/latest).

## Kagan-Bilge-9B

[BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) üzerinde LoRA ile eğitildi
(SFT → RFT → DPO). Her cevaba Türkçe düşünerek başlar; cevap kullanıcının dilindedir. OpenAI uyumlu araç çağırmayı
destekler.

```bash
llama-server -hf salihyesil59/Kagan-Bilge-9B-GGUF:IQ4_XS --jinja --temp 0.8 --top-p 0.95 --presence-penalty 1.0 --repeat-penalty 1.0
```

Tekrar cezası kullanmayın (`repeat_penalty` = 1.0): ceza, düşünmeyi kapatan `</think>` etiketini bastırır ve cevabı
bozar. Ollama ve LM Studio'da varsayılan 1.1 olabilir.

| Değerlendirme (doğruluk %) | Bilge-9B-base (few-shot) | Kagan-Bilge-9B |
|---|---:|---:|
| GSM8K-TR | 37.8 | 70.0 |
| TurkishMMLU | 20.9 | 49.4 |
| Türkçe talimat takibi (60 örnek) | 31.7 | 83.3 |
| Yabancı dilde sorular (40 örnek) | 40.0 | 90.0 |
| Araç kararı | 21.8 | 61.0 |

Soru başına 2 örnek, `temperature 0.8`, `presence_penalty 1.0`, en çok 8192 token. Eğitim verisi, ara aşamaların
sonuçları ve ölçüm ayrıntıları [model kartındadır](https://huggingface.co/salihyesil59/Kagan-Bilge-9B).

**Bilinen sınırlar:** eksik bilgide soru sormak yerine aracı çağırabilir, aynı çağrıyı tekrarlayabilir ve açık uçlu
cevaplarda yanlış ayrıntı verebilir. Geri alınamaz işlem yapan araçlarda kullanıcıdan onay alın.

## Kagan-Bilge-embedding-1B

[BILGEM-AI/Bilge-embedding-1B](https://huggingface.co/BILGEM-AI/Bilge-embedding-1B) modelinin llama.cpp için
dönüşümüdür; ağırlıklar yeniden eğitilmedi. Vektör boyutu 2048. Ölçülen metinlerde Q8_0 dosyasının asıl modelle
en düşük kosinüs benzerliği 0.9998'dir.

```bash
llama-server -hf salihyesil59/Kagan-Bilge-embedding-1B-GGUF:Q8_0 --embedding -c 8192
```

Aramada sorgulara görev yönergesi eklenir, belgelere eklenmez; önekler
[model kartındadır](https://huggingface.co/salihyesil59/Kagan-Bilge-embedding-1B-GGUF).

## Gereksinim

GGUF dosyaları, Bilge ön tokenizer desteğini içeren bir llama.cpp sürümü ister
([PR #34408](https://github.com/ggml-org/llama.cpp/pull/34408), 11 Aralık 2026). Ollama ve LM Studio'nun da bu desteği
içeren bir sürümü gerekir.

## Lisans

Modeller, BILGEM-AI modellerinin türevidir ve **Bilge Community License 1.0** şartlarına tabidir:
[LICENSE.md](LICENSE.md) · https://bilge.gov.tr/license
