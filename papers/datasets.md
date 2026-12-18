[Selected papers](../README.md#datasets) | [Full bibliography](../README-detailed.md#datasets)

# Datasets and benchmarks

**Last updated: 2026-12-19.**

[Datasets](datasets.md) | [2026](2026.md) | [2025](2025.md) | [2024](2024.md) | [2023](2023.md) | [2022](2022.md) | [2021 and earlier](before-2021.md)

### Common Datasets

- ImageNet [[ILSVRC 2012](https://huggingface.co/datasets/ILSVRC/imagenet-1k)] [[All collections](https://image-net.org/download.php)]
- MS COCO [[Download1](https://cocodataset.org/#download)] [[Download2](https://huggingface.co/datasets/detection-datasets/coco)]
- Cityscapes (street scenes) [[Download](https://www.cityscapes-dataset.com/downloads/)]
- FFHQ (Flickr-Faces-HQ) [[Dataset](https://github.com/NVlabs/ffhq-dataset)]
- LSUN [[Dataset](https://github.com/fyu/lsun)] [[Download1](http://lsun.cs.princeton.edu/2017)] [[Download2](https://hyper.ai/datasets/5675)] [[Download(church)](https://huggingface.co/datasets/tglcourse/lsun_church_train)] [[Download(bedrooms)](https://huggingface.co/datasets/pcuenq/lsun-bedrooms)]
- <a id="painter-datasets"></a>WikiArt (paintings) [[Download1](https://www.kaggle.com/competitions/painter-by-numbers/)] [[Download2](https://huggingface.co/datasets/huggan/wikiart)]
- Horse2Zebra (unpaired image translation) [[Project](https://github.com/junyanz/CycleGAN#datasets)] [[Download](https://efrosgans.eecs.berkeley.edu/cyclegan/datasets/horse2zebra.zip)]
- AFHQv2 [[Dataset](https://github.com/NVlabs/stylegan3#preparing-datasets)] [[Download1](https://www.dropbox.com/scl/fi/0aha0j1yvhjdnr1r86u0g/?rlkey=ji6v8s9tkma1vg87bwowi9v1e&e=1)] [[Download2](https://huggingface.co/datasets/huggan/AFHQv2)]
- Facades (paired image translation) [[Project](https://phillipi.github.io/pix2pix/)] [[Download](https://efrosgans.eecs.berkeley.edu/pix2pix/datasets/facades.tar.gz)]

### Real-world Datasets

BDD100K dataset: [[Download](https://bdd-data.berkeley.edu)] <br>

### Game Datasets

GTA5 dataset: [[Download](https://download.visinf.tu-darmstadt.de/data/from_games/index.html)] <br>
Viper dataset: [[Download](https://playing-for-benchmarks.org)] <br>

### Medical Datasets

BraTS 2018 dataset [[Download1](https://www.med.upenn.edu/sbia/brats2018/)] [[Download2](https://drive.google.com/file/d/1kF0g8fMR5XPQ2FTbutfTQ-hwG_mTqerx/view)] <br>
LDCT-and-Projection-data  dataset [[Download1](https://wiki.cancerimagingarchive.net/pages/viewpage.action?pageId=52758026)] [[Download2](https://drive.google.com/file/d/1kF0g8fMR5XPQ2FTbutfTQ-hwG_mTqerx/view)] <br>
Prostate-MRI-US-Biopsy dataset [[Download1](https://www.cancerimagingarchive.net/collection/prostate-mri-us-biopsy/)] [[Download2](https://drive.google.com/file/d/1kF0g8fMR5XPQ2FTbutfTQ-hwG_mTqerx/view)] <br>

### Style Transfer and Image Editing Benchmarks

- AffectEdit (1,406 edits from five image editors rated for emotional effect and scene preservation, 2026) [[Paper](https://arxiv.org/abs/2612.28798)] <br>
- FakeFlickr (349,613 generated or edited images paired with 31,783 real photographs, 2026) [[Paper](https://arxiv.org/abs/2612.22133)] [[GitHub](https://github.com/marek-lechowicz/fakeflickr-benchmark)] [[Dataset](https://huggingface.co/datasets/marek-lechowicz/FakeFlickr)] <br>
- VPEBench (742 visual prompt editing cases across 17 tasks, 2026) [[Paper](https://arxiv.org/abs/2612.17461)] [[GitHub](https://github.com/Dwell-Jing/vpebench)] [[Dataset](https://huggingface.co/datasets/Whalesjyb/VPEBench)] <br>
- MIRA-Bench (200 images with instance masks and five simultaneous editing instructions per image, 2026) [[Paper](https://arxiv.org/abs/2604.05180)] [[GitHub](https://github.com/ZiqianLiu666/MIRAGE)] <br>
- MTER-Bench (retention of earlier instructions across multiple edits, 2026) [[Paper](https://arxiv.org/abs/2612.17123)] [[GitHub](https://github.com/ZhuJiwei111/Drift-Rehearsal)] <br>
- C³-Edit Bench (1,300 complex editing tasks across four difficulty levels, 2026) [[Paper](https://arxiv.org/abs/2612.16893)] [[GitHub](https://github.com/VisionXLab/C3-Edit)] [[Dataset](https://huggingface.co/datasets/VisionXLab/C3-Edit)] <br>
- ReSwap (tests whether image editing judges distinguish requested and unrequested changes, 2026) [[Paper](https://arxiv.org/abs/2612.16052)] [[Project](https://wannagetacat.github.io/ReSwap/)] [[Dataset](https://huggingface.co/datasets/sihyuun/ReSwap)] <br>
- AnomCraft (mask-free reference-guided anomaly generation, 2026) [[Paper](https://arxiv.org/abs/2612.14961)] [[GitHub](https://github.com/mdswyz/AnomCraft)] <br>
- Lens-Edit-200M (203 million editing pairs for post-training image editors, 2026) [[Paper](https://arxiv.org/abs/2612.05807)] <br>
- ORIE-25K / ORIE-Bench (ordinal references to repeated object instances in image editing, 2026) [[Paper](https://arxiv.org/abs/2612.08699)] <br>
- CalliCanvasBench (347 reference-conditioned full-page Chinese calligraphy generation cases) [[Paper](https://arxiv.org/abs/2612.02117)] <br>
- Mural image restoration benchmark · ICME 2026 [[Paper](https://doi.org/10.1109/icme66108.2026.11791488)] <br>
- ISED (instruction-guided sticker editing) · ICME 2026 [[Paper](https://doi.org/10.1109/icme66108.2026.11791845)] <br>
- DOMINO-Bench (151 real-world editing sequences with photographed outcomes for evaluating physical consistency across turns) [[Paper](https://arxiv.org/abs/2611.39488)] [[Project](https://cmlab-korea.github.io/DOMINO/)] <br>
- LOCO-bench (photographed indoor composites for evaluating spatially varying illumination) [[Paper](https://arxiv.org/abs/2611.39569)] [[Project](https://jinseo.kr/LOCO)] <br>
- PlaySyn-100K and PlayBench (105,724 reference-guided creative editing samples and 2,050 evaluation tasks) [[Paper](https://arxiv.org/abs/2611.40655)] <br>
- SPRITE (491 structurally difficult text-guided image edits) [[Paper](https://arxiv.org/abs/2611.35262)] [[Data](https://huggingface.co/datasets/Oshikaka/SPRITE)] <br>
- LayerBeauty (layered facial makeup for compositional transfer and editing) [[Paper](https://arxiv.org/abs/2611.35956)] [[Project](https://ming053l.github.io/IrisMix/)] <br>
- IntrinsicPairs (paired object-present and object-absent scenes with amodal intrinsic annotations) [[Paper](https://arxiv.org/abs/2611.37846)] [[Project](https://cr-1201.github.io/IntrinsicLayers/)] <br>
- LayoutLoop (multi-round 3D layout-controlled editing with appearance revisits, 2026) [[Paper](https://arxiv.org/abs/2611.33885)] [[Project](https://ykchizs.github.io/layoutrecall.github.io/)] <br>
- LayerFolio (100,377 human-reviewed layered scenes for generation and editing, 2026) [[Paper](https://arxiv.org/abs/2611.30067)] [[Data](https://huggingface.co/datasets/FolioWeaver/LayerFolio)] <br>
- EditSafetyBench (instruction-guided image editing safety, arXiv 2026) [[Paper](https://arxiv.org/abs/2611.26569)] <br>
- ImgEdit and ImgEdit-Bench (NeurIPS 2025) [[Paper](https://papers.neurips.cc/paper_files/paper/2025/hash/bec783f119b969772c35243b1c801090-Abstract-Datasets_and_Benchmarks_Track.html)] <br>
- HQ-Edit (ICLR 2025) [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b639c526a942618f1dba2b7a5fa0bac0-Abstract-Conference.html)] <br>
- KRIS-Bench (NeurIPS 2025) [[Paper](https://papers.neurips.cc/paper_files/paper/2025/hash/e619b285582fb12f4c3de3a507b8b99c-Abstract-Datasets_and_Benchmarks_Track.html)] <br>
- OmniStyle-1M / OmniStyle-150K (CVPR 2025) [[Paper](https://arxiv.org/abs/2505.14028)] [[Project](https://wangyephd.github.io/projects/OmniStyle/cvpr25_omnistyle.html)] [[Download (150K)](https://huggingface.co/datasets/StyleXX/OmniStyle-150k)] <br>
- I2I-Bench (CVPR 2026) [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_I2I-Bench_A_Comprehensive_Benchmark_Suite_for_Image-to-Image_Editing_Models_CVPR_2026_paper.html)] <br>
- EditHF-1M (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/4044)] [[Resource](https://github.com/IntMeGroup/EditHF)] <br>
- GRADE (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/3710)] [[Resource](https://grade-bench.github.io/)] <br>
- OpenImages-Style-600k (ACMMM 2026) [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[Github](https://github.com/fikry102/StyleCom)] <br>
- VeriEdit-Bench (2026) [[Paper](https://arxiv.org/abs/2610.04381)] [[Resource](https://github.com/flare200020/VeriEdit-Bench)] <br>
- HandEdit (NeurIPS 2026) [[Paper](https://openreview.net/forum?id=rd5iXeQ5SH)] [[Project](https://handedit.github.io/)] <br>
- TransEdit-Bench (EMNLP 2026) [[Paper](https://aclanthology.org/2026.emnlp-main.2409/)] <br>
- DeCo-Bench (NeurIPS 2026) [[Paper](https://arxiv.org/abs/2610.39265)] <br>
- LME-Bench (2026) [[Paper](https://arxiv.org/abs/2609.35611)] <br>
- UniREditBench / UniREdit-Data-100K (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/4175)] <br>
- SciFormaData-700K / SciFormaBench-2K (SIGGRAPH Asia 2026) [[Paper](https://arxiv.org/abs/2607.18091)] [[Proceedings](https://doi.org/10.1145/3829340.3842172)] [[Data](https://huggingface.co/datasets/microsoft/SciFormaData-700K)] [[Benchmark](https://huggingface.co/datasets/microsoft/SciFormaBench)] <br>
- Language-based Image Colorization benchmark / Color-Turbo (2025) [[Paper](https://arxiv.org/abs/2503.14974)] [[Github](https://github.com/lyf1212/Color-Turbo)] <br>
- StyleID (SIGGRAPH 2026) [[Paper](https://arxiv.org/abs/2604.21689)] [[Project](https://kwanyun.github.io/StyleID_page/)] <br>
- ChartStyle-100K / ChartStyle-Bench (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/5569)] [[Resource](https://github.com/yuweiyang-anu/ChartStyle)] <br>
- ABACUS (arXiv 2026; accepted at WACV 2027) [[Paper](https://arxiv.org/abs/2610.28316)] [[Resource](https://github.com/CEA-LIST/ABACUS)] <br>
- EVR multi-reference editing dataset (SIGGRAPH Asia 2026) [[Paper](https://arxiv.org/abs/2607.29025)] [[Proceedings](https://doi.org/10.1145/3829340.3842333)] [[Data](https://huggingface.co/datasets/moore12138/EVR_dataset)] <br>
- GIVE-Data / GIVE-Bench (SIGGRAPH Asia 2026) [[Paper](https://arxiv.org/abs/2606.24225)] [[Proceedings](https://doi.org/10.1145/3829340.3842304)] [[Project](https://geometry-instructed-video-editing.github.io/give/)] <br>
- MTEdit / MTEdit-Bench (2026) [[Paper](https://arxiv.org/abs/2610.23751)] <br>
- 3CReal (2026) [[Paper](https://arxiv.org/abs/2610.23297)] [[Project](https://ming053l.github.io/FlashReFocus/)] <br>
- Add-and-Preserve (2026) [[Paper](https://arxiv.org/abs/2611.06741)] [[Data](https://huggingface.co/datasets/Lyricccco/Add-and-Preserve)] <br>
- ControlTile dataset (SIGGRAPH 2026) [[Paper](https://arxiv.org/abs/2606.22945)] [[Data](https://modelscope.cn/datasets/heika94/ctile-dataset)] <br>
- EditJudge-Bench (NeurIPS 2026) [[Paper](https://arxiv.org/abs/2611.12524)] [[Project](https://jenspars.github.io/EditJudge-Bench/)] <br>
- GlyphAtlas-Data-1.5M (2026) [[Paper](https://arxiv.org/abs/2611.20192)] [[Data](https://huggingface.co/datasets/Fr0zencr4nE/GlyphAtlas-Data-1.5M)] <br>
- InfoEdit (EMNLP 2026) [[Paper](https://arxiv.org/abs/2609.33286)] [[Resource](https://infoedit.github.io)] <br>
- LAVAT (TMLR 2026) [[Paper](https://arxiv.org/abs/2611.22645)] [[Project](https://uark-aicv.github.io/REVEAL/)] <br>
- MindView (2026) [[Paper](https://arxiv.org/abs/2610.28622)] [[Project](https://yanbo-23.github.io/MindView/)] <br>
- PhyEditBench (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/5047)] [[Resource](https://github.com/Previsior/PhyEditBench)] <br>
- RealManip-40K / ManipEval (ACMMM 2026) [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[Github](https://github.com/nenhang/PhyEdit)] <br>
- SI-Data (ACMMM 2026) [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[Github](https://github.com/ywxsuperstar/SIEdit)] <br>
- StitchEditBench (NeurIPS 2026) [[Paper](https://arxiv.org/abs/2611.07922)] [[Project](https://guoqincode.github.io/StitchEdit/)] <br>
- StyleJudge human-rating benchmark (ICVGIP 2026) [[Paper](https://arxiv.org/abs/2611.19475)] [[Github](https://github.com/tomoeOOseven/StyleJudge)] <br>
- WaveBench (NeurIPS 2026) [[Paper](https://arxiv.org/abs/2611.15617)] [[Github](https://github.com/PinkYearwww/WaveletLoRA)] <br>
- YANAMI-400K / YANAMI-Bench (2026) [[Paper](https://arxiv.org/abs/2611.05280)] [[Project](https://rowletqwq.github.io/YANAMI)] <br>
- ASTRA-Data / ASTRA-Score (2026) [[Paper](https://arxiv.org/abs/2610.10003)] <br>
- CE-Bench (2026) [[Paper](https://arxiv.org/abs/2610.18819)] <br>
- CropWeed-EditBench (2026) [[Paper](https://arxiv.org/abs/2611.19076)] <br>
- DecoDataset / DecoBench (DecoEdit) (2026) [[Paper](https://arxiv.org/abs/2611.19121)] <br>
- EditJudgeBias (2026) [[Paper](https://arxiv.org/abs/2610.01670)] <br>
- LayerEditor-100K (2026) [[Paper](https://arxiv.org/abs/2610.24738)] <br>
- P2P-Data / P2P-Bench (2026) [[Paper](https://arxiv.org/abs/2611.09387)] <br>
- RCEdit-500K (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/5946)] <br>
- RigIT-Synth / RigIT-CAO (SIGGRAPH Asia 2026) [[Paper](https://rigit-project.github.io/static/pdfs/RigIt.pdf)] [[Proceedings](https://doi.org/10.1145/3829340.3842367)] [[Data (Synth)](https://huggingface.co/datasets/ayankashyap/RigIT-Synth)] [[Data (CAO)](https://huggingface.co/datasets/ayankashyap/RigIT-CAO)] <br>
- ScribbleEdit (2026) [[Paper](https://arxiv.org/abs/2610.09382)] <br>
- SlideBench (2026) [[Paper](https://arxiv.org/abs/2610.14253)] <br>
- STE25K (SIGGRAPH Asia 2026) [[Paper](https://arxiv.org/abs/2611.17733)] [[Proceedings](https://doi.org/10.1145/3829340.3842375)] <br>
- Transform-360K (2026) [[Paper](https://arxiv.org/abs/2610.34333)] <br>
- V-CAPE (2026) [[Paper](https://arxiv.org/abs/2610.38611)] <br>
- WeEdit (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/4337)] <br>
- WeGenEditBench (2026) [[Paper](https://arxiv.org/abs/2610.41210)] <br>
- RSPD human-preference benchmark (arXiv 2026; accepted at WACV 2027) [[Paper](https://arxiv.org/abs/2611.21816)] [[Github](https://github.com/pubgeo/rspd)] Benchmark images are pending release. <br>
- LUTBench (2026) [[Paper](https://arxiv.org/abs/2611.23113)] [[Repository](https://github.com/LouckXu/LUTBench)] Code and data are not yet released. <br>

### Video Editing and Stylization Benchmarks

- StereoBench-100 (100 stereo clips with ground-truth right views and visibility masks, 2026) [[Paper](https://arxiv.org/abs/2612.28176)] [[GitHub](https://github.com/MindVision-AI/GeoSVS)] <br>
- TeleMatte (950 synthetic video call clips with per-frame alpha mattes, 2026) [[Paper](https://arxiv.org/abs/2612.27925)] <br>
- AVENUE (1,291 source clips and 7,957 audio, video and joint editing instructions, 2026) [[Paper](https://neurips.cc/virtual/2026/poster/138887)] <br>
- CoW-Bench (140 real videos covering seven classes of physical consequences, 2026) [[Paper](https://arxiv.org/abs/2612.26047)] [[GitHub](https://github.com/SpXace/Chain-of-World)] [[Dataset](https://huggingface.co/datasets/SpXace/CoW-Bench)] <br>
- NoSeam (matched source videos for evaluating detection of paste-back and whole-frame person edits, 2026) [[Paper](https://arxiv.org/abs/2612.22751)] [[Project](https://yanan-wang-cs.github.io/NoSeam/)] [[GitHub](https://github.com/Yanan-Wang-cs/NoSeam)] <br>
- UE-Edit-410K (410,445 instruction-guided video editing triplets rendered in Unreal Engine, 2026) [[Paper](https://arxiv.org/abs/2612.21694)] [[Project](https://cuc-mipg.github.io/UE-Edit.github.io/)] <br>
- EraseKeep-Bench (1,200 paired variants for video erasure and preservation across six tasks and nine languages, 2026) [[Paper](https://arxiv.org/abs/2612.20776)] <br>
- MTVEdit-Bench (2,375 annotated edits across 350 multi-turn video editing chains, 2026) [[Paper](https://arxiv.org/abs/2612.20174)] [[Project](https://mtvedit-bench.github.io/)] <br>
- PCVE-RigidBench (paired source and counterfactual videos with physical ground truth, 2026) [[Paper](https://arxiv.org/abs/2609.35134)] [[GitHub](https://github.com/Hammour-steak/VideoPhysEdit)] <br>
- WearAct-Bench (garment fidelity, long-term consistency and human–garment interaction, 2026) [[Paper](https://arxiv.org/abs/2612.13700)] [[Dataset](https://huggingface.co/datasets/TaobaoTmall-AlgorithmProducts/WearAct-Bench)] <br>
- MSESpace (560 human-verified source videos and instructions for editing across shots, 2026) [[Paper](https://arxiv.org/abs/2612.10998)] <br>
- AVANT-Bench (joint audio–video editing tasks and cross-modal consistency, 2026) [[Paper](https://arxiv.org/abs/2612.08199)] [[Project](https://kkwenz.github.io/AVANT/)] <br>
- Video colorization and color propagation benchmark (153 real-world scenes and comparisons of 13 methods, 2026) [[Paper](https://arxiv.org/abs/2612.02608)] [[Project](https://videoprocessing.ai/benchmarks/video-colorization.html)] <br>
- RefVideo-6M (5 million video editing samples and 1 million image editing samples, accepted at AAAI 2027) [[Paper](https://arxiv.org/abs/2608.26101)] [[Dataset](https://huggingface.co/datasets/RefVideo6M/RefVideo6M)] <br>
- IsaacWave (49.6 hours of paired audiovisual simulations with and without an interacting object) [[Paper](https://arxiv.org/abs/2612.00215)] [[Dataset](https://huggingface.co/datasets/ZijunCui/IsaacWave)] <br>
- TriAct-Bench (video object insertion with interactions and reactions from the surrounding scene) [[Paper](https://arxiv.org/abs/2612.00393)] <br>
- SmartEraser-Bench (1,000 synthetic and 100 real-world videos for overlay removal) [[Paper](https://arxiv.org/abs/2611.38788)] <br>
- VMEBench (instruction-based human motion editing in real videos) [[Paper](https://arxiv.org/abs/2611.40463)] [[Project](https://szy-young.github.io/vmedit)] <br>
- ChatVE-Bench (144 multi-turn video editing sessions) [[Paper](https://arxiv.org/abs/2611.35928)] [[Project](https://jiayizhanga.github.io/VideoBanana)] <br>
- HumanCtrl-Bench (606 human-centric audiovisual generation and editing cases) [[Paper](https://arxiv.org/abs/2611.36824)] <br>
- ProxyVerse-15K (14,923 video clips with editable 3D proxies) [[Paper](https://arxiv.org/abs/2611.36315)] [[Project](https://garfield-kh.github.io/ProxyVerse-15K/)] <br>
- PhyCoVE (physical counterfactual edits with paired target videos, 2026) [[Paper](https://arxiv.org/abs/2611.29184)] [[Data](https://huggingface.co/datasets/ccmoony/PhyCoVE)] <br>
- OmniEdit-Bench (2026) [[Paper](https://arxiv.org/abs/2608.05049)] [[Data](https://huggingface.co/datasets/OmniEdit-Bench/OmniEdit-Bench)] <br>
- MoviEdit-Bench (2026) [[Paper](https://arxiv.org/abs/2611.02737)] [[Project](https://multi-shot-edit.github.io/)] <br>
- CineCraft-120K (2026) [[Paper](https://arxiv.org/abs/2611.00899)] [[Data](https://huggingface.co/datasets/Anna-SY/CineCraft-120K)] <br>
- LociArt-100K / LociArt Benchmark (2026) [[Paper](https://arxiv.org/abs/2610.36456)] [[Project](https://higherhu.github.io/lociart/)] <br>
- AVE-Dataset (2026) [[Paper](https://arxiv.org/abs/2610.27947)] <br>

### Image Restoration Benchmarks

- AVT-VQDB-UHD-1-VSR and AVT-VSR-2 (two subjective video quality datasets for super-resolution, 2026) [[Paper](https://arxiv.org/abs/2612.25423)] [[GitHub](https://github.com/Telecommunication-Telemedia-Assessment/AVT-VQDB-UHD-1-VSR)] [[GitHub](https://github.com/Telecommunication-Telemedia-Assessment/AVT-VSR-2)] <br>
- MovieID (reference-guided face video restoration and identity preservation, 2026) [[Paper](https://arxiv.org/abs/2612.20866)] <br>
- RealHDR-Bench (340 damaged historical document crops, AAAI 2027 (accepted)) [[Paper](https://arxiv.org/abs/2612.17201)] [[GitHub](https://github.com/hehuiguo/RealHDR)] <br>
- CCSR (over 11,000 aligned shadow and shadow-free aerial image pairs, AAAI 2027 (accepted)) [[Paper](https://arxiv.org/abs/2612.14367)] <br>
- BlurScope (rendered motion-blur exposures with matched sharp targets) [[Paper](https://arxiv.org/abs/2612.00266)] <br>
- CodedHDR (27 coded RAW videos for evaluating single-shot HDR reconstruction) [[Paper](https://arxiv.org/abs/2612.00855)] [[GitHub](https://github.com/Prsteps/CodedHDR)] <br>

### Virtual Try-On Benchmarks

- Body-Fitting DressCode (body-proxy supervision for upper-, lower-, and full-body try-on, 2026) [[Paper](https://arxiv.org/abs/2611.30203)] <br>
- OpenVTON-Bench (NeurIPS 2026) [[Paper](https://arxiv.org/abs/2601.22725)] [[Github](https://github.com/RenxingIntelligence/OpenVTON-Bench)] <br>
- TripVVT (ECCV 2026) [[Paper](https://arxiv.org/abs/2604.27958)] <br>
- MVShoes / MVShoes-clean (NeurIPS 2025) [[Paper](https://arxiv.org/abs/2610.18325)] [[Resource](https://colorful-liyu.github.io/ShoeFit/)] <br>
- VTONQA (ACMMM 2026) [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[Data](https://huggingface.co/datasets/weixiny0408/vtonqa)] <br>
- VTON-QBench (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/5449)] [[Resource](https://github.com/litelightlite/VTON-IQA)] <br>
- OmniView (ACMMM 2026) [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[Project](https://boomvvt.github.io/boomvvt)] <br>
- VTEdit-Bench (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/3764)] <br>
- CURVTON-205K (arXiv 2026; accepted at WACV 2027) [[Paper](https://arxiv.org/abs/2611.24042)] [[Project](https://curvton2.github.io/curvton/)] [[Data](https://huggingface.co/datasets/curvton2/curvton2)] <br>
- Fit4Men (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/4018)] [[Resource](https://github.com/tiny-smart/FitControler)] <br>
- LVTON (ECCV 2026) [[Paper](https://eccv.ecva.net/virtual/2026/poster/4142)] <br>

### Virtual Staining and Medical Editing Benchmarks

- DynaCell (NeurIPS 2026) [[Paper](https://arxiv.org/abs/2611.02324)] [[Project](https://biohub.github.io/dynacell/)] <br>
- Med-Banana-80K (Findings of EMNLP 2026) [[Paper](https://aclanthology.org/2026.findings-emnlp.1260/)] <br>
- BRIDGE (2026; dataset release forthcoming) [[Paper](https://arxiv.org/abs/2611.13883)] [[Documentation](https://github.com/JAMielcarz/BRIDGE-dataset)] <br>

[Back to selected papers](../README.md#datasets) | [Back to full bibliography](../README-detailed.md#datasets)
