## 최종 결정
- 방법: AI Model, [Vits](https://github.com/jaywalnut310/vits)
- 사유: AIHub에서 아나운서 데이터로 사전 학습한 모델을 제공함.
- 코덱: H.264, 1080p, 

## 용어 정리
- TTS(Text To Speech)
  - 텍스트를 음성으로 변환함.
- SST(Speech To Text)
  - 음성을 텍스트로 변환함.
- RVC(Retrieval-based Voice Conversion)
  - 화자의 억양과 특성을 보존하면서 음성 간 변환을 수행하는 AI Model
- Vocoder
  - 목소리 부호화?

## 구현 후보

### SaaS
- [TypeCast](https://typecast.ai/)
- [ElevenLabs](https://elevenlabs.io/)
- [AWS/Polly](https://aws.amazon.com/ko/polly/)
- [Google/TTS](https://cloud.google.com/text-to-speech?hl=ko)
- [Naver/Clova Voice](https://www.ncloud.com/product/aiService/clovaVoice)


아나운서 컨셉은 Typecast가 가장 자연스러운 목소리가 생성되는 것 같음.


### AI
- [Vits](https://github.com/jaywalnut310/vits)
- [Vits2](https://github.com/p0p4k/vits2_pytorch)
- [GPT-SoVits](https://github.com/RVC-Boss/GPT-SoVITS)
- [Bert-Vits2](https://github.com/fishaudio/Bert-VITS2)
- [OpenVoice](https://github.com/myshell-ai/OpenVoice)
- [xTTS](https://huggingface.co/coqui/XTTS-v2)
- [FishSpeech](https://github.com/fishaudio/fish-speech)
- [Nvidia/Tacotron2](https://github.com/NVIDIA/tacotron2)
- [Mozilla/TTS](https://github.com/mozilla/TTS)


#### DataSet
- [AIHub/뉴스 대본 및 앵커 음성 데이터 ](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&dataSetSn=71557)
  - 7개 분야에 대한 뉴스 기사 대본(정치, 경제, 사회, 문화, 국제, 지역, 스포츠, IT)
  - 전/현직 아나운서, 아나운서 교육생 86명, 1,132시간
- [Kaggle/KSS](https://www.kaggle.com/datasets/bryanpark/korean-single-speaker-speech-dataset/data)
  - 전문 여성 성우, 약 12시간, 12853개, 44100Hz Sample 

### 참고 자료
- [Vits API](https://github.com/Artrajz/vits-simple-api)