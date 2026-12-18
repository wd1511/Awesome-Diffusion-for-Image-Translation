[Selected papers](README.md) | **Full bibliography**

# Diffusion for Image-to-Image Translation [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/wd1511/Awesome-Diffusion-for-Image-Translation)

The complete bibliography of diffusion and flow models for image translation, editing, and style transfer. **Last updated: 2026-12-19.**

[Datasets](#datasets) | [2026](#2026) | [2025](#2025) | [2024](#2024) | [2023](#2023) | [2022](#2022) | [2021 and earlier](#2021-and-earlier)

## Datasets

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

[Browse all datasets →](papers/datasets.md)

## 2026

**AffectEdit: What Should an Affective Image Editing Metric Measure?** <br>
*Kilichbek Haydarov, Digbalay Bose, Sanjoy Chowdhury, Sayan Nag, Mohamed Elhoseiny.* <br>
**Image Editing / Evaluation**, King Abdullah University of Science and Technology & Adobe & University of Maryland, College Park <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.28798)] <br>

**Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing** <br>
*Miso Park, Boseok Jang, Bushin Choi, Yong-Goo Shin.* <br>
**Image Dehazing**, Korea University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.28660)] <br>

**Seeing Around Occlusions: Steering Video Diffusion with Geometric Anchors for Training-Free Stereo Video Synthesis** <br>
*Yu Jiang, Xiaoyan Li, Chaofeng Chen.* <br>
**Stereo Video Synthesis**, Wuhan University & Beijing University of Technology & Institute for Math and AI, Wuhan <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.28176)] [[GitHub](https://github.com/MindVision-AI/GeoSVS)] <br>

**Latent Diffusion with a Detail Prior for Continuous Remote Sensing Super-Resolution** <br>
*Yunan Liu, Yueming Hu, Man Wu, Chen Li, Hao Yang, Lu Wang.* <br>
**Remote Sensing Image Super-Resolution**, Hainan University & Hainan Provincial Engineering Research Center for Spatial Data Application <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.27968)] <br>

**TeleMatte: Synthesizing Video Matting Data for Background Replacement in Video Calls** <br>
*Prakrut Patel, Ryan Krasinski, Haoze Li, Katie Sugg, Shikha Vyas, Shreya Ravi, Mengnan Wang, Miao Song, Roni Sengupta.* <br>
**Video Matting / Dataset**, University of North Carolina at Chapel Hill & Lenovo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.27925)] <br>

**What Limits Few-Step Diffusion Bridge Sampling?** <br>
*Sankarshana Venugopal, Mohammad Mostafavi, Jonghyun Choi.* <br>
**Base I2I Translation**, Seoul National University <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.27924)] <br>

**Comparing Blind Restoration and Image-to-Video Generation for Identity Verification under Face Degradation** <br>
*Yen Nguyen Thi, Huyen Dao Thi, Hieu Vu Dinh, Cong Tran, Nam Vu Hoai, Hassan Ugail.* <br>
**Face Restoration / Evaluation**, Posts and Telecommunications Institute of Technology & University of Bradford <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.26883)] [[GitHub](https://github.com/Yin-nt/identity-preservation-evaluation)] <br>

**PromptRoute: Routing Different Image Customization Tasks in a Unified Model via Simple Prompts** <br>
*Shiwen Zhang.* <br>
**Image Style Transfer / Customization**, StyleEMP.ai <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.26844)] [[GitHub](https://github.com/witcherofresearch/PromptRoute)] <br>

**SPIN: Image Immunization Against Diffusion Editing via Single-Step Projection in Stochastic Neighborhoods** <br>
*Fengming Gu, Jie Zhang, Zhongqi Wang, Qiankun Li, Shiguang Shan, Xilin Chen.* <br>
**Image Editing / Robustness**, University of Chinese Academy of Sciences & Institute of Computing Technology, Chinese Academy of Sciences & Imperial College London <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.06334)] <br>

**CFDiffusion: Toward Consistent and Faithful Human Image Animation with Diffusion Models** <br>
*Haoyu Zhao, Haoran Chen, Jiaxi Gu, Qingping Zheng, Zhongang Qi, Yeying Jin, Zuxuan Wu, Yu-Gang Jiang.* <br>
**Human Image Animation**, Fudan University & Tencent & Xiamen University & vivo <br>
IEEE Transactions on Image Processing 2026. [[Journal](https://doi.org/10.1109/tip.2026.3762969)] <br>

**Spatial-Temporal Adaptive Forward Attention Control for training-free diffusion style transfer** <br>
*Yaqian Wang, Shuxu Jing.* <br>
**Image Style Transfer** <br>
Computers & Graphics 2026. [[Journal](https://doi.org/10.1016/j.cag.2026.104815)] <br>

**Aurora: Unified Video Editing with a Tool-Using Agent** <br>
*Yongsheng Yu, Ziyun Zeng, Zhiyuan Xiao, Zhenghong Zhou, Hang Hua, Wei Xiong, Jiebo Luo.* <br>
**Video Editing** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/149555)] <br>

**CoVisIT: Cross-modal Prior Guided Diffusion Model for Visible-to-Infrared Image Translation** <br>
*Linfeng Tang, Tong Hu, Hao Zhang, Zizhuo Li, Han Xu, Zhenfeng Shao, Jiayi Ma.* <br>
**Visible-to-Infrared Image Translation** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/152458)] <br>

**Beyond Single-Shot Conditioning: Test-Time Condition Refinement for Diffusion-Based Image Restoration** <br>
*Aiping Zhang, Jiangang Wang, Shangquan Sun, Yuning Cui, Fan Li, Renjing Pei, Wenqi Ren, Xiaochun Cao.* <br>
**Image Restoration** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/153799)] <br>

**PRISM: Prior Rectification and Uncertainty-Aware Structure Modeling for Diffusion-Based Text Image Super-Resolution** <br>
*Zihang Xu, Xiaoyang Liu, Zheng Chen, Yulun Zhang, Xiaokang Yang.* <br>
**Scene Text Image Super-Resolution** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/151894)] <br>

**FEAD: Fine-Grained Epipolar Attention Diffusion for Large-Disparity Light Field Spatial Super-Resolution** <br>
*Wenbin Wang, Youfang Lin, Gao Chen, Shuo Zhang.* <br>
**Light Field Super-Resolution** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/152855)] <br>

**When Latents Forget Pixels: Restoring Fidelity in Diffusion Transformer Super-Resolution** <br>
*Yu Shi, Yuyao Zhang, Yu-Wing Tai.* <br>
**Image Super-Resolution** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/155544)] <br>

**Everything at Every Scale: Scale-Invariant Diffusion with Continuous Super-Resolution** <br>
*Jessie Chen, Zhuo Chen, Archer Wang, Jeff Gore, Bill Freeman, Congyue Deng, Marin Soljacic.* <br>
**Image Super-Resolution** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/150103)] <br>

**AVENUE: Audio-Video Editing Understanding and Evaluation** <br>
*Hayeon Kim, Yoojin Jang, Jaejun Yoo.* <br>
**Audio-Visual Editing / Evaluation** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/138887)] <br>

**Vera: A Layered Diffusion Model for Content-Preserving Video Editing** <br>
*Hongkai Zheng, Ta-Ying Cheng, Benjamin Klein, Yisong Yue, Zhuoning Yuan.* <br>
**Video Editing** <br>
TMLR 2026. [[Paper](https://openreview.net/forum?id=aDJRKLtUeQ)] <br>

**Faithful Image Editing via Degraded Representations** <br>
*Shahin Hakemi, Naveed Akhtar, Ghulam Mubashar Hassan, Ajmal Saeed Mian.* <br>
**Image Editing** <br>
TMLR 2026. [[Paper](https://openreview.net/forum?id=U2fY7u10QY)] <br>

**Efficient Image Restoration with State-Dependent Forward Diffusion** <br>
*Ziwei Luo, Fredrik K. Gustafsson, Jens Sjölund, Thomas B. Schön.* <br>
**Image Restoration** <br>
TMLR 2026. [[Paper](https://openreview.net/forum?id=Eq9k6Va3hY)] <br>

**Adaptive multi-frame sampling for consistent zero-shot text-to-video editing** <br>
*Thérèse Tisseau des Escotais, Clément Rambour, Bertrand Leroy, Arnaud Breloy.* <br>
**Video Editing** <br>
TMLR 2026. [[Paper](https://openreview.net/forum?id=vcZ6qdbADL)] <br>

**Discontinuity-Preserving Image Super-Resolution using MRF-Regularized One-Step Diffusion** <br>
*Sanchar Palit, Subhasis Chaudhuri, Biplab Banerjee.* <br>
**Image Super-Resolution** <br>
TMLR 2026. [[Paper](https://openreview.net/forum?id=CLrWXyyL5c)] <br>

**Complex-Edit: CoT-Like Instruction Generation for Complexity-Controllable Image Editing Benchmark** <br>
*Siwei Yang, Mude Hui, Bingchen Zhao, Yuyin Zhou, Nataniel Ruiz, Cihang Xie.* <br>
**Image Editing / Evaluation** <br>
TMLR 2026. [[Paper](https://openreview.net/forum?id=lL1JR6dxG8)] <br>

**GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography** <br>
*Kunchong Shi, Jing Zhang.* <br>
**Semantic Typography / Glyph Editing**, East China University of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.26518)] [[GitHub](https://github.com/JingVIPLab/GlyphTune)] <br>

**Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing** <br>
*Junsong Zhang, Ziyang Wang, Zhijie Shen, Yinxi He, Chunyu Lin, Lang Nie, Rongxin Xu, Tao Hu, Huaida Liu, Kang Liao.* <br>
**Panoramic Image Editing**, Beijing Jiaotong University & Chongqing University of Posts and Telecommunications & DJI & Nanyang Technological University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.26249)] [[Project](https://oceanwzy.github.io/Lorikeet/)] <br>

**Chain-of-World: Video Editing Where the World Follows the Laws of Physics** <br>
*Zikang Wang, Zhao Wang, Zhengtao Wu, Zihao Pan, Zhengrong Yue, Xiangyu Zeng, Wei Li, Bo Zheng, Yali Wang, Mengting Chen.* <br>
**Video Editing**, Shanghai Jiao Tong University & Alibaba & Sun Yat-sen University & Nanjing University & MMLab, SIAT <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.26047)] [[GitHub](https://github.com/SpXace/Chain-of-World)] [[Dataset](https://huggingface.co/datasets/SpXace/CoW-Bench)] <br>

**CMDiff: Cross Modality Guidance for Guided Thermal Super-Resolution with Diffusion Models** <br>
*Jiangcong Xu, Hui Li, Chunyang Cheng, Zhongwei Shen, Xiaoqing Luo, Gulimila Kezierbieke, Xiaoning Song, Xiaojun Wu.* <br>
**Thermal Image Super-Resolution**, Jiangnan University & Suzhou University of Science and Technology & Xinjiang Agricultural University <br>
IJCNN 2026. [[PDF](https://arxiv.org/abs/2612.25995)] [[DOI](https://doi.org/10.1109/IJCNN69854.2026.11728971)] [[GitHub](https://github.com/xjcong404/CMDiff)] <br>

**Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity** <br>
*Yifan Cai, Ting Hu, Zhe Li, Jinchao Feng, Xiaobin Zhao, Nanrun Zhou, Ran Tao.* <br>
**Hyperspectral Image Restoration** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.25868)] <br>

**Demand-Aware Mixed Resolution Diffusion for Scene Text Image Restoration** <br>
*Hanxing Chi, Zhenyao Wu, Xinyi Wu, Yu Wang, Song Wang, Congchao Zhu.* <br>
**Scene Text Image Restoration** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.25817)] <br>

**Realigning Generative Priors for Mismatched Inverse Problems** <br>
*Timofey Efimov, Aswin C. Sankaranarayanan.* <br>
**Image Reconstruction / Inverse Problems**, Carnegie Mellon University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.25626)] <br>

**Geometry-Conditioned Post-Training: Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems** <br>
*Xin Zhao, Nico Scherf, Robert Trampel, Kerrin J. Pine, Nikolaus Weiskopf.* <br>
**Image Reconstruction / Inverse Problems**, Max Planck Institute for Human Cognitive and Brain Sciences <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.25473)] [[GitHub](https://github.com/TtoastXin/geometry-conditioned-post-training)] <br>

**Can We Rely On Visual Quality Models When Assessing Video Super-Resolution Methods? Two Subjective Datasets and a Cross-Dataset Benchmark** <br>
*Benjamin Herb, Steve Göring, Alexander Raake, Rakesh Rao Ramachandra Rao.* <br>
**Video Super-Resolution / Evaluation**, RWTH Aachen University & Technische Universität Ilmenau <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.25423)] [[GitHub](https://github.com/Telecommunication-Telemedia-Assessment/AVT-VQDB-UHD-1-VSR)] [[GitHub](https://github.com/Telecommunication-Telemedia-Assessment/AVT-VSR-2)] <br>

**IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing** <br>
*Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh, Trung Bui, Branislav Kveton, Yong Jae Lee, Mohit Bansal.* <br>
**Video Editing**, Adobe Research & University of North Carolina at Chapel Hill <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.25016)] [[Project](https://idedit-adobe.github.io/)] <br>

**Let It Beat with EchoCVDiff: Cross-View Generation of Full-Cycle Echocardiographic Videos from an Arbitrary Frame** <br>
*Ruoyu Wang, Wenqi Ren, Yuning Cui, Xiaorui Luo, Xintong Liu, Shirui Luo, Linchao Zhang.* <br>
**Cross-View Medical Video Synthesis** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.24597)] <br>

**Image Quality Improvement based on the Variance of Diffusion Restoration Models : an Application to SAR and Medical Ultrasound Imagery** <br>
*Yuxin Zhang, Clément Huneau, Jérôme Idier, Diana Mateus.* <br>
**Image Restoration / Despeckling**, Nantes Université & École Centrale de Nantes & CNRS <br>
Signal Processing (May 2027 issue). [[PDF](https://arxiv.org/abs/2612.24563)] [[DOI](https://doi.org/10.1016/j.sigpro.2026.111070)] [[GitHub](https://github.com/Yuxin-Zhang-Jasmine/DiffusionDespeckle_US_SAR)] <br>

**GaMEnhancer: Efficient Diffusion-Based Continuous Space-Time Video Super-Resolution with Content-Adaptive Gaussian Modeling** <br>
*Shuoyan Wei, Feng Li, Man Liu, Zeyu Xiao, Huihui Bai, Xinchao Wang.* <br>
**Video Super-Resolution**, Beijing Jiaotong University & Hefei University of Technology & Anhui University & National University of Singapore <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.24557)] [[Project](https://w-shuoyan.github.io/GaMEnhancer/)] <br>

**Beyond Structural Preservation: Semantic Representation Alignment for Adversarially Robust Diffusion Image Editing** <br>
*Zhenbang Peng, Jianqi Chen, Jinxi Ye, Zhenwei Shi, Zhengxia Zou.* <br>
**Image Editing / Robustness** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.24065)] <br>

**ReScene: Editable Cinematic Transfer from a Reference Scene** <br>
*Seunghyun Shin, Sangeyl Lee, Seungho Park, Wooseok Jeon, Hae-Gon Jeon.* <br>
**Video Editing / Cinematic Transfer**, GIST & Yonsei University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.23980)] [[Project](https://seunghyuns98.github.io/ReScene)] <br>

**ReliMVTON: Multi-View Virtual Try-On via Target-Conditioned View Reliability** <br>
*Quyen Nguyen Duc, Phuong Dam, Minh Son Hoang, Trung Xuan Pham, Daeyoung Kim.* <br>
**Virtual Try-On**, KAIST <br>
WACV 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.23853)] <br>

**TerraZoom-RAE: Arbitrary-Scale Super-Resolution of Sentinel-2 Imagery with Representation Autoencoders** <br>
*Pranav Asthana, Elizabeth Mary Hou, Matthias Zwicker.* <br>
**Remote Sensing Image Super-Resolution**, Systems & Technology Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.23633)] [[Project](https://terrazoom-rae.github.io/)] <br>

**Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution** <br>
*Jiaqi Guo, Mingzhen Li, Haohong Wang, Aggelos K. Katsaggelos.* <br>
**Video Super-Resolution**, Northwestern University & TCL <br>
NeurIPS 2026 (accepted poster). [[PDF](https://arxiv.org/abs/2612.23313)] [[Poster](https://neurips.cc/virtual/2026/poster/150084)] [[GitHub](https://github.com/GuoJiaqi-1020/MetaVSR)] <br>

**NoSeam: Exposing a Detection Gap in Whole-Frame Person Editing** <br>
*Yanan Wang, Tianyi Wang, Shengcai Liao, Guangyi Liu, Khaled Shuaib, Xiaodan Liang.* <br>
**Video Editing / Evaluation**, Mohamed bin Zayed University of Artificial Intelligence <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.22751)] [[Project](https://yanan-wang-cs.github.io/NoSeam/)] [[GitHub](https://github.com/Yanan-Wang-cs/NoSeam)] <br>

**FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting** <br>
*Marek Lechowicz, Jacek Mańdziuk.* <br>
**Image Inpainting / Evaluation** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.22133)] [[GitHub](https://github.com/marek-lechowicz/fakeflickr-benchmark)] [[Dataset](https://huggingface.co/datasets/marek-lechowicz/FakeFlickr)] <br>

**Countering Unauthorized Inpainting: Generating Unlearnable Examples Against Personalized Diffusion Inpainting** <br>
*Xianlong Wang, Zeyu Ye, Shijia Zhou, Hangtao Zhang, Wenbo Pan, Ziqi Zhou, Li Zeng, Leo Yu Zhang, Xiaohua Jia.* <br>
**Image Inpainting** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.21817)] <br>

**UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing** <br>
*Yangyi Cao, Yuanhang Li, Lan Chen, Yiren Song, Qi Mao.* <br>
**Video Editing / Dataset**, Communication University of China & Show Lab, National University of Singapore <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.21694)] [[Project](https://cuc-mipg.github.io/UE-Edit.github.io/)] <br>

**CanoST: Learning Canonical Generative States for Continuous Space-Time Video Super-Resolution** <br>
*Geunhyuk Youk, Jeonghyeok Do, Munchurl Kim.* <br>
**Video Super-Resolution**, KAIST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.21557)] <br>

**PointLUT: Point-Conditioned Flow Matching for 3D LUT-Based Photorealistic Style Transfer** <br>
*Yifan Wang, Zhixiang Hao, Yu Wang, Congchao Zhu.* <br>
**Photorealistic Style Transfer** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.21456)] <br>

**TransFont: Learning Transparent Typography from a Single Example with Controllable Boundary Stylization** <br>
*Wuyang Luo, Yiwei Qu, Su Yang.* <br>
**Typography / Style Transfer** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.21156)] <br>

**DiCa: Displacement-Guided Caching for Multimodal Flow Editing** <br>
*Yubo Dong, Xu Jingran, Liang Zhang, Linjian Mo, Hehe Fan.* <br>
**Image and Video Editing**, Zhejiang University & Ant Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20972)] [[Project](https://cnsdqd-dyb.github.io/workshare/dica/)] <br>

**RestoreAnyone: Reference-Guided Face Video Restoration with Zero-Shot Identity Adaptation** <br>
*Ziyan Chen, Liangbin Xie, Yihao Liu, Zheyuan Li, Fanghua Yu, Shihao Zou, Chao Dong.* <br>
**Face Video Restoration**, Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences & University of Chinese Academy of Sciences & Shanghai AI Laboratory <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20866)] <br>

**Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer** <br>
*Shiwen Zhang.* <br>
**Image Style Transfer**, StyleEMP.ai <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20806)] [[GitHub](https://github.com/witcherofresearch/minimax-h3-image-restyle)] <br>

**EraseAnything: A Unified Video Eraser for Objects and Overlays** <br>
*Deshui Miao, Yun Pei, Xingsen Huang, Haijun Zhang, Xin Li, Ming-Hsuan Yang.* <br>
**Video Object Removal** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20776)] <br>

**HALO: Holistic Amodal Layered Vectorization for Editable SVGs** <br>
*Jianhuang He, Min Lu, Yuanfeng He, Zheng Gu, Zhida Sun, Daniel Cohen-Or, Hui Huang.* <br>
**Image Layer Decomposition / Vectorization**, Shenzhen University & Hong Kong University of Science and Technology (Guangzhou) & Tel Aviv University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20683)] <br>

**FaithfulEdit: Faithful, Fast, and Training-free Source-to-Target Image Editing via Schrödinger Bridge Transition** <br>
*Shaoliang Xu, Zehua Chen, Andong Wang, Jianfei Chen, Jun S. Liu, Jun Zhu.* <br>
**Image Editing**, Tsinghua University & Renmin University of China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20373)] <br>

**MTVEdit-Bench: Benchmarking Editability and Audio-Visual Quality in Multi-Turn Video Editing** <br>
*Lovart Research, Haofan Wang, Song Wu, Tianyu Lao, Yichen Gong.* <br>
**Video Editing / Evaluation**, Lovart Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.20174)] [[Project](https://mtvedit-bench.github.io/)] <br>

**Fidelity-Aware Diffusion for All-in-One Image Restoration** <br>
*Yan-Ting Chen, Yu-Syuan Xu, Hao-Wei Chen, Hsien-Kai Kuo, Chun-Yi Lee.* <br>
**Image Restoration** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.19565)] <br>

**Reference key and value guidance for rectified flow image editing with latent look ahead** <br>
*Lei Yurun, Deli Chen, Zhen Tong, Xiyu Wan, Xu Liu.* <br>
**Image Editing** <br>
ICMIP 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.19179)] <br>

**PB-Flow: Preserving Background via Spatial Proximal Control for Flow-Based Local Image Editing** <br>
*Enze Jiang, Jinwei He, Zheng Ma.* <br>
**Image Editing**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.19169)] <br>

**LightningHead: Audio-Driven DiT with Motion-Appearance Warping for Real-Time One-Shot Portrait Animation** <br>
*Yudi Ruan, Eric Sheen, Huaiqu Feng, Weikai Li.* <br>
**Portrait Animation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.19132)] <br>

**AgenticST: Rethinking Style Transfer with Multi-Agent Collaboration** <br>
*Shiwen Wang, Xinzhe Wei, Yuxin Zhang, Xincan Wang, Fuzhang Wu, Tong-Yee Lee, Weiming Dong.* <br>
**Image Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.19124)] <br>

**Surface-Anchored Correspondence Injection for Video Reshooting** <br>
*Boying Li, Cheng Zhang, Meng Wei, Jianfei Cai.* <br>
**Video Reshooting**, Monash University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.18434)] [[Project](https://leeby68.github.io/SurfShot/)] <br>

**VPEBench: The Image Plane Is an Instruction Surface for Image Editing** <br>
*Yubin Jing, Ziyang Zhang, Yuyao Li, Tianyu Lao, Zhaohui Xiong, Haofan Wang, Yichen Gong.* <br>
**Image Editing / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.17461)] [[GitHub](https://github.com/Dwell-Jing/vpebench)] [[Dataset](https://huggingface.co/datasets/Whalesjyb/VPEBench)] <br>

**MIRAGE: Benchmarking and Aligning Multi-Instance Image Editing** <br>
*Ziqian Liu, Stephan Alaniz.* <br>
**Image Editing / Evaluation**, LTCI, Télécom Paris, Institut Polytechnique de Paris <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2604.05180)] [[GitHub](https://github.com/ZiqianLiu666/MIRAGE)] <br>

**MFKP-VVTO: mask-free video virtual try-on via keyframe guidance** <br>
*Xiangyan Fu, Weihua Pu, Shengling Geng, XiaoJuan Dang, FeiZhuan Fan.* <br>
**Virtual Try-On**, Qinghai Normal University & Shaanxi Fashion Engineering University <br>
Scientific Reports 2026. [[Journal](https://doi.org/10.1038/s41598-026-84051-8)] <br>

**SDMatte++: Grafting High-Resolution Diffusion Models for Interactive Matting** <br>
*Longfei Huang, Linxiao Shi, Bo Li, Peng-Tao Jiang.* <br>
**Image Matting**, Shanghai University & vivo <br>
IEEE Transactions on Pattern Analysis and Machine Intelligence (January 2027 issue). [[Journal](https://doi.org/10.1109/tpami.2026.3742220)] <br>

**LatRef-Diff: Latent and Reference-Guided Diffusion for Facial Attribute Editing and Style Manipulation** <br>
*Wenmin Huang, Weiqi Luo, Xiaochun Cao, Jiwu Huang.* <br>
**Facial Attribute Editing / Style Transfer**, Shantou University & Sun Yat-sen University & Shenzhen MSU-BIT University <br>
IEEE Transactions on Visualization and Computer Graphics 2026. [[Journal](https://doi.org/10.1109/tvcg.2026.3740083)] <br>

**Human Image Animation via Siamese Diffusion Transformer** <br>
*Shuhao Liu, Changlin Li, Zeyi Shi, Yuancheng Li, Zhihui Li, Xiaojun Chang.* <br>
**Human Image Animation**, North China Electric Power University & Stanford University & University of Technology Sydney <br>
IEEE Transactions on Multimedia 2026. [[Journal](https://doi.org/10.1109/tmm.2026.3764023)] <br>

**HarmonPaint: Harmonized Training-Free Diffusion Inpainting** <br>
*Xinzhe Li, Ying Li, Yong Du, Yangyang Xu, Junyu Dong, Shengfeng He.* <br>
**Image Inpainting**, Ocean University of China & Harbin Institute of Technology & Singapore Management University <br>
IEEE Transactions on Visualization and Computer Graphics 2026. [[Journal](https://doi.org/10.1109/tvcg.2026.3735551)] <br>

**Don't Disconnect, Just Redirect: Rotation-Based Residual Steering for Multi-Instance Image Editing** <br>
*Jing-Cheng Yang, Ling Lo, Jian-Yu Jiang-Lin, Wen-Huang Cheng.* <br>
**Image Editing**, National Taiwan University & National Tsing Hua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.18495)] <br>

**From Critique to Credit: Grounding VLM Feedback for Image Editing** <br>
*Jicai Pan, Yingguo Gao, Bingcan Wang, Jingting Ding, Jinjie Gu.* <br>
**Image Editing**, Ant Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.18134)] <br>

**Fast Cross-Domain Image Composition via One-Step Inversion** <br>
*Sunghyun Kim, Sangbeom Han, Minsik Lee.* <br>
**Image Composition**, Hanyang University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.17929)] <br>

**Code as Pixels: Language Model Programs for Better Image Diffusion** <br>
*Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang.* <br>
**Image Editing / Layout Control**, University of Southern California & Brown University & Rice University & Cornell University & Toyota Research Institute <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.17346)] [[Project](https://hongyang-du.github.io/code_as_pixels/)] [[GitHub](https://github.com/Hongyang-Du/code_as_pixels)] <br>

**Agentic Video Motion Editing with Point Tracks** <br>
*Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu.* <br>
**Video Editing**, National Yang Ming Chiao Tung University & University of Waterloo & Adobe Research & University of Maryland, College Park <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.17336)] [[Project](https://agentic-video-motion-editing.github.io/)] <br>

**A Judge Is All You Need: Adding Control to Editing Models without Paired Data** <br>
*Chen Liu, Michael Fischer, Iliyan Georgiev, Anna Frühstück, Tobias Ritschel, Sam Sartor.* <br>
**Image Editing**, Adobe Research & University College London <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.17229)] [[Project](https://ryushinn.github.io/judge-edit/)] <br>

**RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration** <br>
*Huiguo He, Ruixiang Ji, Jiantao Zhang, Cheng Da, Changqian Yu, Lianwen Jin.* <br>
**Document Image Restoration** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.17201)] [[GitHub](https://github.com/hehuiguo/RealHDR)] <br>

**Drift Rehearsal: Learning Error Compensation for Multi-Turn Image Editing** <br>
*Jiwei Zhu, Jinyang Li, Bing Su, Fengyuan Piao, Baoyan Zhuang, Pengda Qin, Yue Ma, Wei Xu.* <br>
**Multi-Turn Image Editing**, Tencent & Tsinghua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.17123)] [[GitHub](https://github.com/ZhuJiwei111/Drift-Rehearsal)] <br>

**Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models** <br>
*Stelio Bompai, Stavros Bouras, Konstantinos Tserpes.* <br>
**Video Reconstruction**, National Technical University of Athens <br>
WACV 2027 Data4VFM Workshop (accepted). [[PDF](https://arxiv.org/abs/2612.16924)] <br>

**C³-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions** <br>
*Peiyuan Zhang, Qiuwei Ren, Xueying Li, Yibo Wang, Wenhui Jin, Hongbo Liu, Ningjing Liu, Xiangyu Zhao, Pengfei Chen, Yu Tian, Shaofeng Zhang, Zhihang Zhong, Xue Yang.* <br>
**Image Editing / Evaluation**, Shanghai Jiao Tong University & Wuhan University & Tongji University & Huawei Technologies & 360 Security Capability Center & University of Science and Technology of China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16893)] [[GitHub](https://github.com/VisionXLab/C3-Edit)] [[Dataset](https://huggingface.co/datasets/VisionXLab/C3-Edit)] <br>

**Learning Instance-Specific Timestep Schedules for Few-Step Diffusion Inverse Problems** <br>
*Yujia Wu, Lingdan Wu, Sicheng Zhao, Zhaoqiang Liu.* <br>
**Image Restoration**, University of Electronic Science and Technology of China & Guangdong University of Technology <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.16859)] <br>

**Edit What Matters: Context-Aware Sparse Inference for Visual Editing** <br>
*Daneul Kim, Masato Ishii, Akio Hayakawa, Takashi Shibuya, Jaesik Park, Yuki Mitsufuji.* <br>
**Image Editing**, Seoul National University & Sony Group Corporation <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16694)] [[Project](https://carpedkm.github.io/projects/slice/index.html)] <br>

**TesserOn: Synchronized Multi-View Video Virtual Try-On from a Single Video** <br>
*Xiangyu Sai, Loc-Phat Truong, Hugo Bertiche, Alberto Garcia-Garcia, Thabo Beeler, Sergio Orts-Escolano, Yong Xu, Sergio Escalera, Meysam Madadi.* <br>
**Virtual Try-On**, South China University of Technology & Universitat de Barcelona & Computer Vision Center & Google & Guangdong Provincial Key Laboratory of Multimodal Big Data Intelligent Analysis <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16588)] [[GitHub](https://github.com/locphattruong/TesserOn)] <br>

**Diverse Style Transfer for Multiple Artists** <br>
*Bin Liu, Wenhui Liu, Yubo Ma, Zhi-Fen He, Bo Li.* <br>
**Image Style Transfer**, Nanchang Hangkong University & Shenzhen University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16342)] <br>

**ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns** <br>
*Chia-Ming Lee, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu.* <br>
**Multi-Turn Image Editing**, University at Albany, SUNY & National Yang Ming Chiao Tung University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16323)] [[Project](https://ming053l.github.io/ForceEdit/)] [[GitHub](https://github.com/ming053l/ForceEdit)] [[Model](https://huggingface.co/ming0531/ForceEdit)] <br>

**BRAVER: Animating RGB References into Reusable RGBA Videos** <br>
*Mingwei Li, Shuning Chang, Yi Yang.* <br>
**Video Matting / RGBA Generation**, Zhejiang University & ByteDance <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16112)] [[Project](https://longxiang-ai.github.io/BRAVER)] <br>

**ReSwap: Do Image Editing Judges Match Changes to the Request?** <br>
*Sihyun Kim, Sanghyun Jo, Kyungsu Kim.* <br>
**Image Editing / Evaluation**, Seoul National University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.16052)] [[Project](https://wannagetacat.github.io/ReSwap/)] [[Dataset](https://huggingface.co/datasets/sihyuun/ReSwap)] <br>

**Looking Outside the Box: Leveraging Context for Generative Super-Resolution** <br>
*Asvin Kumar Venkataramanan, Abhiram Gnanasambandam, Abhinau K. Venkataramanan, Seok-Jun Lee, Hamid Rahim Sheikh.* <br>
**Image Super-Resolution**, The University of Texas at Austin & Samsung Research America <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.15991)] <br>

**AnomCraft: A Data Pipeline and Benchmark for Mask-Free Reference-Guided Anomaly Generation** <br>
*Yuanzhi Wang, Ruiqi Li, Shangquan Sun, Xu He, Tianwei Zhang, MingXuan Weng, Shijian Lu.* <br>
**Reference-Guided Image Editing / Evaluation**, Nanyang Technological University & Hyundai-NTU-A*STAR Corporate Lab & Hyundai Motor Group Innovation Center Singapore <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14961)] [[GitHub](https://github.com/mdswyz/AnomCraft)] <br>

**PCD: Reference-Free Detection of Impactful Hallucinations in Super-Resolved MRI** <br>
*Jaivardhan Biyani, Vadivu G.* <br>
**Medical Image Super-Resolution / Evaluation**, Independent Researcher & SRM Institute of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14903)] <br>

**Morph-VTON: Morphology-aware Virtual Try-on for Individualized Garment Adaptation** <br>
*Tongze Wang, Jing Zhang.* <br>
**Virtual Try-On**, East China University of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14561)] [[GitHub](https://github.com/JingVIPLab/Morph-VTON)] <br>

**Consistent Multi-Image Multi-Turn Editing with Memory-Conditioned Fusion** <br>
*Xingyuan Li, Kehan Li, Yu Lu, Yawei Luo, Lunxi Yuan, Yi Yang.* <br>
**Multi-Turn Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14437)] <br>

**StreamST: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models** <br>
*Peilin Sun, Guo-Hua Wang, Xiaohao Chen, Qing-Guo Chen, Zhao Xu, Weihua Luo.* <br>
**Video Super-Resolution**, Nanjing University & Alibaba Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14373)] <br>

**GeoSurprise: Geometry-Aware Spatial Surprise Diffusion for Low-Altitude Remote Sensing Shadow Removal** <br>
*Yuqian Meng, Ding Yuan, Yangyan Deng, Yifan Yang, Jiaxu Wan.* <br>
**Image Shadow Removal** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.14367)] <br>

**DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening** <br>
*Chenghao Yue, Ran Ran, Yu Zhong, Zihan Cao, Hong-Xia Dou, Liang-Jian Deng.* <br>
**Pansharpening**, University of Electronic Science and Technology of China & Xihua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14232)] [[GitHub](https://github.com/detimage123/DiGAConv)] <br>

**Recovering Degradations with Generative Models: A Consistency-Aware Distillation Network for Infrared and Visible Image Fusion** <br>
*Hongwei Yu, Daoqing Zha, Jiawei Li, Yudong Zhang, Xiaowen Zhang, Yancheng Bai, Lei Sun.* <br>
**Image Fusion** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2612.14148)] <br>

**ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling** <br>
*Dahye Kim, Ding Liu, Yilin Wang, Xiaohang Zhan, Eli Shechtman, Zhe Lin, Sohrab Amirghodsi, Deepti Ghadiyaram, Connelly Barnes.* <br>
**Multi-Turn Image Editing**, Adobe & Boston University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.14085)] [[Project](https://kim-dahye.github.io/recast/)] <br>

**VideoPhysEdit: Physical Counterfactual Video Editing via Rigid-Body Physical Scene Reconstruction** <br>
*Conghan Yue, Yuanjie Chen, Yue Han, Ya Gao, Yunyan Xiao, WeiYao Zhang, Zhineng Chen.* <br>
**Video Editing / Evaluation**, Fudan University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.35134)] [[GitHub](https://github.com/Hammour-steak/VideoPhysEdit)] <br>

**FreeShadow: Training-Free Shadow Removal via Selective Content Preservation in Diffusion Models** <br>
*Yinan Wang, Yan Huang, Yong Xu, Patrick Le Callet.* <br>
**Image Shadow Removal** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2607.26715)] <br>

**DeepTasteDM: A Real-Time Food Appearance Transformation AR System Using Diffusion Models** <br>
*Karina Karasawa, Haruto Fujita, Kizashi Nakano, Keiji Yanai.* <br>
**Image-to-Image Translation** <br>
ACCV 2026 Workshops (MADiMa). [[Proceedings](https://openaccess.thecvf.com/content/ACCV2026W/MADiMa/html/Karasawa_DeepTasteDM_A_Real-Time_Food_Appearance_Transformation_AR_System_Using_Diffusion_ACCVW_2026_paper.html)] <br>

**SyncBEV: Diffusion-Based, High-Fidelity Synchronized Bird's-Eye-View Synthesis from Ground-View Data** <br>
*Alaa Eddine Ben Zekri, Reza Bahmanyar, Joshua Niemeijer, Franz Kurz, Houda Chaabouni-Chouayakh.* <br>
**Cross-View Image Translation** <br>
ACCV 2026 Workshops (MLCSA2026). [[Proceedings](https://openaccess.thecvf.com/content/ACCV2026W/MLCSA2026/html/Zekri_SyncBEV_Diffusion-Based_High-Fidelity_Synchronized_Birds-Eye-View_Synthesis_from_Ground-View_Data_ACCVW_2026_paper.html)] <br>

**ClickSteer: One-click residual routing for precise instruction-based image editing** <br>
*Keliang Yin, Shuyong Gao, Yipan Xu, Xingqi He, Jiyuan Fu, Wenqiang Zhang.* <br>
**Image Editing** <br>
Pattern Recognition (April 2027 issue). [[Journal](https://doi.org/10.1016/j.patcog.2026.115259)] <br>

**SFDiff: Degradation-robust semantic alignment and frequency consistent diffusion for real-world image super-resolution** <br>
*Longhao Sun, Yitian Ma, Keiji Yanai.* <br>
**Image Super-Resolution** <br>
Computer Vision and Image Understanding (January 2027 issue). [[Journal](https://doi.org/10.1016/j.cviu.2026.105007)] <br>

**RefinedStyle: Text-conditioned style attention reconstruction for training-free style transfer** <br>
*Yilun Liu, Jingyue Wang, Meiqing Wang.* <br>
**Image Style Transfer** <br>
Computer Vision and Image Understanding (January 2027 issue). [[Journal](https://doi.org/10.1016/j.cviu.2026.104988)] <br>

**Control-guided attention anchoring for structure-preserving image editing** <br>
*Zhiqiang Xu, Pengsong Duan.* <br>
**Image Editing** <br>
Computer Vision and Image Understanding (January 2027 issue). [[Journal](https://doi.org/10.1016/j.cviu.2026.104984)] <br>

**Hyperbolically guided parameter decoupling diffusion model for all-day adverse weather image restoration** <br>
*Chen Yang, Qinxu Gao, Xinran Wang, Xiao Chen, Huiying Li.* <br>
**Image Restoration** <br>
Pattern Recognition (April 2027 issue). [[Journal](https://doi.org/10.1016/j.patcog.2026.115275)] <br>

**Semantic–visual interaction guided diffusion for hyperspectral–multispectral image fusion** <br>
*Sen Liu, Jiahui Qu, Wenqian Dong, Xuyao Liu, Yunsong Li.* <br>
**Image Fusion** <br>
Pattern Recognition (April 2027 issue). [[Journal](https://doi.org/10.1016/j.patcog.2026.115210)] <br>

**ImIR: Image-Instruction Tuning for All-in-One Image Restoration** <br>
*Süleyman Aslan, Görkay Aydemir, Mısra Yavuz, Yunus Bilge Kurt, Nasrin Rahimi, Ahmet Rasim Emirdagi, Burak Can Biner, Mustafa Akın Yılmaz.* <br>
**Image Restoration** <br>
ACCV 2026. [[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Aslan_ImIR_Image-Instruction_Tuning_for_All-in-One_Image_Restoration_ACCV_2026_paper.html)] <br>

**Latent geometry shapes fidelity in diffusion-based medical image super-resolution** <br>
*Sebastian Cajas, Judith Ashaba, Rahul Gorijavolu, Sahil Kapadia, Hillary Clinton Kasimbazi, Leo Kinyera, Emmanuel Paul Kwesiga, Sri Sri Jaithra Varma Manthena, Luis Filipe Nakayama, Doreen Ninsiima, Leo Anthony Celi.* <br>
**Medical Image Super-Resolution / Evaluation** <br>
Scientific Reports 2026. [[Journal](https://doi.org/10.1038/s41598-026-82708-y)] <br>

**S2C-LRD: Scale-semantic-controlled Latent Residual Diffusion Network for Arbitrary-scale Hyperspectral Image Super-resolution** <br>
*Shuo Wang, Zhenbei Zhang, Yingdong Pi, Haiming Zhang, Xinyi Wang, Mi Wang.* <br>
**Hyperspectral Image Super-Resolution** <br>
Information Fusion 2026. [[Journal](https://doi.org/10.1016/j.inffus.2026.105060)] <br>

**Robust Shadow Removal via Cross-Attentive Multi-Resolution Diffusion Models** <br>
*Donghyun Han, Yuseok Bae, Byoung-Dai Lee.* <br>
**Image Shadow Removal** <br>
Neurocomputing 2026. [[Journal](https://doi.org/10.1016/j.neucom.2026.135904)] <br>

**WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On** <br>
*Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, Zhao Wang, Zhengtao Wu, Hao Yan, Ge Wu, Hao Sun, Tao Liu, Yaqi Cai, Wei Li, Bo Zheng.* <br>
**Virtual Try-On**, Taobao & Tmall Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.13700)] [[GitHub](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct)] [[Dataset](https://huggingface.co/datasets/TaobaoTmall-AlgorithmProducts/WearAct-Bench)] [[Project](https://taobaotmall-algorithmproducts.github.io/wearact/)] <br>

**Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3** <br>
*Zhonghao Dai, Yunfeng Wu, Songhua Liu.* <br>
**Video Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.13358)] <br>

**Alters: Unifying Remote Sensing Generation and Dense Prediction via Image Editing** <br>
*Ziyu Zhou, Zijian Hua, Keyan Hu, Junzhe Wang, Yinhe Liu, Yanfei Zhong.* <br>
**Remote Sensing Image Editing**, Wuhan University & Hohai University & Central South University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12872)] <br>

**NAGDiff: Pixel-Space Diffusion with Null-Space Guidance and Adaptive Token Granularity for Image Super-Resolution** <br>
*Hao Chen, Junyang Chen, Jinshan Pan, Xindong Zhang, Jiangxin Dong.* <br>
**Image Super-Resolution**, Nanjing University of Science and Technology & OPPO Research Institute <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12848)] [[GitHub](https://github.com/Chanson94/NAGDiff)] <br>

**Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams** <br>
*Dingcheng Zhen, Qian Qiao, Bo Hu, Tan Yu, Xinsheng Wang.* <br>
**Video Editing**, Soul AI Lab <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12697)] [[Project](https://soul-ailab.github.io/Loxi-Edit)] [[GitHub](https://github.com/Soul-AILab/Loxi-Edit)] <br>

**STAR: Task-Adaptive Dual-Axis Control for Unified Training-Free Image Editing** <br>
*Yujeong Seo, Kwangsu Kim.* <br>
**Image Editing** <br>
arXiv 2026 (accepted at AAAI 2027). [[PDF](https://arxiv.org/abs/2612.12475)] <br>

**HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration** <br>
*Zhiming Hu, Angela Ye, Ran Zhang, Tristan Ty Aumentado-Armstrong, Samrudhdhi B. Rangrej, Faraz Ali, Dong Huo, Konstantinos Derpanis, Alex Levinshtein, Iqbal Mohomed.* <br>
**Image Restoration / Evaluation**, Samsung Electronics & University of Toronto & Vector Institute & York University <br>
NeurIPS 2026 (accepted poster). [[PDF](https://arxiv.org/abs/2612.12446)] [[Conference](https://neurips.cc/virtual/2026/poster/155031)] [[Project](https://hallucitext.github.io/)] <br>

**CLEMENS: Controllable Learning for Multi-Degradation Image Restoration and Enhancement with Selectivity** <br>
*Qiyu Yang, Fayang Liu, Tingyu Yang, Yuchen Zhang, Yuan Cheng, Xiaoyun Yuan.* <br>
**Image Restoration**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12441)] <br>

**ReViseSR: Revising Generative Real-World Super-Resolution Where It Fails** <br>
*Congyu Wang, Long Sun, Jiangxin Dong, Jinshan Pan.* <br>
**Image Super-Resolution**, Nanjing University of Science and Technology & Hunan University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12336)] [[GitHub](https://github.com/cywang22/ReViseSR)] <br>

**AGPOSR: Adaptive Generative Prior Orchestration for Image Super-Resolution** <br>
*Junyang Chen, Jiangxin Dong, Hao Chen, Xindong Zhang, Jinshan Pan.* <br>
**Image Super-Resolution**, Nanjing University of Science and Technology & OPPO Research Institute <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12319)] [[GitHub](https://github.com/JyChen9811/AGPOSR)] <br>

**DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer** <br>
*Haoxiang Rao, Kailai Feng, Yuxiang Wei, Bo Chen, Yang Pan, Wei Zhou, Chun Liu, Xiaoming Li, Fang Zhao, Caifeng Shan, Jagmohan Chauhan, Yuan Gao, Daniel K. Du.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.12225)] [[Project](https://echrao.github.io/DreamLite2/)] <br>

**Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control** <br>
*Emile Anand, Sarah Liaw, Richard Hoffmann, Jan van den Brand, Jacob Abernethy.* <br>
**Training-Free Image and Video Editing**, Google Research & Georgia Tech & Harvard University & Caltech <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.11776)] <br>

**Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps** <br>
*Chih-Hao Lin, Jin Huang, Haoxiang Li, Shenlong Wang.* <br>
**Image and Video Editing**, University of Illinois Urbana-Champaign & Pixocial <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.11698)] [[Project](https://chih-hao-lin.github.io/revelio-page/)] <br>

**Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing** <br>
*Hila Manor, Matan Kleiner, Tomer Michaeli.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.11002)] [[Project](https://hilamanor.github.io/InspirationSliders/)] <br>

**MSESpace: Benchmarking Multi-Shot Video Editing** <br>
*Jiayang Xu, Majun Zhang, Xiaoda Yang, Jinting Wang, Sashuai Zhou, Zehan Wang, Siyu Chen, Changhao Pan, Chenyuhao Wen, Fan Zhuo, Zhou Zhao.* <br>
**Video Editing / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.10998)] <br>

**Looped Conditioning for Generative Image Restoration** <br>
*Tongtong Cheng, Xiaoxu Chen, Kai Li, Chunwei Tian.* <br>
**Image Restoration**, The Chinese University of Hong Kong, Shenzhen & Alibaba Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.10918)] <br>

**ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies** <br>
*Yuanhong Zheng.* <br>
**Video Editing**, Peking University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.10888)] [[Project](https://yuanhong-zheng.github.io/proxyeditor/)] [[GitHub](https://github.com/Yuanhong-Zheng/proxyeditor)] <br>

**Learning to Intervene: Execution-Grounded Policies for Counterfactual Traffic Video Editing** <br>
*Yu Jiang, Xiangyu Li, Yunpeng Bai, Zhaomiao Guo, Qixing Huang.* <br>
**Video Editing**, The University of Texas at Austin <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.10094)] <br>

**Unlocking the High-Noise Regime for Faithful Real-Image Recoloring** <br>
*Yuntong Li, Hengxing Liu, Hainuo Wang, Xiaojie Guo.* <br>
**Image Recoloring**, Tianjin University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.09492)] <br>

**CamPrompt: Camera-Controlled Video-to-Video Generation from Text Prompt** <br>
*Xinhao Liu, Kan Chen, Yuan Zhong, Pengchong Jin, Yan Xu, Zhuoyuan Chen, Ting Yu.* <br>
**Video-to-Video Translation**, Google <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2612.09374)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[Project](https://camprompt.github.io/)] <br>

**Distortion-Aware Inversion for Training-Free High-Resolution Editing** <br>
*Xin Zhang, Yujiao Yang, Linghao Shen.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.08955)] <br>

**R$^3$: Region-Relation Reasoning for All-in-One Image Restoration** <br>
*Jiazhe Wei, Kangbiao Shi, Pengwei Zhang, Wei Dong, Haofei Qian, Peng Wu, Axi Niu.* <br>
**Image Restoration**, Northwestern Polytechnical University & Institute of Automation, Chinese Academy of Sciences & Xi’an University of Architecture and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.08933)] <br>

**Ordinally Referenced Image Editing: ORIE-Bench and the MorEdit Verification-Guided Agent** <br>
*Xiaohaoyang Lei, Kai Cheng, Haojie Li, Kai Ma, Cunjian Chen.* <br>
**Image Editing / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.08699)] <br>

**AVANT: Agentic Audio-Video Editing with Attention Control** <br>
*Wen Zhang, Jiacong Xu, Dingqiang Ye, Vishal M. Patel.* <br>
**Audiovisual Editing / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.08199)] [[Project](https://kkwenz.github.io/AVANT/)] <br>

**Stably Wrong: Temporal Filtering Stabilises Hallucination in Generative Video Super-Resolution** <br>
*Guofu Tang, Jiaxing Lai.* <br>
**Video Super-Resolution / Evaluation**, The Hong Kong University of Science and Technology (Guangzhou) <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.08166)] [[GitHub](https://github.com/PLANCK234/TexFlux)] [[Project](https://planck234.github.io/TexFlux/)] <br>

**SCOPE: Support-Conditioned Planning for Efficient Image Editing** <br>
*Morsali Mohammad, Escalera Sergio, Madadi Meysam.* <br>
**Image Editing**, Universitat Politècnica de Catalunya & University of Barcelona <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.08148)] <br>

**REVE: Region-Aware Velocity Extrapolation for Accelerated Image Editing** <br>
*Jingxuan He, Siyu Xu, Yunke Wang, Chang Xu.* <br>
**Image Editing**, The University of Sydney <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.07412)] <br>

**PairFlow: Joint Distribution-Guided Dataset Distillation for Image Restoration** <br>
*Hwalmin Lee, Minkyung Kim, Jae-Young Yim, Jae-Young Sim.* <br>
**Image Restoration / Dataset Distillation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.07327)] <br>

**PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion** <br>
*Tianchen Wang, Xiaoyang Liu, Zheng Chen, Zihang Xu, Yuqian Zhang, Yang Lu, Chaoyu Feng, Dongqing Zou, Yulun Zhang.* <br>
**Image Deblurring**, Shanghai Jiao Tong University & Xiaomi Corporation <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.07246)] <br>

**LAMP: Learning Agentic Multidimensional Planning for Image Editing** <br>
*Yuheng Wang, Zhuohan Bao, Runde Yang, Qiran Zhang, Fengyuan Ran, Ruijie Shi, Qi He, Haijie Gu, Lei Xiao, Shijia E, Chen Qian.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.07127)] <br>

**SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration** <br>
*Yujin Ham, Abhinau K. Venkataramanan, Hamid R. Sheikh, Seok-Jun Lee.* <br>
**Video Restoration** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.06916)] <br>

**LoCoFlow: Global Context-Guided Generative Flow Model for High-Resolution Local Motion Deblurring** <br>
*Jue Gong, Zihan Zhou, Jingkai Wang, Zheng Chen, Yuqian Zhang, Yang Lu, Chaoyu Feng, Dongqing Zou, Yulun Zhang.* <br>
**Image Deblurring**, Shanghai Jiao Tong University & Xiaomi Corporation <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.06871)] <br>

**Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening** <br>
*Seong Jong Yoo, Vaishnavi S Patil, Joseph JaJa, Yiannis Aloimonos, Cornelia Fermüller.* <br>
**Image Inpainting / Video In-Betweening** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.06453)] [[Project](https://seongjong-yoo.github.io/vpd/)] <br>

**Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing** <br>
*Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor.* <br>
**Video Editing**, Cornell University & Decart <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.06310)] [[Project](https://cornell-vailab.github.io/DnA/)] <br>

**RulerEdit: Quantitative Image Editing via 3D Rulers** <br>
*Jinglin Chen, Shiyi Zhang, Zetong Zhao, Shilin Ma, Yansong Tang.* <br>
**Image Editing**, Tsinghua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.06292)] [[Project](https://cjl196.github.io/RulerEdit-page/)] <br>

**Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training** <br>
*Qinhong Yang, Yanchen Dong, Xiuyu Wu, Sirui Zhang, Yunuo Chen, Jinjing Zhao, Dong Chen, Fangyun Wei, Tianyi Wei, Ziyu Wan, Dongdong Chen, Ji Li, Xulin Li, Tao Gong, Qi Chu, Nenghai Yu.* <br>
**Image Editing / Dataset** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.05807)] [[GitHub](https://github.com/LensFamily/Lens-MoRE)] <br>

**Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming** <br>
*Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu.* <br>
**Video Editing**, Tsinghua University & ShengShu Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.05429)] <br>

**LoRAception: Predicting and Composing LoRAs for Content-Preserving Style Transfer** <br>
*Oğuz Kağan Hitit, Hakan Çapuk, İdil Görgülü, Damla Görgülü, Erkut Erdem, Aykut Erdem.* <br>
**Image Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.04654)] <br>

**Rover: Interaction-Preserving Video Reshooting** <br>
*Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren.* <br>
**Video Editing**, NVIDIA & Nanyang Technological University & A*STAR <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.04354)] [[Project](https://research.nvidia.com/labs/sil/projects/rover/)] <br>

**Closer from Afar: Tackling Texture Smearing in Realistic Portrait Restoration** <br>
*Jue Gong, Zihan Zhou, Kaidi Chen, Jingkai Wang, Zheng Chen, Yulun Zhang.* <br>
**Face Restoration**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.04102)] [[GitHub](https://github.com/gobunu/CloserFace)] <br>

**GLOSS-Relight: Geometry-Anchored Lighting Conditioning for One-Step Video Relighting with Source-Guided Temporal Stabilization** <br>
*Runqi Meng, Zonghao Lin, Anqi Tang, Ziyang Zong, An Yan, Yingfang Zhu, Fengjie Zhu, Leilei Cao.* <br>
**Video Relighting**, Transsion & University of Electronic Science and Technology of China & Sun Yat-sen University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.03474)] [[Project](https://gloss-relight.github.io/)] <br>

**iPAD: Intrinsic Harmonization with Physically Anchored Diffusion for Realistic Image Compositing** <br>
*Chenxin Zheng, Lechao Cheng, Shengeng Tang, Yimin Liu, Tianrui Hui, Nan Pu, Zhun Zhong.* <br>
**Image Harmonization**, Hefei University of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.03423)] <br>

**Domain-Adapted Stable Diffusion for Mask-Guided Residential Landscape Inpainting: A Small-Data Case Study** <br>
*Moazzam Umer Gondal, Muhammad Arham, Abdullah Umar, Hamad Ul Qudous.* <br>
**Image Inpainting**, National University of Computer and Emerging Sciences <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.03083)] <br>

**Trajectory Drift Guides Dynamic Inference for Image Restoration** <br>
*Qi Yu, Hanlin Wu, Xiaohui Sun.* <br>
**Image Restoration** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.02943)] <br>

**HoliLight: Holistic Lighting Understanding, Estimation, and Editing** <br>
*Zitian Zhang, Sam Sartor, Valentin Deschaintre, Michael Fischer, Zhixin Shu, Yannick Hold-Geoffroy, Jean-François Lalonde, Iliyan Georgiev.* <br>
**Image Relighting**, Université Laval & Adobe Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.02776)] [[Project](https://lvsn.github.io/HoliLight)] <br>

**A Comprehensive Benchmark for Evaluating Video Colorization and Color Propagation Methods** <br>
*Sergey Muravlev, Sergey Lavrushkin, David Chikovani, Dmitriy Vatolin.* <br>
**Video Colorization / Evaluation** <br>
ICASSP 2026. [[PDF](https://arxiv.org/abs/2612.02608)] [[Proceedings](https://doi.org/10.1109/ICASSP55912.2026.11461527)] [[Project](https://videoprocessing.ai/benchmarks/video-colorization.html)] <br>

**TGSR: Text-Grounded Diffusion for Faithful Image Super-Resolution** <br>
*Zhiming Hu, Ran Zhang, Angela Ye, Raghav Goyal, Faraz Ali, Tristan Ty Aumentado-Armstrong, Samrudhdhi B. Rangrej, Konstantinos G. Derpanis, Iqbal Mohomed, Alex Levinshtein.* <br>
**Image Super-Resolution**, Samsung Electronics & AMD & University of Toronto & Vector Institute & York University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.14281)] <br>

**Principled static reframing in motion transfer with video diffusion models** <br>
*Donggyu Lee, Seongmin Hong, Se Young Chun.* <br>
**Video Motion Transfer** <br>
Computer Vision and Image Understanding 2026. [[Journal](https://doi.org/10.1016/j.cviu.2026.105058)] <br>

**From pixels to pigments: a physics-informed diffusion framework for scientific mural restoration** <br>
*Junwei Bai, Fazhi He, Chuanlong Ye, Rubin Fan, Yupeng Song.* <br>
**Image Restoration / Mural Restoration** <br>
Pattern Recognition (2027 issue). [[Journal](https://doi.org/10.1016/j.patcog.2026.115507)] <br>

**CODE: Multimodal medical image fusion via conditional diffusion model** <br>
*Wei Tang, Fazhi He, Yu Liu, Shengjie Zhao.* <br>
**Medical Image Fusion** <br>
Pattern Recognition (2027 issue). [[Journal](https://doi.org/10.1016/j.patcog.2026.115467)] <br>

**Diffusion-guided blind image super-resolution via spatial-prior-oriented asymmetric disentanglement** <br>
*Liangbo Qi, Qingran Liu, Shanshan Wang, Wei Li.* <br>
**Image Super-Resolution** <br>
Computer Vision and Image Understanding 2026. [[Journal](https://doi.org/10.1016/j.cviu.2026.105060)] <br>

**Observation-referenced diffusion-prior optimization for low-count PET restoration** <br>
*Hongmei Tang, Qiyang Zhang, Yunlong Gao, Jiehua Xu, Hairong Zheng, Dong Liang, Xiaohua Zhu, Zhanli Hu.* <br>
**Medical Image Restoration** <br>
Pattern Recognition (2027 issue). [[Journal](https://doi.org/10.1016/j.patcog.2026.115455)] <br>

**Restoring Weather-Degraded and Compressed Images via DCT-Aligned Diffusion and Spectral Quantization** <br>
*Wenxuan Fang, Chao Wang, Ziqi Gu, Jiangwei Weng, Junkai Fan, Jian Yang, Jun Li.* <br>
**Image Restoration**, Nanjing University of Science and Technology & Nanjing Xiaozhuang University <br>
IEEE Transactions on Circuits and Systems for Video Technology 2026. [[Journal](https://doi.org/10.1109/tcsvt.2026.3760826)] <br>

**SAG: Structure-Preserving and Semantics-Enhanced Text-to-Image Editing via Selective Attention Guidance** <br>
*Zhenbo Yu, Jian Jin, Chao Wang, Jian Yang, Lei Luo.* <br>
**Image Editing**, Nanjing University of Science and Technology <br>
IEEE Transactions on Circuits and Systems for Video Technology 2026. [[Journal](https://doi.org/10.1109/tcsvt.2026.3723075)] <br>

**Representation Disentangled Contrastive Optimization and Latent Correction: Breaking Semantic Gaps in Image Editing** <br>
*Yusen Zhang, Min Li, Guanye Xiong, Song Yan, Xianjie Zhang, Yujie He.* <br>
**Image Editing**, Rocket Force University of Engineering & University of Science and Technology of China <br>
IEEE Transactions on Circuits and Systems for Video Technology 2026. [[Journal](https://doi.org/10.1109/tcsvt.2026.3729204)] <br>

**CoRest: Multi-View Image Restoration with Geometric Guidance** <br>
*Yu-Ju Tsai, Lee Hsin-Ying, Ming-Hsuan Yang.* <br>
**Image Restoration**, University of California, Merced <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.02445)] [[Project](https://liagm.github.io/CoRest/)] <br>

**CalliCanvas: Geometry-Constrained Full-Page Chinese Calligraphy Generation from Visual References** <br>
*Junming Chen, Yuxuan Luo, Zhouhui Lian.* <br>
**Calligraphy Style Transfer**, Zhejiang University & Peking University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.02117)] <br>

**Use What Helps, Ignore What Doesn't: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution** <br>
*Jiachen Jiang, Tianyu Ding, Jinxin Zhou, Huminhao Zhu, Zhao-Yang Wang, Junhua Liu, Zhihui Zhu, Luming Liang.* <br>
**Image Super-Resolution**, The Ohio State University & Microsoft & Temple University & University of Southern California <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.01952)] <br>

**Evaluating Super-Resolution Models for Real-World Sentinel-2 Applications: A Case Study** <br>
*Ron Mühlhaus, Sandeep Kumar Jangir, Cecilia Curreli, Paul Karlshöfer, Daniel Cremers.* <br>
**Image Super-Resolution / Evaluation**, Technical University of Munich & German Aerospace Center & Munich Center for Machine Learning <br>
ISPRS Congress 2026 (oral). [[PDF](https://arxiv.org/abs/2612.01662)] [[DOI](https://doi.org/10.5194/isprs-annals-XI-3-2026-215-2026)] <br>

**Manufactured Matches: Reference-Guided Face Restoration Inflates False Alarms in Open-Set Low-Resolution Face Recognition** <br>
*Alexander Apartsin, Yehudit Aperstein.* <br>
**Face Restoration / Evaluation**, Holon Institute of Technology & Afeka College of Engineering <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.01644)] <br>

**WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation** <br>
*Shaobin Zhuang, Zhipeng Huang, Canmiao Fu, Xiaoqiang Zhou, Hao Lu, Ying Zhang, Chen Li, Jing Lyu, Yali Wang.* <br>
**Image Editing**, Shanghai Jiao Tong University & Shenzhen Institutes of Advanced Technology & WeChat Vision, Tencent <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.01618)] [[Project](https://wechatcv.github.io/WeGen2/)] <br>

**ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion** <br>
*Jiangang Wang, Wenqi Ren, Yuning Cui, Shangquan Sun, Xiaochun Cao.* <br>
**Image Super-Resolution**, Sun Yat-sen University & Technical University of Munich & Nanyang Technological University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.01466)] [[Project](https://w-jg.github.io/ScaleSR/)] <br>

**Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models** <br>
*Xijun Wang, Yizhen Zhang, Zanwei Zhou, Yuchi Xu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Xin Li, Zhibo Chen, Bo Zheng.* <br>
**Video Super-Resolution**, University of Science and Technology of China & Alibaba Group & Shanghai Jiao Tong University & Zhejiang University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.01206)] <br>

**MSO-Diff: Tuning-Free Controlled Multi-Subject and Multi-Object Personalization in Text-to-Image Diffusion Models** <br>
*Muhammad Rifqi Fauzi, Novanto Yudistira, Gembong Edhi Setyawan, Yuta Nakashima.* <br>
**Reference-Guided Image Synthesis**, Universitas Brawijaya & The University of Osaka <br>
ACCV 2026. [[PDF](https://arxiv.org/abs/2612.01052)] [[Conference](https://openreview.net/forum?id=qs1GzvNKXm)] [[GitHub](https://github.com/MRifqiFz/MSO-Diff)]
[[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Fauzi_MSO-Diff_Tuning-Free_Controlled_Multi-Subject_and_Multi-Object_Personalization_in_Text-to-Image_Diffusion_ACCV_2026_paper.html)] <br>

**Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution** <br>
*Luyang Xiao, Zijiu Yang, Yong Liu, Yanyin Guo, Junwei Li.* <br>
**Image Super-Resolution**, Zhejiang University & DAMO Academy, Alibaba Group & HuPan Laboratory <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.00983)] <br>

**CodedHDR: Single-Shot HDR from Coded Frames** <br>
*Peiran Li, Rohit Banerjee, Christopher Metzler, Sotiris Nousias, Adithya Pediredla.* <br>
**HDR Reconstruction**, University of Maryland & Purdue University & Dartmouth College <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.00855)] [[GitHub](https://github.com/Prsteps/CodedHDR)] <br>

**ProxyCam: Extreme-View Video Reshooting with Proxy Representation** <br>
*Seonggwan Ko, Cunjian Chen, Tien-Tsin Wong.* <br>
**Video Editing**, Monash University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.00794)] [[Project](https://seonggwanko.github.io/projects/proxycam)] <br>

**TriAct: Video Object Insertion with Action, Reaction, and Interaction** <br>
*Guofeng Zhang, Guoxian Song, Soo Ye Kim, Zhenghong Zhou, Yuqian Zhou, Hui Qu, Yijun Li, Xingtai Li, Alan Yuille, Zhe Lin, He Zhang.* <br>
**Video Object Insertion**, Johns Hopkins University & Adobe & University of Rochester <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.00393)] <br>

**MotionX: Motion Deblurring through Exposure Decomposition** <br>
*Yu Liang, Yueqian Lin, Lixun Zhang, Lichen Zhu, Hai Helen Li, Yiran Chen.* <br>
**Image Deblurring**, Duke University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.00266)] <br>

**GRAVITY: Physically Grounded Audio-Visual Object Removal** <br>
*Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian.* <br>
**Video Object Removal**, The University of Texas at Dallas & ELLIS Institute Finland & Aalto University & University of Toronto & Adobe Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2612.00215)] [[Project](https://zijuncui.com/GRAVITY/)] [[GitHub](https://github.com/ZijunCui02/GRAVITY)] [[Data](https://huggingface.co/datasets/ZijunCui/IsaacWave)] <br>

**NeuroRefine: Attribute-guided Reconstruction Of Viewed Images From fMRI** <br>
*Runqi Xu, Vince D. Calhoun.* <br>
**Medical Image Reconstruction**, Georgia State University & Georgia Institute of Technology & Emory University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33309)] <br>

**Physics Guided Diffusion Model Based Exposure Interpolation for High Dynamic Range Imaging** <br>
*Zhengguo Li, Chaobing Zheng.* <br>
**HDR Reconstruction**, Institute of Advanced Intelligence and Computing, A*STAR & Wuhan University of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.37135)] <br>

**Hihaze: One-Step Diffusion for High-Resolution Real-World Image Dehazing** <br>
*Zheng Chen, Yuchen Huang, Xiaoyang Liu, Jue Gong, Linghe Kong, Yulun Zhang.* <br>
**Image Dehazing**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.25832)] [[GitHub](https://github.com/zhengchen1999/Hihaze)] <br>

**STeP: Solving Scientific Video Inverse Problems with Spatiotemporal Diffusion Priors** <br>
*Bingliang Zhang, Zihui Wu, Berthy T. Feng, Yang Song, Yisong Yue, Katherine L. Bouman.* <br>
**Video Reconstruction**, California Institute of Technology & Meta <br>
Transactions on Machine Learning Research 2026. [[PDF](https://arxiv.org/abs/2504.07549)] [[Journal](https://openreview.net/forum?id=WxLMAKnoRZ)] [[Project](https://zhangbingliang2019.github.io/STeP/)] [[GitHub](https://github.com/zhangbingliang2019/STeP)] <br>

**Anchor the Man, Move the Camera** <br>
*Yuntian Ke, Weijie Lyu, Shuo Chen, Zhixin Shu, Ming-Hsuan Yang.* <br>
**Video Editing**, University of Pennsylvania & University of California, Merced & Adobe Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.41760)] [[Project](https://kytttt.github.io/AnchorMan/)] <br>

**Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple** <br>
*Yujia Hu, Songhua Liu.* <br>
**Video Editing**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.41728)] [[GitHub](https://github.com/YujiaHu1109/DAJA)] <br>

**OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation** <br>
*Seungho Choi, Sanglim Han, Victoria Vesna, Jihyong Oh.* <br>
**Image Restoration / Super-Resolution**, Chung-Ang University & University of California, Los Angeles <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40957)] [[Project](https://cmlab-korea.github.io/OTTER/)] <br>

**PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation** <br>
*Yuxiang Jiang, Cong Guo, Ke Lin, Youzheng Wu, Xiaodong He.* <br>
**Image Editing / Dataset**, JD Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40655)] <br>

**VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer** <br>
*Ziyang Song, Ran Zhang, Jinxu Xiang, Alan Zhao.* <br>
**Video Editing**, Tencent Video Solar System <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40463)] [[Project](https://szy-young.github.io/vmedit)] <br>

**ThinkerBell: Understanding Before Generation for Track-Conditioned Video Motion Editing** <br>
*Minjung Shin, Sooyeon Go, Dongseok Shim, Takashi Shibuya, Shusuke Takahashi, Wei-Yao Wang, Youngjung Uh, Yuki Mitsufuji.* <br>
**Video Editing**, Yonsei University & Sony Group Corporation <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40295)] [[Project](https://minjung-s.github.io/thinkerbell)] <br>

**DAWN: Regression and Flow Matching on LoRA-Tuned DINOv3 for Thermal-to-Visible Drone Imagery** <br>
*Chaitanya Dumbre, Rachit Udaseen, Trupti Baraskar.* <br>
**Thermal-to-Visible Translation**, MIT World Peace University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40261)] [[GitHub](https://github.com/NotArsenic/Dawn-Paper-Release)] [[Model](https://huggingface.co/Arsenicc/Dawn-Paper-Release)] <br>

**ArtiFix: Localizing and Repairing Artifacts in AI-Generated Videos** <br>
*Henry Kam, Jenna Kang, Niall L. Williams, Sai Qian Zhang, Qi Sun.* <br>
**Video Inpainting**, New York University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40165)] <br>

**UniHDR: Universal HDR Reconstruction from a Single Image** <br>
*Xiaopan Chu, Guanzhou Ji, Zheng Zheng.* <br>
**HDR Reconstruction**, Northeastern University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40149)] [[GitHub](https://github.com/xpchu/UniHDR)] <br>

**Image Diffusion Models Are Training-Free Pixel Art Generators If Constrained** <br>
*Arthus de Senneville, Adhemar de Senneville.* <br>
**Image Stylization**, Independent researchers <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.40102)] <br>

**RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions** <br>
*Jialiang Feng, Shengxin Liu, Yong Du, Shengfeng He, Yangyang Xu, Jun Yu.* <br>
**Video Refocusing**, Harbin Institute of Technology, Shenzhen & Ocean University of China & Singapore Management University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.39933)] <br>

**FastLayered: Training-Free Acceleration for Image-to-Layer Generation via Composite-Guided Velocity Calibration** <br>
*Changwang Mei, Peisong Wang, Meng Li, Zekun Li, Zehua Wang, Zhihui Wei, Jian Cheng.* <br>
**Image Layer Decomposition**, Nanjing University of Science and Technology & Institute of Automation, Chinese Academy of Sciences & Beijing Academy of Artificial Intelligence <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.39707)] <br>

**LOCO: Local Light-Aware Object Compositing with Spatially Varying Illumination-Augmented Data** <br>
*Jinseo Jeong, Hyunsoo Kim, Junseo Koo, Junhyeog Yun, Gunhee Kim, Soo Ye Kim.* <br>
**Image Compositing**, Seoul National University & Adobe Research <br>
NeurIPS 2026 (accepted). [[PDF](https://arxiv.org/abs/2611.39569)] [[Conference](https://neurips.cc/virtual/2026/poster/153475)] [[Project](https://jinseo.kr/LOCO)] <br>

**DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing** <br>
*Jeahun Sung, Seungho Choi, Taekyung Kim, Jihyong Oh.* <br>
**Image Editing / Evaluation**, Chung-Ang University & NAVER AI Lab <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.39488)] [[Project](https://cmlab-korea.github.io/DOMINO/)] <br>

**PhyScale: Physically Grounded Object Size Correction in Text-to-Image Generation** <br>
*Lingxiao Li, Ledell Wu, Boqing Gong.* <br>
**Image Editing**, Boston University & Creatify AI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.38935)] [[Project](https://lingxiao-li.github.io/physcale/)] <br>

**Taming Video Generative Models for One-Step Mask-Free Video Overlay Removal** <br>
*Zijie Lou, Xiangwei Feng, Jifei Che, Xiaochao Qu, Luoqi Liu, Ting Liu.* <br>
**Video Restoration**, MT Lab, Meitu <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.38788)] <br>

**SPACE-SET: Staged Pixel-Space Adaptation of Conditioning and EO Generation for Low-Step SAR-to-EO Translation** <br>
*Hyunseo Lee, Jeonghyeok Do, Munchurl Kim.* <br>
**SAR-to-Optical Translation**, KAIST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.38782)] [[Project](https://kaist-viclab.github.io/SPACE-SET_site)] <br>

**SPECTRA: Source-Preserving Editing with Cross-Scale Transform and Representation Adaptation** <br>
*Md Sakib Hossain Shovon, Dahee Kwon, Jaesik Choi.* <br>
**Image Editing**, KAIST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.38712)] <br>

**DiffCTE: Consistent Style Text Editing with Diffusion Model** <br>
*Xiangxiang Wang, Huang Chen, Bing Liu, Haoyu Cao, Xin Li, Yinsong Liu, Deqiang Jiang, Xing Sun.* <br>
**Scene Text Editing**, Tencent YouTu Lab <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.38390)] <br>

**DORS: A Compact Dual-Observation Reverse Solver for Linear Inverse Problems** <br>
*Fengyang Xiao, Jingjia Feng, Xinge Guo, Zheng Chen, Baoxi Feng, Guanyi Qin, Chunming He, Sina Farsiu.* <br>
**Image Restoration**, Duke University & Shanghai Jiao Tong University & National University of Singapore <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.38353)] <br>

**StablePrivacy: Zero-Shot Full-Body Video Anonymization Using Diffusion Models For Downstream Data Utility** <br>
*Rohit Bharadwaj, Duolikun Danier, Zhenzhang Ye, Jugesh Sundram, Laura Sevilla-Lara, Hakan Bilen.* <br>
**Video Anonymization**, University of Edinburgh & Toyota Motor Europe <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2611.38312)] [[Project](https://rohit901.github.io/stable-privacy/)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion** <br>
*Rui Chen, Yue Gong, Xiang Li, Dongliang Shao, Le Zhang, Jun Huang, Xiaochao Qu, Luoqi Liu, Junlin Hu, Ting Liu.* <br>
**Image Editing**, Beihang University & MT Lab, Meitu <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37846)] [[Project](https://cr-1201.github.io/IntrinsicLayers/)] <br>

**Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators** <br>
*Shen Ou-Yang, Dong Chen, Xianhui Lin, Xiaoming Li.* <br>
**Portrait Editing**, Tsinghua University & Nanjing University & vivo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37825)] [[Project](https://shenouy03.github.io/simshoot)] <br>

**Beyond a single frame: multi-frame reflection removal** <br>
*Yu Chen, Xi Tong, Jinlei Li, Chunyu Zhu, Zixuan Chen, Du Chen, Zhe-Ming Lu, Zewei He.* <br>
**Image Restoration**, Zhejiang University & Huanjiang Laboratory & Xidian University & The Chinese University of Hong Kong & vivo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37792)] <br>

**Every Model Has Its Moment: Multi-Diffusion Hypothesis Sharing for Real-World Image Super-Resolution** <br>
*Zhong Ji, Yiliang Zhao, Jingren Liu, Kanzhi Wu.* <br>
**Image Super-Resolution**, Tianjin University & vivo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37728)] <br>

**ERASCORE: Reference-Free Evaluation of Scene-Consistent Object Removal** <br>
*Yoojeong Lee, Sehwa Lee, Seogkyu Jeon, Kibeom Hong.* <br>
**Image Editing / Evaluation**, Sookmyung Women’s University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37589)] <br>

**PHANTESA: Projection Harmonizes Anatomical Non-paired Trajectories, Enforcing Subject-specific Alignment for Synthesizing Missing Scans from Brain MRI** <br>
*Yu Deng, Salah Ghamizi, Daniele Perlo, Georgia Kanli, Byung-Woo Hong, Olivier Keunen.* <br>
**Medical Image Translation**, Luxembourg Institute of Health & Chung-Ang University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37448)] <br>

**Hint-AUC: Deterministic Region-based Hint Generation for Line Art Colorization Evaluation** <br>
*Koki Madono, Yuan Mingcheng, Edgar Simo-Serra.* <br>
**Image Colorization / Evaluation**, Waseda University <br>
IEEE TVCG 2026. [[PDF](https://arxiv.org/abs/2611.37315)] [[DOI](https://doi.org/10.1109/TVCG.2026.3738401)] [[Project](https://madonokouki.github.io/projects/hintauc/)] [[GitHub](https://github.com/MADONOKOUKI/DetFill-with-DHT)] <br>

**FCEdit: Frequency-Calibrated Endpoint Correction for Source-Consistent Inversion-Free Flow Editing** <br>
*Soyun Lee, Chaewon Park, Sehwa Lee, Tae-Kyun Kim, Kibeom Hong.* <br>
**Image Editing**, Sookmyung Women’s University & KAIST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.37258)] <br>

**HumanCtrl-Bench: Evaluating Controllability in Human-Centric Audiovisual Generation and Editing** <br>
*Xiyang Li, Tengjie Li, Tao Liu, Rong Qin, Ke Lin, Youzheng Wu, Xiaodong He.* <br>
**Video Editing / Evaluation**, JD Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.36824)] <br>

**ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation** <br>
*Kehong Gong, Guanli Hou, Xiaoxu Zheng, Seunghun Lee, Mingxi Xu, Zhengyu Li, Daisheng Jin, Yichen Zhou, Weijia Wu, Xiaoyu He, Mingyuan Zhang, Michael Bi Mi.* <br>
**Video Editing / Dataset**, Huawei Technologies & Huawei Noah Research Institute <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.36315)] [[Project](https://garfield-kh.github.io/ProxyVerse-15K/)] <br>

**IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion** <br>
*Chia-Ming Lee, Ming-Ching Chang, Xin Li, Hong-Han Shuai, Yu-Lun Liu, Chih-Chung Hsu.* <br>
**Makeup Transfer / Image Editing**, University at Albany, SUNY & National Yang Ming Chiao Tung University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35956)] [[Project](https://ming053l.github.io/IrisMix/)] <br>

**VideoBanana: Agentic Multi-Turn Conversational Video Editing** <br>
*Jiayi Zhang, Xiangbo Gao, Vardhan Dongre, Franck Dernoncourt, Ryan A. Rossi, Zhengzhong Tu.* <br>
**Video Editing**, The University of Texas at Austin & Texas A&M University & University of Illinois Urbana-Champaign & Adobe Research & Zillow <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35928)] [[Project](https://jiayizhanga.github.io/VideoBanana)] [[GitHub](https://github.com/taco-group/VideoBanana)] <br>

**TriDiT: Accelerating Video Editing via Dynamic Source Token Compression** <br>
*Han Wu, Songhua Liu.* <br>
**Video Editing**, Tianjin University & Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35927)] [[Project](https://kimberley2006.github.io/TriDiT-page/)] [[GitHub](https://github.com/Kimberley2006/TriDiT)] <br>

**FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning** <br>
*Zhiyang Guo, Yanni Zhang, Hanlei Guo, Haolin Lu, Alan Zhao, Ran Zhang.* <br>
**Video Relighting**, Tencent & University of California <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35735)] [[Project](https://jasongzy.github.io/FiatLux/)] <br>

**RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring** <br>
*Sicheng Yang, Song Fei, Tian Ye, Jianan Sun, Bin Chen, Yu Wang, Lei Zhu.* <br>
**Image Deblurring**, The Hong Kong University of Science and Technology (Guangzhou) & Honor Device & The Hong Kong University of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35700)] [[GitHub](https://github.com/script-Yang/rawmoment)] [[Data](https://huggingface.co/datasets/yscript/RawMoment)] <br>

**DeltaStyle: Residual Reuse for Efficient Streaming Video Stylization** <br>
*Naoto Nishida.* <br>
**Video Stylization**, The University of Tokyo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35664)] <br>

**R²LR: Reliable Reward Learning for High-Fidelity Reference-Based Image Editing** <br>
*Xijie Huang, Donghao Luo, Chao Wen, Chengming Xu, Peng Tang, Caoshuo Li, Xu Peng, Yongqi Yang, Xuyi Hu, Junyi He, Chengjie Wang, Yanwei Fu.* <br>
**Image Editing / Evaluation**, Fudan University & Tencent YouTu Lab & University of Cambridge & Shanghai Innovation Institute <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35658)] <br>

**DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators** <br>
*Jiayi Wu, Haoming Cai, Cornelia Fermuller, Yezhou Yang, Furong Huang, Christopher Metzler, Yiannis Aloimonos.* <br>
**Video Editing**, University of Maryland, College Park & Arizona State University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35509)] [[Project](https://jiayi-wu-leo.github.io/duoedit/)] <br>

**EmbroMaster: Controllable Multi-Stitch Embroidery Synthesis with Craft-Aware Planning** <br>
*Zhanlin Chen, Zheng Gu, Hao Liang, Wenhua Shi, Xin Jin, Jing Huo, Yang Gao.* <br>
**Style Transfer**, Nanjing University & Shenzhen University & Shanghai Institute of Technology & Beijing Electronic Science and Technology Institute & Beijing Institute for General Artificial Intelligence <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35475)] [[Project](https://njuczl.github.io/EmbroMaster/)] <br>

**TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing** <br>
*Samuel Teodoro, Soo Ye Kim, Jihyong Oh, Munchurl Kim.* <br>
**Video Editing**, KAIST & Adobe Research & Chung-Ang University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35430)] [[Project](https://kaist-viclab.github.io/taco-zero-site/)] <br>

**GUIDE: Guided Unbiased Image Diffusion for Endoscopy** <br>
*Siddhartha Kapuria, Naruhiko Ikoma, Joga Ivatury, Sandeep Chinchali, Farshid Alambeigi.* <br>
**Medical Image Editing / Data Augmentation**, The University of Texas at Austin & The University of Texas MD Anderson Cancer Center <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35317)] <br>

**SynthHair: Leveraging MetaHumans for a High-Quality 4K Hair Matting Dataset** <br>
*Markus Karmann, Shile Li, Qi Zhang, Peng-Tao Jiang, Bo Li, Puneet K. Dokania, Philip Torr, Onay Urfalioglu.* <br>
**Image Matting / Dataset**, University of Oxford & vivo Tech Research & vivo BlueImage Lab <br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[PDF](https://arxiv.org/abs/2611.35303)] [[Conference](https://neurips.cc/virtual/2026/poster/139817)] [[GitHub](https://github.com/mkarmann/synth-hair)] <br>

**UltraEdit: Text-Guided Editing with Adaptive Coupling** <br>
*Xinru Jiang, Armand Comas, Lei Lu, Yizhou Zhao, Xi Xiao, Chenrui Ma, Xiaomeng Yang, Xiao Wang, Octavia Camps, Lin Zhao.* <br>
**Image Editing**, Northeastern University & Google & Amazon & Carnegie Mellon University & University of Alabama at Birmingham & University of Virginia & Oak Ridge National Laboratory <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35262)] [[Project](https://oshikaka.github.io/UltraEdit/)] [[GitHub](https://github.com/Oshikaka/UltraEdit)] [[Data](https://huggingface.co/datasets/Oshikaka/SPRITE)] <br>

**ARCO: Regression-Anchored Controllable Diffusion for OCT-to-OCTA Translation** <br>
*Jinpeng Liao, Tianyu Zhang, Chunhui Li.* <br>
**Medical Image Translation**, University of Dundee <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.35261)] <br>

**Improving and Expanding Video Editing Capabilities Without Videos** <br>
*Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, Louis-Philippe Morency.* <br>
**Video Editing**, Carnegie Mellon University & Nanyang Technological University & University of Technology Sydney & University of Michigan <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.34941)] [[Project](https://i2v-transfer.github.io)] <br>

**High-Fidelity Image Matting with Pixel-Space Diffusion Transformers** <br>
*Baihan Yang, Xin Lin, Yufan Wei, Baiang Li, Yuheng Liu, Juanxi Tian, Xiaohui Xie, Truong Nguyen.* <br>
**Image Matting**, University of California San Diego & Princeton University & University of California Irvine & Nanyang Technological University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.34929)] [[Project](https://white-yc.github.io/pixelmatte/)] <br>

**PreserveReward: Reliable Consistency Reward Modeling for Image Editing via Dual-Teacher On-Policy Self-Distillation** <br>
*Xueheng Li, Yong Liu, Wen Xue, Shi-Yu Tian, Zhuofan Xia, Chengjun Xie, Yipeng Sun, Simiu Gu.* <br>
**Image Editing / Evaluation**, JD.com & University of Science and Technology of China & South China University of Technology & Nanjing University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.34446)] <br>

**LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing** <br>
*Yankuan Chi, Xin Lin, Baihan Yang, Yuheng Liu, Jason Li, Truong Nguyen.* <br>
**Image Editing**, University of California San Diego & University of California Irvine & Nanyang Technological University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33885)] [[Project](https://ykchizs.github.io/layoutrecall.github.io/)] <br>

**X-Matte: VAE-Free Pixel-Space Flow Matching for Single-Step Image Matting** <br>
*Zanyi Wang, Jiaang Li, Dengyang Jiang, Ziru Wang, Chengzu Li, Davit Abrahamyan, Harry Yang, Serge Belongie, Mengmeng Wang.* <br>
**Image Matting**, University of California San Diego & University of Copenhagen & HKUST & Independent Researcher & University of Cambridge & Zhejiang University of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33874)] <br>

**Structured Noise Diffusion for Echocardiography Haze Removal** <br>
*Zike Luo, Hao Li, Mengxiao Wang, Qingya Li, Ching-Hui Sia, Lei Li.* <br>
**Medical Image Restoration** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33860)] <br>

**Hybrid Reinforcement Learning for One-step Degraded Infrared and Visible Image Fusion** <br>
*Hongwei Yu, Daoqing Zha, Jiawei Li, Yancheng Bai, Lei Sun, Xiangxiang Chu.* <br>
**Image Fusion**, University of Science and Technology Beijing & Amap, Alibaba Group <br>
NeurIPS 2026 (accepted spotlight). [[PDF](https://arxiv.org/abs/2611.33857)] [[Conference](https://neurips.cc/virtual/2026/poster/148710)] [[Project](https://yuhongwei22.github.io/onehrl-site/)] <br>

**Recovering What Matters, Transferring Only What Is Reliable: Toward Precise Reference-Based Super-Resolution** <br>
*Sihan Ji, Wenxin Chen, Yue Shi, Jiezhang Cao.* <br>
**Image Super-Resolution**, Shanghai Jiao Tong University & University of Michigan & Shanghai Artificial Intelligence Laboratory <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33455)] <br>

**MotifFlow: Training-Free, Self-Contained Style Transfer from Color to Motif in Rectified Flow Transformers** <br>
*Chun Xie, Itaru Kitahara.* <br>
**Style Transfer**, University of Tsukuba <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33371)] <br>

**StyleID++: Position-Decoupled and Structure-Coherent Style Retrieval across Diffusion Architectures** <br>
*Chun Xie, Itaru Kitahara.* <br>
**Style Transfer**, University of Tsukuba <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33323)] <br>

**RePix-VFI: Re-rendering Observed Pixels for Video Frame Interpolation with Generative Priors from One-Step Diffusion** <br>
*Dayeon Kim, Jeonghyeok Do, Munchurl Kim.* <br>
**Video Frame Interpolation**, KAIST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.33016)] [[Project](https://kaist-viclab.github.io/RePix-VFI_site)] <br>

**TokenMatte: Unlocking T2V Diffusion Priors for Pixel-Native Video Matting** <br>
*Zanyi Wang, Dengyang Jiang, Fengfei Yu, Shilong Liu.* <br>
**Video Matting**, University of California San Diego & HKUST & Princeton University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32675)] <br>

**FewRef-5: Fixed-Reference Test-Time Adaptation for Virtual Staining** <br>
*Wenxuan Wang, Liwen Wang, Mingmin Wu, Xingbo Dong, Zhe Jin.* <br>
**Virtual Staining**, Anhui University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32591)] <br>

**Déjà-VAE: Training-Free Consistent Editing with Pseudo-Invertible Encoders and Latent Back-Projection** <br>
*Ron Libman, Yamit Ehrlich, Ohad Fried, Assaf Shocher.* <br>
**Image Editing**, Technion – Israel Institute of Technology & Reichman University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32501)] <br>

**Every Edit Its Own Budget: Per-Instruction Token Freezing for Training-Free Acceleration of Multi-Edit Image Editing** <br>
*Jyotirmoy Nath, Neeraj Kumar, Brejesh Lall.* <br>
**Image Editing**, Indian Institute of Technology Delhi & Adobe <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32407)] <br>

**BEACON: Learning Observation-Conditioned Starting Points for Guided Conditional Flow Matching in Microscopy** <br>
*Anirban Ray, Florian Jug.* <br>
**Microscopy Image Restoration**, Human Technopole & Technische Universität Dresden <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32406)] <br>

**MYSTIQUE: Few-Shot Facial Identity Transfer with Performance Preservation** <br>
*Shihan Cheng, David Hyde, Junting Deng, Michael Bao, Paul Debevec, Roshni Cooper, Soshi Shimada.* <br>
**Image Editing**, Vanderbilt University & Carnegie Mellon University & Netflix <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32232)] <br>

**Interpretable Orthogonal Latent Diffusion with Scale-Selective Uncertainty for Medical Image Super-Resolution** <br>
*Onkar Jadhav, Tim French.* <br>
**Medical Image Super-Resolution**, University of Western Australia <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32135)] <br>

**EditText: Structure-Aware Generation and Selective Visual Transport for Fine-Grained Text Editing** <br>
*Zhaobin Chu, Guandong Li, Xin Lv, Zhiwei Zeng.* <br>
**Scene Text Editing**, University of Science and Technology of China & iFlytek <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.32134)] <br>

**Denoising Diffusion with Progressive Posterior Sampling** <br>
*Zeyu Luo, Shuai Huang.* <br>
**Image Restoration**, Auburn University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.31558)] <br>

**Diffutoon-2: Toon Shading with Video Diffusion Models** <br>
*Yuze Sun, Zhongjie Duan, Yingda Chen, Jingjing Chen.* <br>
**Video Stylization**, Shanghai Jiao Tong University & ModelScope Team, Alibaba Group & Fudan University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.30945)] [[Github](https://github.com/modelscope/DiffSynth-Studio)] <br>

**LiveMirror: Real-Time Diffusion Virtual Try-On on a Consumer GPU and Its Self-Supervised Adaptation to Indian Ethnic Wear** <br>
*Jigyansha Jeevan Rout, Sukanta Kumar Sabut.* <br>
**Virtual Try-On**, KIIT Deemed to be University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.30461)] <br>

**ToWo-VTON: Take-Off Wear-On Virtual Try-On via Topology-aware Decoupling** <br>
*Zhenchen Wan, Tianxi Chen, Runqi Lin, Tianyi Bo, Ce Chen, Jiaxin Huang, Yanwu Xu, Tongliang Liu, Mingming Gong.* <br>
**Virtual Try-On**, University of Sydney & University of Melbourne & University of Oxford & MBZUAI & Google <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.30203)] <br>

**SF-Flow: Spectral Flow Matching with High Structural Fidelity for Hallucination-Suppressed Scientific Image Generation** <br>
*Zehua Wang, Patxi Fernandez-Zelaia, Mohamed Wahib, Xiao Wang, Isaac Lyngaas, Amir Koushyar Ziabari, Ferdinando Fioretto.* <br>
**Image-to-Image Translation**, University of Virginia & Oak Ridge National Laboratory & RIKEN <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.30073)] <br>

**FolioWeaver: A LayerGraph-Grounded Agent for Layered Image Generation and Editing** <br>
*Wentao Lu, Shengzhe Cui, Xihao Wu, Dingxin Yan, Yixuan Qin, Pengfei Fang.* <br>
**Image Editing**, Southeast University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.30067)] [[Data](https://huggingface.co/datasets/FolioWeaver/LayerFolio)] <br>

**Seeing vs. Knowing: Counterfactual Supervision and Correction for 3D-Aware Object Editing** <br>
*Jian Zhang, Zhijun Zhang.* <br>
**Image Editing**, South China University of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.29542)] <br>

**PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics** <br>
*Conghan Yue, Yuanjie Chen, Yunyan Xiao, Zeyu Peng, Xingsong Ye, Ya Gao, Yanglin Huang, WeiYao Zhang, Yue Han, Zhineng Chen, Yu-Gang Jiang.* <br>
**Video Editing / Evaluation**, Fudan University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.29184)] [[Project](https://phycove.github.io)] [[Github](https://github.com/Hammour-steak/PhyCoVE)] [[Data](https://huggingface.co/datasets/ccmoony/PhyCoVE)] <br>

**TesseraFlow: Scalable Video Diffusion for Dynamic Medical Imaging Inverse Problems** <br>
*Atakan Topcu, Mohammadhossein Momeni, Alfredo De Goyeneche, Michael Lustig.* <br>
**Medical Image Restoration**, University of California, Berkeley & Voio <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.29099)] [[Github](https://github.com/mikgroup/TesseraFlow)] <br>

**XShot: Cross-Shot Video Object Insertion from a Reference Video** <br>
*Bangxun Tang, Chen Chen.* <br>
**Video Editing**, University of California Irvine & University of Central Florida <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.28942)] <br>

**Omni-H3-Image: Constrained Foundation Priors Usher in a New Era of All-in-One Blind Image Restoration** <br>
*Zihao He, Songhua Liu.* <br>
**Image Restoration**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.28836)] [[Github](https://github.com/RedRoman/Omni-H3)] <br>

**ReCoRain: Reliability-Coupled Content and Noise Conditioning for Event-Guided Video Deraining** <br>
*Runzhe Li, Zhaocheng Yu, Binbin Song, Kui Jiang, Junjun Jiang, Xianming Liu.* <br>
**Video Restoration**, Harbin Institute of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.28717)] <br>

**TOGO: Take One Image Editor, Get One Video Editor for Free** <br>
*Yixuan Luo, Jose Caballero, Yanjing Li.* <br>
**Video Editing**, University of Chicago & Epic Games & Northeastern University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.28397)] <br>

**Causal Dioramas: Controllable Video Generation, Revision and Editing via Intervention** <br>
*Yifan Shen, Xinyi Yang, Peiyuan Zhu, Yichang Jian, Jinyuan Hu, Xilin He, Fengming Zhu, Guangyi Chen, Kun Zhang.* <br>
**Video Editing**, Mohamed bin Zayed University of Artificial Intelligence & Tencent & Carnegie Mellon University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.28098)] <br>

**Solar-Conditioned Flow Matching for Multitemporal Aerial Visible-to-Infrared Image Translation** <br>
*Wenwen Fang, Bingwei Hui, Xin Chen, Zhongzhen Sun, Zhenfeng Shao.* <br>
**Image-to-Image Translation**, National University of Defense Technology & Wuhan University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.27501)] <br>

**What Stays in the Picture? From Redundant Instructions to Dependency-Aware Image Editing** <br>
*Zi-Jun Wang, Yu Lin, Zhilin Zhao.* <br>
**Image Editing**, Sun Yat-sen University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.27388)] <br>

**Borrow the Style, Follow the Prompt: Progressive Reference-Guided Stylization** <br>
*Yu Lin, Zi-Jun Wang, Zhilin Zhao.* <br>
**Style Transfer**, Sun Yat-sen University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.27360)] <br>

**V2VFusion: Text-Controlled Video-to-Video Diffusion for Degradation-Aware Video Fusion** <br>
*Jiajun Chen, Han Xu, Yunfei Huang, Zhuoya Zhang, Guangcan Liu, Jiayi Ma.* <br>
**Video Fusion**, Southeast University & Wuhan University <br>
NeurIPS 2026 (accepted poster). [[PDF](https://arxiv.org/abs/2611.27063)]
[[Conference](https://neurips.cc/virtual/2026/poster/153740)]
[[Github](https://github.com/ChenDoubleJ/V2VFusion)] <br>

**Causal Diffusion for Extreme Super-Resolution in Interactive Games** <br>
*Christina Zhang, Jenna Kang, Colin Groth, Akshay Jindal, Stavros Diolatzis, Qi Sun.* <br>
**Video Super-Resolution**, New York University & Intel <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.26963)] <br>

**Text-Aware, Vision-Blind: How Multimodal Image Editing Systems Handle Unsafe Inputs** <br>
*Ziqing Yang, Yixin Wu, Michael Backes, Yang Zhang.* <br>
**Image Editing Benchmark**, CISPA Helmholtz Center for Information Security & The Hong Kong University of Science and Technology (Guangzhou) & The Hong Kong University of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.26569)] <br>

**Fixing the Last Mile: Failure-Aware Image Restoration with Region-Specific Guidance** <br>
*Hongyu An, Fanghua Yu, Kainan Yan, Luc Van Gool, Chao Dong, Jinjin Gu.* <br>
**Image Restoration**, INSAIT, Sofia University & University of Hong Kong & Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences & Shenzhen University of Advanced Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.26456)] <br>

**FlexVSR: Continuous-Scale Super-Resolution for Streaming Video Generation** <br>
*Ji Wang, Haonan An, Jiasheng Zhang, Renlong Chen.* <br>
**Video Super-Resolution**, Philo AI & City University of Hong Kong <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.26178)] <br>

**One-to-Many: Diverse and Bidirectional Image-to-Image Translation via Rectified Flow** <br>
*Sho Shimotsumagari, Seiichi Uchida, Shumpei Takezaki.* <br>
**Image-to-Image Translation**, Kyushu University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.26058)] <br>

**Multi-View Transformer with Geometry-Guided Multi-Modal ControlNet for 3D Virtual Try-On** <br>
*Sarthak Batra, Armin Mustafa, Adrian Hilton.* <br>
**Virtual Try-On**, University of Surrey <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.25979)] <br>

**Inject Where It Matters: Objective-Dependent Feature Control in Rectified-Flow Image Editing** <br>
*Nina Goncharova, Alexandra Ivanova, Aibek Alanov.* <br>
**Image Editing**, HSE University & FusionBrain Lab <br>
NeurIPS 2026 PriGM Workshop (accepted poster). [[PDF](https://arxiv.org/abs/2611.25811)] <br>

**TRACE: Attribute Execution for Sequential Image Editing** <br>
*Xiyang Zhang, Yuanhe Tian, Hongzhi Wang, Yan Song.* <br>
**Image Editing**, Harbin Institute of Technology & Zhongguancun Academy & Zhongguancun Institute of Artificial Intelligence & University of Science and Technology of China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.25648)] <br>

**TileCache: Serving Multi-Round Diffusion Image Editing with Compressed Activation Caches** <br>
*Yuyang Tian, Desen Sun, Shuncheng Jie, Lishan Yang, Sihang Liu.* <br>
**Image Editing**, University of Waterloo & George Mason University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.20246)] <br>

**Beyond Resemblance: Image Fusion Reimagined** <br>
*Hao Zhang, Yumin Huang, Linfeng Tang, Junjun Jiang, Jiayi Ma.* <br>
**Image Fusion**, Wuhan University & Harbin Institute of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.25453)] <br>

**Zero to Four Views: Unified Panorama Generation and Preference RL for Unobserved Regions** <br>
*Rui Hong, Xugang Ye, Jana Košecká, Kai Fan.* <br>
**Image Outpainting**, George Mason University & Independent Researchers <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.25389)] <br>

**H3Remover: Reinforcing Video Object Removal without Paired Data** <br>
*Kangjie Chen, Xiangyu Li, Jinhao Deng, Dongbin Zhang, Chaoda Zheng, Shijia Chen, Yuqi Zhang, Choo Sin Wai, Boyi Sun, Puyi Wang, Yu Zhang, Xianming Liu, Boyang Wang.* <br>
**Video Editing**, XPENG & Tsinghua University & University of Chinese Academy of Sciences & Chinese University of Hong Kong <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.24633)]
[[Project](https://chenkangjie1123.github.io/H3Remover/)]
[[Github](https://github.com/chenkangjie1123/H3Remover)]
[[Model](https://huggingface.co/chenkangjie1123/H3Remover)] <br>

**MLIE-CoT: Chain-of-Thought Reasoning via Multi-Level Image Editing** <br>
*Baichuan Yang, Dongyuan Xu, Zhao Yang, Yong Liu, Bing Su.* <br>
**Image Editing**, Renmin University of China & Zhongguancun Academy <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.24433)]
[[Github](https://github.com/yang031119/MLIE-CoT)] <br>

**GenRF: Generative Registration-free Image Fusion** <br>
*Linfeng Tang, Zhijun Fan, Yang Chen, Zizhuo Li, Hao Zhang, Jiayi Ma.* <br>
**Image Fusion**, Wuhan University & Raytron Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.24157)] <br>

**CURVTON-205K: A Mask-Free Difficulty-Stratified Synthetic Dataset for Robust and Scalable Virtual Try-On** <br>
*Dipan Bartaula, Anuj Shrestha, Ankit Belbase, Anish Bishwakarma, Saroj Poudel, Samip Ghimire, Shashank Bhatta, Eric Arazo, Binod Bhattarai.* <br>
**Virtual Try-On / Dataset**, Tribhuvan University & NAAMII & Fogsphere (Redev.AI Ltd) & University of Aberdeen <br>
arXiv 2026; accepted at WACV 2027. [[PDF](https://arxiv.org/abs/2611.24042)]
[[Project](https://curvton2.github.io/curvton/)]
[[Github](https://github.com/curvton2/CURVTON_205K)]
[[Data](https://huggingface.co/datasets/curvton2/curvton2)] <br>

**Image-Condition-Controlled Diffusion Network with Large-Scale CT Pretraining for CT-Free Attenuation Correction in Dynamic Cardiac PET** <br>
*Zhejia Zhang, Scott M. Leonard, Jinkui Hao, Ryan J. Avery, Richard L. Weinberg, Bo Zhou.* <br>
**Medical Image Translation**, Northwestern University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.23672)] <br>

**Isthmus: Bridging Supervision Islands Restores Uncertainty and Stability in One-Step Flows** <br>
*Luming Yang, Siqing Li, Haoxian Liu, Zhenyu Bu, Jiazheng Zhu, Alper Yilmaz.* <br>
**Image Inpainting**, Ohio State University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.23616)] <br>

**Reimagine Video Dynamics: A Unified Framework for Video Editing with Editable Spatiotemporal Tokens** <br>
*Yu Yuan, Yawen Lu, Guoxian Song, Kevin Duarte, Ratheesh Kalarot, Di Chang, Xijun Wang, Stanley H. Chan.* <br>
**Video Editing**, Adobe & Purdue University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.36496)]
[[Project](https://yuyuanspace.com/RVD/)]
[[Github](https://github.com/pandayuanyu/RVD)] <br>

**OmniEdit-Bench: A Comprehensive Benchmark for Instruction-based Video Editing** <br>
*Chenxuan Miao, Yutong Feng, Yi Lu, Yunfeng Yan, Donglian Qi, Shiwei Zhang, Yu Liu, Xi Chen, Hengshuang Zhao.* <br>
**Dataset / Evaluation**, University of Hong Kong & Alibaba Group & Zhejiang University & Peking University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.05049)]
[[Project](https://omniedit-bench.github.io)]
[[Data](https://huggingface.co/datasets/OmniEdit-Bench/OmniEdit-Bench)] <br>

**Localize, Don't Beautify: Client-Side Control of Image-Editing APIs for Cosmetic Surgery Previews** <br>
*Sukhrobbek Ilyosbekov.* <br>
**Image Editing / Evaluation**, Northeastern University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.02841)] <br>

**Frequency-consistent conditional diffusion residual refinement network for small-sample GPR B-scan image restoration** <br>
*Dengfeng Chen, Yingjun Liu, Wei Liang, Liang Zhao, Tunliang Meng.* <br>
**Image Restoration**, Xi’an University of Architecture and Technology & XAUAT Engineering Technology Co., Ltd <br>
Measurement Science and Technology 2026. [[Paper](https://doi.org/10.1088/1361-6501/aebb56)] <br>

**LUTBench: Benchmarking Text-Driven Photographic Look Transfer** <br>
*Chuanzhi Xu, Boyu Wei, Chengkun Yue, Xuanhua Yin, Yiyang Li, Chupeng Liu, Zihan Deng, Weidong Cai.* <br>
**Dataset / Evaluation**, University of Sydney & Indiana University & University of Hong Kong <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.23113)]
[[Repository](https://github.com/LouckXu/LUTBench)] Repository reserved; code and data are not yet released. <br>

**ConserveEdit: Source-Anchored Transactions for Drift-Bounded Iterative Image Editing** <br>
*Shuyang Jiang, Fucheng Deng, Yuchuan Luo, Zhenyu Wu.* <br>
**Image Editing**, University of California, Los Angeles & Aimakj & National University of Defense Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.22724)] <br>

**REVEAL: Reconstructing Video Amodal Content via Language and Flow Guidance** <br>
*Minh Tran, Winston Bounsavy, Ngan Le.* <br>
**Video Editing**, University of Arkansas <br>
TMLR 2026. [[PDF](https://arxiv.org/abs/2611.22645)]
[[Project](https://uark-aicv.github.io/REVEAL/)]
[[OpenReview](https://openreview.net/forum?id=pbTFy1bNyZ)] <br>

**Motion-Aware Reward Modeling for Instruction-Guided Video Editing** <br>
*Li Li, Xiangbo Gao, Bo Ni, Samyadeep Basu, Viet Dac Lai, Jing Shi, Seunghyun Yoon, Gang Wu, Yu Wang, Thien Huu Nguyen, Tyler Derr, Franck Dernoncourt, Zhengzhong Tu, Yue Zhao.* <br>
**Video Editing**, University of Southern California & Texas A&M University & Vanderbilt University & Adobe & University of Georgia & Amazon <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.22495)] <br>

**Domain-Tuned Diffusion Super-Resolution for 4K Facial Asset Maps** <br>
*Elly Akhoundi, Mathieu Lamarre, Thibault Goyallon, Patrick Anderson, Étienne Danvoye.* <br>
**Image Super-Resolution**, Electronic Arts <br>
SIGGRAPH Asia 2026 Technical Communications. [[PDF](https://arxiv.org/abs/2611.21890)]
[[Proceedings](https://doi.org/10.1145/3829339.3847845)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=tcom_170&sess=sess191)] <br>

**PromptPack: Training-Free Augmentation of Diffusion Editors for Intent-Aligned Spatial and Semantic Control** <br>
*Sophia Zalewski, Mustafa Munir, Enting Liu, Anjul Patney, David Dynerman.* <br>
**Image Editing**, NVIDIA <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.21865)] <br>

**Rethinking Perceptual Similarity for Remote Sensing: Multi-Layer Attention Scoring and Human Preference Benchmarking** <br>
*Eli Underwood, Marc Bosch, Neil Joshi, Jeffrey Wen, Myron Brown.* <br>
**Dataset / Evaluation**, Johns Hopkins University Applied Physics Laboratory & Duke University <br>
arXiv 2026; accepted at WACV 2027. [[PDF](https://arxiv.org/abs/2611.21816)]
[[Github](https://github.com/pubgeo/rspd)] Benchmark images are pending release. <br>

**StyleComposer: Training-Free Multi-Reference Style Composition** <br>
*Sanghyeok Lee, Jihye Kang, Namhyuk Ahn.* <br>
**Style Transfer**, Inha University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.05213)] <br>

**Evaluation-Verification Reward for Consistent Multi-Reference Image Editing** <br>
*Yingmao Miao, Pengfei Zhang, Xiaochen Lv, Meng Yu, Lei Sun, Xiangxiang Chu, Chao Shen, Chenhao Lin.* <br>
**Image Editing**, Xi’an Jiaotong University & Amap & Shanghai Jiao Tong University <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2607.29025)]
[[Proceedings](https://doi.org/10.1145/3829340.3842333)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=papers_2232&sess=sess149)]
[[Github](https://github.com/AMAP-ML/EVR)]
[[Model](https://huggingface.co/moore12138/EVR_checkpoint)]
[[Data](https://huggingface.co/datasets/moore12138/EVR_dataset)] <br>

**Geometry-Instructed Video Editing** <br>
*Chirui Chang, Xiaoyang Lyu, Yi-Hua Huang, Haoru Tan, Shizhen Zhao, Yikang Ding, Jianmin Bao, Xin Tao, Pengfei Wan, Xiaojuan Qi.* <br>
**Video Editing**, University of Hong Kong & Kuaishou Technology <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2606.24225)]
[[Proceedings](https://doi.org/10.1145/3829340.3842304)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=papers_2071&sess=sess151)]
[[Project](https://geometry-instructed-video-editing.github.io/give/)] <br>

**Controllable Texture Tiling via Diffusion Transformers with Transformed Rotary Embeddings** <br>
*Junrong Huang, Zhiyuan Zhang, Rui Tang, Hongbo Fu, Jing Liao.* <br>
**Image Editing**, City University of Hong Kong & Manycore Tech Inc. & Hong Kong University of Science and Technology <br>
SIGGRAPH 2026 Conference Papers. [[PDF](https://arxiv.org/abs/2606.22945)]
[[DOI](https://doi.org/10.1145/3799902.3811172)] (arXiv title: *Controllable Texture Tiling with Transformed RoPE-Enhanced Diffusion Models*)
[[Github](https://github.com/junrongh/ControlTile)]
[[Model](https://modelscope.cn/models/heika94/control-tile/summary)]
[[Data](https://modelscope.cn/datasets/heika94/ctile-dataset)] <br>

**SciForma: Structure-Faithful Generation of Scientific Diagrams** <br>
*Yuxuan Luo, Peng Zhang, Xinjie Zhang, Xun Guo, Zhouhui Lian, Yan Lu.* <br>
**Image Editing**, Peking University & Zhejiang University & Microsoft Research Asia <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2607.18091)]
[[Proceedings](https://doi.org/10.1145/3829340.3842172)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=papers_1149&sess=sess149)]
[[Project](https://microsoft.github.io/SciForma/)]
[[Github](https://github.com/microsoft/SciForma)]
[[Model (9B)](https://huggingface.co/LoYuXrqw/SciForma-9B)]
[[Model (Base)](https://huggingface.co/LoYuXrqw/SciForma-Base)]
[[Data](https://huggingface.co/datasets/microsoft/SciFormaData-700K)]
[[Benchmark](https://huggingface.co/datasets/microsoft/SciFormaBench)] <br>

**BridgeEdit: Scaling Bridge Models for Precise Image Editing** <br>
*Rui Song, Guo-Hua Wang, Tongda Xu, Tianyu Cui, Qing-Guo Chen, Weihua Luo, Yan Wang, Jun Zhang.* <br>
**Image Editing**, Hong Kong University of Science and Technology & Alibaba & Tsinghua University <br>
SIGGRAPH Asia 2026 (Conference Papers). [[Proceedings](https://doi.org/10.1145/3829340.3842247)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=papers_1649&sess=sess141)] <br>

**RigIt: Precise Interactive Articulation of Objects in Images** <br>
*Ayan Kashyap, Aishwarya Agarwal, Deepti Ghadiyaram, Vineet Gandhi.* <br>
**Image Editing**, International Institute of Information Technology, Hyderabad & Adobe Research & Boston University <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://rigit-project.github.io/static/pdfs/RigIt.pdf)]
[[Proceedings](https://doi.org/10.1145/3829340.3842367)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=papers_2642&sess=sess151)]
[[Project](https://rigit-project.github.io/)]
[[Github](https://github.com/rigit-project/RigIT)]
[[Model](https://huggingface.co/ayankashyap/RigIT-FLUX1-dev-LoRA)]
[[Data (Synth)](https://huggingface.co/datasets/ayankashyap/RigIT-Synth)]
[[Data (CAO)](https://huggingface.co/datasets/ayankashyap/RigIT-CAO)] <br>

**RAGE: Residual-Adaptive Gating for Flow-Based Image Editing** <br>
*Ruofeng Mei, Xiangyu Xu.* <br>
**Image Editing**, Xi’an Jiaotong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.21177)] <br>

**MedicalDPO: Multi-Objective Direct Preference Optimization for CT to PET translation** <br>
*Huiting Zhang, Yingxin Cai, Siyuan Wang, Xi Yang, Yuyao Yan, Rui Zhang, Kaizhu Huang.* <br>
**Medical Image Translation**, Xi’an Jiaotong-Liverpool University & Duke Kunshan University <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2611.21098)]
[[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**QASK-Edit: Adaptive Sparse Attention Across Queries and Key Sources for Efficient Video Editing** <br>
*Hengrui Liu, Wenbo Xu, Ziqi Sheng, Wei Lu.* <br>
**Video Editing**, Sun Yat-sen University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.20704)] <br>

**LEDGE: Separating Critic and Editor Failures in Text-to-Image Self-Correction** <br>
*Vyom Agarwal, Mokshda Gangrade, Samet Ayhan, Giacinto Paolo Saggese.* <br>
**Dataset / Evaluation**, University of Maryland, College Park <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.20446)] <br>

**GlyphAtlas: Disentangling Stroke Detail from Layout for Scene Text Synthesis** <br>
*Luozheng Qin, Changhai Zhou, Yiyi Zhou.* <br>
**Image Editing**, Xiamen University & Fudan University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.20192)]
[[Project](https://fr0zencrane.github.io/project-glyphatlas/)]
[[Github](https://github.com/Fr0zenCrane/GlyphAtlas)]
[[Model](https://huggingface.co/Fr0zencr4nE/GlyphAtlas)]
[[Data](https://huggingface.co/datasets/Fr0zencr4nE/GlyphAtlas-Data-1.5M)] <br>

**Equal Dose, Different Coverage: Tracing Rate and Duration in Image Editing** <br>
*Yi Liu.* <br>
**Dataset / Evaluation**, University of Science and Technology of China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.19955)] <br>

**StyleJudge: A Human-Validated, In-Context-Learning Vision-Language Evaluator for Artistic Style Transfer** <br>
*Lokesh, Pramukto Mandal, Somanshu Juneja, Jashnoor Singh, Amit Kumar, Pranav Adlinge, Richa Thakur, Kunal Swami, Aditya Nigam.* <br>
**Dataset / Evaluation**, Indian Institute of Technology Mandi & Samsung R&D Institute India-Bangalore <br>
ICVGIP 2026. [[PDF](https://arxiv.org/abs/2611.19475)]
[[Github](https://github.com/tomoeOOseven/StyleJudge)] <br>

**SAR-TopoGuard: Training-Free, Speckle-Aware Topological Verification for Structure-Preserving SAR-to-Optical Translation** <br>
*Satabarto Sarkar, Debojyoti Ghosh, Subhranil Biswas, Kaustav Mandal, D. Sobya.* <br>
**SAR Image Translation** <br>
IEEE GRSL 2026. [[PDF](https://arxiv.org/abs/2611.19316)]
[[Github](https://github.com/researchworksofsomeone/SAR-TopoGuard_Repo)]
[[DOI](https://doi.org/10.1109/LGRS.2026.3753492)] <br>

**DecoEdit: Beyond Flat Control for 3D-Aware Unified Image Editing** <br>
*Xiaotang Gai, Jinbo Xing, Zijie Meng, Jiayi Yi, Jimin Xiao, Yixuan Qian, Yu Liu, Chaojie Mao, Zuozhu Liu.* <br>
**Image Editing**, Zhejiang University & Alibaba Group & University of Illinois Urbana-Champaign <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.19121)] <br>

**SearchChord: Prompt Preselection and Field Recomposition for One-Step Image Editing** <br>
*Boyang Deng, Yuzhen Lu.* <br>
**Image Editing**, Michigan State University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.19076)] <br>

**Latent Fusion: Channel Stacking for Structure-Preserving Image Editing** <br>
*Mohit Dulani.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.18727)] <br>

**Object-Aware Background-Controlled Editing via Weighted Velocity Guidance** <br>
*Wuji Wang, Yue Wu, Chenhao Yi, Shuhui Wang.* <br>
**Image Editing**, Carnegie Mellon University & Institute of Computing Technology, Chinese Academy of Sciences & University of Chinese Academy of Sciences <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.06288)]
[[Github](https://github.com/wwj-code/OAVC)] <br>

**Complex Schrödinger Bridges** <br>
*Dong-Sig Han, Tolga Birdal.* <br>
**Base I2I Translation**, Imperial College London <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2611.17746)]
[[Project](https://circle-group.github.io/research/CSB/)]
[[Conference](https://neurips.cc/virtual/2026/poster/153202)] <br>

**HarmonyText: Harmonious Scene Text Editing via Reverse-to-Refined Pair Synthesis and Region-Decoupled Frequency Learning** <br>
*Ziqi Yi, Huiguo He, Guitao Xu, Peirong Zhang, Cheng Da, Xinyao Yu, Zhanpeng Wang, Changqian Yu, Huan Yang, Kun Gai, Lianwen Jin.* <br>
**Image Editing**, South China University of Technology & Kolors Team, KlingAI Research <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2611.17733)]
[[Proceedings](https://doi.org/10.1145/3829340.3842375)] <br>

**Open-World Scene Deocclusion** <br>
*K. M. S. J. Kumarasinghe, Neil A. Dodgson, Fang-Lue Zhang.* <br>
**Image Editing**, Victoria University of Wellington & University of New South Wales <br>
arXiv 2026; accepted at WACV 2027. [[PDF](https://arxiv.org/abs/2611.17695)]
[[Project](https://sashjk.github.io/owsd/)] <br>

**Real-Time Diffusion Relighting as a Neural Sensor: Closing the Low-Light Domain Gap for Robotic Perception** <br>
*Shengjie Xu, Alexander Gao, Anshul Rai, Dae Yeol Lee, Guan-Ming Su, Ming C. Lin.* <br>
**Image Editing**, University of Maryland, College Park & Dolby Laboratories <br>
IROS 2026. [[PDF](https://arxiv.org/abs/2611.17438)]
[[Project](https://shengjie-xu.com/conferences/2026_IROS_neural-sensor/)] <br>

**Back to Pixels: Lifting Latent Video Diffusion into Pixel Space** <br>
*Yanke Song, Shuo Chen, Chris Rockwell, Guande He, Nan Liu, Desai Xie, Tianpei Gu, Yong-Hyun Park, Aryan V S, Dennis Yuren Menn, Ming-Hsuan Yang, Xun Huang.* <br>
**Video Editing**, Roblox & University of California, Merced & University of Pennsylvania & University of Texas at Austin <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.17336)]
[[Project](https://chenshuo20.github.io/PixVid/)] <br>

**UniSpark: Exploring Hybrid Attention for Multimodal Understanding and Generation** <br>
*Jiancheng Pan, Yuzheng Liu, Hengyuan Cao, Qiyuan Zhang, Yangyan Li, Biao Gong, Zheng Zhang, Ka Leong Cheng, Xinyang Wang, Yujun Shen.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.16517)]
[[Project](https://lucaria-academy.github.io/UniSpark/)] <br>

**Stylization as Geodesic Navigation on Diffusion Manifolds** <br>
*Yan Li, Zehao Li, Xinlong Sun, Fuchen Long, Xi Chen, Wenhan Luo, Yike Guo.* <br>
**Image Style Transfer**, HKUST & Peking University & Tencent <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.14097)] <br>

**The BRIDGE dataset: paired brightfield whole-slide images of prostate core-needle biopsies in paraffin, after deparaffinization and H&E staining** <br>
*Julia A. Mielcarz, Justyna Durślewicz, Marek Zdrenka, Ahmad Abbadi, Martin Eklund, Mateusz Matusiak, Łukasz Szylberg, Andrea Camilloni.* <br>
**Dataset / Evaluation**, Karolinska Institutet & Prof. Franciszek Łukaszczyk Oncology Centre & Bydgoszcz University of Science and Technology & Nicolaus Copernicus University in Toruń <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.13883)] <br>
Dataset release through BioImage Archive is forthcoming.
[[Documentation](https://github.com/JAMielcarz/BRIDGE-dataset)] <br>

**Inversion-Free High-Dimensional Counterfactual Inference** <br>
*Saketh Vishnubhatla, Pingchuan Ma, Shu Wan, Alimohammad Beigi, Andre Harrison, Adrienne Raglin, Huan Liu.* <br>
**Image Editing**, Arizona State University & DEVCOM Army Research Laboratory <br>
arXiv 2026 (accepted at IEEE BigData 2026). [[PDF](https://arxiv.org/abs/2611.12815)] <br>

**DynOLAT: OLAT Video Prediction for Controllable Dynamic Full-Body Relighting** <br>
*Taoming Liu, Yinji ShenTu, Guangzhao He, Yudong Jin, Yukang Ye, Siyu Zhang, Fan Jia, Wei Hua, Hujun Bao, Xiaowei Zhou.* <br>
**Video Editing**, Zhejiang University & Cornell University & 4DV.ai & Ant Group & Zhejiang Lab <br>
ACM TOG (SIGGRAPH Asia) 2026. [[PDF](https://arxiv.org/abs/2611.11210)]
[[Project](https://zju3dv.github.io/DynOLAT)]
[[DOI](https://doi.org/10.1145/3842500)] <br>

**Disentangled Stylized Image Generation via IP-Cross-Attention Rearrangement** <br>
*Beibei Dong, Yueming Lyu, Yue Jiang, Jing Dong.* <br>
**Image Style Transfer**, Institute of Automation, Chinese Academy of Sciences <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.10717)] <br>

**Split and Bridge: Multimodal Generation via Diffusion Bridging** <br>
*Ahmad Arrabi, Xiaohan Zhang, Xingyu Li, Safwan Wshah.* <br>
**Base I2I Translation**, University of Vermont & Center for Excellence in Brain Science and Intelligence Technology <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2611.10441)]
[[Github](https://github.com/AhmadArrabi/SnB)]
[[Conference](https://neurips.cc/virtual/2026/poster/151356)] <br>

**IdealCache: Rethinking Cache Scheduling in Diffusion Transformers via Ideal Trajectories** <br>
*Shang Xue, Li Zhu, Ping Chen.* <br>
**Image Editing**, University of Electronic Science and Technology of China <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2611.10340)]
[[Conference](https://neurips.cc/virtual/2026/poster/155683)] <br>

**Frequency-consistent synthesis and selective transfer for medical image analysis** <br>
*Zhuhui Wang, Jianwei Zuo, Xin Peng, Kai Zhong, Xuliang Deng, Jiajia Luo.* <br>
**Medical Image Translation**, Peking University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.10070)] <br>

**VLM as an Editing Pilot: VLM-Steered Velocity Control for Flow-Based Image Editing** <br>
*Kuan-Shen Chiu, Jia-Wei Liao, Yu-Chieh Chao, Li-Xuan Peng, Wei-Yun Ma, Cheng-Fu Chou.* <br>
**Image Editing**, National Taiwan University & University of California, Davis & National Tsinghua University & Academia Sinica <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2611.10066)]
[[Github](https://github.com/Kuanshen77/V2C-Edit)] <br>

**Covariate-Conditioned One-Step Diffusion for Multi-Horizon 3D Brain MRI Prediction in Aging and Neurodegeneration** <br>
*Natenaile Asmamaw Shiferaw, Ali Farki, Deepika Koundal, Jussi Tohka.* <br>
**Medical Image Translation**, University of Eastern Finland & University of Petroleum and Energy Studies <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.10043)]
[[Github](https://github.com/natenaile/OneStepBrainMRI)] <br>

**A Bridge from Paste to Place: Physics-Guided One-Step Image Composition via Object-Scene Interaction** <br>
*Hongzhen Li, Youwei Pan, Yingfang Zhu, Sen Zhu, Fengjie Zhu, Leilei Cao.* <br>
**Image Editing**, Transsion <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.09387)] <br>

**FlashRelight: Portrait Video Relighting with Dynamic Lighting** <br>
*Jiahui Sheng, Le Li, Limin Lin, Jiahao Li, Wansen Feng, Hong Gu, Shuhan Chen, Xiaorun Li, Rui Hu.* <br>
**Video Editing**, Zhejiang University & vivo BlueImage Lab <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2611.06355)]
[[Github](https://github.com/vivoCameraResearch/FlashRelight)]
[[Conference](https://neurips.cc/virtual/2026/poster/153615)] <br>

**Qwen-Image-Layered 1.5: Unified Image Generation and Editing with Native Transparency Awareness** <br>
*Shengming Yin, Zekai Zhang, Yixian Xu, Kaiyuan Gao, Zhendong Wang, Lihan Jiang, Ningyuan Tang, Tianhe Wu, Xiaoyue Chen, Yanran Zhang, Zihao Liu, Zikai Zhou, Jiahao Li, Xiao Xu, Kun Yan, Yuxiang Chen, Yilei Chen, Yan Shu, Jie Zhang, Heung-Yeung Shum, Lionel M. Ni, Jingren Zhou, Chenfei Wu.* <br>
**Image Editing** <br>
EMNLP 2026. [[Conference](https://aclanthology.org/2026.emnlp-main.2409/)] <br>

**Med-Banana: Learning Quality-Controlled Medical Image Editing from Success-and-Failure Trajectories** <br>
*Zhihui Chen, Qingyuan Lei, Kai He, Yanrui Du, Mengling Feng.* <br>
**Medical Image Translation** <br>
Findings of EMNLP 2026. [[Conference](https://aclanthology.org/2026.findings-emnlp.1260/)] <br>

**ACE: Affective Continuous Editing via Object–Atmospheric Control for Fine-Grained Image Editing** <br>
*Hao Li, Kai Shu, Gang Yang, Jingyang Jia, Xun Chen, Aiping Liu.* <br>
**Image Editing** <br>
Findings of EMNLP 2026. [[Conference](https://aclanthology.org/2026.findings-emnlp.1481/)]
[[Github](https://github.com/xixixixixxxx/ACE)] <br>

**HandEdit: A Unified Benchmark for Egocentric Human-to-Robot Dexterous Hand Image Editing** <br>
*Zhenjie Yang, Xingyu Jiao, Guopeng Zhong, Shuzhe Yang, Shi Che, Chao Wu, Chenyu Jiang, Dongjie Zhang, Yideng Zhang, Zheng Zhang, Muyun Jiang, Haisheng Su, Shuang Jin, Donghang Zhang, Chao Yang, Li Chen, Hongyang Li, Zuxuan Wu, Yu-Gang Jiang, Xiaosong Jia, Junchi Yan.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[Conference](https://neurips.cc/virtual/2026/poster/139003)]
[[Paper](https://openreview.net/forum?id=rd5iXeQ5SH)]
[[Project](https://handedit.github.io/)] <br>

**The Devil Is in the Leakage: A Disentangled Dual-Purification Framework for High-Fidelity Hairstyle Transfer** <br>
*Jijie Li, Jiankuo Zhao, Xiangyu Zhu, Zhen Lei.* <br>
**Image Editing**, SAI, UCAS & MAIS, CASIA <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2607.11281)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**VTONQA: A Multi-Dimensional Quality Assessment Dataset for Virtual Try-on** <br>
*Wei Xinyi, Sijing Wu, Zitong Xu, Yunhao Li, Huiyu Duan, Jia Wang, Ning Liu.* <br>
**Dataset / Evaluation**, Shanghai Jiao Tong University <br>
ACMMM 2026 (Datasets track). [[Proceedings](https://doi.org/10.1145/3767308.3838680)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Data](https://huggingface.co/datasets/weixiny0408/vtonqa)] <br>

**SI-Edit: Toward Sketch-Instruction Guided Local Image Editing with Pixel-Level Precision** <br>
*Weixin Ye, Wei Wang, Hongguang Zhu, Xuecheng Nie.* <br>
**Image Editing**, Institute of Information Science, Beijing Jiaotong University & City University of Macau & Meitu Inc. <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835538)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Github](https://github.com/ywxsuperstar/SIEdit)] <br>

**Imagine A Reference: MLLM-Augmented Versatile Image Stylization** <br>
*Hanyu Xing, Fei Gao, Xi Yang, Ziyun Li, Pengyu Chen, Nannan Wang.* <br>
**Image Style Transfer**, Xidian University & KTH Royal Institute of Technology <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835024)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Github](https://github.com/Vincotto/MAIST)] <br>

**SREdit: A Self-Rewarding Framework with Intrinsically Aligned Critic for Image Editing** <br>
*Yuqi Wang, Qian Bao, Yingying Ao, Ting Zhang, Haotian Yang, Jianwei Niu, Xuefeng Liu, Xudong Liu, Huaiwen Wu, Jianping Fang, Jintao Fang.* <br>
**Image Editing**, Meituan & Beijing Normal University <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835647)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**StraightEdit: Efficient Low-Step Inversion-Free Text-Guided Image Editing** <br>
*Xiyu Wang, Mengyu Zheng, Daochang Liu, Chang Xu.* <br>
**Image Editing**, The University of Sydney & Beijing Jiaotong University & University of Western Australia <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835799)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**SVIE: Stitching Video Priors for Physics-Aware Image Editing** <br>
*Runan Li, Qi Cai, Yingwei Pan, Jingjing Chen, Ting Yao, Tao Mei.* <br>
**Image Editing**, Fudan University & HiDream.ai Inc. <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3836175)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**BooM-VVT: Boosting Mask-Free Video Virtual Try-On with Image-Level Pseudo Data** <br>
*Wei Zhang, Xin Li, Peishu Shi, Jialin Gao, Xuekang Peng, Zhichao Lian, Yeying Jin.* <br>
**Virtual Try-On**, Nanjing University of Science and Technology & University of Science and Technology of China & National University of Singapore & Meituan <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835712)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Project](https://boomvvt.github.io/boomvvt)] <br>

**One is Enough: Disentangled Style Transfer via One-to-One Token Distillation** <br>
*Derui Zhang, Yiji Feng, Fei Gao, Nannan Wang.* <br>
**Image Style Transfer**, Xidian University <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3834976)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Github](https://github.com/IIP-Lab-XDU/OOTD)] <br>

**PhyEdit: Towards Real-World Object Manipulation via Physically-Grounded Image Editing** <br>
*Ruihang Xu, Dewei Zhou, Xiaolong Shen, Fan Ma, Yi Yang.* <br>
**Image Editing**, Zhejiang University <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835046)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Github](https://github.com/nenhang/PhyEdit)] <br>

**StyleCom: Taming Style Transfer and Collage Prior for Training-Based Cross-Domain Image Composition** <br>
*Qiang Lyu, Tao Yang, Kunze Wu, Yuheng Li, Yuanjun Liao, Zeyu Qiu, Haolin Shi, Yuning Gong, Jianlou Si, Fangda Chen, Bing Zhang, Junyuan Xiao, Yanchao Zhao, Zicong Chen, Yichen Liu, Chongxiao Wang, Jun Huang, Fei Ding, Zhou Jiang, Zhihao Li, Chun Pong Lau, Weiqiang Wang.* <br>
**Image Editing**, University of Chinese Academy of Sciences & Chongqing University & Sichuan University & Youku & Alibaba Cloud & The Hong Kong University of Science and Technology (Guangzhou) & Tsinghua University & Beihang University‌ & South China University of Technology & Harbin Institute of Technology & City University of Hong Kong <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835612)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)]
[[Github](https://github.com/fikry102/StyleCom)] <br>

**AmodalEdit: Advancing Instruction-Based Image Editing via Amodal Scene Layout Perception** <br>
*Jiyun Sun, Zhichao Zeng, Xiyue Gao, Jiasheng Zhang, Jiangtao Cui, Xiaotian Qiao.* <br>
**Image Editing**, Xidian University & Xi'an University of Posts and Telecommunications‌ <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835135)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**DSR-Tryon: Dual-Scale Semantic Reasoning for Versatile and Coherent Virtual Try-On** <br>
*Puli Wang, Ruxue Wen, Xiaowei Xu, Qiushi Guo, Tiezheng Ge.* <br>
**Virtual Try-On**, Zhejiang University & Alibaba Group <br>
ACMMM 2026. [[Proceedings](https://doi.org/10.1145/3767308.3835735)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**Disentangling Instruction Influence in Diffusion Transformers for Parallel Multi-Instruction-Guided Image Editing** <br>
*Hui Liu, Bin Zou, Kecheng Chen, Suiyun Zhang, Rui Liu, Yifan Bai, Haoliang Li.* <br>
**Image Editing**, City University of Hong Kong & The University of Hong Kong & Huawei Technologies Ltd. & Tianjin University <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2504.04784)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**CoSTA$\ast$: Cost-Sensitive Toolpath Agent for Multi-turn Image Editing** <br>
*Advait Gupta, NandaKiran Velaga, Dang Nguyen, Tianyi Zhou.* <br>
**Image Editing** <br>
Findings of EMNLP 2026. [[PDF](https://arxiv.org/abs/2503.10613)]
[[Github](https://github.com/tianyi-lab/CoSTAR)]
[[Proceedings](https://aclanthology.org/2026.findings-emnlp.1356/)] <br>

**TailSteer: Trajectory-Tail Steering for Drift-Resistant Multi-turn Image Editing** <br>
*Ruikang Li, Zixuan Chen, Jiarui Wu, Mingde Yao, Yiyuan Zhang, Yujin Wang, Hanming Deng, Lewei Lu, Tianfan Xue.* <br>
**Image Editing**, MMLab, CUHK & SenseTime Research & Shanghai Artificial Intelligence Laboratory <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.06741)]
[[Project](https://lyricccco.github.io/tailsteer/)]
[[Github](https://github.com/Lyricccco/tailsteer)]
[[Data](https://huggingface.co/datasets/Lyricccco/Add-and-Preserve)]
[[Model (FLUX.2)](https://huggingface.co/Lyricccco/FLUX.2-klein-base-9B-TailSteer)]
[[Model (SenseNova)](https://huggingface.co/sensenova/SenseNova-U1.5-8B-MoT-TailSteer)]
[[Model (Qwen)](https://huggingface.co/Lyricccco/Qwen-Image-2.1-TailSteer)] <br>

**YANAMI: A Large-Scale Multimodal Dataset and Benchmark for Multiturn Stateful Interaction** <br>
*Shengyu Wang, Tengyue Nong, Junming Liu, Haosong Peng, Siyu Li, Ruiqi Lei, Fushuo Huo, Yuhao Pan, Yunfeng Fan, Ding Wang, Nan Cheng, Haozhao Wang, Wenchao Xu.* <br>
**Dataset / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.05280)]
[[Project](https://rowletqwq.github.io/YANAMI)] <br>

**Synthesizing Dexterous Robot Demonstrations from Human Videos via Virtual Try-On** <br>
*Seungyong Lee, Suhyeok Jang, Minyoung Kim, Jinwoo Shin.* <br>
**Video Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.05163)]
[[Project](https://ryan-seungyong-lee.github.io/RoboTryOn)] <br>

**Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising** <br>
*Maosen Zhao, Xianfang Zeng, Pengtao Chen, Peng Ye, Gang Yu, Jiayuan Fan, Tao Chen.* <br>
**Image Editing**, Shanghai Innovation Institute & Fudan University & StepFun & The Chinese University of Hong Kong <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.04416)] <br>

**FlowTranslator: Training-Free In-Image Machine Translation with Flow-Based Editing** <br>
*Zhixian Li, Xingsong Ye, Yongkun Du, Yunyan Xiao, Yanglin Huang, Pinxuan Chen, Jiyu Zhuang, Cong Xu, Zhineng Chen.* <br>
**Image Editing**, Fudan University & Shanghai Key Laboratory of Multimodal Embodied AI <br>
arXiv 2026 (accepted at AAAI 2027). [[PDF](https://arxiv.org/abs/2611.04303)]
[[Author](https://yesianrohn.github.io/)] <br>

**A Novel Conditional Adversarial Diffusion Model for High-Fidelity OCT-to-OCT Image Translation and Precise Anti-VEGF Therapy Response Prediction in Diabetic Macular Edema** <br>
*Reza Rasti, Armin Biglari, Sobhan Mohammadi Hafshejani, Alireza Dehghani, Michael J. Allingham, Sina Farsiu.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.03958)] <br>

**VideoEditor-MoE: Scaling Complex Video Editing with Mixture of Experts** <br>
*Xiao Cao, Fuchen Long, Yansong Qu, Wen Xiao, Xin Zhang, Xinlong Sun, Xi Chen, Zhiyong Huang.* <br>
**Video Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.03043)]
[[Github](https://github.com/massyzs/Video-Editor-MoE)] <br>

**MoviEdit: Long-form Multi-Shot Video Editing Made Easy** <br>
*Suhyeon Lee, Zhengang Li, Soo Ye Kim, Peihao Zhu, Jong Chul Ye, Chun-Hao Paul Huang, Duygu Ceylan, Yan Kang, Hyeonho Jeong.* <br>
**Video Editing**, Adobe & KAIST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.02737)]
[[Project](https://multi-shot-edit.github.io/)] <br>

**DynaCell: an Evaluation Framework for Dynamic 3D Virtual Staining of Live Cells** <br>
*Alexandr Kalinin, Dihan Zheng, Taylla Milena Theodoro, Ivan Ivanov, Eduardo Hirata Miyasaki, See-Chi Lee, Aofei Liu, Sricharan Reddy Varra, Talon Chandler, Soorya Pradeep, Chad Liu, Manuel D Leonetti, Carolina Arias, Bo Huang, Shalin Mehta.* <br>
**Dataset / Evaluation**, Biohub & University of California, San Francisco <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2611.02324)]
[[Conference](https://neurips.cc/virtual/2026/poster/139363)]
[[Project](https://biohub.github.io/dynacell/)] <br>

**Recoverability-Aware Evaluation of Diffusion Video Inpainting and Object Removal** <br>
*Yanliang Qi, Jiacheng Ding, Cong Guo, Peihua Mai.* <br>
**Dataset / Evaluation**, University of Memphis & National University of Singapore <br>
arXiv 2026 — **withdrawn by the authors on 2026-11-17**. [[arXiv withdrawal notice](https://arxiv.org/abs/2611.01578)] <br>

**FilmTogether: Cinematic Video Generation from Low-Cost Inputs** <br>
*Shiying Zhang, Xiaobin Hu, Qianchi Zhang, Jiaqi Zhao, Xiaoda Yang, Bo Yin, Shuicheng Yan.* <br>
**Video Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.00899)]
[[Project](https://shiying-zhang.github.io/FilmTogether/)]
[[Github](https://github.com/Shiying-Zhang/FilmTogether)]
[[Data](https://huggingface.co/datasets/Anna-SY/CineCraft-120K)] <br>

**From Cross-Section to Cross-Omics: Conditional Cell Nucleus Image Editing in Spatial Transcriptomics** <br>
*Yuechen Yang, Junchao Zhu, Junlin Guo, Yanfan Zhu, Ruining Deng, Zhengyi Lu, Tianyuan Yao, Chongyu Qu, Marilyn Lionts, Xingyi Guo, Yaohong Wang, Yu Wang, Shilin Zhao, Haichun Yang, Yuankai Huo.* <br>
**Medical Image Translation**, Vanderbilt University & Weill Cornell Medicine & Vanderbilt University Medical Center & The University of Texas MD Anderson Cancer Center <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2611.00226)] <br>

**RetryRoute: Retry-Aware Model Routing for Agentic Image Editing Services** <br>
*Hanshuai Cui, Zhiqing Tang, Zhi Yao, Jun Luo, Weijia Jia.* <br>
**Image Editing**, Beijing Normal University & Nanyang Technological University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.41460)] <br>

**From Evaluation to Evolution: Benchmarking Image Editing and Evolving Image Models** <br>
*Jun He, Canmiao Fu, Ying Zhang, Zhipeng Huang, Chenyu Mu, Yazhen Xie, Chen Li, Jing Lyu, Weijia Li, Xiang Zhang.* <br>
**Dataset / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.41210)] <br>

**RADI3N: GeometRic ImAge EDiting via ParametrIc 3D CoNtrol** <br>
*Abdul Wasi Lone, Akhil Gorugantu, Mahesh Bhosale, Anjan Dutta, Junsong Yuan, Sauradip Nag, David Doermann.* <br>
**Image Editing**, University at Buffalo & University of Surrey & Simon Fraser University <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2610.40973)]
[[Github](https://github.com/wasilone11/Radi3n)]
[[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**CS-LDM: Clinically Guided Structure-Aware Latent Diffusion for Knee Radiographic Forecasting** <br>
*Shaotian Li, Chenhui Wang, Wenhua Wu, Yanqiu Wu, Xiaohan Yu.* <br>
**Medical Image Translation**, Macquarie University & The University of Sydney <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.40717)] <br>

**DiffUltra: Task-Guided Pathology Synthesis for Large-Scale Real-World Lung Ultrasound Data** <br>
*Gary Y. Li, Yu-Cheng Chou, Li Chen, Mohsen Zahiri, Priyam Patel, Balasundar Raju, Jochen Kruecker, Alvin Chen.* <br>
**Medical Image Translation**, Philips North America <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.40705)] <br>

**AegisFlow: Training-Free Non-Myopic Path-Safe Guided Flow Matching** <br>
*Kunpeng Liu, Boshi Zhang, Keyou You.* <br>
**Image Editing**, Tsinghua University <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.39825)]
[[Github](https://github.com/LiuKunpeng03/AegisFlow)]
[[Conference](https://neurips.cc/virtual/2026/poster/149715)] <br>

**EditAgent: Rethinking Agentic Image Editing** <br>
*Haiyang Xu, Tianyu Wang, Jialu Li, Jiteng Mu, Yuanjun Xiong, Jianming Zhang, Zhuowen Tu, Mingze Xu.* <br>
**Image Editing**, Adobe Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.39664)] <br>

**FlexTry-On: A Time-Efficient Framework for Multi-Scenario Virtual Try-on** <br>
*Phuong Dam, Quyen Nguyen Duc, Son Hoang Minh, Daeyoung Kim.* <br>
**Virtual Try-On**, KAIST <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2610.39646)]
[[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**DeCoRL: Decomposed Consistency Reinforcement Learning for Multi-Image Composition** <br>
*Zhiqiang Wu, Shuang Sun, Jiale Zhang, Jing Li, Yibo Chen, Xu Tang, Yao Hu.* <br>
**Image Editing**, Xiaohongshu <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.39265)]
[[Conference](https://neurips.cc/virtual/2026/poster/148478)] <br>

**V-CAPE: Visual Consistency Assessment for Product Image Editing** <br>
*Iaroslav Melekhov, Roberto Alcover Couso, Francesco Taioli, Daniel Coelho, Artur Bekasov, Virginia Fernandez Arguedas, Jose Miguel Grande Saiz.* <br>
**Dataset / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.38611)] <br>

**Structure-retained low-rank adapters for weather synthesis** <br>
*Shunxin Wang, Alexandros Stergiou, Luuk Spreeuwers, Estefania Talavera, Nicola Strisciuglio.* <br>
**Base I2I Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.38413)] <br>

**FrameForge: Harnessing Priors of Video Foundation Models for Unified Image Generation** <br>
*Yijing Lin, Zhendong Mao, Mengqi Huang, Yuxin Wang, Yongdong Zhang.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.36545)] <br>

**Nemotron-Labs-Diffusion-Uni: Elastic Self-Refining Unified Diffusion LLM with Cross-Paradigm On-Policy Distillation** <br>
*Shufan Li, Hanrong Ye, Greg Heinrich, Yonggan Fu, Haotian Zhang, Sifei Liu, Aditya Grover, Pavlo Molchanov.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.36466)]
[[Github](https://github.com/NVlabs/Nemotron-Labs-Diffusion-Uni)]
[[Model](https://huggingface.co/nvidia/NLD-Uni)] <br>

**LociArt: A Unified Paradigm for Free-Style Local Video Stylization** <br>
*Yuxuan Chen, Feng Xie, Jiagao Hu, Fuhao Li, Zepeng Wang, Fei Wang, Daiguo Zhou.* <br>
**Dataset / Evaluation**, Xiaomi & Xidian University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.36456)]
[[Project](https://higherhu.github.io/lociart/)] <br>
GRN-based method; includes a video stylization dataset and benchmark. <br>

**Finetuning Prompt-Based Image Editor for Geometry-Consistent Room Defurnishing** <br>
*Prakhar Kulshreshtha, Brian Pugh, Zachary Nussdorfer, Salma Jiddi.* <br>
**Image Editing**, Geomagical Labs <br>
IEEE ISMAR 2026 (non-archival poster). [[PDF](https://arxiv.org/abs/2610.34597)] <br>

**CrossPair: Unlocking Generalist Visual Transformation Learning in Image Editors** <br>
*Yibo Zhao, Lifan Jiang, Senlin cheng, Tianrun Wu, Bolei Xu, Xiaobo Li, Can Ye, Xiaofei He, Dehai Zhao, Boxi Wu.* <br>
**Image Editing**, Zhejiang University & Ant Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.34333)] <br>

**Grounded Exploration for Open-Ended Image Editing** <br>
*Jieyu Zhou, Mehdi Ben Ayed, Shubham Gupta, Zhenyu Tan, Jiajing Xu, Dmitry Kislyuk, Eric Tzeng, Christopher J. MacLellan, Charles Rosenberg.* <br>
**Image Editing**, Georgia Institute of Technology & Pinterest <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.33810)] <br>

**Support-guided OOD Removal with Diffusion** <br>
*Alireza Kheirandish, Sara Fridovich-Keil.* <br>
**Image Editing**, Georgia Institute of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.33194)]
[[Github](https://github.com/voilalab/SORD)] <br>

**EditJev: System One Routing for Image Editing Models** <br>
*Zhile Guan, Xu Jiang, Yule Duan, Gongbo Zhang, Shuyu Wang, Xiao Chen, Jian Zhang.* <br>
**Image Editing**, Peking University & Tsinghua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.32635)] <br>

**LOCI: Localized Continuous Control for Multi-Subject Image Editing** <br>
*Sai Vidyaranya Nuthalapati, Shlok Kumar Mishra.* <br>
**Image Editing**, Meta AI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.31950)] <br>

**UniVOE: A Removal-Driven Framework for Interaction-Aware Universal Video Object Editing** <br>
*Shuzhou Yang, Lanqing Guo, Lingen Li, Weiqi Li, Zhao Zhong, Liefeng Bo, Jian Zhang.* <br>
**Video Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.31641)] <br>

**SAKURA: Serving Attention Key-Value State Under Rate Adaptation for Private Image Editing on Phones** <br>
*Shuncheng Jie, Desen Sun, Ri Hong, Yuyang Tian, Hong Zhang, Sihang Liu.* <br>
**Image Editing**, University of Waterloo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.29733)] <br>

**HorizonComposer: Spatiotemporally Consistent Driving Video Editing with Enriched Traffic Semantics** <br>
*Mauricio Soroco, Yuqiu Liu, Zaid Tasneem, Francesco Pittaluga, Abhishek Aich, Wuyang Chen, Manmohan Chandraker, Ziyu Jiang.* <br>
**Video Editing**, Simon Fraser University & NEC Labs America <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.28829)]
[[Conference](https://neurips.cc/virtual/2026/poster/150588)] <br>

**MindView: Benchmarking Generative Multi-View Spatial Intelligence** <br>
*Yanbo Wang, Siqi Luo, Siyu Zhang, Chenming Zhu, Wenzhao Zheng, Qian Yu, Juncheng Yan, Bin Fu, Tai Wang, Yu Qiao, Yihao Liu, Jiwen Lu.* <br>
**Dataset / Evaluation**, Tsinghua University & Shanghai Artificial Intelligence Laboratory & Shanghai Jiao Tong University & Fudan University & The University of Hong Kong & University of California, Berkeley <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.28622)]
[[Project](https://yanbo-23.github.io/MindView/)] <br>

**Edit in Sync: Unified End-to-End Audio-Visual Editing for Human-Centric Videos** <br>
*Ziye Yuan, Minghong Cai, Xu He, Ruchang Yao, Xiao Fu, Kaixin Ding, Ming Zhang, Xiangyu Du, Tianpeng Lan, Da Xie, Xiangyu Yue.* <br>
**Video Editing**, The University of Hong Kong & National University of Defense Technology & Kling AI, Kuaishou Technology & Peking University & The Chinese University of Hong Kong & Tsinghua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.27947)] <br>

**VitronEdit: Universal Visual Editing across Images, Videos, and 3D Scenes** <br>
*Jing Wang, Yanlin Li, Mong-Li Lee, Wynne Hsu, Shengqiong Wu, Hao Fei.* <br>
**Image Editing**, National University of Singapore & University of Oxford <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.27049)]
[[Project](https://vitron-llm.github.io/VitronEdit/)] <br>

**Open-Form Geometric Style Transfer** <br>
*Adar Elad, Gal Metzer, Omer Dahary, Min Lu, Daniel Cohen-Or.* <br>
**Image Style Transfer**, Tel Aviv University & Shenzhen University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.26820)] <br>

**CheckDistill: Adaptive Checklist Distillation for Efficient Distributional Reward Modeling in Image Editing** <br>
*Yaqi Cai, Zuan Gao, Mengting Chen, Wei Li, Bo Zheng.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.26740)] <br>

**From Legacy to Contemporary: Scalable Color Modernization for Long Videos** <br>
*Dongyun Kim, Jiwoo Choi, Jaeseong Lee, Seon Joo Kim.* <br>
**Video Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.26391)]
[[Github](https://github.com/jiwoo-mood/Video_Color_Modernization)] <br>

**GeoNaviDiff: Transferring Disentangled Semantic Controls to Diffusion Features via Local Riemannian Navigation** <br>
*Tao Sun, Huanting Guo, Baao Xie, Zhou Fang, Qiuyu Chen, Hao Zheng, Wenjun Zeng.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.26091)] <br>

**IECLA: Interpretable Emotion Contribution Learning for Affective Image Editing** <br>
*Yijie Guo, Dexiang Hong, Weidong Chen, Xinyan Liu, Zhendong Mao.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.25015)] <br>

**Editing Images into Reusable Layers via Compositional Edit-Prior Distillation** <br>
*Wen Xue, Yong Liu, Xueheng Li, Si Wu, Yong Xu, Yipeng Sun, Yan Li, Simiu Gu.* <br>
**Image Editing**, South China University of Technology & Tsinghua University & University of Science and Technology of China & Peng Cheng Laboratory & JD.com <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.24738)] <br>

**SERO: Semantic Prediction for Single-Step Object Removal** <br>
*Amreen Hasheem Siraj, Alireza Javanmardi, Pragati Jaiswal, Didier Stricker, Alain Pagani.* <br>
**Image Editing**, RPTU Kaiserslautern-Landau & DFKI <br>
CVMP 2026. [[PDF](https://arxiv.org/abs/2610.24173)]
[[Project](https://dfki-av.github.io/SERO/)] <br>

**GliomaINK: A Tumor and Anatomy Conditioned Flow Matching Framework for 3D MRI Sequence Synthesis in Glioma Patients** <br>
*Moinak Bhattacharya, Annie Singh, Mohammad Chaudhry, Prateek Prasanna, Gagandeep Singh.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.24044)] <br>

**MTEdit: Packed Trajectories Beat Rollouts for Multi-Turn Image Editing** <br>
*Houyuan Chen, Fanzhou Wang, Xiangyu Fan, Songlin Yang, Zhitao Yang, Lvmin Zhang, Pei Yang, Hao Zhao, Dahua Lin, Lei Yang, Anyi Rao.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.23751)] <br>

**PreciseEdit: Strong Yet Stable Semantic Transport for One-Step Image Editing** <br>
*Jingyi Wang, Xiao Lu.* <br>
**Image Editing**, Hainan University & Shanghai University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.23535)] <br>

**FlashReFocus: Interactive Image Refocusing in Seconds** <br>
*Ching-Heng Cheng, Chia-Ming Lee, Ming-Ching Chang, Xin Li, Chih-Chung Hsu.* <br>
**Image Editing**, National Cheng Kung University & State University of New York at Albany & National Yang Ming Chiao Tung University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.23297)]
[[Project](https://ming053l.github.io/FlashReFocus/)]
[[Github](https://github.com/ming053l/FlashReFocus)] <br>

**Domain-Adapted Latent Diffusion Models for CT-to-PET Image Translation** <br>
*Yann Bourdé, Lea Bogensperger, Arnela Hadzic, Michael Krauthammer.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.35132)] <br>

**KINESYS: Test-Time Adaptation for Reference-Based Effect Editing in Images** <br>
*Noah Frahm, Luchao Qi, Haoze Li, Dan B Goldman, Sambit Bhattacharya, Roni Sengupta.* <br>
**Image Editing**, University of North Carolina at Chapel Hill & Industrial Light & Magic & Fayetteville State University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.33292)]
[[Project](https://noahfrahm.github.io/KINESYS-Project-Page)] <br>

**One Evaluation Is Enough: Inversion-Free Image Editing with Trajectory Correction** <br>
*Lifan Jiang, Taiyang Chen, Senlin Cheng, Bolei Xu, Xiaobo Li, Can Ye, Dehai Zhao, Deng Cai, Boxi Wu.* <br>
**Image Editing**, Zhejiang University & Ant Group & Chongqing University of Posts and Telecommunications <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.30827)] <br>

**ER-Chord: Spatially Consistent One-Step Image Editing via Equal-Energy Reliability Redistribution** <br>
*Peize Li, Hanzhen Zhao, Xingguo Xu, Yilong Fan, Zhen Tao, Bo Yin, Zhifei Liu, Qingdong He, Xiaobin Hu.* <br>
**Image Editing**, National University of Singapore & Kuaishou Technology & Dalian University of Technology & Tianjin University & Harbin Institute of Technology & Tencent <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.29248)]
[[Github](https://github.com/Peizeli1/ER-Chord)] <br>

**ABACUS: A Benchmark for Image Editing Models to Assess Object Category and Counting Under Scene Conservation** <br>
*Aymen Lassoued, Angelique Loesch, Romaric Audigier.* <br>
**Dataset / Evaluation**, Université Paris-Saclay, CEA, List <br>
arXiv 2026; accepted at WACV 2027 (Evaluations & Datasets track). [[PDF](https://arxiv.org/abs/2610.28316)]
[[Github](https://github.com/CEA-LIST/ABACUS)] <br>

**Dancing Diffusion: Learning Continuous Programs for Image Generation and Editing** <br>
*Cui Enhe, Jinyue Yang, Bojian Yin, Guoqi Li.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.28003)]
[[Project](https://mistakes-glitch.github.io/declabeldiff/)]
[[Github](https://github.com/mistakes-glitch/declabeldiff)] <br>

**MT Forcing: Towards Stable and Consistent Multi-Turn Image Editing with Autoregressive Diffusion** <br>
*Houyuan Chen, Fanzhou Wang, Xiangyu Fan, Zesong Qiu, Yukun Wei, Songlin Yang, Zhitao Yang, Lvmin Zhang, Pei Yang, Hao Zhao, Dahua Lin, Lei Yang, Anyi Rao.* <br>
**Image Editing**, SenseTime Research & HKUST MMLab & Stanford University & AIR, Tsinghua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.25404)]
[[Project](https://houyuanchen111.github.io/mt-forcing.github.io/)]
[[Github](https://github.com/houyuanchen111/MT-Forcing)]
[[Model](https://huggingface.co/houyuanchen/MT-Forcing)] <br>

**SIA: Selective Image Analogy** <br>
*Amirhossein Alimohammadi, Kian Izadpanah, Bardiya Kariminia, Yiorgos Chrysanthou, Ali Mahdavi-Amiri.* <br>
**Image Editing**, Simon Fraser University & University of Cyprus & Shahid Beheshti University & CYENS Centre of Excellence <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2611.33894)]
[[Proceedings](https://doi.org/10.1145/3829340.3842205)]
[[Project](https://selective-image-analogy.github.io/)]
[[Github](https://github.com/alimohammadiamirhossein/selective-image-analogy)] <br>

**ACEdit: Stable Multi-Turn Image Editing via Asymmetric Conditioning** <br>
*Sara Dorfman, Nir Goren, Gal Barak, Daniel Cohen-Or, Or Patashnik.* <br>
**Image Editing**, Tel Aviv University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.22328)]
[[Project](https://saradorfman1.github.io/ACEdit/)] <br>

**Rethinking Classifier-Free Guidance for TI2I Flow Matching** <br>
*Andreas Floros, Elena Koritska, Teofilo de Campos, Christoph Vogel, Chu-Tak Li, Anuj Sharma, Alexandros Neophytou.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.21550)] <br>

**Intern Lumina U2: A Multi-Codebook Diffusion Large Language Model for Omni-Visual Understanding and Image Generation** <br>
*Qian Yu, Zongyang Qiu, Juncheng Yan, Hongliang Li, Qi Qin, Keqi Wang, Siqi Luo, Junkui Ju, Yapeng Mi, Tiantian Lu, Tian Liu, Pengyu Xie, Chenhao Ji, Minghui Zhang, Yiang Zhao, Siyu Yan, Haiying Xu, Yanbo Wang, Jianghan Shen, Yuandong Pu, Jiayi Lei, Borui Zhang, Jinxin Shi, Bo Zhang, Yuhang Zang, Shenglong Ye, Lixin Gu, Hongjie Zhang, Linghan Liu, Xinyuan Chen, Yuewen Cao, Lihe Zhang, Xiaohong Liu, Junjun He, Qiangwei Liu, Qi Zhang, Yu Cheng, Tianfan Xue, Hui Xiong, Chang Xu, Yu Qiao, Yihao Liu, Bin Fu.* <br>
**Image Editing**, Shanghai AI Laboratory & Shanghai Jiao Tong University & Huawei Technologies, Shenzhen, China & Dalian University of Technology & Tsinghua University & Shanghai Innovation Institute & The University of Sydney & HKUST(GZ) & SIAT, CAS & USTC & The Chinese University of Hong Kong <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.20818)]
[[Project](https://internlm.github.io/InternLumina-U2)]
[[Github](https://github.com/InternLM/InternLumina-U2)]
[[Model](https://huggingface.co/internlm/InternLumina-U2)] <br>

**BluePixel: Toward Native 4K Agentic Image Editing** <br>
*Shanyan Guan, Shiyu Li, Xin Li, Zhizhou Chen, Yunzhe Xu, Yuehao Liu, Ruixue Shen, Shiju Zhang, Min Jin, Qiang Liu, Junbo Liu, Penggang Shi, Sheng Sun, Xiao Wang, Yong Zhang, Zhongang Qi, Wei Li, Chao Ma, Ying Tai, Yanhao Ge.* <br>
**Image Editing**, vivo Mobile Communication Co., Ltd. & Nanjing University & Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.19882)]
[[Project](https://tech.vivo.com/BluePixel)]
[[Github](https://github.com/vivo/BluePixel)] <br>

**DuplexBridge: Coordinating Understanding and Generation for Unified Image Editing** <br>
*Yidi Liu, Jie Xiao, Chaojie Mao, Jingfeng Zhang, Xueyang Fu.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.18819)] <br>

**BridgeTwist: Twisting Schrödinger Bridges for Training-Free Conditional Sampling** <br>
*Mengyu Li, Qianqian Qu, Jun S. Liu.* <br>
**Base I2I Translation**, Department of Statistics and Data Science, Tsinghua University, Beijing, China <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.18658)] <br>

**Efficient Scene-Text Refinement via Pixel-Space Grouped Image Generation** <br>
*Yaoli Liu, Guo-Hua Wang, Yiyang Chen, Qing-Guo Chen, Zhao Xu, Weihua Luo, Yao-Xiang Ding.* <br>
**Image Editing**, State Key Lab of CAD&CG, Zhejiang University & Alibaba Group & State Key Laboratory of General Artificial Intelligence, Peking University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.18284)] <br>

**SliderEdit++: Improved Slider Trajectories in Instruction-Based Image Editing** <br>
*Arman Zarei, Sayan Nag, Bryan Wang, Franck Dernoncourt, Varun Manjunatha, Nedim Lipka, Soheil Feizi, Samyadeep Basu.* <br>
**Image Editing**, Adobe Research & University of Maryland <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.14253)] <br>

**What We Talk About When We Talk About Emotion Editing** <br>
*Xingzu Zhan, Lin Gu, Ruogu Fang.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.13558)] <br>

**ThinkDrag: Semantic Drag-Based Image Editing with Visual Reasoning** <br>
*Armando Fortes, Tianyi Wei, Chindanai Trakantannarong, Shangchen Zhou, Xingang Pan.* <br>
**Image Editing**, S-Lab, Nanyang Technological University, Singapore <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.13316)]
[[Project](https://atfortes.github.io/projects/thinkdrag/)] <br>

**Temporal Diffusion Bridge Model for Vessel Extraction Using Physics-informed Synthetic Data** <br>
*Jinkui Hao, Donald R. Cantrell, Ramez Abdalla, Sameer A. Ansari, Bo Zhou.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.14105)]
[[Github](https://github.com/Advanced-AI-in-Medicine-and-Physics-Lab/TDBM)] <br>

**Rubric-CEPR: Self-Evolving Image Editing via Reward-Verified Self-Distillation** <br>
*Ritesh Thawkar, Shubham Patle, Shravan Venkatraman, Rao Muhammad Anwer.* <br>
**Image Editing**, Mohamed bin Zayed University of Artificial Intelligence & Aalto University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.12469)]
[[Github](https://github.com/riteshthawkar/Rubric-CEPR)]
[[Project](https://riteshthawkar.github.io/Rubric-CEPR/)] <br>

**VibeEdit: Image Editing with Canvas Instructions** <br>
*Jinjing Zhao, Fangyun Wei, Yitong Wang, Xiuyu Wu, Yunuo Chen, Yang Yue, Sirui Zhang, Wenbo Wang, Hongyang Zhang, Dong Chen, Yan Lu, Chang Xu.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.12229)]
[[Project](https://zhaojingjing713.github.io/VibeEdit/)] <br>

**Healthy Counterfactual Generation via Diffusion Inpainting for Mammography Classification** <br>
*Inês Cruchinho Garcia, Mariana Mourão, Francisco Maria Calisto, Carlos Santiago, Jacinto Nascimento.* <br>
**Medical Image Translation**, Institute for Systems and Robotics, Instituto Superior Técnico, Lisbon, Portugal <br>
MICCAI Deep-Brea3th Workshop 2026. [[PDF](https://arxiv.org/abs/2610.12147)]
[[Github](https://github.com/ines03garcia/diffusion-based-counterfactual-generation)] <br>

**VINCIE-NExT: Unlocking Video Editing from Images via In-Context Modeling** <br>
*Leigang Qu, Feng Cheng, Ziyan Yang, Bangbang Yang, Zhaoyang Huang, Wei Chow, Yicong Li, Wenjie Wang, Tat-Seng Chua, Yan Zeng.* <br>
**Video Editing**, National University of Singapore & ByteDance Seed & University of Science and Technology of China <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.12104)]
[[Project](https://vincie-next.github.io/)]
[[Conference](https://neurips.cc/virtual/2026/poster/152863)] <br>

**Transforming Image Editors into Video Editors** <br>
*Feng Wang, Zijie Li, Ceyuan Yang, Alan Yuille, Peng Wang.* <br>
**Video Editing**, ByteDance Seed & Johns Hopkins University <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.11037)]
[[Github](https://github.com/wangf3014/AVE)]
[[Conference](https://neurips.cc/virtual/2026/poster/149320)] <br>

**Perceptually Aligned Evaluation of Style Transfer** <br>
*Yang Deng, Eleftherios Ioannou, David Mould, Steve Maddock, Paul L. Rosin, Yu-Kun Lai.* <br>
**Dataset / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.10003)] <br>

**ScribbleEdit: A Benchmark for Scribble-Only Image Editing** <br>
*Jie Ren, Hao Kang, Kai Guo, Yiding Yang, Bo Liu, Liming Jiang, Qing Yan, Zichuan Liu, Yizhi Song, Yue Xing, Hui Liu, Xin Lu.* <br>
**Dataset / Evaluation**, ByteDance & Michigan State University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.09382)] <br>

**Zero-Shot Brain MRI Inpainting with 2.5D Unconditional Flow Priors** <br>
*Arnela Hadzic, Franz Thaler, Simon Johannes Joham, Martin Urschler.* <br>
**Medical Image Translation**, Institute for Medical Informatics, Statistics and Documentation, Medical University of Graz, Graz, Austria <br>
MICCAI 2026 BraTS Inpainting Challenge. [[PDF](https://arxiv.org/abs/2610.08983)]
[[Challenge paper](https://papers.miccai.org/miccai-2026-sat/BraTS_Inpainting_003.html)]
[[Github](https://github.com/imigraz/brats2026-inpainting)] <br>

**Local Content-Style Control for Diffusion-based Image Stylization** <br>
*Amir Semmo.* <br>
**Image Style Transfer**, Digital Masterpieces GmbH , Potsdam , Germany <br>
SIGGRAPH Asia 2026 Technical Communications. [[PDF](https://arxiv.org/abs/2610.08704)]
[[Proceedings](https://doi.org/10.1145/3829339.3847814)] <br>

**Disentangling Dual Image References in Frequency Aware Diffusion Models for Personalized Generation** <br>
*Haipeng Liu, Yang Wang, Meng Wang.* <br>
**Image Style Transfer**, School of Computer Science and Information Engineering, Hefei University of Technology, China <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.07684)]
[[Github](https://github.com/htyjers/Dual-FDM)] <br>

**UniSlider: Perceptually Uniform Sliders for Continuous Image Editing** <br>
*David Serrano-Lozano, Duygu Ceylan, Yannick Hold-Geoffroy, Iliyan Georgiev, Javier Vazquez-Corral, Anna Frühstück.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.06831)]
[[Project](https://color.cvc.uab.cat/unislider)] <br>

**Scalable Minimal-Change Learning for Controllable Image Editing** <br>
*Shuo Chen, Fengming Huang, Yu Yao, Mingming Gong, Tongliang Liu.* <br>
**Image Editing**, Sydney AI Centre, The University of Sydney & University of Melbourne <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.06021)]
[[Github](https://github.com/Showwwwwwwww/ARRO)]
[[Conference](https://neurips.cc/virtual/2026/poster/153198)] <br>

**FACET: Factorized Asymmetric Conditioning for Efficient Transport in High-Fidelity Fluorescence Microscopy Synthesis** <br>
*Sazan Mahbub, Caleb N. Ellington, Eric P. Xing.* <br>
**Medical Image Translation**, Carnegie Mellon University & GenBio AI & Mohamed bin Zayed University of AI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.05353)] <br>

**Salvation Lies Within: Eliciting Inherent Style Transfer in Step-Distilled Diffusion Models** <br>
*Shengyin Sun, Yiming Li, Yingzhao Lian, Xing Li, Xingzhi Zhou, Anxin Tian, Zhili Wang, Haoyang Li, Ziqiang Cui, Chen Ma.* <br>
**Image Style Transfer**, Huawei Technologies & Hong Kong Polytechnic University & City University of Hong Kong <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.05066)]
[[Github](https://github.com/sunshy-1/StyleForge)] <br>

**TRACE: Time-Adaptive Residual Attention Control with Content-Style Decomposition for Training-Free Diffusion Style Transfer** <br>
*Duc Khoan Le, Kim Ngoc Tran, Minh Nhat Le, Thanh An Tran, Viet Toan Nguyen, Khanh An Lay, Tran Thai Son, Hoang Pham Minh.* <br>
**Image Style Transfer**, Faculty of Information Technology, University of Science, Ho Chi Minh City, Vietnam & Vietnam National University, Ho Chi Minh City, Vietnam <br>
ACCV 2026. [[PDF](https://arxiv.org/abs/2610.04922)]
[[Github](https://github.com/pixelchemy-research/TRACE)]
[[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Khoan_TRACE_Time-Adaptive_Residual_Attention_Control_with_Content-Style_decomposition_for_Training-Free_ACCV_2026_paper.html)] <br>

**FASTER: Fast Adjoint Stochastic Transport for Endpoint Refinement in Reward-Guided Image Editing** <br>
*Yimiao Zhou, Zejia Zhong, Jingya Wang, Ye Shi.* <br>
**Image Editing**, ShanghaiTech University, Shanghai, China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.04538)] <br>

**Beyond Plausibility: Verifiable Fine-Grained Image Editing on Structured Assets** <br>
*Muyao Wang, Chen Zhu, Shiqi Yang, DongHyun Hwan, Hideki Nakayama.* <br>
**Dataset / Evaluation**, SB Intuitions & University of Tokyo <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.04381)]
[[Github](https://github.com/flare200020/VeriEdit-Bench)] <br>

**Uncertainty as a Proxy for Semantic Correctness in Diffusion-Based Medical Image Synthesis** <br>
*Yuxuan Ou, Konstantinos Kamnitsas, OxAAA Study, AICT Consortium, Regent Lee, Vicente Grau.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.03224)] <br>

**Distributionally Robust Schrödinger Bridge** <br>
*Jinhwan Sul, Panagiotis Theodoropoulos, Vincent Pacelli, Jaemoo Choi, Evangelos Theodorou.* <br>
**Base I2I Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.02043)] <br>

**When Text-to-Image Helps Editing: The Effects of Conditioning During Denoising** <br>
*Lidia Troeshestova, Alexander Ustyuzhanin, Sergey Kastryulin.* <br>
**Image Editing**, HSE University & Yandex <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.01681)] <br>

**Do MLLM Judges Judge the Edit? Auditing Bias in Image Editing Evaluation with Verified Quality Preservation** <br>
*Yuan Huang, Zirui Song, Xiuying Chen.* <br>
**Dataset / Evaluation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.01670)] <br>

**Spatially Gated Diffusion for Localized Counterfactual Chest Radiograph Editing** <br>
*Kamran Ullah Afaq, Basit Raza.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.00805)] <br>

**CPathOGen: Spatially and Morphologically Controlled H&E Counterfactuals for Probing Pathology Models** <br>
*Samarth Singhal, Varang Rai.* <br>
**Medical Image Translation**, University of North Dakota & Google <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.00602)]
[[Github](https://github.com/a12dongithub/PathOGen)]
[[Model](https://huggingface.co/a12donhf/CPathOGen)] <br>

**TexTailor: Texture-Preserving Video Virtual Try-On via Adaptive Garment Conditioning** <br>
*Zijing Qin, Jun Zhou, Ruicheng Zhang, Jiaqi Hou, Zunnan Xu, Ronghui Li, Zhenyu Xie, Xiu Li.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.39335)] <br>

**Diffusion Editing with Soft Mask: Pixel Level Redo of Image and Video with Adjustable Strength** <br>
*Candi Zheng, Yuan Lan.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.00359)] <br>

**STEPS: Scene Text Editing with Preserved Style Using Diffusion and Contrastive Style Encoding** <br>
*Nicolas Thiebaut, Nameer Hirschkind, Xiao Yu, Kyle Spence.* <br>
**Image Editing**, Roblox, San Mateo, CA, USA <br>
PAKDD 2026. [[PDF](https://arxiv.org/abs/2609.38636)] <br>

**CLeaR: A Unified Framework for Resolving the Leakage-Degradation Dilemma in Style Transfer** <br>
*Teng Zhou, Yunhao Chen.* <br>
**Image Style Transfer**, Zhejiang University & Fudan University <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2609.38136)]
[[Github](https://github.com/0606zt/CLeaR)]
[[Conference](https://neurips.cc/virtual/2026/poster/151839)] <br>

**The Camera Inside the Editor: Reading the Implicit Camera of Image Editors with Painted Calibration Patterns** <br>
*Sebastian Rückerl.* <br>
**Dataset / Evaluation**, University of Hagen, Germany <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.37732)] <br>

**PCaPaint: Prostate Cancer Inpainting by Mitigating Shortcut Learning** <br>
*Levente Lippenszky, Hongxu Yang, Marcell Dömötör, Krisztian Koos, László Ruskó.* <br>
**Medical Image Translation**, GE HealthCare <br>
MICCAI DGM4MICCAI Workshop 2026. [[PDF](https://arxiv.org/abs/2609.37350)] <br>

**LoRA Direction Extraction for Controllable Light Toggling in FLUX.1 Kontext** <br>
*Petr Golenderov, Dmitry Mazyar, Natalia Sovpel, Alexander Aksenov.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2610.03771)] <br>

**Drag as Evidence: Motion-Grounded Latent Recomposition for Drag-Based Editing** <br>
*Xinyu Pu, Hongsong Wang, Jie Gui, Pan Zhou.* <br>
**Image Editing**, Southeast University & Purple Mountain Laboratories & Singapore Management University <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2609.36755)]
[[Conference](https://neurips.cc/virtual/2026/poster/149674)] <br>

**Mind the RefGAP: Correcting Reference Attention in Diffusion-Based Visual Editing** <br>
*Yanan Wang, Shengcai Liao, Guangyi Liu, Xiaodan Liang.* <br>
**Image Editing**, Mohamed bin Zayed University of Artificial Intelligence, Institute of Foundation Models & United Arab Emirates University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.35708)]
[[Project](https://yanan-wang-cs.github.io/RefGAP/)] <br>

**FlowTool: Controlling Tool Parameter in Image Retouching via Flow Matching** <br>
*Thanh-Long V. Le, Steven Walton, Seunghyun Yoon, Branislav Kveton, Trung Bui, Eunho Yang, Viet Lai.* <br>
**Image Editing**, Adobe Research & KAIST AI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.35673)] <br>

**On-Policy Self-Distillation for Multi-Turn Image Editing** <br>
*Liangbing Zhao, Le Zhuo, Mohamed Elhoseiny.* <br>
**Image Editing**, KAUST & Krea AI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.35611)] <br>

**Tilted Schrödinger Bridge Matching** <br>
*Sergei Kholkin, Evgeny Burnaev, Alexander Korotin.* <br>
**Base I2I Translation**, Applied AI Institute <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.34642)] <br>

**Attention-Scoped Guidance: Training-Free Spatial Control for Image Editing** <br>
*Zeyan Li, Wei Zhou, Hadi Amirpour, Minghao Zou, Panqi Yang, Jianfeng Xu.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.37492)] <br>

**DecFlowEdit: Self-Localized Flow-based Image Editing via Guidance Decoupling** <br>
*Zheyuan Zhan, Can Wang, Jiawei Chen, Chun Chen, Siwei Lyu, Zeyu Zheng, Defang Chen.* <br>
**Image Editing**, Zhejiang University & University at Buffalo & University of California, Berkeley <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.34237)] <br>

**Constrained Edit Fields for Training-Free Flow Editing** <br>
*Jingxuan Kang, Yinsong Wang, Che Liu, Chen Qin.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.33735)] <br>

**Fill2SR: Repurposing Inpainting Diffusion Transformers for Real-World Super-Resolution** <br>
*Xingfu Yi, Xiaoxue Yu.* <br>
**Image Super-Resolution** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2609.33582)] [[Proceedings](https://doi.org/10.1007/978-3-032-37556-8_24)] [[Project](https://xingfu-yi.github.io/Fill2SR/)] [[GitHub](https://github.com/Xingfu-Yi/Fill2SR)] <br>

**In-Token Learning for High-Fidelity Image Restoration via Diffusion Transformers** <br>
*Xingfu Yi, Xiaoxue Yu.* <br>
**Image Colorization**, Independent Researcher, Hangzhou, China & Zhejiang University, Hangzhou, China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.33523)] <br>

**InfoEdit: Probing Global Layout Reasoning in Infographic Editing** <br>
*Cheng Yang, Chufan Shi, Huijuan Wang, Bo Shui, Yaokang Wu, Muzi Tao, Yibo Yan, Xuezhe Ma, Taylor Berg-Kirkpatrick.* <br>
**Dataset / Evaluation**, University of California San Diego & University of Southern California & University of Illinois Urbana-Champaign & Carnegie Mellon University <br>
EMNLP 2026. [[PDF](https://arxiv.org/abs/2609.33286)]
[[Proceedings](https://aclanthology.org/2026.emnlp-main.2513/)] <br>

**GeoSET: Generalist Foundation Model for SAR-to-EO Image Translation** <br>
*Jeonghyeok Do, Munchurl Kim.* <br>
**SAR Image Translation**, Korea Advanced Institute of Science and Technology (KAIST) <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.37496)]
[[Project](https://kaist-viclab.github.io/GeoSET_site/)] <br>

**RefAdapt-DiT: Adaptive Joint Attention for Reference-Conditioned Diffusion Transformers** <br>
*Jian Tang, Jiawei Fan, Qiannan Zhou, Qingbin Liu, Jiang Bian, Zang Li.* <br>
**Image Editing**, Platform and Content Group, Tencent <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.32415)] <br>

**RefCompose: Multi-Reference Image Generation via LoRA-Conditioned Diffusion** <br>
*Sai Sri Teja Kuppa, Parth Shinde, Priyadharsan Balaji S, Jinka Harshavardhan, Sriprabha Ramanarayanan.* <br>
**Base I2I Translation**, Eros Innovation, India & Indian Institute of Technology Madras, India <br>
ECCV AI for Visual Arts Workshop 2026. [[PDF](https://arxiv.org/abs/2609.32389)] <br>

**PredRA: Fast Medical Image Translation by Deterministic Component Extraction and Controlled Stochastic Refinement** <br>
*Jianhai Zhang, Pattarawut Charatpangoon, Donghao Zhang, Bijoy K. Menon, Wu Qiu, M. Ethan MacDonald, Aravind Ganesh.* <br>
**Medical Image Translation**, Department of Clinical Neurosciences, Cumming School of Medicine, University of Calgary, Calgary, AB, Canada & Ron and Rene Ward Centre for Healthy Brain Aging Research, Hotchkiss Brain Institute, University of Calgary, Calgary, AB, Canada & Department of Biomedical Engineering, School of Life Science and Technology, Huazhong University of Science and Technology, Wuhan, Hubei, China & Department of Biomedical Engineering, Schulich School of Engineering, University of Calgary, Calgary, AB, Canada <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.31912)]
[[Github](https://github.com/jianhai-zhang/RredRA)] <br>

**ContraFM-S2O: Flow Matching-Based One-step SAR-to-Optical Image Translation Model with Contrastive Learning** <br>
*Mingqian Yu, Wei-kuan Chiang, Qiurui Wang, Peilin Zhao.* <br>
**SAR Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.31378)] <br>

**Zero-Shot Object Removal via Attention Masking, Latent Anchoring, and Refinement** <br>
*Arman Taghizadeh, Ulf Krumnack, Kai-Uwe Kühnberger.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.28342)]
[[Github](https://github.com/arman-taghizadeh/zero-shot-diffusion-object-removal)] <br>

**KwaiMind Technical Report** <br>
*Boheng Zhang, Fan Yang, Jia Sun, Junlong Wu, Wenwu Ou, Yuting Hu, Zijun Li, Dewen Fan, Fei Zuo, Honglie Wang, Huaiqing Wang, Pengcheng Wei, Yimin Zhou, Haixuan Gao, Lihui Peng, Tingxuan She, Yuqing Li.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.26375)]
[[Github](https://github.com/KwaiMmu/KwaiMind)] <br>

**Delving into Asymmetric Information Dynamics for High-Fidelity Virtual Try-On** <br>
*Zishu Qin, Zhiyu Jin, Pipei Huang, Hao Zhou.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.25881)] <br>

**InstaEdit: Instant Image Editing via Optimized Noise Prediction** <br>
*Ning Ma, Yangrui Shao.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9581.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5247)] <br>

**H-Adapter: Pose-Robust Hairstyle Transfer via Attention-Derived, Source-Aligned Hair Masks** <br>
*Seulgi Jeong, Yunseong Cho, Sanghun Park.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.25578)]
[[Project](https://sanghunpark.github.io/hadapter_page/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5686)] <br>

**InnoText: A Unified Model for Visual Text Generation and Editing** <br>
*Haowei Liu, Runze He, Jian Lu, Ao Ma, Run Ling, Ke Cao, Jiasong Feng, Wei Feng, Shuo Lu, Yexing Xu, Yun Wang, Jing Wang, Zhanjie Zhang.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.22101)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3140)] <br>

**V-HOLD: Stabilizing Flow Trajectories to Rethink the Edit–Preservation Trade-off** <br>
*Gahyeon Kim, Dong-oh Kang.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/11268.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5540)] <br>

**Text-Conditioned Background Generation for Editable Multi-Layer Documents** <br>
*Taewon Kang, Joseph K J, Chris Tensmeyer, Jihyung Kil, Wanrong Zhu, Ming C. Lin, Vlad I. Morariu.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2512.17151)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3585)] <br>

**Follow-Your-Mind: Towards Inversion-Free Brain-Driven Visual Context Synthesis and Editing** <br>
*Haodong Jing, Panqi Yang, Rongchao Zhang, Zhipeng Liu, Yajun Liu, Xuehai Bai, Yongqiang Ma, Nanning Zheng.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2275.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3632)] <br>

**Target-aware Image Editing via Cycle-consistent Constraints** <br>
*Yanghao Wang, Zhen Wang, Long Chen.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2510.20212)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4615)] <br>

**DreamLite: A Lightweight On-Device Unified Model for Image Generation and Editing** <br>
*Kailai Feng, Yuxiang Wei, Bo Chen, Yang Pan, Hu Ye, Songwei Liu, Chenqian Yan, Yuan Gao.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.28713)]
[[Project](https://carlofkl.github.io/dreamlite/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4308)] <br>

**GIDE: Unlocking Diffusion LLMs for Precise Training-Free Image Editing** <br>
*Zifeng Zhu, Jiaming Han, Jiaxiang Zhao, Minnan Luo, Xiangyu Yue.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.21176)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5051)] <br>

**DiTailed: Ensuring Visual Object Consistency in Text-Image-to-Image Flow Matching Models** <br>
*Francesco Taioli, Daniel Coelho, Iaroslav Melekhov, Roberto Alcover-Couso, Jose Miguel Grande Saiz, Virginia Fernandez Arguedas, Artur Bekasov.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.12539)]
[[Project](https://francescotaioli.github.io/DiTailed/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3539)] <br>

**SR-Edit: Region-Aware Image Editing via Self-Refinement** <br>
*Andong Wang, Zehua Chen, Yuxuan Jiang, Jun Zhu.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2609.02504)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5892)] <br>

**StereoEdit: A Diffusion-Based Framework for Stereo-Consistent Image Editing** <br>
*Baolin Liu, Zongyuan Yang, Yingde Song, yongping xiong.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/8980.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5131)] <br>

**Unlocking Complex Image Editing via Natively Interleaved Visual Textual CoT with Deep Confidence Reasoning** <br>
*Zhentao Zou, Zhengrong Yue, Kunpeng Du, Binglei Bao, Hanting Li, Haizhen Xie, Guozheng Xu, Yue Zhou, jie hu, Xue Jiang, Xinghao Chen.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9141.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5162)]
[[Github](https://github.com/zhentao-zou/MURE)] <br>

**Wavelet-Guided Semantic Signal Compensation for Inversion-Free Image Editing** <br>
*Anqi Tang, Wenhao Sun, Zhaoqiang Liu.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.02421)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5053)] <br>

**PhysEdit: Physically Consistent Image Editing via Causal Enforcement** <br>
*Siqi Wan, Jingwen Chen, Yehao Li, Yingwei Pan, Ting Yao, Tao Mei.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9693.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5273)]
[[Project](https://github.com/HiDream-ai/PhysEdit)] <br>

**VLTR: Vision-Language Tool Reasoning for Instruction-Guided Image Editing** <br>
*Yike Wang, Yitao Yu, Shaohua Sun, Ping Luo.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/14573.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5950)] <br>

**LayerVerse: Finding the Sweet Spot for KV-Injection in Training-Free Image Editing** <br>
*Mikhail Zhirnov, Arsen Kuzhamuratov, Andrey Kuznetsov, Ivan Oseledets, Konstantin Sobolev.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6255.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4504)]
[[Project](https://v-gen-ai.github.io/LayerVerse/)] <br>

**VGEdit: Unlocking Video Generation Priors for Reasoning-Informed Image Editing** <br>
*Haiquan Lu, Gongfan Fang, Xinyin Ma, Xinchao Wang.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/723.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3271)] <br>

**Learn Once, Edit Anywhere: Visual Direction Transfer for Diffusion Models** <br>
*Yusuf Dalva, Hidir Yesiltepe, Pinar Yanardag.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2403.19645)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3264)] <br>

**A$^2$-Edit: Precise Reference-Guided Image Editing of Arbitrary Objects and Ambiguous Masks** <br>
*Huayu Zheng, Guangzhao Li, Baixuan Zhao, Siqi Luo, Hantao Jiang, Guangtao Zhai, Xiaohong Liu.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.10685)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4028)] <br>

**Editing Everything Everywhere All at Once** <br>
*Fabio Quattrini, Carmine Zaccagnino, Enis Simsar, Marta Tintoré Gazulla, Rita Cucchiara, Alessio Tonioni, Silvia Cascianelli.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.31278)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5825)] <br>

**CORE-V: Chain-Of-thought REasoning for Image Editing with Visual Interaction** <br>
*Tianyang Yan, Peisen Zhao, Guanghao Zheng, Mingxing Xu, Zhibo Zhang, Wenrui Dai, Junni Zou, Hongkai Xiong, Xiaopeng Zhang, Qi Tian.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/273.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3188)] <br>

**h-Flow: Flexible Flow-based Image Editing via Doob's h-Transform** <br>
*ZeHui Guo, Zhen Wang, Junwei Shu, Changbo Wang, Long Chen, Yang Li.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10512.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5419)] <br>

**GeoEdit: Geometry-Aware Object Editing via Dual-Branch Denoising** <br>
*Yi He, Jiangming Wang, Xinyu Wang, Mark Fong, Songchun Zhang, Yuxuan Xue, Hai-Tao Zheng, Yue Ma.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.30003)]
[[Github](https://github.com/Heey731/GeoEdit)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4817)] <br>

**BlenderFusion: 3D-Grounded Visual Editing and Generative Compositing** <br>
*Jiacheng Chen, Ramin Mehran, Xuhui Jia, Saining Xie, Sanghyun Woo.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2506.17450)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5075)] <br>

**Recolour What Matters: Region-Aware Colour Editing via Token-Level Diffusion** <br>
*Yuqi Yang, Dongliang Chang, Yijia Ling, Ruoyi Du, Zhanyu Ma.* <br>
**Image Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.18466)]
[[Project](https://yangyuqi317.github.io/ColourCrafter.github.io/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4439)] <br>

**OpenVE-3M: A Large-Scale High-Quality Dataset for Instruction-Based Video Editing** <br>
*Haoyang He, Jie Wang, Jiangning Zhang, Zhucun Xue, Xingyuan Bu, Qiangpeng Yang, Min Zheng, Lei Xie.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/680.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3261)] <br>

**EditHF-1M: A Million-Scale Rich Human Preference Feedback for Image Editing** <br>
*Zitong Xu, Huiyu Duan, Zhongpeng Ji, Xinyun Zhang, Yutao Liu, Xiongkuo Min, Ke Gu, Jian Zhang, Shusong Xu, Jinwei Chen, Bo Li, Guangtao Zhai.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.14916)]
[[Github](https://github.com/IntMeGroup/EditHF)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4044)] <br>

**PhyEditBench: A Real-World Multi-Stage Benchmark for Physics-Aware Image Editing** <br>
*Shengbin Guo, Shaokang He, Chaoyue Meng, Shengpeng Xiao, Xunzhi Xiang, Shaofeng Zhang, Qi Fan.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.26551)]
[[Github](https://github.com/Previsior/PhyEditBench)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5047)] <br>

**UniREditBench: A Unified Reasoning-based Image Editing Benchmark** <br>
*Feng Han, Yibin Wang, Chenglin Li, Zheming Liang, Dianyi Wang, Yang Jiao, Zhipeng Wei, Chao Gong, Cheng Jin, Jiaqi Wang.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2511.01295)]
[[Project](https://maplebb.github.io/UniREditBench)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4175)] <br>

**Reference-Free Quality Assessment for Virtual Try-On via Human Feedback** <br>
*Yuki Hirakawa, Takashi Wada, Ryotaro Shimizu, Takuya Furusawa, Yuki Saito, Ryosuke Araki, Tianwei Chen, Fan Mo, Yoshimitsu Aoki.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/10675.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5449)]
[[Github](https://github.com/litelightlite/VTON-IQA)] <br>

**VTEdit-Bench: A Comprehensive Benchmark for Multi-Reference Image Editing Models in Virtual Try-On** <br>
*Xiaoye Liang, Zhiyuan Qu, Mingye Zou, Jiaxin Liu, Lai Jiang, Mai Xu, Yiheng Zhu.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.11734)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3764)] <br>

**FED-Bench: A Cross-Granular Benchmark for Disentangled Evaluation of Facial Expression Editing** <br>
*Fengjian Xue, Xuecheng Wu, Heli Sun, Yunyun Shi, Shi Chen, Liangyu Fu, Jinheng Xie, Dingkang Yang, Hao Wang, Junxiao Xue, Liang He.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.29697)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5905)] <br>

**CHARTSTYLE-100K: A Large-Scale Dataset for Structured Visualization Style Transfer** <br>
*Yuwei Yang, Tianchi Xie, Jinhong Ni, Yukai Guo, Jing Zhang, Liang Zheng, Yalong Bai, YUHUI YUAN.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/11449.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5569)]
[[Project](https://chartstyle-100k.github.io/)] <br>

**WeEdit: A Dataset, Benchmark and Glyph-Guided Framework for Text-centric Image Editing** <br>
*Hui Zhang, Juntao Liu, Zongkai Liu, Liqiang Niu, Fandong Meng, Zuxuan Wu, Yu-Gang Jiang.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.11593)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4337)] <br>

**RCEdit-500K: Reference Completion for Image-Conditioned Image Editing** <br>
*Jingxu Zhang, Daneul Kim, Yueming Pan, DONG CHEN, Kai Qiu, Yang Liu, Yifan Yang, Qi Dai, Xiaoyan Sun, Chong Luo.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/14529.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5946)] <br>

**Goku: A Million-Scale Universal Dataset and Benchmark for Instruction-Based Video Editing** <br>
*Sen Liang, Cong Wang, Zhentao Yu, Fengbin Guan, Zhengguang Zhou, Teng Hu, Youliang Zhang, Yuan Zhou, Xin Li, Qinglin Lu, Zhibo Chen.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.30599)]
[[Project](https://flying-sky999.github.io/Goku.github.io/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3375)] <br>

**GRADE: Benchmarking Discipline-Informed Reasoning in Image Editing** <br>
*Mingxin Liu, Ziqian Fan, Zhaokai Wang, Leyao Gu, Zirun Zhu, Yiguo He, Yuchen Yang, Changyao Tian, Xiangyu Zhao, Ning Liao, Shaofeng Zhang, Qibing Ren, Zhihang Zhong, Xuanhe Zhou, Junchi Yan, Xue Yang.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.12264)]
[[Project](https://grade-bench.github.io/)]
[[Github](https://github.com/VisionXLab/GRADE)]
[[Dataset](https://huggingface.co/datasets/VisionXLab/GRADE)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3710)] <br>

**SpecV: Specification Verification for Robust Unified Multimodal Evaluation** <br>
*Weihao Yu, Rongyao Fang, Yuxuan Cai, Linjiang Huang, Yuhuan Yang, Xianwei Zhuang, Junyang Lin, Yixuan Yuan, Shuai Bai.* <br>
**Dataset / Evaluation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6821.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4643)]
[[Github](https://github.com/yuyouxixi/SpecV)] <br>

**Unpaired Geometry-Guided Sim2Real Translation for Autonomous Driving** <br>
*Xinzhuo Chen, Shijie Wang, Chao Gao, Jinguang Gu, Gongjin Lan.* <br>
**Base I2I Translation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/12756.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5751)] <br>

**Improving Image-to-Image Translation via a Rectified Flow Reformulation** <br>
*Satoshi Iizuka, Shun Okamoto, Kazuhiro Fukui.* <br>
**Base I2I Translation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.20186)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5655)] <br>

**Y-diff: Structure-Texture Decoupled Diffusion Distillation for H&E-to-pCLE Translation** <br>
*Haodong Wang, Yan Wen, Hongen Liao, Fang Chen, Tianqi Huang.* <br>
**Medical Image Translation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/9496.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5229)]
[[Github](https://github.com/Hdw2agon/Y_diff)] <br>

**Spectral Consistent Flow for One-step 3D Medical Image Translation** <br>
*Haoqing Li, Jun Shi, Mingchao Li, Zehua Zhu, Qiwei Jia, Jiong Shi, Hong An.* <br>
**Medical Image Translation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.10627)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4006)] <br>

**UniCSG: Unified High-Fidelity Content-Constrained Style-Driven Generation via Staged Semantic and Frequency Disentanglement** <br>
*Jingwei Yang, Ruoxi Wu, Wei Shen, Meng Li, Yulong Liu, Huimin She, Lunxi Yuan.* <br>
**Image Style Transfer** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2604.17850)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4742)] <br>

**Hierarchical Style Aggregation for Versatile Chinese Handwriting Generation** <br>
*Jiangpeng Wang, Fei Gao, Nannan Wang.* <br>
**Image Style Transfer** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/3526.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3883)]
[[Github](https://github.com/IIP-Lab-XDU/HiSAC)] <br>

**D3F-IR: Dual-Domain Deterministic Flow Matching for Visible-to-Infrared Translation** <br>
*Peiyi Zeng, Diedong Feng, Zhen Liu, Zhenming Peng, Bing Zeng, Shuaicheng Liu.* <br>
**Infrared Image Translation** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/6631.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4599)]
[[Github](https://github.com/WanrenZeng/D3F-IR)] <br>

**MTVDiff: Multimodal Conditional Latent Diffusion for Enhanced Thermal-to-Visible Face Translation** <br>
*Zhiyuan Xia, Haojie Li, Jingyu Lin, Yiguo Qiao, Cunjian Chen.* <br>
**Infrared Image Translation** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.19886)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4826)] <br>

**Layering Virtual Try-On** <br>
*Chun Feng, Bowei Chen, Mengyi Shan, Ira Kemelmacher-Shlizerman.* <br>
**Virtual Try-On** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.22924)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4142)] <br>

**FitControler: Toward Fit-Aware Virtual Try-On** <br>
*Lu Yang, Yicheng Liu, Letian Zhou, Yanan Li, Xiang Bai, Hao Lu.* <br>
**Virtual Try-On** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2512.24016)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4018)] <br>

**TryOnCrafter: Unleashing Camera Trajectories for Realistic Video Virtual Try-on via a Renderable 4D Try-on Proxy** <br>
*Hao Sun, Hao Yan, Mengting Chen, Quanjian Song, Yu Li, Juan Cao, Jinsong Lan, Xiaoyong Zhu, Bo Zheng, Sheng Tang.* <br>
**Virtual Try-On** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.26092)]
[[Project](https://sunhao242.github.io/TryOnCrafter_web.github.io/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3423)] <br>

**LangDriveCTRL: Natural Language Controllable Driving Scene Editing with Multi-modal Agents** <br>
*Yun He, Francesco Pittaluga, Ziyu Jiang, Matthias Zwicker, Manmohan Chandraker, Zaid Tasneem.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2512.17445)]
[[Project](https://yunhe24.github.io/langdrivectrl/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4542)] <br>

**OSVE: One Step Video Editing with One Step Diffusion Models** <br>
*Habin Lim, Gyeong-Moon Park.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.19895)]
[[Github](https://github.com/KU-VGI/OSVE)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5170)] <br>

**MSEditor: Toward Consistent Multi-Shot Video Editing** <br>
*Kunyu Feng, Yue Ma, Bingyuan Wang, Yuefeng Wang, Zhiyuan Qin, Hao Cheng, Hao Li, Qifeng Chen, Zeyu Wang.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2608.17559)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5638)] <br>

**Versatile Editing of Video Content, Actions, and Dynamics without Training** <br>
*Vladimir Kulikov, Roni Paiss, Andrey Voynov, Inbar Mosseri, Tali Dekel, Tomer Michaeli.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.17989)]
[[Project](https://dynaedit.github.io/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5505)] <br>

**StreamGVE: Training-Free Video Editing via Few-Step Streaming Video Generation** <br>
*Guanlong Jiao, Chenyangguang Zhang, Jia Xian, Zewei Zhang, Renjie Liao.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1050.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3345)]
[[Project](https://dsl-lab.github.io/StreamEdit/)] <br>

**LiveEdit: Towards Real-Time Diffusion-Based Streaming Video Editing** <br>
*Xinyu Wang, Chongbo Zhao, Fangneng Zhan, Yue Ma.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.26740)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4792)] <br>

**In-Context Sync-LoRA for Portrait Video Editing** <br>
*Sagi Polaczek, Or Patashnik, Ali Mahdavi-Amiri, Daniel Cohen-Or.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2512.03013)]
[[Project](https://sagipolaczek.github.io/Sync-LoRA/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4473)] <br>

**Consistent Video-to-Video Translation via Explicit Correspondences** <br>
*Gaurav Parmar, Zhengqi Li, Richard Zhang, Jun-Yan Zhu, Srinivasa G. Narasimhan, Eli Shechtman, Yotam Nitzan.* <br>
**Video Editing**, Carnegie Mellon University & Adobe Research <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2023.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3572)]
[[arXiv](https://arxiv.org/abs/2611.17298)]
[[Project](https://www.cs.cmu.edu/~vid2vid-long/)] <br>

**Memory-V2V: Memory-Augmented Video-to-Video Diffusion for Consistent Multi-Turn Editing** <br>
*Dohun Lee, Chun-Hao Paul Huang, Xuelin Chen, Jong Chul Ye, Duygu Ceylan, Hyeonho Jeong.* <br>
**Video Editing** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2601.16296)]
[[Project](https://dohunlee1.github.io/MemoryV2V)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4121)] <br>

**Stylized Video Generation via Decoupled Data Synthesis and Gated Style Token Injection** <br>
*Xin Wei, Yijie Fang, Yanjia Li, Liangyi Wu, Qin Yang, Mingrui Zhu, Nannan Wang, Xinbo Gao.* <br>
**Video Style Transfer** <br>
ECCV 2026. [[PDF](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/334.pdf)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3198)]
[[Project](https://sixi111.github.io/MoStyle/)] <br>

**Accelerated Image Editing via Consistency-Aware Source Token Pruning** <br>
*Jeongsol Kim, Jong Chul Ye, Yufei Wang, Jian Wang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=mrTRzrrt4V)]
[[Conference](https://neurips.cc/virtual/2026/poster/149846)] <br>

**AsymPipe: Accelerating Large-scale DiTs Image Editing via Asymmetry-Aware Pipeline Parallelism** <br>
*Huage Deng, LYU WENKAI, WU YONGJIN, Tianyang Zheng, heng Guo, Fangyun Zhou, Yu Shi, Wenxi Zhu, Minwen Deng.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=zvdQTz8byr)]
[[Conference](https://neurips.cc/virtual/2026/poster/148143)] <br>

**Barycentric Guidance: Turning Foundation Image Editors into Continuous Affective Controllers** <br>
*Harvey Mannering, Zhiwu Huang, Adam Prugel-Bennett.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=Nx9IIc3xpv)]
[[Conference](https://neurips.cc/virtual/2026/poster/153096)] <br>

**Delta-Adapter: Scalable Exemplar-Based Image Editing with Single-Pair Supervision** <br>
*Jiacheng Chen, Songze Li, Han Fu, Baoquan Zhao, Wei Liu, Yanyan Liang, Qing Li, Xudong Mao.* <br>
**Image Editing** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2605.07940)]
[[Project](https://delta-adapter.github.io/)]
[[Conference](https://neurips.cc/virtual/2026/poster/153315)] <br>

**Do Image Editing Models Understand Lighting?** <br>
*Tim Küchler, Johann-Friedrich Feiden, Matthias Niessner, Carsten Rother.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2606.26738)]
[[Project](https://tim-kuechler.github.io/3DLP)]
[[Conference](https://neurips.cc/virtual/2026/poster/139308)] <br>

**EditDistill: Is It Possible to Guide Video Editing with Image Editing?** <br>
*Guojun Lei, Hong Li, Hongbing Yang, Lixue Gong, Chi Wang, Zheng Dong.* <br>
**Video Editing** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.34303)]
[[Paper](https://openreview.net/forum?id=C8Uf36RhCB)]
[[Conference](https://neurips.cc/virtual/2026/poster/154635)]
[[Project](https://yu-shaonian.github.io/EditDistill-Web/)] <br>

**EditJudge-Bench: Auditing VLM Image-Edit Judges with Synthetic Ground Truth** <br>
*Jens Parslov, Marco Schouten, Dim Papadopoulos.* <br>
**Dataset / Evaluation**, Technical University of Denmark & Pioneer Centre for AI <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=eynW4BxY28)]
[[Conference](https://neurips.cc/virtual/2026/poster/139200)]
[[PDF](https://arxiv.org/abs/2611.12524)]
[[Project](https://jenspars.github.io/EditJudge-Bench/)] <br>

**GPT-Image-Edit-1M: An Auditable Million-Scale Dataset for Instruction-Guided Image Editing** <br>
*Yuhan Wang, Siwei Yang, Bingchen Zhao, Letian Zhang, Jiawei Mao, Juncheng Wu, Zeyu Zheng, Huaxiu Yao, Qing Liu, Cihang Xie, Yuyin Zhou.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=EL9b5Y17no)]
[[Conference](https://neurips.cc/virtual/2026/poster/139632)] <br>

**Inline Critic Steers Image Editing** <br>
*Weitai Kang, Xiaohang Zhan, Yizhou Wang, Mang Tik Chiu, Jason Kuen, Kangning Liu, Yan Yan.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=RT1DXXQkZm)]
[[Conference](https://neurips.cc/virtual/2026/poster/152644)] <br>

**Mission Impossible: Diagnosing and Fixing Non-Operative Instruction Following in Image Editing** <br>
*Guoyizhe Wei, Feng Wang, Alan Yuille, Rama Chellappa.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=iOwBRaRA9N)]
[[Conference](https://neurips.cc/virtual/2026/poster/139144)] <br>

**OTEdit: Entropic Transport Corrected Trajectory for Inversion-Free Flow-Based Image Editing** <br>
*Rameshwar Mishra, Akshay Modi, A. Subramanyam.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=SnQJpsC6YB)]
[[Conference](https://neurips.cc/virtual/2026/poster/152476)] <br>

**SpatialFlow-GRPO: Where Spatial Credit Drives Image Editing** <br>
*Yankai Yang, Yancheng Long, Wei Chen, Xingyu Lu, Hongyang Wei, Bin Wen, Fan Yang, Tingting Gao, Han Li, Shuo Yang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=vOr0WAaBeN)]
[[Conference](https://neurips.cc/virtual/2026/poster/148740)] <br>

**StitchEdit: Stitching Depth Priors into Image Editors via Per-Layer Gradient Probing** <br>
*Qin Guo, Dan Xu.* <br>
**Image Editing**, HKUST <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=Q7G74v5nSs)]
[[Conference](https://neurips.cc/virtual/2026/poster/152828)]
[[PDF](https://arxiv.org/abs/2611.07922)]
[[Project](https://guoqincode.github.io/StitchEdit/)] <br>

**Text-Vision Co-Instructed Image Editing** <br>
*Chenxi Xie, Yuhui Wu, Qiaosi Yi, Lei Zhang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=yC4H5QD0ot)]
[[Conference](https://neurips.cc/virtual/2026/poster/148391)] <br>

**VTBench: Disentangled and Human-Aligned Evaluation for Image-Based Virtual Try-on** <br>
*Donghao Luo, Yujie Liang, Caoshuo Li, Xiaobin Hu, Zuxuan Wu, Yanwei Fu.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=Don9L8oTcT)]
[[Conference](https://neurips.cc/virtual/2026/poster/139643)] <br>

**Anatomy-Preserving Unpaired Medical Image Translation via Shared Latent Anchoring** <br>
*Zhilin Zou, Hieu Minh Le, Saumya Gupta, Jingyi Xu, Prateek Prasanna, Chao Chen.* <br>
**Medical Image Translation**, Stony Brook University & University of North Carolina at Charlotte <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=AC5Xd25rUC)]
[[Conference](https://neurips.cc/virtual/2026/poster/154881)]
[[PDF](https://arxiv.org/abs/2611.10236)]
[[Github](https://github.com/RNZZL/Anatomy-Preserving-Unpaired-Medical-Image-Translation-via-Shared-Latent-Anchoring)] <br>

**AR-Edit: Training-Free Streaming Video Editing without Inversion** <br>
*Hovhannes Margaryan, Vicky Kalogeiton, Quentin Bammey, Christian Sandor.* <br>
**Video Editing**, Université Paris-Saclay & CNRS & École Polytechnique & Télécom Paris & Institut Polytechnique de Paris <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=Tq0zQSyHNl)]
[[Conference](https://neurips.cc/virtual/2026/poster/152336)]
[[PDF](https://arxiv.org/abs/2611.09795)]
[[Project](https://marghovo.github.io/AR-Edit/)] <br>

**Constrained Look-ahead Guidance for Interference-Aware Flow Editing** <br>
*Doudou ZHANG, Qi CHEN.* <br>
**Image Editing**, ELLIS Institute Finland & Aalto University <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=YT8RaVa0pT)]
[[Conference](https://neurips.cc/virtual/2026/poster/151736)]
[[PDF](https://arxiv.org/abs/2611.10751)]
[[Github](https://github.com/aalto-icl/ConstrainedLookaheadGuidance)] <br>

**FlowTrack: Controlling Edit-Signal Execution in Inversion-Free Flow Video Editing** <br>
*Jielun Zhong, Di Wang, Jisheng Dang, Leigang Qu, Bimei Wang, Jingwen Zhao, Wencan Zhang, Hong Peng, Bin Hu.* <br>
**Video Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=USNrqsbBWX)]
[[Conference](https://neurips.cc/virtual/2026/poster/152250)] <br>

**FreqCa: Accelerating Image generation and editing via Frequency-Aware Caching** <br>
*Jiacheng Liu, Peiliang Cai, Qinming Zhou, Yuqi Lin, Deyang Kong, Benhao Huang, Yupei Pan, Haowen Xu, Chang Zou, Junshu Tang, Shikang Zheng, Linfeng Zhang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=xRAhPVJ1wk)]
[[Conference](https://neurips.cc/virtual/2026/poster/148488)] <br>

**GenScale: A Benchmark for Relative Object Scale in Image Generation and Editing** <br>
*Lingxiao Li, Max Whitton, Ledell Wu, Boqing Gong.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=MN4vF7NV07)]
[[Conference](https://neurips.cc/virtual/2026/poster/139494)] <br>

**GMO-E²DIT: Grounded Multi-Operation Editing for E-Commerce Images** <br>
*Zipeng Guo, Xiaoan Liu, Lichen Ma, Cheng Wang, Yu He, Xiaolong Fu, Jingling Fu, Xinyuan Shan, Shaojie Guo, Luohang Liu, Junshi Huang, Yan Li.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=VXvQ42upd6)]
[[Conference](https://neurips.cc/virtual/2026/poster/152097)] <br>

**Identifying and Mitigating Diversity Collapse in Zero-Shot Personalization with I2I Editing Models** <br>
*Uichan Lee, Jongeon Baek, Sangheum Hwang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=tDe4M34lN8)]
[[Conference](https://neurips.cc/virtual/2026/poster/149053)] <br>

**Internalize External Competence for Visual Instruction Editing** <br>
*Wenjun Huang, Rui Zhao, Suyang Hou, Jiahao Tang, Wenjia Wang, Zhuobai Dong, Alex Jinpeng Wang, Hu J Guo.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=mKfQzVpQIM)]
[[Conference](https://neurips.cc/virtual/2026/poster/149907)] <br>

**Long Video Instructional Editing in the Wild** <br>
*Yiqi Lin, Guoqiang Liang, Ziyun Zeng, Zechen Bai, Yanzhe Chen, Mike Zheng Shou.* <br>
**Video Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=WxwO1ainQv)]
[[Conference](https://neurips.cc/virtual/2026/poster/151911)] <br>

**NP-LoRA: Null Space Projection for Subject-Style LoRA Fusion** <br>
*Chuheng Chen, Xiaofei Zhou, Geyuan Zhang, Yong Huang, Gang Xiong.* <br>
**Image Style Transfer** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=7ruWsRZRGX)]
[[Conference](https://neurips.cc/virtual/2026/poster/155156)] <br>

**Paint Anything: Toward Any-Color Controllable Image Generation and Editing** <br>
*Ji Xie, Dewei Zhou, Xinyu Huang, Xun Wang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=pfRkR1nSI5)]
[[Conference](https://neurips.cc/virtual/2026/poster/149500)] <br>

**ProEdit: Inversion-based Editing From Prompts Done Right** <br>
*Zhi Ouyang, Dian Zheng, Xiao-Ming Wu, Jian-Jian Jiang, Kun-Yu Lin, Jingke Meng, Wei-Shi Zheng.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=yr9AcyQrnt)]
[[Conference](https://neurips.cc/virtual/2026/poster/148302)] <br>

**Real In, Real Out: What If We Only Use Real Data for Scene Text Editing?** <br>
*Xingsong Ye, Yongkun Du, Jiaxin Zhang, Chong Sun, Zhineng Chen.* <br>
**Image Editing** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2610.27592)]
[[Github](https://github.com/YesianRohn/TextRIRO)]
[[Conference](https://neurips.cc/virtual/2026/poster/153296)] <br>

**SteerVTE: Seamless Video Text Editing with Style and Glyph Control** <br>
*Kai Zeng, Moran Li, Zhengwei Wang, Yingchen Yu, Yiheng Lin, Ruichuan An, Ming Lu, Qi She, Wentao Zhang.* <br>
**Video Editing** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2606.23254)]
[[Project](https://zengkaiya.github.io/SteerVTE/)]
[[Conference](https://neurips.cc/virtual/2026/poster/148744)] <br>

**StyleRoute: Diffusion Style Transfer via Regional Routing and Conflict-aware Projection** <br>
*Xunhao Lin, Yu Sun, Xinpeng Ding, Fei Gao, Maoying Qiao, Lihuo He, Nannan Wang.* <br>
**Image Style Transfer** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=4kfUQ7cPeY)]
[[Conference](https://neurips.cc/virtual/2026/poster/155545)] <br>

**UniDG: Universal Defect Generation via Defect-Context Editing** <br>
*Yuanting Fan, Jun Liu, Bin-Bin Gao, Xiaochen Chen, Yuhuan Lin, Zhewei Dai, Jiawei Zhan, Chengjie Wang.* <br>
**Image Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=A3soBL3Ciu)]
[[Conference](https://neurips.cc/virtual/2026/poster/154905)] <br>

**VicEdit: Learning to Edit Videos from Visual In-Context Examples** <br>
*Yuji Wang, Teng Hu, Yuheng Chen, Ran Yi, Han Feng, Weijian Cao, Chengjie Wang, Lizhuang Ma, Jiangning Zhang.* <br>
**Video Editing** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=1P8vkGpb52)]
[[Conference](https://neurips.cc/virtual/2026/poster/155979)] <br>

**ViTeX-Bench: Benchmarking High-Fidelity Video Scene Text Editing** <br>
*Xinghao Chen, Xiangbo Gao, Jiongze Yu, Yuheng Wu, Zhengzhong Tu.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=fyPHDFABOs)]
[[Conference](https://neurips.cc/virtual/2026/poster/139184)] <br>

**WaveletLoRA: Frequency-Aware Content-Style Decomposition for Personalized Image Generation** <br>
*Peiyao Wang, Jiahui Sun, Weining Wang, Jing Liu.* <br>
**Image Style Transfer** <br>
NeurIPS 2026. [[Paper](https://openreview.net/forum?id=SEc7mCUDGI)]
[[Conference](https://neurips.cc/virtual/2026/poster/152557)]
[[PDF](https://arxiv.org/abs/2611.15617)]
[[Github](https://github.com/PinkYearwww/WaveletLoRA)] <br>

**Why Do DiT Editors Drift? Plug-and-Play Low Frequency Alignment in VAE Latent Space** <br>
*Xiaoce Wang, Sifan Zhou, Kaifei Wang, Leli Xu, Xuerui Qiu, Tao He, Ming Li.* <br>
**Image Editing** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2605.08250)]
[[Github](https://github.com/ZephinueCode/VAE-LFA)]
[[Conference](https://neurips.cc/virtual/2026/poster/151149)] <br>

**SafeStyle: Calibrated Style Residual Injection for Controllable Style-Leakage Trade-off in Diffusion Stylization** <br>
*Zhangping Yang, Min Li, Song Yan, Rong Gao, Xinliang Bi, Guanye Xiong, Yujie He.* <br>
**Image Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.21242)] <br>

**Refinement Is Inherently Editable: Training-Free Prompt-to-Prompt Image Editing with Generative Refinement Network** <br>
*Yulong Chen, Ziqian Zhang, Haoyu Zhang, Ao He, Yaxing Wang, Senmao Li, Kai Wang.* <br>
**Image Editing**, City University of Hong Kong (Dongguan), Guangdong, China & City University of Hong Kong, Hong Kong, China & Jilin University, Changchun, China & Mohamed bin Zayed University of Artificial Intelligence, Masdar, Abu Dhabi <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.20633)]
[[Github](https://github.com/mura1n/RefineEdit)] <br>

**Bridging Modalities on the Cortex: Surface-based MRI to PET Translation with a Diffusion Bridge** <br>
*Yitong Li, Alexandra Samoylova, Fabian Bongratz, Timo Grimmer, Dennis M. Hedderich, Igor Yakushev, Christian Wachinger.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.20147)]
[[Github](https://github.com/ai-med/DB-SUiT)] <br>

**JewelTry: Mask-Free Scale Aware Jewelry Virtual Try-On** <br>
*Xinlei Niu, Peixia Li, Jun Wang, Chenchen Xu, Jiayu Yang, Jing Zhang, Pulak Purkait, Hongdong Li.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.16626)] <br>

**Semantically Aligned Gradient-Driven Context-Preserving Image Editing** <br>
*Chiranjeev Chiranjeev, Muskan Dosi, Mayank Vatsa, Richa Singh.* <br>
**Image Editing**, Indian Institute of Technology Jodhpur, India <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2609.12691)]
[[Github](https://github.com/IAB-IITJ/IABEdit)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5901)] <br>

**Overpainting: Localized Context-aware Diffusion Image Editing** <br>
*Sam Sartor, Iliyan Georgiev, Michael Fischer, Valentin Deschaintre, Pieter Peers.* <br>
**Image Editing**, College of William & Mary, Williamsburg, USA & Adobe Research, United Kingdom <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.10811)]
[[Project](https://overpainting.github.io/)] <br>

**Multi-History-Step SDE Inversion for Image Editing with Superior Regional Awareness** <br>
*Haiyan Wei, Yunlong Wang, Huaibo Huang, Zhenan Sun, Kunbo Zhang.* <br>
**Image Editing**, New Laboratory of Pattern Recognition (NLPR), Institute of Automation, Chinese Academy of Sciences & University of Chinese Academy of Sciences <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2609.06602)]
[[Project](https://whywwwzzzg.github.io/MIEdit/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5667)] <br>

**One Model, Two Worlds: Bidirectional Sonar-Optical Translation** <br>
*Shengji Jin, Trung Tien Dong, Ahmed Lamidi, Chen Chen, Xiaomin Lin, Yi Sheng.* <br>
**Sonar Image Translation**, University of South Florida & University of Central Florida <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.06253)] <br>

**LensStyle: Learning the Optical Aesthetics for Controllable Stylized Lens Effect Rendering** <br>
*Yachuan Huang, Liwen Xiao, Liao Shen, Qiwen Wang, Huiqiang Sun, Zhiyu Pan, Zhiguo Cao.* <br>
**Image Style Transfer**, School of AIA, Huazhong University of Science and Technology, Wuhan, China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2609.04939)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3542)] <br>

**Abstract-LoRA: Unlocking Single-Image Style Transfer through Targeted U-Net Block Training** <br>
*Xinglin Hu.* <br>
**Image Style Transfer**, School of Data Science, The Chinese University of Hong Kong, Shenzhen <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.13239)] <br>

**AffectDelta: Beyond Emotion Labels for Image Editing** <br>
*Xingzu Zhan, Lin Gu, Ruogu Fang.* <br>
**Image Editing** <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2609.02616)] <br>

**RGB-to-IR image translation for infrared vehicle detection in unseen UAV domains** <br>
*Thijs A. Eker, Ella P. Fokkinga, Jan Erik van Woerden, Elfi I. S. Hofmeijer, Sebastiaan P. Snel, Klamer Schutte, Friso G. Heslinga.* <br>
**Infrared Image Translation** <br>
SPIE Artificial Intelligence for Security and Defence Applications IV 2026. [[PDF](https://arxiv.org/abs/2609.02556)]
[[Proceedings](https://doi.org/10.1117/12.3116638)] <br>

**CameraEditor: Camera-Controlled Image Editing via Video-Prior Sequential Modeling** <br>
*Xin Shen, Chengyou Jia, Keshuo Xing, Zifeng Zhu, Changliang Xia, Bowen Ping, Zhuohang Dang, Hangwei Qian, Minnan Luo.* <br>
**Image Editing**, Xi’an Jiaotong University, China & Agency for Science, Technology and Research (A*STAR), Singapore <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2609.01479)]
[[Github](https://github.com/King-Wood-Shen/CameraEditor)]
[[Model](https://huggingface.co/keenwood/CameraDiT)]
[[Dataset](https://huggingface.co/datasets/keenwood/CamEditor-Bench)]
[[Project](https://king-wood-shen.github.io/CameraEditor-Home/)] <br>

**MegaStyle++: Scaling Image Style Space through Hierarchical Style Definition** <br>
*Junyao Gao, Sibo Liu, Jiaxing Li, Yanan Sun, Weidong Zhang, Jun Zhang, Cairong Zhao.* <br>
**Image Style Transfer**, Tongji University & Tencent & Nanyang Technological University & Hong Kong University of Science and Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2609.01423)]
[[Github](https://github.com/Tencent/MegaStyle)] <br>

**ReFlowSET: Representation-Aligned Latent Flow Matching for SAR-to-EO Image Translation** <br>
*Jeonghyeok Do, Seungchul Lee, Munchurl Kim.* <br>
**SAR Image Translation**, KAIST & Stellarvision Inc <br>
IEEE GRSL 2026. [[PDF](https://arxiv.org/abs/2609.00968)]
[[Github](https://github.com/KAIST-VICLab/ReFlowSET)]
[[Project](https://kaist-viclab.github.io/ReFlowSET_site)]
[[DOI](https://doi.org/10.1109/LGRS.2026.3750856)] <br>

**Discrete Diffusion Bridges for Spatiotemporally Aligned Image Translation and Generation** <br>
*Xing Xie, Jiawei Liu, Shijun Zhou, Huijie Fan, Zhi Han, Yandong Tang, Liangqiong Qu.* <br>
**Base I2I Translation**, State Key Laboratory of Robotics and Intelligent Systems, Shenyang Institute of Automation, Chinese Academy of Sciences, Shenyang, China & University of Chinese Academy of Sciences, Beijing, China & School of Computing and Data Science, The University of Hong Kong, Hong Kong <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2608.29997)]
[[Github](https://github.com/HKU-HealthAI/DDB)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3280)] <br>

**Generative Translation Priors: Bayesian Imaging with Cross-Modality Image Translation** <br>
*Evan Bell, Jiaming Liu, Yifan Chen, Yu Sun.* <br>
**Base I2I Translation**, Johns Hopkins University & Stanford University & University of California, Los Angeles <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.28872)]
[[Github](https://github.com/Hopkins-CIG/GTP)] <br>

**Learning the Target Priors Before Image Translation: A Decoupled Training Paradigm for Cross-Modal Image Translation in Remote Sensing** <br>
*Keyan Hu, Mingtao Wang, Ziyu Zhou, Tiandong Shi, Haifeng Li, Ji Qi, Chao Tao.* <br>
**SAR Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.28517)] <br>

**There and Back Again: Bidirectional Diffusion Bridges for Multimodality Translation** <br>
*Gabe Guo, Elon Litman, Thanawat Sornwanee, Jose Blanchet, Stefano Ermon.* <br>
**Base I2I Translation**, Stanford University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.27885)] <br>

**LiveVVT: High-Fidelity Video Virtual Try-On in Real Time** <br>
*Yushe Cao, Shikun Feng, Ruxiang Duan, Liyong Wang, Dianxi Shi, Chun Yu, Junliang Xing.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.26714)] <br>

**MAMA-FLUX.2: Image-to-Image Synthesis of Post-Contrast Breast DCE-MRI for the MAMA-SYNTH Challenge** <br>
*Kamil Kwarciak, Marek Wodzinski.* <br>
**Medical Image Translation**, Department of Measurement and Electronics, AGH University of Krakow, Krakow, Poland & Sano Centre for Computational Medicine, Krakow, Poland <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.25648)] <br>

**Through the Schrödinger Bridge: Benchmarking Antemortem Image Restoration from Postmortem Autolysis to Enhance Forensic Diagnostics** <br>
*Shuang Hao, Jiacheng Yue, Yaxuan Zhao, Fan Wang, Jianhua Ma, Erwen Huang, Chunfeng Lian.* <br>
**Medical Image Translation**, Key Laboratory of Biomedical Information Engineering of Ministry of Education, School of Life Science and Technology, Xi’an Jiaotong University, Xi’an, China & Research Center for Intelligent Medical Equipment and Devices (IMED), Xi’an Jiaotong University, Xi’an 710049, China & Faculty of Forensic Medicine, Zhongshan School of Medicine, Sun Yat-Sen University, Guangzhou, 510080, China & School of Mathematics and Statistics, Xi’an Jiaotong University, Xi’an, China <br>
MICCAI 2026. [[PDF](https://arxiv.org/abs/2608.21813)]
[[Github](https://github.com/fengluo233/AutolysisBench)]
[[Proceedings](https://doi.org/10.1007/978-3-032-38470-6_32)] <br>

**DARS: Dual-Level Credit Assignment RL with Structured Reasoning for Instruction-Based Image Editing** <br>
*Haoxiang Cao, Jiajiong Cao, Xuanpu Zhang, Kai Wu, Chaoqun Wang.* <br>
**Image Editing**, South China Normal University & KlingAI Research <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2608.20161)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**Scale-Separated Conditioning for Style-Encoder-Free Diffusion Stylization** <br>
*Jingtao Zhang, Haorui Gao, Youqing Liang, Zeming Liu.* <br>
**Image Style Transfer**, College of Computing, Georgia Institute of Technology, Atlanta, GA, USA & Courant Institute of Mathematical Sciences, New York University, New York, NY, USA & Department of Computer Science, Brown University, Providence, RI, USA <br>
ICONIP 2026. [[PDF](https://arxiv.org/abs/2608.19719)]
[[Proceedings](https://doi.org/10.1007/978-981-92-8156-5_27)] <br>

**EDITBRIDGE: Towards Faithful and Efficient Ultra-High-Resolution Image Editing** <br>
*Jiayi Song, Shijie Huang, Fangtai Wu, Yubo Huang, Zhenxiong Tan, Songhua Liu, Jiaming Liu, Ruihua Huang.* <br>
**Image Editing**, Qwen Business Unit of Alibaba & National University of Singapore <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2608.18063)]
[[Project](https://editbridge.github.io/)]
[[Conference](https://neurips.cc/virtual/2026/poster/154973)] <br>

**Unlocking the Potential of Image Editing via Concept Scaling and Dense Supervision** <br>
*Long Cui, Xiaoqian Liu, Qi Qin, Yi Xin, Tao Lin, Jianguo Li, Linfeng Zhang.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.16812)] <br>

**RRFC: Recursive Refinement via Feedback Conditioning for Iterative Image-to-Image Generation** <br>
*Kareem Hassani, Chaymaa Abbas, Hadi Al Mubasher, Mariette Awad.* <br>
**Base I2I Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.15694)] <br>

**Instruction-Based Video Editing by Repurposing an Image Editing Model** <br>
*Yunpeng Bai, Yossi Gandelsman, Michaël Gharbi, Qixing Huang.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.14790)]
[[Project](https://yunpeng1998.github.io/Qwen-Video-Edit-Page)]
[[Github](https://github.com/yunpeng1998/Qwen-Video-Edit)]
[[Model](https://huggingface.co/yunpeng1998/Qwen-Video-Edit)] <br>

**InstructVVT: Instruction-Driven Video Virtual Try-On without Auxiliary Spatial Priors** <br>
*Dingbao Shao, Song Wu, Xinyu Chen, Qian Wang, Jiahang Li, Kuai Jiang, Jiang Lin, Yuhang Liu, Ziyu Chen, Duo Li, Jiaxin Hu, Shengrong Gu, Ziheng Tang, Rongrong Liu, Yanlun Peng, Liang Li, Junlan Feng, Lujia Jin, Ting Zhang, Jian Yang, Zili Yi.* <br>
**Virtual Try-On** <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2608.14070)]
[[Conference](https://neurips.cc/virtual/2026/poster/149716)] <br>

**Source-Agnostic Image Translation Based on Latent Aware Adaptive Masking** <br>
*Tomislav Dobrički, Byung-Woo Hong.* <br>
**Base I2I Translation**, Chung-Ang University, Seoul, South Korea <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2608.14046)]
[[Github](https://github.com/dtoma95/PM-Edit)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3364)] <br>

**Through Van Gogh's Eyes: Global Style Transfer with Diffusion Model** <br>
*Jeongha Lee, Yujin Kim, Ghazanfar Ali, Suhyun Kim, Jae-In Hwang.* <br>
**Image Style Transfer**, Korea Institute of Science and Technology, & University of Science and Technology, & Korea University, & Gachon University, & Kyung Hee University <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2608.11546)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5399)] <br>

**Diffusion Image Editing via Asynchronous Token Decoding** <br>
*Yang Shi, Liangsi Lu, Minzhe Guo, Yifeng Xie, Yanhui Chen, Jingchao Wang, Xuhang Chen.* <br>
**Image Editing**, Guangdong University of Technology, Guangzhou, China & Hong Kong Baptist University, Hong Kong, China & Peking University, Beijing, China & Huizhou University, Huizhou, China <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2608.09322)] <br>

**MRI super-resolution in ten sampling steps using a diffusion bridge model** <br>
*Mojtaba Safari, Hang Yu, Zach Eidex, Mingzhe Hu, Ryan J. Sanford, Alexandru Florea, Shansong Wang, Chih-Wei Chang, Erik H Middlebrooks, Aditya Juloori, Stanley L. Liauw, Ralph Weichselbaum, Xiaofeng Yang.* <br>
**Medical Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.08819)] <br>

**SDDBMs: Soft Denoising Diffusion Bridge Models** <br>
*Shiyi Qi, Kun He, Mingmou Liu.* <br>
**Base I2I Translation**, Nanjing University & Renmin University of China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.08594)] <br>

**SC-Diff: Semantically Calibrated Diffusion for Visible-to-Infrared Image Translation** <br>
*Junyin Zhang, Siyu Huang, Jianxiong Ye, Haowei Gong, Ruicheng Zhang, Deyu Meng, Chenqiang Gao.* <br>
**Infrared Image Translation**, Sun Yat-sen University & Tsinghua University & Xi’an Jiaotong University <br>
IEEE Transactions on Circuits and Systems for Video Technology 2026. [[PDF](https://arxiv.org/abs/2608.08555)]
[[Journal](https://doi.org/10.1109/TCSVT.2026.3762737)] <br>

**Compositional Cross-Modality Translation via Whole-Volume Multitask Latent Flow Matching** <br>
*Daniele Molino, Alessio Zoboli, Camillo Maria Caruso, Valerio Guarrasi, Paolo Soda.* <br>
**Medical Image Translation**, Unit of Artificial Intelligence and Computer Systems, Department of Engineering, Università Campus Bio-Medico di Roma, Rome, Italy & UniCamillus – Saint Camillus International University of Health Sciences, Rome, Italy & Department of Diagnostics and Intervention, Biomedical Engineering and Radiation Physics, Umeå University, Umeå, Sweden <br>
MICCAI Workshops (SASHIMI) 2026. [[PDF](https://arxiv.org/abs/2608.08135)]
[[Workshop paper](https://papers.miccai.org/miccai-2026-sat/SASHIMI_006.html)]
[[Github](https://github.com/arco-group/Whole-Volume-Latent-FM)] <br>

**Staying True to the Origin: Continuous Image Stylization with Smooth Transitions** <br>
*Rui Xu, Hanmo Zhang, Songhua Liu.* <br>
**Image Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.08125)]
[[Project](https://reychiaro.github.io/StyleController)] <br>

**MaskFlow: Precise, Consistent and Seamless Regional Image Editing** <br>
*Rui Xu, Yang Yong, Shunzi Yang, Ruihao Gong, Chengtao Lv.* <br>
**Image Editing**, SenseTime Research & Beihang University & Nanyang Technological University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.06929)]
[[Project](https://reychiaro.github.io/MaskFlow)] <br>

**UniCycleFlow: Bidirectional Unpaired Image Translation with a Shared Rectified Flow** <br>
*Xianhao Zhou, Jianghao Wu, Shaoting Zhang, Guotai Wang.* <br>
**Base I2I Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.06784)] <br>

**PRISM: Distribution-Gated Flow Matching for Controllable Unpaired Image Translation** <br>
*Elad Yoshai, Natan T. Shaked.* <br>
**Base I2I Translation**, School of Biomedical Engineering, Faculty of Engineering, Tel Aviv University, Tel Aviv, 6997801, Israel <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.06240)] <br>

**Controllable Clothing: Precise Labels and Generation for Virtual Try-On with Latent Diffusion Models** <br>
*Max Rehman Linder.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.05834)] <br>

**UniVVT: A Unified End-to-End Framework for High-Fidelity Video Virtual Try-on** <br>
*Yushe Cao, Shikun Feng, Fei Shen, Haikuo Peng, Jianqiang Xia, Yiheng Zhu, Dianxi Shi, Chun Yu.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2608.05745)] <br>

**Instruction-based Image Editing: A Survey on Data, Models, Evaluation, and Applications** <br>
*Xianghao Zang, Zijian Jiang, Jiarong Cheng, Qianrui Teng, Ying He, Yuxuan Mu, Chao Ban, Huayu Zhang, Lanxiang Zhou, Zerun Feng, Chi Zhang.* <br>
**Survey**, Institute of Artificial Intelligence (TeleAI), China Telecom, Beijing, China <br>
Vicinagearth 2026. [[PDF](https://arxiv.org/abs/2607.25642)] <br>

**WearWow: Native 2K Multi-Garment Virtual Try-On via Adaptive Token Packing and Preference Alignment** <br>
*Xujie Zhang, Runyan Du, Song Chang, Jiang Li, Dongliang Shao, Liping Wu, Wei Luo, Xiaochao Qu, Luoqi Liu, Xiaodan Liang.* <br>
**Virtual Try-On**, Shenzhen Campus of Sun Yat-sen University, China & Meitu Lab, China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.19923)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4590)] <br>

**Image Editing Models are Numerical Solvers** <br>
*Ulysse Mizrahi.* <br>
**Image Editing**, Tel Aviv University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2607.18787)] <br>

**Posterior Samplings are Missing Modalities Generators for Medical Image Translation** <br>
*Jonghun Kim.* <br>
**Medical Image Translation**, Department of Electrical and Computer Engineering, Sungkyunkwan University, Suwon, Korea <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.18763)]
[[Github](https://github.com/jongdory/PS-MIT)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3287)] <br>

**Reviving Ancient Paintings via Poem: A Colorization Framework for Aligning Cultural Semantics** <br>
*Junming Gao, Biao Zhu, Xiaosong Wang, Tan Tang.* <br>
**Image Colorization**, Zhejiang University, Hangzhou, China & Hangzhou Research Institute of AI and Holographic Technology, Hangzhou, China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2607.17638)] <br>

**TAMF-VTON: Token-Wise Sparse Adaptation for Mask-Free Virtual Try-On** <br>
*Jie Wang, Qian He, Gaofeng He, Xiaogang Jin, Huamin Wang.* <br>
**Virtual Try-On**, State Key Lab of CAD & CG, Zhejiang University and Style3D Research, China & Style3D Research, China & State Key Lab of CAD & CG, Zhejiang University, China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2607.14807)] <br>

**A²BM: Alignment-Aware Bridge Matching for Image-to-Image Translation** <br>
*Aimi Okabayashi, Georges Le Bellier, Nicolas Audebert, Charlotte Pelletier, Thomas Corpetti, Nicolas Courty.* <br>
**Base I2I Translation**, Université Bretagne Sud, IRISA, UMR CNRS 6074, F-56000 Vannes, France & Inria, ENS de Lyon, CNRS, Université Claude Bernard Lyon 1, LIP, UMR 5668, & Lyon, France & Conservatoire national des arts et métiers, CEDRIC, F-75141 Paris, France & Université Gustave Eiffel, ENSG, IGN, LASTIG, F-94160 Saint-Mandé, France & CNRS, UMR & LETG, Univ. Rennes 2, & Rennes, France <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2607.16294)]
[[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**Heterogeneity-Adaptive Diffusion Schrodinger Bridge for PET-Guided Whole-Body MRI Translation** <br>
*Chengbo Wang, Jiacheng Yu, Linjie Bian, Ming Qi, Xiaosheng Liu, Tongtong Che, Jichang Zhang, Shuyu Li, Shaoli Song, Xiuying Wang.* <br>
**Medical Image Translation**, The University of Sydney, Sydney, Australia & Department of Nuclear Medicine, Fudan University Shanghai Cancer Center, Shanghai, China & State Key Laboratory of Cognitive Neuroscience and Learning, Beijing Normal University, Beijing, China <br>
MICCAI 2026. [[PDF](https://arxiv.org/abs/2607.07401)]
[[Github](https://github.com/xyw-medical-research/HADSB)] <br>

**Tuning-Free Latent Diffusion Models for Ultrahigh-Resolution Image Editing** <br>
*Wanglong Lu, Lingming Su, Kaijie Shi, Minglun Gong, Xiaogang Jin, Hanli Zhao, Xianta Jiang.* <br>
**Image Editing** <br>
IEEE Transactions on Neural Networks and Learning Systems 2026. [[PDF](https://arxiv.org/abs/2607.06136)]
[[Github](https://github.com/LonglongaaaGo/UltraDiffEdit)] <br>

**AnyStyle: A Single LoRA is Sufficient for Image-Guided Style Transfer** <br>
*Yongwen Lai, Chaoqun Wang.* <br>
**Image Style Transfer**, School of Artificial Intelligence, South China Normal University, Guangzhou, China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2607.04677)]
[[Github](https://github.com/Yvan1001/AnyStyle)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4851)] <br>

**Do Not Break the Vessels: Structure-Preserving Mean Flow for Vascular Image Translation** <br>
*Changjin Sun, Zhuo Hu, Kai-Ni Wang, Baixuan Wu, Shuo Gao, Runan Zheng, Cheng Xue, Yudong Zhang, Guangquan Zhou.* <br>
**Medical Image Translation**, School of Biological Science and Medical Engineering, Southeast University, Nanjing, China & School of Computer Science and Engineering, Southeast University, Nanjing, China & Department of Computer Science and Engineering, The Chinese University of Hong Kong, Hong Kong, China & Zhejiang University, Hangzhou, China & Suzhou Microclear Medical Instruments Co., Suzhou, China <br>
MICCAI 2026. [[PDF](https://arxiv.org/abs/2606.31095)]
[[Proceedings](https://papers.miccai.org/miccai-2026/0300-Paper0915.html)] <br>

**WarpI2I: Image Warping for Image-to-Image Translation** <br>
*Shen Zheng, Anurag Ghosh, Gaurav Parmar, Srinivasa Narasimhan.* <br>
**Base I2I Translation**, Carnegie Mellon University <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.31018)]
[[Project](https://shenzheng2000.github.io/WarpI2I.github.io)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5130)] <br>

**FDM-MFVT: Few-step Sampling Diffusion Model for Mask-Free Virtual Try-On** <br>
*Jiaxin Liu, Xiaoye Liang, Lai Jiang, Mai Xu, Jun Liu.* <br>
**Virtual Try-On**, School of Electronic Information Engineering, Beihang University, Beijing, China & Zhongguancun Academy, Beijing, China & State Key Laboratory of Virtual Reality Technology and Systems, Beihang University, Beijing, China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.29319)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4709)] <br>

**ASTAD: Asymmetric Style Transfer for Synthetic-to-Real Adaptation in Autonomous Driving** <br>
*Dingyi Yao, Xinqi Zhang, Lihui Peng, Jianming Hu, Danya Yao, Yi Zhang.* <br>
**Image Style Transfer**, Department of Automation, Tsinghua University, Beijing 100084, China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.29286)]
[[Github](https://github.com/Dingyi-Yao/ASTAD)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4652)] <br>

**ModaFlow: Modality-Aware Flow Matching for High-Fidelity Virtual Try-On** <br>
*Xiangyu Sai, Meysam Madadi, Sergio Escalera, Yong Xu.* <br>
**Virtual Try-On**, South China University of Technology, Guangzhou, China & Universitat de Barcelona, Barcelona, Spain & Computer Vision Center, Bellaterra, Spain & Guangdong Provincial Key Laboratory of Multimodal Big Data Intelligent Analysis, Guangzhou, China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.27773)] <br>

**Qwen-Image-2.0-RL Technical Report** <br>
*Yixian Xu, Kaiyuan Gao, Yuxiang Chen, Yilei Chen, Zecheng Tang, Zihao Liu, Zikai Zhou, Deqing Li, Hao Meng, Kuan Cao, Jiahao Li, Jie Zhang, Liang Peng, Lihan Jiang, Ningyuan Tang, Shengming Yin, Tianhe Wu, Xiaoyue Chen, Yan Shu, Yanran Zhang, Yi Wang, Yu Wu, Yujia Wu, Zekai Zhang, Zhendong Wang, Xiao Xu, Kun Yan, Chenfei Wu.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.27608)] <br>

**EchoStyle: Unlocking High-Fidelity Video Stylization with Reverse Data Synthesis** <br>
*Huaqiu Li, Jiahao Wang, Sijia Cai, Hualian Sheng, Bing Deng, Jieping Ye, Wenhan Luo.* <br>
**Video Style Transfer**, The Hong Kong University of Science and Technology & Alibaba Group & Xi’an Jiaotong University <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2606.25465)]
[[Project](https://echostyle2026.github.io/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4480)] <br>

**Bridging the Manifold Gap: Riemannian Residual Line Search for One-Step Image Editing** <br>
*Hongzhu Yi, Zhongtian Luo, Tong Li, Yiyan Fan, Jungang Xu.* <br>
**Image Editing**, UCAS & WashU & SHU <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.24844)] <br>

**Prob-BBDM: a Probabilistic Brownian Bridge Diffusion Model for MRI sequence image-to-image translation** <br>
*Martin Valls, Pascal Bourdon, Christine Fernandez-Maloigne, Guillaume Herpe, David Helbert.* <br>
**Medical Image Translation** <br>
Computerized Medical Imaging and Graphics 2026. [[PDF](https://arxiv.org/abs/2606.24313)] <br>

**Delta-Diffusion: Modeling Longitudinal Brain Amyloid-PET Trajectories via Conditional Poisson Diffusion Bridge** <br>
*Yongheng Sun, Minhui Yu, Mengqi Wu, Maureen Kohi, Mingxia Liu.* <br>
**Medical Image Translation**, Department of Radiology and BRIC, University of North Carolina at Chapel Hill, Chapel Hill, North Carolina 27599, USA <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.22216)] <br>

**Addressing Detail Bottlenecks in Latent Diffusion for RGB-to-SWIR Image Translation** <br>
*Kaili Wang, Martin Dimitrievski, Jose Maria Salvador, Ben Stoffelen, David Van Hamme, Lore Goetschalckx.* <br>
**Infrared Image Translation**, imec, & Leuven, Belgium & imec-IPI-Ghent University, & Ghent, Belgium & Yale University, New Haven, CT, USA <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.19961)] <br>

**BindEdit: Taming Attention Leakage for Precise Multi-Object Image Editing** <br>
*Chaewon Park, Soyoon Lee, Naeun Lee, Minjung Shin, Seogkyu Jeon, Kibeom Hong.* <br>
**Image Editing**, Sookmyung Women’s University & Yonsei University & Samsung Research <br>
AAAI 2027 (accepted). [[PDF](https://arxiv.org/abs/2606.18906)] [[Project](https://chaew0nii.github.io/chaewo0nii.github.io/bindedit/)] <br>

**Multimodal Image Colorization: Quantifying the Impact of Text-Conditioned Guidance on Grayscale-to-Color Translation** <br>
*Colten Reissmann, Hugo Garrido-Lestache Belinchon.* <br>
**Image Colorization** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.20722)] <br>

**TeleStyle V2: Beyond Content-Preserving Style Transfer with Self-Distillation and Distribution-Matching-Distillation** <br>
*Shiwen Zhang, Yifan Xu, Haibin Huang, Chi Zhang, Xuelong Li.* <br>
**Image Style Transfer**, TeleAI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.20709)]
[[Github](https://github.com/Tele-AI/TeleStyleV2)]
[[Project](https://witcherofresearch.github.io/TeleStyleV2)] <br>

**Feynman Kac Reweighted Schrödinger Bridge Matching for Surface-Based Tau PET Harmonization** <br>
*Jianwei Zhang, Xinyu Nie, Jiaxin Yue, Yonggang Shi.* <br>
**Medical Image Translation**, University of Southern California <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.17420)]
[[Github](https://github.com/jianweizhang17/FKRSBM)] <br>

**ResEdit: Residual embeddings for precise generative image editing** <br>
*Ahmet Canberk Baykal, Valentin Deschaintre, Yannick Hold-Geoffroy, Michael Fischer, Anna Frühstück, Cengiz Öztireli, Iliyan Georgiev.* <br>
**Image Editing**, Adobe Research & University of Cambridge <br>
EGSR 2026. [[PDF](https://arxiv.org/abs/2606.16457)]
[[Project](https://johnberg1.github.io/resedit/)] <br>

**PPDM: Pixel Puzzling Diffusion Model for Speed and Memory Efficient Volumetric Medical Image Translation** <br>
*Tianqi Chen, Jun Hou, Yinchi Zhou, James S. Duncan, Chi Liu, Bo Zhou.* <br>
**Medical Image Translation**, Northwestern University & Yale University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.15323)] <br>

**Conditioning Matters: Stabilizing Inversion and Attention in Diffusion Image Editing** <br>
*Zheyuan Zhan, Hongchen Li, Can Wang, Yinfei Ma, Mingzhen Huang, Ruoshi Bai, Jiawei Chen, Siwei Lyu, Defang Chen.* <br>
**Image Editing**, HangZhou High-Tech Zong (Binjiang) Institute of Blockchain and Data Security & College of Computer Science, Zhejiang University & State Key Laboratory of Blockchain and Data Security, Zhejiang University & University at Buffalo, State University of New York <br>
ECML PKDD 2026. [[PDF](https://arxiv.org/abs/2606.14125)]
[[Proceedings](https://doi.org/10.1007/978-3-032-37657-2_22)]
[[Github](https://github.com/zju-pi/SimEdit)] <br>

**HiLo-Token: Input-Adaptive High-Low Frequency Token Compression for Efficient Image Editing Model Serving** <br>
*Haoran You, Yotam Nitzan, Lingzhi Zhang, Yifan Gong, Mang-Tik Chiu, Connelly Barnes, Yan Kang, Yuqian Zhou, Haitian Zheng, Eli Shechtman, Sohrab Amirghodsi.* <br>
**Image Editing**, Adobe ART AI Lab & Adobe Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.13898)] <br>

**Compressing Image Style Training into a Single Model Forward** <br>
*Zhongjie Duan, Yingda Chen.* <br>
**Image Style Transfer**, ModelScope Team, Alibaba Group <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.13809)] <br>

**DuET: Dual Expert Trajectories for Diffusion Image Editing** <br>
*Lidia Troeshestova, Alexander Ustyuzhanin, Sergey Kastryulin.* <br>
**Image Editing**, HSE University & Yandex <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.13303)] <br>

**FitVTON: Fit-aware Virtual Try-On via Body-Garment Size Control** <br>
*Yiqun Ning, Ao Shen, Chenhang He, Lei Zhang.* <br>
**Virtual Try-On**, Department of Computing, The Hong Kong Polytechnic University, Hong Kong & Nuvatech <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.12012)]
[[Project](https://zenoning.github.io/FitVTON/)] <br>

**SheafStain: Sheaf-Theoretic Schrödinger Bridge for Spatially and Biologically Coherent Virtual Staining** <br>
*Hyeongyeol Lim, Hongjun Yoon, Eunjin Jang, Daeky Jeong, Won June Cho, Hwamin Lee.* <br>
**Virtual Staining**, Department of Medical Informatics, College of Medicine, Korea University & DEEPNOID Inc <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2606.11846)] <br>

**AnchorEdit: Maintaining Temporal Consistency in Multi-turn Image Editing via Causal Memory** <br>
*Hang Xu, Xiaoxiao Ma, Guohui Zhang, Yu Hu, Siming Fu, Jie Huang, Lin Song, Haoyang Huang, Nan Duan, Feng Zhao.* <br>
**Image Editing**, University of Science and Technology of China & JD Explore Academy <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.11751)]
[[Github](https://github.com/xuhang07/AnchorEdit)] <br>

**SAM-Flow: Source-Anchored Masked Flow for Training-Free Image Editing** <br>
*Haowang Cui, Rui Chen, Tao Luo, Tao Guo, Zheng Qin, Jiaze Wang.* <br>
**Image Editing**, Tianjin University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.06228)]
[[Github](https://github.com/chwbob/Sam-Flow)] <br>

**Style-CCL: Content-Preserving Style Transfer via Curriculum Continual Learning** <br>
*Shiwen Zhang, Haoyuan Wang, Xianghao Zang, Haibin Huang, Chi Zhang, Xuelong Li.* <br>
**Image Style Transfer**, Institute of Artificial Intelligence (TeleAI), China Telecom <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.14746)]
[[Github](https://github.com/witcherofresearch/Qwen-Image-Style-Transfer/)]
[[Github](https://github.com/Tele-AI/TeleStyle/)] <br>

**Edit-R2: Context-Aware Reinforcement Learning for Multi-Turn Image Editing** <br>
*Yuxiao Ye, Haoran He, Fangyuan Kong, Xintao Wang, Pengfei Wan, Kun Gai, Ling Pan.* <br>
**Image Editing**, Hong Kong University of Science and Technology & Kuaishou Technology <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2606.05950)]
[[Github](https://github.com/yuxiaooye/Edit-R2)]
[[Conference](https://neurips.cc/virtual/2026/poster/150113)] <br>

**MT-EditFlow: Reinforcement Learning for Multi-Turn Image Editing with Flow Matching** <br>
*Jiahui Huang, Yasi Zhang, Tianyu Chen, Shu Wang, Jianwen Xie, Oscar Leong, Mingyuan Zhou, Nanzhu Wang, Ying Nian Wu.* <br>
**Image Editing**, Apple & University of California, Los Angeles & University of Texas at Austin & Lambda, Inc <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.01985)] <br>

**Decoupled Residual Denoising Diffusion Models for Unified and Data Efficient Image-to-Image Translation** <br>
*Ziyue Lin, Jiahe Hou, Hongyu Xia, Xinrui Xie, Feifei Wang, Yuyin Zhou, Wei Wang, Jiawei Liu, Liangqiong Qu.* <br>
**Base I2I Translation**, The University of Hong Kong & Shenyang Institute of Automation, Chinese Academy of Sciences & The Chinese University of Hong Kong & University of California, Santa Cruz <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2606.01048)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_Decoupled_Residual_Denoising_Diffusion_Models_for_Unified_and_Data_Efficient_CVPR_2026_paper.html)]
[[Github](https://github.com/HKU-HealthAI/DRDD)] <br>

**SANA-Streaming: Real-time Streaming Video Editing with Hybrid Diffusion Transformer** <br>
*Yuyang Zhao, Yicheng Pan, Qiyuan He, Jincheng Yu, Junsong Chen, Tian Ye, Haozhe Liu, Enze Xie, Song Han.* <br>
**Video Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.30409)]
[[Project](https://nvlabs.github.io/Sana/Streaming/)] <br>

**BlazeEdit: Generalist Image Editing on Mobile Devices with Image-to-Image Diffusion Models** <br>
*Fei Deng, Yanwu Xu, Zhipeng Bao, Zhixing Zhang, Haolin Jia, Karthik Raveendran, Jianing Wei.* <br>
**Image Editing**, Google <br>
CVPR 2026 Workshops (EDGE). [[PDF](https://arxiv.org/abs/2605.28067)] <br>

**Scheduled Style Injection: Expanding the Style-Content Pareto Frontier in Training-Free Diffusion-based Style Transfer** <br>
*Amey Sunil Kulkarni.* <br>
**Image Style Transfer**, Independent Researcher <br>
CVPR 2026 Workshops (NTIRE). [[PDF](https://arxiv.org/abs/2605.26538)]
[[Github](https://github.com/ameyskulkarni/scheduled_style_injection)] <br>

**iTryOn: Mastering Interactive Video Virtual Try-On with Spatial-Semantic Guidance** <br>
*Jun Zheng, Zhengze Xu, Mengting Chen, Jing Wang, Jinsong Lan, Xiaoyong Zhu, Kaifu Zhang, Bo Zheng, Xiaodan Liang.* <br>
**Virtual Try-On**, Shenzhen Campus of Sun Yat-sen University & Taobao & Tmall Group of Alibaba <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2605.21431)]
[[Project](https://zhengjun-ai.github.io/itryon-page)] <br>

**Semantic Granularity Navigation in Image Editing** <br>
*Liangsi Lu, Minzhe Guo, Xuhang Chen, Yang Shi.* <br>
**Image Editing**, Guangdong University of Technology, Guangzhou, China & Huizhou University, Huizhou, China <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2605.21190)] <br>

**VISTA: Triplet-Supervised Video Style Transfer with Diffusion Transformers** <br>
*Yiren Song, Wangzi Yao, Haofan Wang, Mike Zheng Shou.* <br>
**Video Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.17312)] <br>

**ACE-LoRA: Adaptive Orthogonal Decoupling for Continual Image Editing** <br>
*Yuehao Liu, Weijia Zhang, Xuanming Shang, Zhizhou Chen, Yanhao Ge, Shanyan Guan, Chao Ma.* <br>
**Image Editing**, Shanghai Jiao Tong University & Nanjing University & VIVO <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.14948)] <br>

**LPH-VTON: Resolving the Structure-Texture Dilemma of Virtual Try-On via Latent Process Handover** <br>
*Yixin Liu, Baihong Qian, Jinglin Jiang, Jeffery Wu, Yan Chen, Wei Wang, Yida Wang, Lanqing Yang, Guangtao Xue.* <br>
**Virtual Try-On**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.14874)] <br>

**Drag within Prior Distribution: Text-Conditioned Point-Based Image Editing within Distribution Constraints** <br>
*Haoyang Hu, Masataka Seo, Yen-Wei Chen.* <br>
**Image Editing** <br>
ICASSP 2026. [[PDF](https://arxiv.org/abs/2605.13349)] <br>

**DirectTryOn: One-Step Virtual Try-On via Straightened Conditional Transport** <br>
*Xianbing Sun, Jiahui Zhan, Liqing Zhang, Jianfu Zhang.* <br>
**Virtual Try-On**, Shanghai Jiao Tong University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.12939)] <br>

**Stable and Near-Reversible Diffusion ODE Solvers for Image Editing** <br>
*Barbora Barancikova, Daniil Shmelev, Cristopher Salvi.* <br>
**Image Editing**, Department of Computing, Imperial College London, London, United Kingdom & Department of Mathematics, Imperial College London, London, United Kingdom <br>
ICML 2026 Workshops (SPIGM). [[PDF](https://arxiv.org/abs/2605.16399)] <br>

**Qwen-Image-2.0 Technical Report** <br>
*Bing Zhao, Chenfei Wu, Deqing Li, Hao Meng, Jiahao Li, Jie Zhang, Jingren Zhou, Junyang Lin, Kaiyuan Gao, Kuan Cao, Kun Yan, Liang Peng, Lihan Jiang, Niantong Li, Ningyuan Tang, Shengming Yin, Tianhe Wu, Xiao Xu, Xiaoyue Chen, Xihua Wang, Yan Shu, Yanran Zhang, Yi Wang, Yilei Chen, Ying Ba, Yixian Xu, Yujia Wu, Yuxiang Chen, Zecheng Tang, Zekai Zhang, Zhendong Wang, Zihao Liu, Zikai Zhou, An Yang, Chen Cheng, Chenxu Lv, Dayiheng Liu, Fan Zhou, Hantian Xiong, Hongzhu Shi, Hu Wei, Huihong Zhao, Ivy Liu, Jianwei Zhang, Jiawei Zhang, Kai Chen, Kang He, Levon Xue, Lin Qu, Linhan Tang, Luwen Feng, Minggang Wu, Minmin Sun, Na Ni, Rui Men, Shuai Bai, Sishou Zheng, Tao Lan, Tianqi Zhang, Tingkun Wen, Wei Wang, Weixu Qiao, Weiyi Lu, Wenmeng Zhou, Xiaodong Deng, Xiaoxiao Xu, Xinlei Fang, Xionghui Chen, Yanan Wang, Yang Fan, Yichang Zhang, Yixuan Xu, Yu Wu, Zhiyuan Ma, Zhizhi Cai.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.10730)] <br>

**EditTransfer++: Toward Faithful and Efficient Visual-Prompt-Guided Image Editing** <br>
*Lan Chen, Qi Mao, Yiren Song, Yuchao Gu, Siwei Ma.* <br>
**Image Editing**, Communication University of China & National University of Singapore & Peking University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.07455)] <br>

**DBMSolver: A Training-free Diffusion Bridge Sampler for High-Quality Image-to-Image Translation** <br>
*Sankarshana Venugopal, Mohammad Mostafavi, Jonghyun Choi.* <br>
**Base I2I Translation**, Seoul National University <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2605.05889)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Venugopal_DBMSolver_A_Training-free_Diffusion_Bridge_Sampler_for_High-Quality_Image-to-Image_Translation_CVPR_2026_paper.html)]
[[Github](https://github.com/snumprlab/dbmsolver)] <br>

**SpecEdit: Training-Free Acceleration for Diffusion based Image Editing via Semantic Locking** <br>
*Zhengan Yan, Shikang Zheng, Haoran Qin, Xiaobing Tu, Yinggui Wang, Jiacheng Liu, Jiaxuan Ren, Yuqi Lin, Peiliang Cai, Jinkui Ren, Xiantao Zhang, Linfeng Zhang.* <br>
**Image Editing**, EPIC Lab, Shanghai Jiao Tong University & Shandong University & Alibaba Group & UESTC & Jilin University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.02152)] <br>

**Structured Diffusion Bridges: Inductive Bias for Denoising Diffusion Bridges** <br>
*Eitan Kosman, Gabriele Serussi, Chaim Baskin.* <br>
**Base I2I Translation**, Ben-Gurion University of the Negev, Israel <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2605.02973)] <br>

**AttnRouter: Per-Category Attention Routing for Training-Free Image Editing on MMDiT** <br>
*Guandong Li, Mengxia Ye.* <br>
**Image Editing**, iFLYTEK & Aegon THTF <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.01480)] <br>

**SIFT-VTON: Geometric Correspondence Supervision on Cross-Attention for Virtual Try-On** <br>
*Kosuke Takemoto, Takafumi Koshinaka.* <br>
**Virtual Try-On**, The Graduate School of Data Science, Yokohama City University, Kanagawa, Japan <br>
ICPR 2026. [[PDF](https://arxiv.org/abs/2605.01296)]
[[Proceedings](https://doi.org/10.1007/978-3-032-31673-8_31)]
[[Github](https://github.com/takesukeDS/SIFT-VTON)] <br>

**ScribbleEdit: Synthetic Data for Image Editing with Scribbles and Text** <br>
*Anya Ji, George Ma, Téa Wright, Yiming Zhang, David M. Chan, Alane Suhr, Somayeh Sojoudi.* <br>
**Image Editing**, University of California, Berkeley <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2605.01135)] <br>

**TripVVT: A Large-Scale Triplet Dataset and a Coarse-Mask Baseline for In-the-Wild Video Virtual Try-On** <br>
*Dingbao Shao, Song Wu, Shenyi Wang, Ye Wang, Ziheng Tang, Fei Liu, Jiang Lin, Xinyu Chen, Qian Wang, Ying Tai, Jian Yang, Zili Yi.* <br>
**Virtual Try-On**, Nanjing University, China & JIUTIAN Research, CMCC, China & Jilin University, China & ByteDance Inc., China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2604.27958)]
[[Project](https://shaodingbao.github.io/TripVVT/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3935)] <br>

**Edit Where You Mean: Region-Aware Adapter Injection for Mask-Free Local Image Editing** <br>
*Honghao Cai, Xiangyuan Wang, Yunhao Bai, Haohua Chen, Tianze Zhou, Runqi Wang, Wei Zhu, Yibo Chen, Xu Tang, Yao Hu, Zhen Li.* <br>
**Image Editing**, The Chinese University of Hong Kong, Shenzhen & Xiaohongshu Inc & Peking University & Beijing University of Aeronautics and Astronautics & Tsinghua University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2604.23763)] <br>

**Probing Visual Planning in Image Editing Models** <br>
*Zhimu Zhou, Yanpeng Zhao, Qiuyu Liao, Bo Zhao, Xiaojian Ma.* <br>
**Image Editing**, Shanghai Jiao Tong University & State Key Laboratory of General Artificial Intelligence, BIGAI & Renmin University of China <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2604.22868)]
[[Github](https://github.com/spatigen/amaze)]
[[Project](https://spatigen.github.io/amaze.io/)]
[[Conference](https://neurips.cc/virtual/2026/poster/154346)] <br>

**StyleID: A Perception-Aware Dataset and Metric for Stylization-Agnostic Facial Identity Recognition** <br>
*Kwan Yun, Changmin Lee, Ayeong Jeong, Youngseo Kim, Seungmi Lee, Junyong Noh.* <br>
**Dataset / Evaluation**, KAIST, South Korea <br>
SIGGRAPH 2026. [[PDF](https://arxiv.org/abs/2604.21689)]
[[Project](https://kwanyun.github.io/StyleID_page/)] <br>

**Rethinking Where to Edit: Task-Aware Localization for Instruction-Based Image Editing** <br>
*Jingxuan He, Xiyu Wang, Mengyu Zheng, Xiangyu Zeng, Yunke Wang, Chang Xu.* <br>
**Image Editing**, The University of Sydney, Sydney, Australia <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2604.20258)]
[[Project](https://jessie459.github.io/TAL/)] <br>

**HP-Edit: A Human-Preference Post-Training Framework for Image Editing** <br>
*Fan Li, Chonghuinan Wang, Lina Lei, Yuping Qiu, Jiaqi Xu, Jiaxiu Jiang, Xinran Qin, Zhikai Chen, Fenglong Song, Zhixin Wang, Renjing Pei, Wangmeng Zuo.* <br>
**Image Editing**, Huawei Noah’s Ark Lab Harbin Institute of Technology Nankai University <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2604.19406)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Li_HP-Edit_A_Human-Preference_Post-Training_Framework_for_Image_Editing_CVPR_2026_paper.html)] <br>

**UniGeo: Unifying Geometric Guidance for Camera-Controllable Image Editing via Video Models** <br>
*Hong Jiang, Wensong Song, Zongxin Yang, Ruijie Quan, Yi Yang.* <br>
**Image Editing**, ReLER, CCAI, Zhejiang University & DBMI, HMS, Harvard University <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2604.17565)]
[[Project](https://mo230761.github.io/UniGeo.github.io/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3886)] <br>

**Towards In-Context Tone Style Transfer with A Large-Scale Triplet Dataset** <br>
*Yuhai Deng, Huimin She, Wei Shen, Meng Li, Ruoxi Wu, Lunxi Yuan, Xiang Li.* <br>
**Image Style Transfer**, VCIP, School of Computer Science, Nankai University & Nankai International Advanced Research Institute (Shenzhen Futian) & OPPO AI Center, OPPO Inc & AAIS, Nankai University <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2604.16114)]
[[Project](https://dengyuhai.github.io/ICTone_Project/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4607)] <br>

**Is This Edit Correct? A Multi-Dimensional Benchmark for Reasoning-Aware Image Editing** <br>
*Yixuan Ding, Wei Huang, Ruijie Quan, Xiaojuan Qi, Yi Yang.* <br>
**Dataset / Evaluation**, Zhejiang University & The University of Hong Kong GitHub: github.com/Yixuan-Ding-ZJU/RE-Edit Benchmark: huggingface.co/datasets/Yixuan-Ding-ZJU/RE-Edit <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2606.05172)]
[[Github](https://github.com/Yixuan-Ding-ZJU/RE-Edit)]
[[Dataset](https://huggingface.co/datasets/Yixuan-Ding-ZJU/RE-Edit)] <br>

**DiT as Real-Time Rerenderer: Streaming Video Stylization with Autoregressive Diffusion Transformer** <br>
*Hengye Lyu, Zisu Li, Yue Hong, Yueting Weng, Jiaxin Shi, Hanwang Zhang, Chen Liang.* <br>
**Video Style Transfer**, The Hong Kong University of Science and Technology (Guangzhou) & The Hong Kong University of Science and Technology & XMax.AI Ltd & Nanyang Technological University <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2604.13509)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/5415)] <br>

**MAST: Mask-Guided Attention Control for Training-Free Regional-Multi Style Transfer** <br>
*Dongkyung Kang, Jaeyeon Hwang, Junseo Park, Minji Kang, Yeryeong Lee, Beomseok Ko, Hanyoung Roh, Jeongmin Shin, Hyeryung Jang.* <br>
**Image Style Transfer**, Dongguk University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2604.12281)] <br>

**Energy-oriented Diffusion Bridge for Image Restoration with Foundational Diffusion Models** <br>
*Jinhui Hou, Zhiyu Zhu, Junhui Hou.* <br>
**Image Restoration**, Department of Computer Science, City University of Hong Kong & Department of Computer Science, City University of Hong Kong (Dongguan) <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2604.10983)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a042566874294a4aaa13c243cef12336-Abstract-Conference.html)]
[[Project](https://jinnh.github.io/E-Bridge/)] <br>

**FineEdit: Fine-Grained Image Edit with Bounding Box Guidance** <br>
*Haohang Xu, Lin Liu, Zhibo Zhang, Rong Cong, Xiaopeng Zhang, Qi Tian.* <br>
**Image Editing**, Huawei Inc <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2604.10954)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4620)] <br>

**EditCrafter: Tuning-free High-Resolution Image Editing via Pretrained Diffusion Model** <br>
*Kunho Kim, Sumin Seo, Yongjun Cho, Hyungjin Chung.* <br>
**Image Editing**, NC AI & Medipixel, Inc & MAUM.AI & EverEx <br>
CVPR 2026 Workshops. [[PDF](https://arxiv.org/abs/2604.10268)]
[[Project](https://editcrafter.github.io/)] <br>

**FREE-Switch: Frequency-based Dynamic LoRA Switch for Style Transfer** <br>
*Shenghe Zheng, Minyu Zhang, Tianhao Liu, Hongzhi Wang.* <br>
**Image Style Transfer**, Harbin Institute of Technology <br>
CVPR 2026 Findings. [[PDF](https://arxiv.org/abs/2604.10023)] <br>

**What Matters in Virtual Try-Off? Dual-UNet Diffusion Models for Garment Reconstruction** <br>
*Loc-Phat Truong, Meysam Madadi, Sergio Escalera.* <br>
**Virtual Try-On**, Computer Vision Center, Spain & Universitat de Barcelona, Spain <br>
ICPR 2026. [[PDF](https://arxiv.org/abs/2604.08716)]
[[Proceedings](https://doi.org/10.1007/978-3-032-31663-9_22)] <br>

**MegaStyle: Constructing Diverse and Scalable Style Dataset via Consistent Text-to-Image Style Mapping** <br>
*Junyao Gao, Sibo Liu, Jiaxing Li, Yanan Sun, Yuanpeng Tu, Fei Shen, Weidong Zhang, Cairong Zhao, Jun Zhang.* <br>
**Image Style Transfer**, Tongji Univeristy & Tencent & Nanyang Technological University & Hong Kong University of Science and Technology & University of Hong Kong & National University of Singapore & Fuzhou University <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2604.08364)]
[[Project](https://jeoyal.github.io/MegaStyle/)]
[[Conference](https://neurips.cc/virtual/2026/poster/139382)] <br>

**HistDiT: A Structure-Aware Latent Conditional Diffusion Model for High-Fidelity Virtual Staining in Histopathology** <br>
*Aasim Bin Saleem, Amr Ahmed, Ardhendu Behera, Hafeezullah Amin, Iman Yi Liao, Mahmoud Khattab, Pan Jia Wern, Haslina Makmur.* <br>
**Virtual Staining**, Edge Hill University, Ormskirk, L39 4QP, United Kingdom & University of Nottingham Malaysia, & Semenyih, Malaysia & University of Southampton Malaysia, & Iskandar Puteri, Malaysia & Cancer Research Malaysia,, & Subang Jaya, Malaysia <br>
ICPR 2026. [[PDF](https://arxiv.org/abs/2604.08305)]
[[Proceedings](https://doi.org/10.1007/978-3-032-31927-2_28)]
[[Github](https://github.com/AasimBinSaleem/HistDiT)] <br>

**Leveraging Image Editing Foundation Models for Data-Efficient CT Metal Artifact Reduction** <br>
*Ahmet Rasim Emirdagi, Süleyman Aslan, Mısra Yavuz, Görkay Aydemir, Yunus Bilge Kurt, Nasrin Rahimi, Burak Can Biner, M. Akın Yılmaz.* <br>
**Image Editing**, Codeway AI Research <br>
CVPR 2026 Workshops (Med-Reasoner). [[PDF](https://arxiv.org/abs/2604.05934)]
[[Github](https://github.com/ahmetemirdagi/CT-EditMAR)] <br>

**Vanast: Virtual Try-On with Human Image Animation via Synthetic Triplet Supervision** <br>
*Hyunsoo Cha, Wonjung Woo, Byungjun Kim, Hanbyul Joo.* <br>
**Virtual Try-On**, Seoul National University <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2604.04934)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Cha_Vanast_Virtual_Try-On_with_Human_Image_Animation_via_Synthetic_Triplet_CVPR_2026_paper.html)]
[[Project](https://hyunsoocha.github.io/vanast/)] <br>

**Training-Free Image Editing with Visual Context Integration and Concept Alignment** <br>
*Rui Song, Guo-Hua Wang, Qing-Guo Chen, Weihua Luo, Tongda Xu, Zhening Liu, Yan Wang, Zehong Lin, Jun Zhang.* <br>
**Image Editing**, HKUST & Alibaba International Digital Commerce Group & Institute for AI Industry Research (AIR), Tsinghua University & School of Data Science, Lingnan University <br>
ACMMM 2026. [[PDF](https://arxiv.org/abs/2604.04487)]
[[Conference](https://2026.acmmm.org/site/technical-programme.html)] <br>

**FlowSlider: Training-Free Continuous Image Editing via Fidelity-Steering Decomposition** <br>
*Taichi Endo, Guoqing Hao, Kazuhiko Sumi.* <br>
**Image Editing**, Aoyama Gakuin University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2604.02088)]
[[Demo](https://huggingface.co/spaces/dominoer/FlowSlider)] <br>

**SteerFlow: Steering Rectified Flows for Faithful Inversion-Based Image Editing** <br>
*Thinh Dao, Zhen Wang, Kien T. Pham, Long Chen.* <br>
**Image Editing**, The Hong Kong University of Science and Technology, Clear Water Bay, Hong Kong & VinUniversity, Ha Noi, Viet Nam <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2604.01715)] <br>

**Editing on the Generative Manifold: A Theoretical and Empirical Study of General Diffusion-Based Image Editing Trade-offs** <br>
*Yi Hu, Leying Yi, Emily Davis, Finn Carter.* <br>
**Image Editing**, Xidian University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.29736)] <br>

**ColorFLUX: A Structure-Color Decoupling Framework for Old Photo Colorization** <br>
*Bingchen Li, Zhixin Wang, Fan Li, Jiaqi Xu, Jiaming Guo, Renjing Pei, Xin Li, Zhibo Chen.* <br>
**Image Colorization**, University of Science and Technology of China & Huawei Noah’s Ark Lab <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.28162)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Li_ColorFLUX_A_Structure-Color_Decoupling_Framework_for_Old_Photo_Colorization_CVPR_2026_paper.html)] <br>

**InstanceAnimator: Multi-Instance Sketch Video Colorization** <br>
*Yinhan Zhang, Yue Ma, Bingyuan Wang, Kunyu Feng, Yeying Jin, Qifeng Chen, Anyi Rao, Zeyu Wang.* <br>
**Image Colorization**, HKUST(GZ) & NUS & HKUST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.25357)]
[[Project](https://yinhan-zhang.github.io/animator)] <br>

**BiFM: Bidirectional Flow Matching for Few-Step Image Editing and Generation** <br>
*Yasong Dai, Zeeshan Hayder, David Ahmedt-Aristizabal, Hongdong Li.* <br>
**Image Editing**, Australian National University, Australia & Data61-CSIRO, Australia <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.24942)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Dai_BiFM_Bidirectional_Flow_Matching_for_Few-Step_Image_Editing_and_Generation_CVPR_2026_paper.html)] <br>

**HAM: A Training-Free Style Transfer Approach via Heterogeneous Attention Modulation for Diffusion Models** <br>
*Yeqi He, Liang Li, Zhiwen Yang, Xichun Sheng, Zhidong Zhao, Chenggang Yan.* <br>
**Image Style Transfer**, Hangzhou Dianzi University Institute of Computing Technology, Chinese Academy of Sciences Macao Polytechnic University <br>
CVPR 2026 Findings. [[PDF](https://arxiv.org/abs/2603.24043)] <br>

**A training-free framework for high-fidelity appearance transfer via diffusion transformers** <br>
*Shengrong Gu, Ye Wang, Song Wu, Rui Ma, Qian Wang, Lanjun Wang, Zili Yi.* <br>
**Image Editing** <br>
ICASSP 2026. [[PDF](https://arxiv.org/abs/2603.26767)]
[[Proceedings](https://doi.org/10.1109/icassp55912.2026.11464396)] <br>

**Dress-ED: Instruction-Guided Editing for Virtual Try-On and Try-Off** <br>
*Davide Lobba, Fulvio Sanguigni, Bin Ren, Marcella Cornia, Rita Cucchiara, Nicu Sebe.* <br>
**Virtual Try-On**, University of Trento, Italy & University of Pisa, Italy & University of Modena and Reggio Emilia, Italy & MBZUAI, United Arab Emirates <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2603.22607)]
[[Github](https://github.com/aimagelab/Dress-ED)]
[[Project](https://aimagelab.github.io/Dress-ED/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4939)] <br>

**AdaEdit: Adaptive Temporal and Channel Modulation for Flow-Based Image Editing** <br>
*Guandong Li, Zhaobin Chu.* <br>
**Image Editing**, iFLYTEK <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.21615)]
[[Github](https://github.com/leeguandong/AdaEdit)] <br>

**Translating MRI to PET through Conditional Diffusion Models with Enhanced Pathology Awareness** <br>
*Yitong Li, Igor Yakushev, Dennis M. Hedderich, Christian Wachinger.* <br>
**Medical Image Translation**, Lab for Artificial Intelligence in Medical Imaging, Institute for Diagnostic and Interventional Radiology, School of Medicine and Health, TUM Klinikum, Technical University of Munich (TUM), Munich, 81675, Germany & Munich Center for Machine Learning (MCML), Munich, Germany & Department of Nuclear Medicine, School of Medicine and Health, TUM Klinikum, Munich, 81675, Germany & Department of Neuroradiology, School of Medicine and Health, TUM Klinikum, Munich, 81675, Germany <br>
Medical Image Analysis 2026. [[PDF](https://arxiv.org/abs/2603.18896)]
[[Github](https://github.com/ai-med/PASTA)] <br>

**Mixture of Style Experts for Diverse Image Stylization** <br>
*Shihao Zhu, Ziheng Ouyang, Yijia Kang, Qilong Wang, Mi Zhou, Bo Li, Ming-Ming Cheng, Qibin Hou.* <br>
**Image Style Transfer**, VCIP, CS, Nankai University NKIARI, Shenzhen Futian Tianjin University vivo BlueImage Lab <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.16649)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_Mixture_of_Style_Experts_for_Diverse_Image_Stylization_CVPR_2026_paper.html)]
[[Project](https://hh-lg.github.io/StyleExpert-Page/)] <br>

**PROMO: Promptable Outfitting for Efficient High-Fidelity Virtual Try-On** <br>
*Haohua Chen, Tianze Zhou, Wei Zhu, Runqi Wang, Yandong Guan, Dejia Song, Yibo Chen, Xu Tang, Yao Hu, Lu Sheng, Zhiyong Wu.* <br>
**Virtual Try-On**, Xiaohongshu Inc & Beihang University & Tsinghua University <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.11675)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_PROMO_Promptable_Outfitting_for_Efficient_High-Fidelity_Virtual_Try-On_CVPR_2026_paper.html)] <br>

**VeloEdit: Training-Free Consistent and Continuous Instruction-Based Image Editing via Velocity Field Decomposition** <br>
*Zongqing Li, Zhihui Liu, Yujie Xie, Shansiyuan Wu, Hongshen Lv, Songzhi Su.* <br>
**Image Editing**, Xiamen University & Truesight <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.13388)]
[[Github](https://github.com/xmulzq/VeloEdit)] <br>

**StyleGallery: Training-free and Semantic-aware Personalized Style Transfer from Arbitrary Image References** <br>
*Boyu He, Yunfan Ye, Chang Liu, Weishang Wu, Fang Liu, Zhiping Cai.* <br>
**Image Style Transfer**, College of Computer Science and Technology, National University of Defense Technology & School of Design, Hunan University <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.10354)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/He_StyleGallery_Training-free_and_Semantic-aware_Personalized_Style_Transfer_from_Arbitrary_Image_CVPR_2026_paper.html)]
[[Github](https://github.com/iiiiiiiword/StyleGallery)] <br>

**Component-Aware Sketch-to-Image Generation Using Self-Attention Encoding and Coordinate-Preserving Fusion** <br>
*Ali Zia, Muhammad Umer Ramzan, Usman Ali, Muhammad Faheem, Abdelwahed Khamis, Shahnawaz Qureshi.* <br>
**Sketch-to-Image Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.09484)] <br>

**BridgeDiff: Bridging Human Observations and Flat-Garment Synthesis for Virtual Try-Off** <br>
*Shuang Liu, Ao Yu, Linkang Cheng, Xiwen Huang, Li Zhao, Junhui Liu, Zhiting Lin, Yu Liu.* <br>
**Virtual Try-On**, School of Integrated Circuits, Anhui University, Hefei, China & School of Astronautics, Northwestern Polytechnical University, Xi’an,China & Anhui Provincial High-performance Integrated Circuit Engineering Research Center <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.09236)] <br>

**CARE-Edit: Condition-Aware Routing of Experts for Contextual Image Editing** <br>
*Yucheng Wang, Zedong Wang, Yuetong Wu, Yue Ma, Dan Xu.* <br>
**Image Editing**, The Hong Kong University of Science and Technology <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.08589)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_CARE-Edit_Condition-Aware_Routing_of_Experts_for_Contextual_Image_Editing_CVPR_2026_paper.html)]
[[Project](https://care-edit.github.io/)] <br>

**Fourier Transform Infrared microspectroscopy-based super-resolution virtual staining of unlabeled tissues by pixel Diffusion Transformer** <br>
*Yudong Tian, Xiangyu Zhao, Yuqing Liu, Bofei Yang, Chongzhao Wu.* <br>
**Virtual Staining** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.08143)] <br>

**ImageEdit-R1: Boosting Multi-Agent Image Editing via Reinforcement Learning** <br>
*Yiran Zhao, Yaoqi Ye, Xiang Liu, Michael Qizhe Shieh, Trung Bui.* <br>
**Image Editing**, National University of Singapore & Adobe Research <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.08059)]
[[Github](https://github.com/zhaoyiran924/ImageEdit-R1)] <br>

**Virtual Try-On for Cultural Clothing: A Benchmarking Study** <br>
*Muhammad Tausif Ul Islam, Shahir Awlad, Sameen Yeaser Adib, Md. Atiqur Rahman, Sabbir Ahmed, Md. Hasanul Kabir.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.07291)] <br>

**DMD-augmented Unpaired Neural Schrödinger Bridge for Ultra-Low Field MRI Enhancement** <br>
*Youngmin Kim, Jaeyun Shin, Jeongchan Kim, Taehoon Lee, Jaemin Kim, Peter Hsu, Jelle Veraart, Jong Chul Ye.* <br>
**Medical Image Translation**, Korea University, Seoul, Republic of Korea & KAIST, Daejeon, Republic of Korea & NYU Langone Health, New York, NY, USA <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.03769)] <br>

**Mobile-VTON: High-Fidelity On-Device Virtual Try-On** <br>
*Zhenchen Wan, Ce Chen, Runqi Lin, Jiaxin Huang, Tianxi Chen, Yanwu Xu, Tongliang Liu, Mingming Gong.* <br>
**Virtual Try-On**, MBZUAI & University of Melbourne & Google <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2603.00947)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Wan_Mobile-VTON_High-Fidelity_On-Device_Virtual_Try-On_CVPR_2026_paper.html)]
[[Project](https://zhenchenwan.github.io/Mobile-VTON/)] <br>

**A Proper Scoring Rule for Virtual Staining** <br>
*Samuel Tonks, Steve Hood, Ryan Musso, Ceridwen Hopely, Steve Titus, Minh Doan, Iain Styles, Alexander Krull.* <br>
**Virtual Staining**, School of Computer Science, University of Birmingham, Birmingham, UK & GSK Drug Metabolism & Pharmacokinetics, GSK Medicines Research Centre, Stevenage, UK & GSK Genome Biology, Collegeville, PA, USA & School of Electronics, Electrical Engineering and Computer Science, Queen’s University Belfast, UK <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.23305)] <br>

**Uni-Animator: Towards Unified Visual Colorization** <br>
*Xinyuan Chen, Yao Xu, Shaowen Wang, Pengjie Song, Bowen Deng.* <br>
**Image Colorization**, Mississippi State University & UIUC & Hunan University & HKUST <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.23191)] <br>

**PhysCache: Risk-Aware Caching for Efficient Physics-Sensitive Image Editing** <br>
*Minho Park, Minyeong Ju, Yong Man Ro.* <br>
**Image Editing**, Electronics and Telecommunications Research Institute & KAIST & Hongik University <br>
BMVC 2026. [[PDF](https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/00137.pdf)] [[Proceedings](https://bmvc2026.bmva.org/proceedings/papers/paper_00137/)] <br>

**RefineFlow: Estimating the Editing Velocity with Geometric, Trajectory, and Locality Priors for Inversion Free Flow Editing** <br>
*Rameshwar Mishra, A. V. Subramanyam.* <br>
**Image Editing**, Indraprastha Institute of Information Technology Delhi <br>
BMVC 2026. [[PDF](https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/00786.pdf)] [[Proceedings](https://bmvc2026.bmva.org/proceedings/papers/paper_00786/)] <br>

**SourceReward: Source-Preserving Reward Modeling for High-Precision Image Editing** <br>
*Rishav Sahay, Karan Malhotra, Lavanya Tekumalla, Akanksha Roy, Purav Aggarwal.* <br>
**Image Editing / Evaluation**, Amazon <br>
BMVC 2026. [[PDF](https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/01190.pdf)] [[Proceedings](https://bmvc2026.bmva.org/proceedings/papers/paper_01190/)] <br>

**Wavelet Phase Diffusion for Structurally and Semantically Consistent Sim-to-Real Translation** <br>
*Kaiwen Wang, Frank Bieder, Yinzhe Shen, Carlos Fernandez, Jan-Hendrik Pauls, Omer Sahin Tas.* <br>
**Sim-to-Real Translation**, Karlsruhe Institute of Technology & FZI Research Center for Information Technology <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2607.21628)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[Project](https://wavelet-phase-diffusion.kaiwenwang.cv/)] [[GitHub](https://github.com/KIT-MRT/Wavelet-Phase-Diffusion)] <br>

**AdaPhase: Navigating the Trajectory with Adaptive Frequency Modulation for Content-preserving Stylization** <br>
*Sekwang Lee, Ilwoo Lyu.* <br>
**Image Style Transfer**, Pohang University of Science and Technology <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[Research group](https://ai.postech.ac.kr/research/view/id/979)] <br>

**FameVTON: Fine-Detail Adaptation for Mask-Free Editing in Virtual Try-On** <br>
*Mher Beginyan, Hayk Manukyan, Shant Navasardyan.* <br>
**Virtual Try-On**, Picsart AI Research <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[Model](https://huggingface.co/PAIR/FameVTON)] <br>

**PartAlign: Motion-Consistent Facial Part Transfer in Videos via Alignment-Aware Diffusion** <br>
*Weng Ian Chan, Yuantian Huang, Xingchao Yang, Fumio Okura, Takafumi Taketomi.* <br>
**Reference-Guided Video Editing** <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[Author publication list](https://fokura.jp/publication/)] <br>

**FedSGAD: Unsupervised Federated Cross-Modality Medical Image Translation via Structurally-Guided Adversarial Diffusion** <br>
*Yuan Peng, Vincent Tseng.* <br>
**Medical Image Translation** <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**RAPID: Region-aware Attention-driven Token Pruning for Accelerated Inpainting Diffusion** <br>
*Eduard Danielyan, Levon Khachatryan, Shant Navasardyan.* <br>
**Image Inpainting** <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**SketchHair-DiT: Matte-Conditioned Sketch Latents for Hair Editing with a Frozen Diffusion Transformer** <br>
*Seohyeon Jang, Hyuntaek Seo, Dongjoon Kim.* <br>
**Portrait Editing** <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**Image Deblending with Diffusion Models** <br>
*Dan Botchan, Ohad Fried, Yacov Hel-Or.* <br>
**Image Restoration / Layer Decomposition**, Reichman University <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2611.15760)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[GitHub](https://github.com/DanBotchan/image-deblending-diffusion)] <br>

**Preserving Subject Clarity in Image Outpainting with Multiscale Wavelet Supervision** <br>
*Abhilash Neog, Taewan Kim, Yi Wu, Xu Chen, Jian Jiao.* <br>
**Image Outpainting**, Microsoft & Virginia Tech <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2609.13251)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**BASE: Background-Anchored Single-Stage Diffusion Editor for Micro-Defect Synthesis** <br>
*Jeongmin Lee, Yunhyoung Nam, Jaehoon Kim, Do-Nyun Kim.* <br>
**Image Editing / Defect Synthesis**, Seoul National University <br>
WACV 2027 (accepted). [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] [[Research group](https://aisdl.snu.ac.kr/bbs/board.php?bo_table=sub4_1&wr_id=125)] <br>

**Adversarial Latent Diffusion Distillation for One-Step Identity Swapping** <br>
*Ivan Shchekotov, Timofei Gritsaev, Viacheslav Pirogov, Dmitry Vetrov.* <br>
**Face Swapping**, Constructor University & Sumsub <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2610.37503)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**Multimodal-Conditioned Latent Diffusion Models for Spatiotemporal Brain MRI Forecasting** <br>
*Antonio Scardace, Silvia Ingala, Sebastiano Battiato, Daniele Ravi.* <br>
**Medical Image Translation / Longitudinal MRI Synthesis**, University of Catania & Copenhagen University Hospital & University of Messina <br>
arXiv 2026 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2610.25481)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**Cascaded diffusion model and segment anything model for medical image synthesis** <br>
*Haowen Pang, Xiaoming Hong, Peng Zhang, Pengli Zhu, Shun Yao, Fengping An, Guoyuan Yang, Tiantian Liu, Anqi Qiu, Chuyang Ye, Tianyi Yan.* <br>
**Medical Image Translation** <br>
Pattern Recognition 2026. [[Journal](https://doi.org/10.1016/j.patcog.2026.114148)] [[GitHub](https://github.com/PangHaowen-hub/DM-SAM)] <br>

**InvDiff-BSR: Memory-efficient invertible diffusion for burst super-resolution** <br>
*Yadong Zhang, Yu Shi, Liangping Ye, Jun Wang, Yu Liu, Xiaohu Li, Hongqiang Wang.* <br>
**Image Super-Resolution** <br>
Neurocomputing 2026. [[Journal](https://doi.org/10.1016/j.neucom.2026.135806)] <br>

**FREE-Edit: Using Editing-aware Injection in Rectified Flow Models for Zero-shot Image-Driven Video Editing** <br>
*Maomao Li, Yunfei Liu, Yu Li.* <br>
**Video Editing**, The University of Hong Kong & International Digital Economy Academy (IDEA) <br>
ICME 2026. [[PDF](https://arxiv.org/abs/2603.01164)] [[Proceedings](https://doi.org/10.1109/icme66108.2026.11790636)] [[Project](https://free-edit.github.io/page/)] <br>

**A High-Quality Benchmark and A MoE-Corrected Diffusion Model for Mural Image Restoration** <br>
*Taihong Liu, Lihua Zheng.* <br>
**Image Restoration / Evaluation**, University of Electronic Science and Technology of China <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791488)] <br>

**SemIR: Degradation Distinguishability in Diffusion Semantic Space for All-in-One Image Restoration** <br>
*Pei Wang, Xiaotong Luo, Ni Tang, Xueman Ruan, Yanyun Qu.* <br>
**Image Restoration**, Xiamen University & The Hong Kong Polytechnic University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791635)] <br>

**PSD-Net: Physics-Guided Spectral-Temporal Diffusion for Low-Dose PET Restoration** <br>
*Beiqi Chen, Zhijun Zhao, Kai Tong, Haifeng Li, Qiyu Peng.* <br>
**Medical Image Restoration**, Harbin Institute of Technology & Shenzhen Bay Laboratory & Shenzhen Technology University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791726)] <br>

**Dual Denoising U-Net Diffusion Model for End-to-End Image Composition** <br>
*Meiyu Hu, Ting Liu, Bingyan Wang, Huanwei Liang, Xiang Li, Yuhan He, Xucheng Yin, Fang Zhou.* <br>
**Image Composition**, University of Science and Technology Beijing & Beijing Meitu Home Technology Co., Ltd & Hebei University & The University of Sydney <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791444)] <br>

**CycleLoRA: A Cycle-Consistent Low-Rank Approach for Continuous Image Editing** <br>
*Jiajie Zhong, Haoguang Lu, Xiaoyu Dong, Baoquan Zhao, Zhenguo Yang, Qing Li, Xudong Mao.* <br>
**Image Editing**, Sun Yat-sen University & Guangdong University of Technology & The Hong Kong Polytechnic University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791966)] <br>

**ISED: A Large-scale Vision-language Dataset and Benchmark for Instruction-guided Sticker Editing** <br>
*Haorong Hong, Yuk Kwan Chong, Yaowei Li, Qiao Jin, Yuexian Zou.* <br>
**Image Editing / Evaluation**, Shenzhen Graduate School, Peking University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791845)] <br>

**Fine-Grained Human Pose Editing Assessment via Layer-Selective MLLMs** <br>
*Ningyu Sun, Zhaolin Cai, Zitong Xu, Peihang Chen, Huiyu Duan, Yichao Yan, Xiongkuo Min, Xiaokang Yang.* <br>
**Image Editing / Evaluation**, Shanghai Jiao Tong University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791967)] <br>

**Phase-Shifted Temporal Fusion and Spectral Guidance for Diffusion Super-Resolution** <br>
*Yu Chen, Bo Li, Jian Xiong, Tao Deng.* <br>
**Image Super-Resolution**, Xihua University & Nanjing University of Posts and Telecommunications & Soochow University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11792027)] <br>

**FreqLock: Frequency-Locked Latent Diffusion for Unified Perceptual and Task-Driven Restoration** <br>
*Xinyue Su, Yonghong Song.* <br>
**Image Restoration**, Xi'an Jiaotong University <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791464)] <br>

**Towards Efficient Background Preservation in Text-Guided Image Editing via Hybrid Exact Inversion Sampling** <br>
*Zhiyuan Liu, Bin Zhao, Pengchong Qiao.* <br>
**Image Editing**, Guilin University of Electronic Technology & Tongyi Lab <br>
ICME 2026. [[Proceedings](https://doi.org/10.1109/icme66108.2026.11791377)] <br>

**Anomagic: Support-Driven Diffusion for Utility-Aligned Zero-Shot Anomaly Generation** <br>
*Yuxin Jiang, Weiming Shen.* <br>
**Image Editing / Anomaly Synthesis**, Huazhong University of Science and Technology <br>
IEEE Transactions on Pattern Analysis and Machine Intelligence 2026. [[Journal](https://doi.org/10.1109/tpami.2026.3757529)] <br>

**Robust Fidelity Guidance for Diffusion-Based Image Restoration with Non-Gaussian Noise** <br>
*Zhangjing Yang, Tangchun Yang, Rongjin Su, Yiming Wang, Pu Huang, Yuhui Zheng.* <br>
**Image Restoration**, Nanjing Audit University & Qinghai Normal University <br>
IEEE Transactions on Circuits and Systems for Video Technology 2026. [[Journal](https://doi.org/10.1109/tcsvt.2026.3758428)] <br>

**S2DRain: Single Step Diffusion Network via Degradation-Aware Adaptation for Image Deraining** <br>
*Song Fei, Tian Ye, Sixiang Chen, Jianyu Lai, Lei Zhu.* <br>
**Image Deraining**, The Hong Kong University of Science and Technology (Guangzhou) & The Hong Kong University of Science and Technology <br>
ACM Transactions on Multimedia Computing, Communications, and Applications 2026. [[Journal](https://doi.org/10.1145/3863947)] <br>

**One-Step Pruned Diffusion Transformer via Texture-Aware Adversarial Distillation for real-world image super-resolution** <br>
*Longhao Sun, Yitian Ma, Keiji Yanai.* <br>
**Image Super-Resolution** <br>
Computer Vision and Image Understanding (January 2027 issue). [[Journal](https://doi.org/10.1016/j.cviu.2026.105036)] <br>

**RefVideo-6M: A Reliable Reference-Based Dataset for Instructional Video Editing** <br>
*Bojia Zi, Xiaoyan Yang, Yu Zhou, Ruijie Sun, Lihan Zhang, Bin Liang, Kam-Fai Wong, Haibin Huang, Chi Zhang, Xuelong Li.* <br>
**Video Editing / Dataset**, China Telecom (TeleAI) & The Chinese University of Hong Kong & Sun Yat-sen University & Fudan University & Tsinghua University <br>
arXiv 2026 (accepted at AAAI 2027). [[PDF](https://arxiv.org/abs/2608.26101)] [[Project](https://refvideo-6m.github.io/)] [[Dataset](https://huggingface.co/datasets/RefVideo6M/RefVideo6M)] [[Acceptance (author)](https://brotherhuang.github.io/publications.html)] <br>

**PixRestore: Unified Image Restoration via Pixel Diffusion Transformer** <br>
*Lingchen Sun, Rongyuan Wu, Xiangtao Kong, Jixin Zhao, Qiaosi Yi, Yujing Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang.* <br>
**Image Restoration**, The Hong Kong Polytechnic University & OPPO Research Institute <br>
arXiv 2026 (accepted at AAAI 2027). [[PDF](https://arxiv.org/abs/2608.16793)] [[Project](https://csslc.github.io/pixrestore-page/)] [[Acceptance (author)](https://www4.comp.polyu.edu.hk/~cslzhang/)] <br>

**CanvasComposer: Personalized Group Photo Generation via a Multi-Reference Canvas** <br>
*Gordon Guocheng Qian, Ruihang Zhang, Tsai-Shien Chen, Yusuf Dalva, Anujraaj Goyal, Willi Menapace, Ivan Skorokhodov, Meng Dong, Arpit Sahni, Daniil Ostashev, Ju Hu, Mukesh Singhal, Sergey Tulyakov, Kuan-Chieh Jackson Wang.* <br>
**Image Composition**, Snap Inc. & University of Toronto & University of California, Merced & Virginia Tech <br>
SIGGRAPH Asia 2026 (Conference Papers). [[Proceedings](https://doi.org/10.1145/3829340.3842194)] [[Project](https://snap-research.github.io/canvascomposer/)] <br>

**OmniRecolor: Compositional Multimodal Image Recoloring via Diffusion Flow Composition** <br>
*Wen Wen, Zizhao Wu, Xiaoying Wang, Xiaoling Gu, Guodao Zhang, Yan Huang.* <br>
**Image Editing / Recoloring**, Hangzhou Dianzi University & University of California, Los Angeles & Coloro Co., Ltd. <br>
SIGGRAPH Asia 2026 (Conference Papers). [[Proceedings](https://doi.org/10.1145/3829340.3842291)] <br>

**Controllable Virtual Try-On via Video Generative Models** <br>
*Ziyi Liu, Haosen Yang, Xi Chen, Su Guo, Hongxun Yao.* <br>
**Virtual Try-On**, Harbin Institute of Technology & University of Surrey <br>
SIGGRAPH Asia 2026 (Conference Papers). [[Proceedings](https://doi.org/10.1145/3829340.3842370)] [[Conference](https://sa2026.conference-schedule.org/presentation/?id=papers_2660&sess=sess152)] <br>

**Dual-Camera Multi-Reference Smartphone Super-Resolution** <br>
*Alexander Yakovenko, Aleksei Denisov, Iaroslav Koshelev, Violetta Firyaridi, Aleksei Leonov, Xueyi Zou.* <br>
**Image Super-Resolution**, Huawei Noah's Ark Lab <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2611.41664)] [[Proceedings](https://doi.org/10.1145/3829340.3842303)] [[Project](https://dual-camera-multi-ref-sr.github.io/)] <br>

**CompMVR: Compression-Aware Multi-View Restoration Using Diffusion Models for Geometrically Consistent 3D Reconstruction** <br>
*Dong-hwi Kim, Chaewon Moon, Hojun Song, Dongbeom Kim, Junyeong Jang, Aro Kim, Gahyeon Kim, Heejung Choi, Jehee Kim, Gianella Cravioto, Sohyun Lee, Gyeongjin Choi, EunHye Jeong, Soo Ye Kim, Jaehyup Lee, Sang-hyo Park.* <br>
**Multi-View Image Restoration**, Kyungpook National University & Adobe Research <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2610.32800)] [[Proceedings](https://doi.org/10.1145/3829340.3842283)] [[Code](https://github.com/mchaewon/CompMVR)] <br>

**ImageUnwrap: Single-View Dense UV Parameterization for Controllable Material Editing** <br>
*Rosalie Millner, Robin Faury, Yannick Hold-Geoffroy, Jérémy Levallois.* <br>
**Image Editing / Material Editing**, Adobe Research <br>
SIGGRAPH Asia 2026 (Conference Papers). [[Proceedings](https://doi.org/10.1145/3829340.3842254)] [[Project](https://research.adobe.com/publication/imageunwrap-single-view-dense-uv-parameterization-for-controllable-material-editing/)] <br>

**EgoPlay: Event-Triggered Video Editing for Egocentric Streams** <br>
*Jinjie Mai, Gordon Guocheng Qian, Willi Menapace, Arpit Sahni, Chaoyang Wang, Sergey Tulyakov, Bernard Ghanem, Peter Wonka, Rameen Abdal.* <br>
**Video Editing**, King Abdullah University of Science and Technology & Snap Inc. <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2607.24560)] [[Proceedings](https://doi.org/10.1145/3829340.3842276)] <br>

**PhysReflect: Geometry and Perception Guided Diffusion for Physically-Plausible Mirror Reflections** <br>
*Shuheng Ge, Hongwei Ren, Li Zhang, Xiangqian Wu.* <br>
**Image Editing / Reflection Synthesis**, Harbin Institute of Technology <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2609.23442)] [[Proceedings](https://doi.org/10.1145/3829340.3842250)] <br>

**JointLight: Human-Centric Video Relighting with Asynchronous RGB-Irradiance Joint Modeling** <br>
*Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yichen Wang, Haoxian Zhang, Pengfei Wan, Lin Gao.* <br>
**Video Relighting**, Institute of Computing Technology, Chinese Academy of Sciences & University of Chinese Academy of Sciences & Kuaishou Technology & Cardiff University <br>
SIGGRAPH Asia 2026 (Conference Papers). [[PDF](https://arxiv.org/abs/2610.29780)] [[Proceedings](https://doi.org/10.1145/3829340.3842252)] <br>

**CoatFusion: Controllable Material Coating in Images** <br>
*Sagie Levy, Elad Aharoni, Matan Levy, Ariel Shamir, Dani Lischinski.* <br>
**Image Editing / Material Transfer**, Hebrew University of Jerusalem & Reichman University <br>
ACM Transactions on Graphics 2026. [[PDF](https://arxiv.org/abs/2512.02143)] [[Journal](https://doi.org/10.1145/3842546)] <br>

**LiveLight: Real-time Streaming Video Relighting with Interactive Control** <br>
*Yue Ma, Jiangming Wang, Yucheng Wang, Xilai Wang, Zhiyuan Li, Xinyu Wang, Hongyu Liu, Ruofan Liang, Songchun Zhang, Yuxuan Xue, Qifeng Chen.* <br>
**Video Relighting**, Hong Kong University of Science and Technology & Sun Yat-sen University & South China University of Technology & University of Macau & Tsinghua University & University of Toronto & University of Tübingen <br>
ACM Transactions on Graphics 2026. [[Journal](https://doi.org/10.1145/3842529)] [[Project](https://living-lighting.github.io/)] <br>

**Convention-Aware Creative Synthesis via Diffusion for Design Domains** <br>
*Bumsoo Kim, Sanghyun Seo.* <br>
**Reference-Guided Image Synthesis**, Chung-Ang University <br>
SIGGRAPH Asia 2026 Technical Communications. [[Proceedings](https://doi.org/10.1145/3829339.3847844)] [[Project](https://bumsookim00.com/ConvArt/)] <br>

**From Statics to Dynamics: Physics-Aware Image Editing with Latent Transition Priors** <br>
*Liangbing Zhao, Le Zhuo, Sayak Paul, Hongsheng Li, Mohamed Elhoseiny.* <br>
**Image Editing**, KAUST & CUHK MMLab & Krea AI & Huggingface <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2602.21778)]
[[Project](https://liangbingzhao.github.io/statics2dynamics/)]
[[Proceedings](https://proceedings.mlr.press/v306/zhao26cf.html)] <br>

**Training-Free Multi-Concept Image Editing** <br>
*Niki Foteinopoulou, Ignas Budvytis, Stephan Liwicki.* <br>
**Image Editing**, Cambridge Research Laboratory, Toshiba Europe, Cambridge, UK & Independent Researcher, UK <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2602.20839)]
[[Project](https://nickyfot.github.io/cds/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3799)] <br>

**CleanStyle: Plug-and-Play Style Conditioning Purification for Text-to-Image Stylization** <br>
*Xiaoman Feng, Mingkun Lei, Yang Wang, Dingwen Fu, Chi Zhang.* <br>
**Image Style Transfer**, Westlake University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.20721)]
[[Github](https://github.com/Westlake-AGI-Lab/CleanStyle)] <br>

**RegionRoute: Regional Style Transfer with Diffusion Model** <br>
*Bowen Chen, Jake Zuena, Alan C. Bovik, Divya Kothandaraman.* <br>
**Image Style Transfer**, The University of Texas at Austin & Dolby Laboratories, Inc <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2602.19254)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_RegionRoute_Regional_Style_Transfer_with_Diffusion_Model_CVPR_2026_paper.html)] <br>

**CRAFT-LoRA: Content-Style Personalization via Rank-Constrained Adaptation and Training-Free Fusion** <br>
*Yu Li, Yujun Cai, Chi Zhang.* <br>
**Image Style Transfer**, AGI Lab, Westlake University & George Washington University & The University of Queensland <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2602.18936)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Li_CRAFT-LoRA_Content-Style_Personalization_via_Rank-Constrained_Adaptation_and_Training-Free_Fusion_CVPR_2026_paper.html)]
[[Github](https://github.com/Skylanding/CraftLoRA)] <br>

**Dual-Channel Attention Guidance for Training-Free Image Editing Control in Diffusion Transformers** <br>
*Guandong Li.* <br>
**Image Editing**, iFLYTEK <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.18022)] <br>

**CORAL: Correspondence Alignment for Improved Virtual Try-On** <br>
*Jiyoung Kim, Youngjin Shin, Siyoon Jin, Dahyun Chung, Jisu Nam, Tongmin Kim, Jongjae Park, Hyeonwoo Kang, Seungryong Kim.* <br>
**Virtual Try-On**, KAIST AI & NC AI Co., Ltd <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2602.17636)]
[[Project](https://cvlab-kaist.github.io/CORAL)]
[[Conference](https://neurips.cc/virtual/2026/poster/151032)] <br>

**Unpaired Image-to-Image Translation via a Self-Supervised Semantic Bridge** <br>
*Jiaming Liu, Felix Petersen, Yunhe Gao, Yabin Zhang, Hyojin Kim, Akshay S. Chaudhari, Yu Sun, Stefano Ermon, Sergios Gatidis.* <br>
**Base I2I Translation**, Stanford University & LLNL & Johns Hopkins University <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.16664)]
[[Github](https://github.com/StanfordMIMI/SemanticBridge)] <br>

**OmniVTON++: Training-Free Universal Virtual Try-On with Principal Pose Guidance** <br>
*Zhaotong Yang, Yong Du, Shengfeng He, Yuhui Li, Xinzhe Li, Yangyang Xu, Junyu Dong, Jian Yang.* <br>
**Virtual Try-On** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.14552)]
[[Github](https://github.com/Jerome-Young/OmniVTON-PlusPlus)] <br>

**CoCoDiff: Correspondence-Consistent Diffusion Model for Fine-grained Style Transfer** <br>
*Wenbo Nie, Zixiang Li, Renshuai Tao, Bin WU, Yunchao Wei, Yao Zhao.* <br>
**Image Style Transfer**, Institute of Information Science, Beijing Jiaotong University & Visual Intelligence + X International Joint Laboratory of the Ministry of Education <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2602.14464)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd946a6c99541fddc3d64a3ea39a1bc2-Abstract-Conference.html)]
[[Github](https://github.com/Wenbo-Nie/CoCoDiff)] <br>

**UniRef-Image-Edit: Towards Scalable and Consistent Multi-Reference Image Editing** <br>
*Hongyang Wei, Bin Wen, Yancheng Long, Yankai Yang, Yuhang Hu, Tianke Zhang, Wei Chen, Haonan Fan, Kaiyu Jiang, Jiankang Chen, Changyi Liu, Kaiyu Tang, Haojie Ding, Xiao Yang, Jia Sun, Huaiqing Wang, Zhenyu Yang, Xinyu Wei, Xianglong He, Yangguang Li, Fan Yang, Tingting Gao, Lei Zhang, Guorui Zhou, Han Li.* <br>
**Image Editing**, Tsinghua University & Kuaishou Technology & Harbin Institute of Technology, Shenzhen & Hong Kong Polytechnic University & CUHK MMLab <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.14186)] <br>

**FireRed-Image-Edit-1.0 Technical Report** <br>
* Super Intelligence Team, Changhao Qiao, Chao Hui, Chen Li, Cunzheng Wang, Dejia Song, Jiale Zhang, Jing Li, Qiang Xiang, Runqi Wang, Shuang Sun, Wei Zhu, Xu Tang, Yao Hu, Yibo Chen, Yuhao Huang, Yuxuan Duan, Zhiyi Chen, Ziyuan Guo.* <br>
**Image Editing** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.13344)]
[[Github](https://github.com/FireRedTeam/FireRed-Image-Edit/)]
[[Model](https://huggingface.co/FireRedTeam/FireRed-Image-Edit-1.0)]
[[Demo](https://huggingface.co/spaces/FireRedTeam/FireRed-Image-Edit-1.0)] <br>

**Geometric Image Editing via Effects-Sensitive In-Context Inpainting with Diffusion Transformers** <br>
*Shuo Zhang, Wenzhuo Wu, Huayu Zhang, Cheng Jiarong, Xianghao Zang, Chao Ban, Hao Sun, Zhongjiang He, Tianwei Cao, Kongming Liang, Zhanyu Ma.* <br>
**Image Editing**, PRIS, Beijing University of Posts and Telecommunications & Institute of Artificial Intelligence (TeleAI), China Telecom & Beijing Institute of Technology <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2602.08388)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0429ececfb199efc93182990169e73bb-Abstract-Conference.html)] <br>

**SIGMA: Selective-Interleaved Generation with Multi-Attribute Tokens** <br>
*Xiaoyan Zhang, Zechen Bai, Haofan Wang, Yiren Song.* <br>
**Image Editing**, Creatly AI & University of Michigan & Lovart AI & National University of Singapore <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2602.07564)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SIGMA_Selective-Interleaved_Generation_with_Multi-Attribute_Tokens_CVPR_2026_paper.html)] <br>

**RFDM: Residual Flow Diffusion Model for Efficient Causal Video Editing** <br>
*Mohammadreza Salehi, Mehdi Noroozi, Luca Morreale, Ruchika Chavhan, Malcolm Chadwick, Alberto Gil Ramos, Abhinav Mehrotra.* <br>
**Video Style Transfer** <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2602.06871)]
[[Project](https://smsd75.github.io/RFDM_page/)] <br>

**Style-Instructed Mask-Free Virtual Try On** <br>
*Mengqi Zhang, Qi Li, Mehmet Saygin Seyfioglu, Karim Bouyarmane.* <br>
**Virtual Try-On**, Amazon & Georgia Institute of Technology <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2603.29587)]
[[Project](https://smf-vto.github.io)] <br>

**FlowBypass: Rectified Flow Trajectory Bypass for Training-Free Image Editing** <br>
*Menglin Han, Zhangkai Ni.* <br>
**Image Editing**, School of Computer Science and Technology, Tongji University, Shanghai, China <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2602.01805)] <br>

**Neural Clothing Tryer: Customized Virtual Try-On via Semantic Enhancement and Controlling Diffusion Model** <br>
*Zhijing Yang, Weiwei Zhang, Mingliang Yang, Siyuan Peng, Yukai Shi, Junpeng Tan, Tianshui Chen, Liruo Zhong.* <br>
**Virtual Try-On** <br>
Expert Systems with Applications 2026. [[PDF](https://arxiv.org/abs/2601.22838)]
[[Journal](https://doi.org/10.1016/j.eswa.2026.131390)] <br>

**OpenVTON-Bench: A Large-Scale High-Resolution Benchmark for Controllable Virtual Try-On Evaluation** <br>
*Jin Li, Tao Chen, Kai Wen, Siqi Yin, Shuai Jiang, Weijie Wang, Jingwen Luo, Chenhui Wu.* <br>
**Virtual Try-On**, Renxing Intelligence, Hangzhou, China & Hangzhou Dianzi University, Hangzhou, China <br>
NeurIPS 2026. [[PDF](https://arxiv.org/abs/2601.22725)]
[[Github](https://github.com/RenxingIntelligence/OpenVTON-Bench)]
[[Conference](https://neurips.cc/virtual/2026/poster/139156)] <br>

**Unifying Heterogeneous Degradations: Uncertainty-Aware Diffusion Bridge Model for All-in-One Image Restoration** <br>
*Luwei Tu, Jiawei Wu, Xing Luo, Zhi Jin.* <br>
**Image Restoration**, School of Intelligent Systems Engineering, Shenzhen Campus of Sun Yat-sen University, Shenzhen, Guangdong 518107, China & Department of Frontier Research, Peng Cheng Laboratory, Shenzhen, Guangdong 518055, China & Guangdong Provincial Key Laboratory of Fire Science and Technology, Guangzhou 510006, China <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2601.21592)]
[[Proceedings](https://proceedings.mlr.press/v306/tu26d.html)]
[[Github](https://github.com/Jabruson/UDBM)] <br>

**TeleStyle: Content-Preserving Style Transfer in Images and Videos** <br>
*Shiwen Zhang, Xiaoyan Yang, Bojia Zi, Haibin Huang, Chi Zhang, Xuelong Li.* <br>
**Image Style Transfer**, TeleAI <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2601.20175)]
[[Github](https://github.com/Tele-AI/TeleStyle)]
[[Project](https://tele-ai.github.io/TeleStyle/)] <br>

**FBSDiff++: Improved Frequency Band Substitution of Diffusion Features for Efficient and Highly Controllable Text-Driven Image-to-Image Translation** <br>
*Xiang Gao, Yunpeng Jia.* <br>
**Base I2I Translation** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2601.19115)] <br>

**Adaptive Domain Shift in Diffusion Models for Cross-Modality Image Translation** <br>
*Zihao WANG, Yuzhou Chen, Shaogang Ren.* <br>
**Base I2I Translation**, Laplace Lab at University of Tennessee & University of California Riverside & University of Tennessee at Chattanooga <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2601.18623)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8a47fb6a26596c405e5f8db81c9c7d9f-Abstract-Conference.html)] <br>

**Edge-Aware Image Manipulation via Diffusion Models with a Novel Structure-Preservation Loss** <br>
*Minsu Gong, Nuri Ryu, Jungseul Ok, Sunghyun Cho.* <br>
**Image Editing**, Planby Technologies & POSTECH <br>
WACV 2026. [[PDF](https://arxiv.org/abs/2601.16645)]
[[Github](https://github.com/gongms00/SPL)] <br>

**OmniTransfer: All-in-one Framework for Spatio-temporal Video Transfer** <br>
*Pengze Zhang, Yanze Wu, Mengtian Li, Xu Bai, Songtao Zhao, Fulong Ye, Chong Mou, Xinghui Li, Zhuowei Chen, Qian He, Mingyuan Gao.* <br>
**Video Style Transfer** <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2601.14250)]
[[Project](https://pangzecheung.github.io/OmniTransfer/)] <br>

**GO-MLVTON: Garment Occlusion-Aware Multi-Layer Virtual Try-On with Diffusion Models** <br>
*Yang Yu, Yunze Deng, Yige Zhang, Yanjie Xiao, Youkun Ou, Wenhao Hu, Mingchao Li, Bin Feng, Wenyu Liu, Dandan Zheng, Jingdong Chen.* <br>
**Virtual Try-On** <br>
ICASSP 2026. [[PDF](https://arxiv.org/abs/2601.13524)]
[[Project](https://upyuyang.github.io/go-mlvton/)] <br>

**QwenStyle: Content-Preserving Style Transfer with Qwen-Image-Edit** <br>
*Shiwen Zhang, Haibin Huang, Chi Zhang, Xuelong Li.* <br>
**Image Style Transfer**, Institute of Artificial Intelligence (TeleAI), China Telecom <br>
arXiv 2026. [[PDF](https://arxiv.org/abs/2601.06202)]
[[Github](https://github.com/witcherofresearch/Qwen-Image-Style-Transfer)] <br>

**DreamStyle: A Unified Framework for Video Stylization** <br>
*Mengtian Li, Jinshu Chen, Songtao Zhao, Wanquan Feng, Pengqi Tu, Qian He.* <br>
**Video Style Transfer** <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2601.02785)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Li_DreamStyle_A_Unified_Framework_for_Video_Stylization_CVPR_2026_paper.html)]
[[Project](https://lemonsky1995.github.io/dreamstyle/)] <br>

**TimeColor: Flexible Reference Colorization via Temporal Concatenation** <br>
*Bryan Constantine Sadihin, Yihao Meng, Michael Hua Wang, Matteo Jiahao Chen, Hang Su.* <br>
**Image Colorization**, Tsinghua University & The Hong Kong University of Science and Technology <br>
ICME 2026. [[PDF](https://arxiv.org/abs/2601.00296)]
[[Project](https://bconstantine.github.io/TimeColor/)]
[[Proceedings](https://doi.org/10.1109/ICME66108.2026.11791678)] <br>

**Style-GRPO: Semantic-Aware Preference Optimization for Image Style Transfer Guided by Reward Modeling** <br>
*Jianbin Zhao, Chaoran Feng, Miao Yu, Yingtao Li, Zhenyu Tang, Wangbo Yu, Yian Zhao, Xiaomin Li, Li Yuan, Yonghong Tian.* <br>
**Image Style Transfer** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhao_Style-GRPO_Semantic-Aware_Preference_Optimization_for_Image_Style_Transfer_Guided_by_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_Style-GRPO_Semantic-Aware_Preference_Optimization_for_Image_Style_Transfer_Guided_by_CVPR_2026_paper.html)] <br>

**EmoStyle: Emotion-Driven Image Stylization** <br>
*Jingyuan Yang, Zihuan Bai, Hui Huang.* <br>
**Image Style Transfer** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_EmoStyle_Emotion-Driven_Image_Stylization_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_EmoStyle_Emotion-Driven_Image_Stylization_CVPR_2026_paper.html)] <br>

**Resolving Endpoint Underfitting in Diffusion Bridges via Noise Alignment** <br>
*Yurong Gao, Zicheng Zhang, Congying Han, Tiande Guo, Xinmin Qiu.* <br>
**Base I2I Translation** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Gao_Resolving_Endpoint_Underfitting_in_Diffusion_Bridges_via_Noise_Alignment_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_Resolving_Endpoint_Underfitting_in_Diffusion_Bridges_via_Noise_Alignment_CVPR_2026_paper.html)]
[[Github](https://github.com/gyr02/NADB)] <br>

**TherA: Thermal-Aware Visual-Language Prompting for Controllable RGB-to-Thermal Infrared Translation** <br>
*Dong-Guw Lee, Tai Hyoung Rhee, Hyunsoo Jang, Young-Sik Shin, Ukcheol Shin, Ayoung Kim.* <br>
**Infrared Image Translation** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lee_TherA_Thermal-Aware_Visual-Language_Prompting_for_Controllable_RGB-to-Thermal_Infrared_Translation_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_TherA_Thermal-Aware_Visual-Language_Prompting_for_Controllable_RGB-to-Thermal_Infrared_Translation_CVPR_2026_paper.html)] <br>

**SynthRGB-T: Language-Vision Guided Image Translation for Diversity Synthesis** <br>
*Jiangang Ding, Yiquan Du, Pengxiang Li, Lili Pei, Yuanlin Zhao, Wei Li.* <br>
**Infrared Image Translation** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ding_SynthRGB-T_Language-Vision_Guided_Image_Translation_for_Diversity_Synthesis_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Ding_SynthRGB-T_Language-Vision_Guided_Image_Translation_for_Diversity_Synthesis_CVPR_2026_paper.html)] <br>

**ConsistCompose: Unified Multimodal Layout Control for Image Composition** <br>
*Xuanke Shi, Boxuan Li, Xiaoyang Han, Zhongang Cai, Lei Yang, Quan Wang, Dahua Lin.* <br>
**Image Editing** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_ConsistCompose_Unified_Multimodal_Layout_Control_for_Image_Composition_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_ConsistCompose_Unified_Multimodal_Layout_Control_for_Image_Composition_CVPR_2026_paper.html)] <br>

**I2I-Bench: A Comprehensive Benchmark Suite for Image-to-Image Editing Models** <br>
*Juntong Wang, Jiarui Wang, Huiyu Duan, Jiaxiang Kang, Guangtao Zhai, Xiongkuo Min.* <br>
**Dataset / Evaluation** <br>
CVPR 2026. [[PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_I2I-Bench_A_Comprehensive_Benchmark_Suite_for_Image-to-Image_Editing_Models_CVPR_2026_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_I2I-Bench_A_Comprehensive_Benchmark_Suite_for_Image-to-Image_Editing_Models_CVPR_2026_paper.html)] <br>

**ChronoEdit: Towards Temporal Reasoning for In-Context Image Editing and World Simulation** <br>
*Jay Zhangjie Wu, Xuanchi Ren, Tianchang Shen, Tianshi Cao, Kai He, Yifan Lu, Ruiyuan Gao, Enze Xie, Shiyi Lan, Jose M. Alvarez, Jun Gao, Sanja Fidler, Zian Wang, Huan Ling.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/10b99813d5992673da90a499b6bcd5f0-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/10b99813d5992673da90a499b6bcd5f0-Abstract-Conference.html)] <br>

**Follow-Your-Shape: Shape-Aware Image Editing via Trajectory-Guided Region Control** <br>
*Zeqian Long, Mingzhe Zheng, Kunyu Feng, Xinhua Zhang, Hongyu Liu, Harry Yang, Linfeng Zhang, Qifeng Chen, Yue Ma.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6b315c0b736711b56f33cbacfb6d5d67-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b315c0b736711b56f33cbacfb6d5d67-Abstract-Conference.html)] <br>

**RegionE: Adaptive Region-Aware Generation for Efficient Image Editing** <br>
*Pengtao Chen, Xianfang Zeng, Maosen Zhao, Mingzhu Shen, Peng Ye, Bangyin Xiang, Zhibo Wang, Wei Cheng, Gang Yu, Tao Chen.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/70270a1bc28ecb2a2aefad566c5e556b-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/70270a1bc28ecb2a2aefad566c5e556b-Abstract-Conference.html)] <br>

**Draw-In-Mind: Rebalancing Designer-Painter Roles in Unified Multimodal Models Benefits Image Editing** <br>
*Ziyun Zeng, David Junhao Zhang, Wei Li, Mike Zheng Shou.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/87f476af4053961667c2c08e9f4b850e-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/87f476af4053961667c2c08e9f4b850e-Abstract-Conference.html)]
[[Github](https://github.com/showlab/DIM)] <br>

**FaSTA*: Fast-Slow Toolpath Agent with Subroutine Mining for Efficient Multi-turn Image Editing** <br>
*Advait Gupta, Rishie Raj, Dang Nguyen, Tianyi Zhou.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/d01db5cd2555ba11f75da0454d57b903-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d01db5cd2555ba11f75da0454d57b903-Abstract-Conference.html)] <br>

**W-EDIT: A Wavelet-Based Frequency-Aware Framework for Text-Driven Image Editing** <br>
*Jiahui Sun, Weining Wang, Mingzhen Sun, Peiyao Wang, Xinxin Zhu, Jing Liu.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f049728dc51a393a6d8c7d6e25198ee5-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f049728dc51a393a6d8c7d6e25198ee5-Abstract-Conference.html)] <br>

**Dragging with Geometry: From Pixels to Geometry-Guided Image Editing** <br>
*Xinyu Pu, Hongsong Wang, Jie Gui, Pan Zhou.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f6775d49c75d819d275148c9902bac57-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f6775d49c75d819d275148c9902bac57-Abstract-Conference.html)]
[[Project](https://xinyu-pu.github.io/projects/geodrag)] <br>

**EditScore: Unlocking Online RL for Image Editing via High-Fidelity Reward Modeling** <br>
*Xin Luo, Jiahao Wang, Chenyuan Wu, Shitao Xiao, Xiyan Jiang, Defu Lian, Jiajun Zhang, Dong Liu, Zheng Liu.* <br>
**Dataset / Evaluation** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/381ceeae4a1feb1abc59c773f7e61839-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/381ceeae4a1feb1abc59c773f7e61839-Abstract-Conference.html)] <br>

**WorldEdit: Towards Open-World Image Editing with a Knowledge-Informed Benchmark** <br>
*Wang Lin, Feng Wang, Majun Zhang, Wentao Hu, Tao Jin, Zhou Zhao, Fei Wu, Jingyuan Chen, Sucheng Ren, Alan Yuille.* <br>
**Dataset / Evaluation** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3b576711b12ab036b45130fc8eb78504-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3b576711b12ab036b45130fc8eb78504-Abstract-Conference.html)] <br>

**EditReward: A Human-Aligned Reward Model for Instruction-Guided Image Editing** <br>
*Keming Wu, Sicong Jiang, Max Ku, PING NIE, Minghao Liu, Wenhu Chen.* <br>
**Dataset / Evaluation** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/4d68af3056842229f8b356d686aec914-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4d68af3056842229f8b356d686aec914-Abstract-Conference.html)] <br>

**PICABench: How Far are We from Physical Realistic  Image Editing?** <br>
*Yuandong Pu, Le Zhuo, Songhao Han, Jinbo Xing, Kaiwen Zhu, Shuo Cao, Bin Fu, Si Liu, Hongsheng Li, Yu Qiao, Wenlong Zhang, Xi Chen, Yihao Liu.* <br>
**Dataset / Evaluation** <br>
ICLR 2026. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae0509bfd3e0c2414164209949708e4e-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae0509bfd3e0c2414164209949708e4e-Abstract-Conference.html)] <br>

**The devil is in the details: Enhancing Video Virtual Try-On via Keyframe-Driven Details Injection** <br>
*Qingdong He, Xueqin Chen, Yanjie Pan, Peng Tang, Pengcheng Xu, Zhenye Gan, Chengjie Wang, Xiaobin Hu, Jiangning Zhang, Yabiao Wang.* <br>
**Virtual Try-On**, Tencent Youtu Lab & Fudan University & Western University & TU Delft <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.20340)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/He_The_devil_is_in_the_details_Enhancing_Video_Virtual_Try-On_CVPR_2026_paper.html)]
[[Dataset](https://huggingface.co/datasets/zijiyingcai/ViT-HD)] <br>

**RePlan: Reasoning-guided Region Planning for Complex Instruction-based Image Editing** <br>
*Tianyuan Qu, Lei Ke, Xiaohang Zhan, Longxiang Tang, Yuqi Liu, Bohao Peng, Bei Yu, Dong Yu, Jiaya Jia.* <br>
**Image Editing**, Tencent AI Lab, China & The Chinese University of Hong Kong, China & The Hong Kong University of Science and Technology, China <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2512.16864)]
[[Project](https://replan-iv-edit.github.io)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3410)] <br>

**Qwen-Image-Layered: Towards Inherent Editability via Layer Decomposition** <br>
*Shengming Yin, Zekai Zhang, Zecheng Tang, Kaiyuan Gao, Xiao Xu, Kun Yan, Jiahao Li, Yilei Chen, Yuxiang Chen, Heung-Yeung Shum, Lionel M. Ni, Junyang Lin, Chenfei Wu.* <br>
**Image Editing**, HKUST(GZ) Alibaba HKUST <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.15603)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Yin_Qwen-Image-Layered_Towards_Inherent_Editability_via_Layer_Decomposition_CVPR_2026_paper.html)]
[[Github](https://github.com/QwenLM/Qwen-Image-Layered)] <br>

**The Devil is in Attention Sharing: Improving Complex Non-rigid Image Editing Faithfulness via Attention Synergy** <br>
*Zhuo Chen, Fanyue Wei, Runze Xu, Jingjing Li, Lixin Duan, Angela Yao, Wen Li.* <br>
**Image Editing**, University of Electronic Science and Technology of China & National University of Singapore Project: <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.14423)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_The_Devil_is_in_Attention_Sharing_Improving_Complex_Non-rigid_Image_CVPR_2026_paper.html)]
[[Project](https://synps26.github.io/)] <br>

**CogniEdit: Dense Gradient Flow Optimization for Fine-Grained Image Editing** <br>
*Yan Li, Lin Liu, Xiaopeng Zhang, Wei Xue, Wenhan Luo, Yike Guo, Qi Tian.* <br>
**Image Editing** <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.13276)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Li_CogniEdit_Dense_Gradient_Flow_Optimization_for_Fine-Grained_Image_Editing_CVPR_2026_paper.html)] <br>

**SCAdapter: Content-Style Disentanglement for Diffusion Style Transfer** <br>
*Luan Thanh Trinh, Kenji Doi, Atsuki Osanai.* <br>
**Image Style Transfer**, LY Corporation <br>
WACV 2026. [[PDF](https://arxiv.org/abs/2512.12963)] <br>

**FlowDC: Flow-Based Decoupling-Decay for Complex Image Editing** <br>
*Yilei Jiang, Zhen Wang, Yanghao Wang, Jun Yu, Yueting Zhuang, Jun Xiao, Long Chen.* <br>
**Image Editing**, Zhejiang University & HKUST & Harbin Institute of Technology (Shenzhen) <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.11395)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FlowDC_Flow-Based_Decoupling-Decay_for_Complex_Image_Editing_CVPR_2026_paper.html)] <br>

**MotionEdit: Benchmarking and Learning Motion-Centric Image Editing** <br>
*Yixin Wan, Lei Ke, Wenhao Yu, Kai-Wei Chang, Dong Yu.* <br>
**Dataset / Evaluation**, Tencent AI, Seattle University of California, Los Angeles <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.10284)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Wan_MotionEdit_Benchmarking_and_Learning_Motion-Centric_Image_Editing_CVPR_2026_paper.html)]
[[Github](https://github.com/elainew728/motion-edit/)]
[[Project](https://motion-edit.github.io/)] <br>

**MagicQuill V2: Precise and Interactive Image Editing with Layered Visual Cues** <br>
*Zichen Liu, Yue Yu, Hao Ouyang, Qiuyu Wang, Shuailei Ma, Ka Leong Cheng, Wen Wang, Qingyan Bai, Yuxuan Zhang, Yanhong Zeng, Yixuan Li, Xing Zhu, Yujun Shen, Qifeng Chen.* <br>
**Image Editing**, HKUST & Ant Group & NEU & ZJU & CUHK <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2512.03046)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_MagicQuill_V2_Precise_and_Interactive_Image_Editing_with_Layered_Visual_CVPR_2026_paper.html)] <br>

**ReasonEdit: Towards Reasoning-Enhanced Image Editing Models** <br>
*Fukun Yin, Shiyu Liu, Yucheng Han, Zhibo Wang, Peng Xing, Rui Wang, Wei Cheng, Yingming Wang, Aojie Li, Zixin Yin, Pengtao Chen, Xianfang Zeng, Gang Yu, Daxin Jiang.* <br>
**Image Editing** <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2511.22625)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Yin_ReasonEdit_Towards_Reasoning-Enhanced_Image_Editing_Models_CVPR_2026_paper.html)]
[[Github](https://github.com/stepfun-ai/Step1X-Edit)] <br>

**Rethinking Garment Conditioning in Diffusion-based Virtual Try-On: Decouple, Don't Denoise** <br>
*Kihyun Na, Jinyoung Choi, Injung Kim.* <br>
**Virtual Try-On**, Advanced AI Talent Education and Research Group for Industrial Innovation, Handong Global University, Pohang 37554, Republic of Korea & Department of Artificial Intelligence, Computer and Electrical Engineering, Handong Global University, Pohang 37554, Republic of Korea <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2511.18775)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/4096)] <br>

**FIA-Edit: Frequency-Interactive Attention for Efficient and High-Fidelity Inversion-Free Text-Guided Image Editing** <br>
*Kaixiang Yang, Boyang Shen, Xin Li, Yuchen Dai, Yuxuan Luo, Yueran Ma, Wei Fang, Qiang Li, Zhiwei Wang.* <br>
**Image Editing** <br>
AAAI 2026. [[PDF](https://arxiv.org/abs/2511.12151)]
[[Github](https://github.com/kk42yy/FIA-Edit)] <br>

**OmniText: A Training-Free Generalist for Controllable Text-Image Manipulation** <br>
*Agus Gunawan, Samuel Teodoro, Yun Chen, Soo Ye Kim, Jihyong Oh, Munchurl Kim.* <br>
**Image Editing**, KAIST & Adobe Research & Chung-Ang University <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2510.24093)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9f0e11daf595e33ed9fe1d0c0069d19b-Abstract-Conference.html)]
[[Project](https://kaist-viclab.github.io/omnitext-site)] <br>

**Residual Diffusion Bridge Model for Image Restoration** <br>
*Hebaixu Wang, Jing Zhang, Haoyang Chen, Haonan Guo, Di Wang, Jiayi Ma, Bo Du.* <br>
**Image Restoration**, School of Electronic Information, Wuhan University, Wuhan, China & Zhongguancun Academy, Beijing, China & School of Computer Science, Wuhan University, Wuhan, China & State Key Laboratory of Information Engineering in Surveying, Mapping and Remote SensingWuhan University, Wuhan, China & School of Robotics, Wuhan University, Wuhan, China <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2510.23116)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Residual_Diffusion_Bridge_Model_for_Image_Restoration_CVPR_2026_paper.html)]
[[Github](https://github.com/MiliLab/RDBM)] <br>

**Coupled Diffusion Sampling for Training-Free Multi-View Image Editing** <br>
*Hadi Alzayer, Yunzhi Zhang, Chen Geng, Jia-Bin Huang, Jiajun Wu.* <br>
**Image Editing**, Stanford University & University of Maryland, College Park <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2510.14981)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Alzayer_Coupled_Diffusion_Sampling_for_Training-Free_Multi-View_Image_Editing_CVPR_2026_paper.html)]
[[Project](https://coupled-diffusion.github.io)] <br>

**Learning an Image Editing Model without Image Editing Pairs** <br>
*Nupur Kumari, Sheng-Yu Wang, Cherry Zhao, Yotam Nitzan, Yuheng Li, Krishna Kumar Singh, Richard Zhang, Eli Shechtman, Jun-Yan Zhu, Xun Huang.* <br>
**Image Editing** <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2510.14978)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b4995cbd0b7f6a1a366ee65f9c4b02ac-Abstract-Conference.html)]
[[Project](https://nupurkmr9.github.io/npedit/)] <br>

**PickStyle: Video-to-Video Style Transfer with Context-Style Adapters** <br>
*Soroush Mehraban, Vida Adeli, Jacob Rommann, Kyryl Truskovskyi, Harrison Sanborn, Babak Taati, Cole Clifford.* <br>
**Video Style Transfer**, Pickford AI University of Toronto Vector Institute <br>
ECCV 2026 Workshops. [[PDF](https://arxiv.org/abs/2510.07546)] <br>

**FreeViS: Training-free Video Stylization with Inconsistent References** <br>
*Jiacong Xu, Yiqun Mei, Ke Zhang, Vishal Patel.* <br>
**Video Style Transfer**, Johns Hopkins University & Adobe Research <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2510.01686)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1458726f6d5280ae99aee06ddbe455f3-Abstract-Conference.html)]
[[Project](https://xujiacong.github.io/FreeViS/)] <br>

**Training-Free Reward-Guided Image Editing via Trajectory Optimal Control** <br>
*Jinho Chang, Jaemin Kim, Jong Chul YE.* <br>
**Image Editing**, Graduate School of Artificial Intelligence & Korea Advanced Institute of Science and Technology & Seoul, South Korea <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2509.25845)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2c3b636b64ca1dfdae3e096e4deeaa42-Abstract-Conference.html)]
[[Github](https://github.com/jinhojsk515/ITOC)] <br>

**OmniStyle2: Learning to Stylize by Learning to Destylize** <br>
*Ye Wang, Zili Yi, Yibo Zhang, Peng Zheng, Xuping Xie, Jiang Lin, Yijun Li, Yilin Wang, Rui Ma.* <br>
**Image Style Transfer** <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2509.05970)]
[[Project](https://wangyephd.github.io/projects/DeStyle/index.html)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3668)] <br>

**Delta Rectified Flow Sampling for Text-to-Image Editing** <br>
*Gaspard Beaudouin, Minghan Li, Jaeyeon Kim, Sung-Hoon Yoon, Mengyu Wang.* <br>
**Image Editing**, Harvard AI and Robotics Lab, Harvard University & École Nationale des Ponts et Chaussées, Institut Polytechnique de Paris & Computer Science Department, Harvard University & Multimodal Intelligence and Perception Lab, DGIST & Kempner Institute for the Study of Natural and Artificial Intelligence, Harvard University <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2509.05342)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Beaudouin_Delta_Rectified_Flow_Sampling_for_Text-to-Image_Editing_CVPR_2026_paper.html)]
[[Github](https://github.com/Harvard-AI-and-Robotics-Lab/DeltaRectifiedFlowSampling)] <br>

**Efficient Image-to-Image Schrödinger Bridge for CT Field of View Extension** <br>
*Zhenhao Li, Song Ni, Long Yang, Xiaojie Yin, Haijun Yu, Jiazhou Wang, Hongbin Han, Weigang Hu, Yixing Huang.* <br>
**Medical Image Translation** <br>
IEEE Transactions on Radiation and Plasma Medical Sciences 2026. [[PDF](https://arxiv.org/abs/2508.11211)] <br>

**TweezeEdit: Consistent and Efficient Image Editing with Path Regularization** <br>
*Jianda Mao, Kaibo Wang, Yang Xiang, Kani Chen.* <br>
**Image Editing**, Department of Mathematics, The Hong Kong University of Science and Technology, Hong Kong SAR <br>
AAAI 2026. [[PDF](https://arxiv.org/abs/2508.10498)] <br>

**X2Edit: Revisiting Arbitrary-Instruction Image Editing through Self-Constructed Data and Task-Aware Representation Learning** <br>
*Jian Ma, Xujie Zhu, Zihao Pan, Qirong Peng, Xu Guo, Chen Chen, Haonan Lu.* <br>
**Image Editing** <br>
AAAI 2026. [[PDF](https://arxiv.org/abs/2508.07607)]
[[Github](https://github.com/OPPO-Mente-Lab/X2Edit)] <br>

**CycleDiff: Cycle Diffusion Models for Unpaired Image-to-image Translation** <br>
*Shilong Zou, Yuhang Huang, Renjiao Yi, Chenyang Zhu, Kai Xu.* <br>
**Base I2I Translation**, National University of Defense Technology & Fudan University & Xiangjiang Laboratory & Chinese Academy of Sciences <br>
IEEE TIP 2026. [[PDF](https://arxiv.org/abs/2508.06625)]
[[Project](https://zoushilong1024.github.io/CycleDiff/)] <br>

**UniEdit-I: Training-free Image Editing for Unified VLM via Iterative Understanding, Editing and Verifying** <br>
*Chengyu Bai, Jintao Chen, Xiang Bai, Yilong Chen, Qi She, Ming Lu, Shanghang Zhang.* <br>
**Image Editing** <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2508.03142)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Bai_UniEdit-I_Training-free_Image_Editing_for_Unified_VLM_via_Iterative_Understanding_CVPR_2026_paper.html)] <br>

**CoCoLIT: ControlNet-Conditioned Latent Image Translation for MRI to Amyloid PET Synthesis** <br>
*Alec Sargood, Lemuel Puglisi, James H. Cole, Neil P. Oxtoby, Daniele Ravì, Daniel C. Alexander.* <br>
**Medical Image Translation** <br>
AAAI 2026. [[PDF](https://arxiv.org/abs/2508.01292)]
[[Github](https://github.com/brAIn-science/CoCoLIT)] <br>

**Reasoning to Edit: Hypothetical Instruction-Based Image Editing with Visual Reasoning** <br>
*Qingdong He, Xueqin Chen, Chaoyi Wang, Yanjie Pan, Xiaobin Hu, Zhenye Gan, Yabiao Wang, Chengjie Wang, Xiangtai Li, Jiangning Zhang.* <br>
**Image Editing**, Tencent Youtu Lab, China & Sichuan University, China & University of the Chinese Academy of Sciences, China & Fudan University, China & National University of Singapore, Singapore & Nanyang Technological University, Singapore & Zhejiang University, China <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2507.01908)]
[[Github](https://github.com/hithqd/ReasonBrain)] <br>

**OmniGen2: Towards Instruction-Aligned Multimodal Generation** <br>
*Chenyuan Wu, Jiahao Wang, Pengfei Zheng, Ruiran Yan, Shitao Xiao, Xin Luo, Yueze Wang, Wanli Li, Xiyan Jiang, Yexin Liu, Junjie Zhou, Ziyi Xia, Ze Liu, Chaofan Li, Haoge Deng, Kun Luo, Bo Zhang, Jiajun Zhang, Dong Liu, Defu Lian, Xinlong Wang, Zhongyuan Wang, Tiejun Huang, Zheng Liu.* <br>
**Image Editing**, Beijing Academy of Artificial Intelligence & University of Science and Technology of China & Zhejiang University & Institute of Automation, Chinese Academy of Sciences <br>
CVPR 2026. [[PDF](https://arxiv.org/abs/2506.18871)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_OmniGen2_Towards_Instruction-Aligned_Multimodal_Generation_CVPR_2026_paper.html)]
[[Project](https://vectorspacelab.github.io/OmniGen2)]
[[Github](https://github.com/VectorSpaceLab/OmniGen2)] <br>

**VINCIE: Unlocking In-context Image Editing from Video** <br>
*Leigang Qu, Feng Cheng, Ziyan Yang, Qi Zhao, Shanchuan Lin, Yichun Shi, Yicong Li, Wenjie Wang, Tat-Seng Chua, Lu Jiang.* <br>
**Image Editing**, National University of Singapore ByteDance Seed <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2506.10941)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/baf0fab890edc9dce805d7c518058712-Abstract-Conference.html)]
[[Project](https://vincie2025.github.io/)] <br>

**FlowAlign: Trajectory-Regularized, Inversion-Free Flow-based Image Editing** <br>
*Jeongsol Kim, Yeobin Hong, Jonghyun Park, Jong Chul YE.* <br>
**Image Editing**, KAIST <br>
ICLR 2026. [[PDF](https://arxiv.org/abs/2505.23145)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c613667b7f11fbf478293266a156aabe-Abstract-Conference.html)] <br>

**SAEdit: Token-level control for continuous image editing via Sparse AutoEncoder** <br>
*Ronen Kamenetsky, Sara Dorfman, Daniel Garibi, Roni Paiss, Or Patashnik, Daniel Cohen-Or.* <br>
**Image Editing**, Tel Aviv University & Google DeepMind <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2510.05081)]
[[Project](https://ronen94.github.io/SAEdit/)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3936)] <br>

**Query-Kontext: An Unified Multimodal Model for Image Generation and Editing** <br>
*Yuxin Song, Wenkai Dong, Shizun Wang, Qi Zhang, Song Xue, Tao Yuan, Hu Yang, Haocheng Feng, Hang Zhou, Xinyan Xiao, Jingdong Wang.* <br>
**Image Editing**, Baidu VIS & National University of Singapore <br>
ECCV 2026. [[PDF](https://arxiv.org/abs/2509.26641)]
[[Conference](https://eccv.ecva.net/virtual/2026/poster/3482)] <br>

**Amortized Guidance for Image Inpainting with Pretrained Diffusion Models** <br>
*Yilie Huang, Xun Yu Zhou.* <br>
**Image Inpainting**, Columbia University <br>
NeurIPS 2026 (accepted). [[PDF](https://arxiv.org/abs/2605.13010)]
[[Conference](https://neurips.cc/virtual/2026/poster/152907)] <br>

**Improving Diffusion Posterior Samplers with Lagged Temporal Corrections for Image Restoration** <br>
*Davide Evangelista, Elena Morotti, Francesco Pivi, Maurizio Gabbrielli.* <br>
**Image Restoration**, University of Bologna <br>
NeurIPS 2026 (accepted). [[PDF](https://arxiv.org/abs/2605.12573)]
[[Conference](https://neurips.cc/virtual/2026/poster/151348)] <br>

**RSEdit: Text-Guided Image Editing for Remote Sensing** <br>
*Zhenyuan Chen, Zechuan Zhang, Feng Zhang.* <br>
**Image Editing**, Zhejiang University <br>
IEEE Geoscience and Remote Sensing Letters 2026. [[PDF](https://arxiv.org/abs/2603.13708)]
[[DOI](https://doi.org/10.1109/LGRS.2026.3695484)]
[[GitHub](https://github.com/Bili-Sakura/RSEdit-Preview)] <br>

**EarthBridge: A Solution for 4th Multi-modal Aerial View Image Challenge Translation Track** <br>
*Zhenyuan Chen, Yuanshen Guan, Feng Zhang.* <br>
**Cross-modal Image Translation**, Zhejiang University & University of Science and Technology of China <br>
CVPR Workshops (PBVS) 2026. [[Proceedings](https://openaccess.thecvf.com/content/CVPR2026W/PBVS/html/Chen_EarthBridge_A_Solution_for_4th_Multi-modal_Aerial_View_Image_Challenge_CVPRW_2026_paper.html)]
[[PDF](https://arxiv.org/abs/2603.06753)]
[[GitHub](https://github.com/Bili-Sakura/EarthBridge-Preview)] <br>

**Are Image-to-Video Models Good Zero-Shot Image Editors?** <br>
*Zechuan Zhang, Zhenyuan Chen, Zongxin Yang, Yi Yang.* <br>
**Image Editing**, Zhejiang University & Harvard University <br>
CVPR 2026. [[Proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Are_Image-to-Video_Models_Good_Zero-Shot_Image_Editors_CVPR_2026_paper.html)]
[[PDF](https://arxiv.org/abs/2511.19435)] <br>

**Training-Free Text-Guided Color Editing with Multi-Modal Diffusion Transformer** <br>
*Zixin Yin, Xili Dai, Ling-Hao Chen, Deyu Zhou, Jianan Wang, Duomin Wang, Gang Yu, Lionel M. Ni, Lei Zhang, Heung-Yeung Shum.* <br>
**Image Editing / Video Editing**, HKUST & International Digital Economy Academy & HKUST (Guangzhou) & Tsinghua University & Astribot & StepFun <br>
ICLR 2026. [[PDF](https://openreview.net/pdf?id=N1DfzTVuUY)] [[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/59f278de1619bdb6b53fd04e8e0976e0-Abstract-Conference.html)] [[Project](https://zxyin.github.io/ColorCtrl/)] [[GitHub](https://github.com/zxYin/ColorCtrl_Code)] <br>

**LiteVSR: Lightweight Adaptation of Frozen Diffusion Transformers for Video Super-Resolution** <br>
*Yu Cao, Ziquan Liu, Zhensong Zhang, Jiankang Deng, Shaogang Gong, Jifei Song.* <br>
**Video Super-Resolution**, Queen Mary University of London & Huawei Darwin Research Center & Imperial College London <br>
ICML 2026. [[PDF](https://arxiv.org/abs/2606.09250)] [[Proceedings](https://proceedings.mlr.press/v306/cao26n.html)] [[Project](https://yucao16.github.io/LiteVSR/)] <br>

**Z-STAR+: A Zero-Shot Style Transfer Method Adjusting Style Distribution** <br>
*Yingying Deng, Xiangyu He, Fan Tang, Weiming Dong.* <br>
**Image Style Transfer**, Chinese Academy of Sciences <br>
Computational Visual Media 2026. [[PDF](https://arxiv.org/abs/2411.19231)]
[[Journal](https://doi.org/10.26599/cvm.2025.9450507)] <br>

**ArtCrafter: Text-Image Aligning Artistic Attribute Transfer via Embedding Reframing** <br>
*Nisha Huang, Kaer Huang, Yifan Pu, Jiangshan Wang, Jie Guo, Yiqiang Yan, Xiu Li, Tong-Yee Lee.* <br>
**Image Style Transfer**, Tsinghua University & Peng Cheng Laboratory & Lenovo Research <br>
IEEE Transactions on Visualization and Computer Graphics 2026. [[PDF](https://arxiv.org/abs/2501.02064)]
[[Journal](https://doi.org/10.1109/tvcg.2025.3647628)] <br>

**Learned Universal Interoperable Virtual Try-ON** <br>
*Cong Cao, Xianhang Cheng, Jingyuan Liu, Yujian Zheng, Zhenhui Lin, Ren Li, Meriem Chkir, Hao Li.* <br>
**Virtual Try-On**, MBZUAI, Abu Dhabi, United Arab Emirates & The University of Tokyo, Tokyo, Japan & SUSTech, China & Pinscreen, USA & MBZUAI, United Arab Emirates <br>
ACM Transactions on Graphics 2026. [[PDF](https://arxiv.org/abs/2509.05030)]
[[Project](https://cao-cong0.github.io/LUIVITON-Learned-Universal-Interoperable-VIrtual-Try-ON/)]
[[Journal](https://doi.org/10.1145/3811307)] <br>

**Group Relative Attention Guidance for Image Editing** <br>
*Xuanpu Zhang, Xuesong Niu, Ruidong Chen, Dan Song, Jianhao Zeng, Penghui Du, Haoxiang Cao, Kai Wu, An-an Liu.* <br>
**Image Editing**, Tianjin University & Kolors Team, Kuaishou Technology <br>
CVPR 2026 Findings. [[PDF](https://arxiv.org/abs/2510.24657)]
[[Github](https://github.com/little-misfit/GRAG-Image-Editing)]
[[Project](https://little-misfit.github.io/GRAG-Image-Editing/)]
[[Proceedings](https://doi.org/10.1109/cvprf71909.2026.00372)] <br>

**OT-ALD: Aligning Latent Distributions with Optimal Transport for Accelerated Image-to-Image Translation** <br>
*Zhanpeng Wang, Shuting Cao, Yuhang Lu, Yuhan Li, Na Lei, Zhongxuan Luo.* <br>
**Base I2I Translation** <br>
AAAI 2026. [[PDF](https://arxiv.org/abs/2511.11162)]
[[Proceedings](https://doi.org/10.1609/aaai.v40i31.39886)] <br>

**Inversion-Free Style Transfer with Dual Rectified Flows** <br>
*Yingying Deng, Xiangyu He, Fan Tang, Weiming Dong, Xucheng Yin.* <br>
**Image Style Transfer** <br>
IEEE Transactions on Image Processing 2026. [[PDF](https://arxiv.org/abs/2511.20986)]
[[Github](https://github.com/HolmesShuan/Inversion-Free-Style-Transfer-with-Dual-Rectified-Flows)]
[[Journal](https://doi.org/10.1109/tip.2026.3752226)] <br>

**NumeriKontrol: Adding Numeric Control to Diffusion Transformers for Instruction-based Image Editing** <br>
*Zhenyu Xu, Xiaoqi Shen, Haotian Nan, Xinyu Zhang.* <br>
**Image Editing**, East China Normal University & South China University of Technology <br>
CVPR 2026 Findings. [[PDF](https://arxiv.org/abs/2511.23105)]
[[Proceedings](https://doi.org/10.1109/cvprf71909.2026.00423)] <br>

**Zero-Shot Video Translation and Editing with Frame Spatial-Temporal Correspondence** <br>
*Shuai Yang, Junxin Lin, Yifan Zhou, Ziwei Liu, Chen Change Loy.* <br>
**Video Style Transfer** <br>
IEEE Transactions on Pattern Analysis and Machine Intelligence 2026. [[PDF](https://arxiv.org/abs/2512.03905)]
[[Github](https://github.com/Sunnycookies/FRESCO-v2)]
[[Project](https://williamyang1991.github.io/projects/FRESCOv2/)]
[[Journal](https://doi.org/10.1109/tpami.2026.3740757)] <br>

**MIRA: Multimodal Iterative Reasoning Agent for Image Editing** <br>
*Ziyun Zeng, Hang Hua, Jiebo Luo.* <br>
**Image Editing**, University of Rochester & MIT-IBM Watson AI Lab <br>
CVPR 2026 Findings. [[PDF](https://arxiv.org/abs/2511.21087)]
[[Proceedings](https://doi.org/10.1109/cvprf71909.2026.00916)] <br>

**A Unified and Fast-Sampling Diffusion Bridge Framework via Stochastic Optimal Control** <br>
*Mokai Pan, Kaizhen Zhu, Yuexin Ma, Yanwei Fu, Jingyi Yu, Jingya Wang, Ye Shi.* <br>
**Base I2I Translation**, ShanghaiTech University & Fudan University <br>
IEEE Transactions on Pattern Analysis and Machine Intelligence 2026. [[PDF](https://arxiv.org/abs/2505.21528)]
[[Github](https://github.com/2769433owo/UniDB-plusplus)]
[[Journal](https://doi.org/10.1109/tpami.2026.3710696)] <br>

**PQDAST: Depth-Aware Arbitrary Style Transfer for Games via Perceptual Quality-Guided Distillation** <br>
*Eleftherios Ioannou, Steve Maddock.* <br>
**Image Style Transfer**, The University of Sheffield <br>
IEEE Transactions on Games 2026. [[PDF](https://arxiv.org/abs/2502.16996)]
[[Journal](https://doi.org/10.1109/tg.2026.3660906)] <br>

**Beyond Simple Edits: X-Planner for Complex Instruction-Based Image Editing** <br>
*Chun-Hsiao Yeh, Yilin Wang, Nanxuan Zhao, Richard Zhang, Yuheng Li, Yi Ma, Krishna Kumar Singh.* <br>
**Image Editing**, UC Berkeley & Adobe & HKU <br>
AAAI 2026. [[PDF](https://arxiv.org/abs/2507.05259)]
[[Project](https://danielchyeh.github.io/x-planner/)]
[[Proceedings](https://ojs.aaai.org/index.php/AAAI/article/view/38187)] <br>

**Unpaired Volumetric Harmonization of Brain MRI with Conditional Latent Diffusion** <br>
*Mengqi Wu, Minhui Yu, Shuaiming Jing, Pew-Thian Yap, Zhengwu Zhang, Mingxia Liu.* <br>
**Medical Image Translation**, University of North Carolina <br>
Medical Image Analysis 2026. [[PDF](https://arxiv.org/abs/2408.09315)]
[[Github](https://github.com/MW1798/HCLD)]
[[Journal](https://doi.org/10.1016/j.media.2025.103849)] <br>

**Inverse-and-Edit: Simple and Effective Framework for Fast Image Editing** <br>
*Ilia Beletskii, Andrey Kuznetsov, Aibek Alanov.* <br>
**Image Editing**, HSE University, AIRI & AIRI, Sber, Innopolis <br>
BMVC 2026. [[PDF](https://arxiv.org/abs/2506.19103)]
[[Github](https://github.com/ControlGenAI/Inverse-and-Edit)]
[[Proceedings](https://bmvc2026.bmva.org/proceedings/papers/paper_01303/)] <br>

**FastEdit: fast text-guided single-image editing via semantic-aware diffusion fine-tuning** <br>
*Zhi Chen, Zecheng Zhao, Yadan Luo, Yan Li, Xiaohui Tao, Zi Huang.* <br>
**Image Editing**, University of Southern Queensland & University of Queensland <br>
Pattern Recognition 2026. [[PDF](https://arxiv.org/abs/2408.03355)]
[[Journal](https://doi.org/10.1016/j.patcog.2025.112583)] <br>

**Collaborative learning for unsupervised multimodal image registration: Integrating self-supervision and MIM-guided diffusion-based image translation** <br>
*Xiaochen Wei, Weiwei Guo, Wenxian Yu.* <br>
**SAR Image Translation**, Shanghai Jiao Tong University & Tongji University <br>
Information Fusion 2026. [[PDF](https://arxiv.org/abs/2505.22000)]
[[Journal](https://doi.org/10.1016/j.inffus.2025.103813)] <br>

**SceneTextStylizer: a training-free diffusion framework for scene text style transfer** <br>
*Honghui Yuan, Keiji Yanai.* <br>
**Image Style Transfer**, The University of Electro-Communications & Tokyo <br>
Multimedia Systems 2026. [[PDF](https://arxiv.org/abs/2510.10910)]
[[Journal](https://doi.org/10.1007/s00530-026-02346-2)] <br>

**TDiR: Transformer based Diffusion for Image Restoration Tasks** <br>
*Abbas Anwar, Ibrahim Radwan, Ali Arshad Nasir, Mudassir Masood, Saeed Anwar.* <br>
**Image Restoration**, University of Technology Nowshera & National University of Computer and Emerging Sciences & University of Canberra & King Fahd University of Petroleum and Minerals & University of Western Australia <br>
ACCV 2026. [[PDF](https://arxiv.org/abs/2506.20302)]
[[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Anwar_TDiR_Transformer_based_Diffusion_for_Image_Restoration_Tasks_ACCV_2026_paper.html)] <br>

**Self-Distilled Diffusion for Super-Resolution** <br>
*JoonKyu Park, Kyoung Mu Lee.* <br>
**Image Super-Resolution** <br>
ACCV 2026. [[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Park_Self-Distilled_Diffusion_for_Super-Resolution_ACCV_2026_paper.html)] <br>

**Noise-Free One-Step LoRA for Task-Driven Image Restoration with Diffusion Priors** <br>
*Jaeha Kim, Kyoung Mu Lee.* <br>
**Image Restoration**, Seoul National University <br>
ACCV 2026. [[PDF](https://arxiv.org/abs/2607.25390)]
[[Github](https://github.com/JaehaKim97/NOLA-IR)]
[[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Kim_Noise-Free_One-Step_LoRA_for_Task-Driven_Image_Restoration_with_Diffusion_Priors_ACCV_2026_paper.html)] <br>

**Dynamics-Inspired Diffusion for Foreground-Preserving Document Background Editing** <br>
*Taewon Kang, Yu Shen, Ming C. Lin.* <br>
**Image Editing**, University of Maryland, College Park & Adobe Research <br>
ACCV 2026. [[PDF](https://arxiv.org/abs/2601.21857)]
[[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Kang_Dynamics-Inspired_Diffusion_for_Foreground-Preserving_Document_Background_Editing_ACCV_2026_paper.html)] <br>

**DA-CoLoR: Scalable Text-Guided Long-Video Colorization with Dual Attention and Video Diffusion** <br>
*Rintaro Kimura, Keiji Yanai.* <br>
**Image Colorization**, The University of Electro-Communications <br>
ACCV 2026. [[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Kimura_DA-CoLoR_Scalable_Text-Guided_Long-Video_Colorization_with_Dual_Attention_and_Video_ACCV_2026_paper.html)] <br>

**CleanEdit: Decoupling Editing and Preservation in Rectified Flow via Clean Estimates** <br>
*Zijian Wu, Jinjia Zhou.* <br>
**Image Editing** <br>
ACCV 2026. [[Proceedings](https://openaccess.thecvf.com/content/ACCV2026/html/Wu_CleanEdit_Decoupling_Editing_and_Preservation_in_Rectified_Flow_via_Clean_ACCV_2026_paper.html)] <br>

**Improved Diffusion-based Image Colorization via Piggybacked Models** <br>
*Hanyuan Liu, Jinbo Xing, Minshan Xie, Chengze Li, Tien-Tsin Wong.* <br>
**Image Colorization**, The Chinese University of Hong Kong & Caritas Institute of Higher Education <br>
CVPR 2026 HiGen Workshop. [[PDF](https://arxiv.org/pdf/2304.11105)]
[[Project](https://piggyback-color.github.io)]
[[Github](https://github.com/hyliu/piggyback-color)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2026W/HiGen/html/Liu_Improved_Diffusion-based_Image_Colorization_via_Piggybacked_Models_CVPRW_2026_paper.html)] <br>

**Shape-Aware Diffusion for Nighttime Human Shadow Removal** <br>
*Zhihao Ma, Weiliang Meng, Xixi Zhao, Rongtao Xu, Longyu Jiang.* <br>
**Image Restoration**, Southeast University & Institute of Automation, Chinese Academy of Sciences & University of Chinese Academy of Sciences & Mohamed bin Zayed University of Artificial Intelligence <br>
SIGGRAPH Asia 2026 Technical Communications. [[Proceedings](https://doi.org/10.1145/3829339.3847816)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=tcom_121&sess=sess198)] <br>

**SegRender: Precise Control of Product Component and Material Inpainting in Diffusion Models via Interactive Segmentation** <br>
*Shuyue Feng, Yufan Zhang, Xinyu Li, Cedric Caremel, Yoshihiro Kawahara.* <br>
**Image Inpainting**, The University of Tokyo & Zhejiang University <br>
SIGGRAPH Asia 2026 Posters. [[Proceedings](https://doi.org/10.1145/3829333.3847878)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=pos_149&sess=sess170)] <br>

**Geometry-Guided Latent Diffusion for Localized 2D Surface Carving** <br>
*Jung Yang, Dong-Yi Wu, Sheng-Yi Yao, Wei Chen, Thi-Ngoc-Hanh Le, Tong-Yee Lee.* <br>
**Image Editing**, National Cheng Kung University & International University, VNU-HCM <br>
SIGGRAPH Asia 2026 Posters. [[Proceedings](https://doi.org/10.1145/3829333.3847894)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=pos_189&sess=sess170)] <br>

**CubeCanvas: In-VR Sketch-Conditioned 360° Panorama Generation via Six-Face Diffusion Refinement** <br>
*Haerim Jung, JongWeon Lee, Sujin Lee.* <br>
**Sketch-to-Image Translation**, Sejong University <br>
SIGGRAPH Asia 2026 Posters. [[Proceedings](https://doi.org/10.1145/3829333.3847936)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=pos_281&sess=sess170)] <br>

**Measuring Color Consistency in Manga Colorization** <br>
*Mikhail Nikolaev, Maksim Golyadkin, Ilya Makarov.* <br>
**Image Colorization / Evaluation**, MIRIAI & AXXXX & National Research Nuclear University MEPhI & Ural Federal University <br>
SIGGRAPH Asia 2026 Posters. [[Proceedings](https://doi.org/10.1145/3829333.3847965)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=pos_351&sess=sess170)] <br>

**Do Video VAEs Preserve Controlled Edits? Why Reconstruction Fidelity Is Not Enough** <br>
*Auzaei Saffiey, Athirah Zaini, Allan Fowler.* <br>
**Video Editing / Evaluation**, Fisher & Paykel Appliances Limited & University of Auckland <br>
SIGGRAPH Asia 2026 Posters. [[Proceedings](https://doi.org/10.1145/3829333.3847981)]
[[Conference](https://sa2026.conference-schedule.org/presentation/?id=pos_390&sess=sess170)] <br>

**SOYO: A Tuning-Free Approach for Video Style Morphing via Style-Adaptive Interpolation in Diffusion Models** <br>
*Haoyu Zheng, Qifan Yu, Binghe Yu, Yang Dai, Wenqiao Zhang, Juncheng Li, Siliang Tang, Yueting Zhuang.* <br>
**Video Style Transfer**, Zhejiang University <br>
ICME 2026. [[PDF](https://arxiv.org/abs/2503.06998)]
[[Proceedings](https://doi.org/10.1109/ICME66108.2026.11790548)] <br>

**EfficientVITON: an efficient virtual try-on model using an optimized diffusion process** <br>
*Mariam Ayman, Mostafa Kotb, Ahmed Rashed, Ashrakat Saeed, Abdelrahman Said, Ahmed Fares.* <br>
**Virtual Try-On**, Egypt-Japan University of Science and Technology & Benha University <br>
Scientific Reports 2026. [[PDF](https://arxiv.org/abs/2501.11776)]
[[Journal](https://doi.org/10.1038/s41598-026-76142-3)] <br>

[Browse all papers →](papers/2026.md)

## 2025

**Trustworthy Image Super-Resolution via Generative Pseudoinverse** <br>
*Andreas Floros, Seyed-Mohsen Moosavi-Dezfooli, Pier Luigi Dragotti.* <br>
**Image Super-Resolution**, Imperial College London & Apple <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.12375)] <br>

**HaineiFRDM: Structure-Preserving Diffusion for Film Restoration under Fast Motion and Diverse Defects** <br>
*Rongji Xun, Junjie Yuan, Zhongjie Wang.* <br>
**Video Restoration**, Tongji University & Shanghai Film Restoration Laboratory <br>
arXiv 2025 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2512.24946)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**IE2Video: Adapting Pretrained Diffusion Models for Event-Based Video Reconstruction** <br>
*Dmitrii Torbunov, Yi Huang, Onur Okuducu, Odera Dim, Rebecca Coles, Yonggang Cui, Yihui Ren.* <br>
**Event-to-Video Reconstruction**, Brookhaven National Laboratory <br>
arXiv 2025 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2512.05240)] [[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**ShoeFit: A New Dataset and Dual-image-stream DiT Framework for Virtual Footwear Try-On** <br>
*Yuhan Li, Zhiyu Jin, Yifan Tong, Wenxiang Shang, Benlei Cui, Xuanhong Chen, Ran Lin, Bingbing Ni.* <br>
**Virtual Try-On**, Alibaba Group & Shanghai Jiao Tong University <br>
NeurIPS 2025. [[Paper](https://papers.neurips.cc/paper_files/paper/2025/hash/2e9f9cde1b709281a06dd14f679e4c51-Abstract-Conference.html)]
[[arXiv](https://arxiv.org/abs/2610.18325)]
[[Project](https://colorful-liyu.github.io/ShoeFit/)] <br>

**QK-Edit: Revisiting Attention-based Injection in MM-DiT for Image and Video Editing** <br>
*Tiancheng Shen, Zilong Huang, Xiangtai Li, Zhijie Lin, Jiyang Liu, Yitong Wang, Jiashi Feng, Ming-Hsuan Yang, Jun Hao Liew.* <br>
**Image Editing**, UC Merced & ByteDance Seed & ByteDance Intelligent Creation & CUHK <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2610.17829)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Shen_QK-Edit_Revisiting_Attention-based_Injection_in_MM-DiT_for_Image_and_Video_ICCV_2025_paper.html)] <br>

**Instruction-based Image Editing with Planning, Reasoning, and Generation** <br>
*Liya Ji, Chenyang Qi, Qifeng Chen.* <br>
**Image Editing**, HKUST <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2602.22624)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Ji_Instruction-based_Image_Editing_with_Planning_Reasoning_and_Generation_ICCV_2025_paper.html)] <br>

**Deterministic Image-to-Image Translation via Denoising Brownian Bridge Models with Dual Approximators** <br>
*Bohan Xiao, Peiyong Wang, Qisheng He, Ming Dong.* <br>
**Base I2I Translation** <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2512.23463)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Xiao_Deterministic_Image-to-Image_Translation_via_Denoising_Brownian_Bridge_Models_with_Dual_CVPR_2025_paper.html)]
[[Github](https://github.com/bohan95/dual-app-bridge)] <br>

**Multi-Attribute guided Thermal Face Image Translation based on Latent Diffusion Model** <br>
*Mingshu Cai, Osamu Yoshie, Yuya Ieiri.* <br>
**Infrared Image Translation**, Graduate School of Information, Production and Systems, Waseda University & Kitakyushu, Fukuoka, Japan <br>
IJCB 2025. [[PDF](https://arxiv.org/abs/2512.21032)] <br>

**Plasticine: A Traceable Diffusion Model for Medical Image Translation** <br>
*Tianyang Zhang, Xinxing Cheng, Jun Cheng, Shaoming Zheng, He Zhao, Huazhu Fu, Alejandro F Frangi, Jiang Liu, Jinming Duan.* <br>
**Medical Image Translation** <br>
IEEE Transactions on Artificial Intelligence 2026. [[PDF](https://arxiv.org/abs/2512.18455)]
[[Journal](https://doi.org/10.1109/TAI.2025.3647595)] <br>

**ContextDrag: Precise Drag-Based Image Editing via Context-Preserving Token Injection and Position-Aligned Attention** <br>
*Huiguo He, Pengyu Yan, Ziqi Yi, Weizhi Zhong, Zheng Liu, Yejun Tang, Huan Yang, Guanbin Li, Lianwen Jin.* <br>
**Image Editing**, Huiguo He, Pengyu Yan, Ziqi Yi, and Lianwen Jin are with the School of Electronic and Information Engineering, South China University of Technology, Guangzhou, China ( & Zheng Liu, Yejun Tang, and Huan Yang are with KlingAI Research, Kuaishou Technology, Beijing, China ( & Weizhi Zhong is with The University of Hong Kong, Hong Kong, China & Guanbin Li is with Shenzhen Loop Area Institute, Shenzhen, China <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2512.08477)] <br>

**DirectDrag: High-Fidelity, Mask-Free, Prompt-Free Drag-based Image Editing via Readout-Guided Feature Alignment** <br>
*Sheng-Hao Liao, Shang-Fu Chen, Tai-Ming Huang, Wen-Huang Cheng, Kai-Lung Hua.* <br>
**Image Editing**, National Taiwan University of Science and Technology & National Taiwan University & Microsoft Taiwan <br>
WACV 2026. [[PDF](https://arxiv.org/abs/2512.03981)]
[[Proceedings](https://openaccess.thecvf.com/content/WACV2026/html/Liao_DirectDrag_High-Fidelity_Mask-Free_Prompt-Free_Drag-based_Image_Editing_via_Readout-Guided_Feature_WACV_2026_paper.html)]
[[Project](https://frakw.github.io/DirectDrag/)]
[[Github](https://github.com/frakw/DirectDrag)] <br>

**Prompt-based Consistent Video Colorization** <br>
*Silvia Dani, Tiberio Uricchio, Lorenzo Seidenari.* <br>
**Image Colorization**, University of Firenze, Italy & University of Pisa, Italy <br>
ICIAP 2025. [[PDF](https://arxiv.org/abs/2511.22330)]
[[Proceedings](https://doi.org/10.1007/978-3-032-10185-3_43)] <br>

**TReFT: Taming Rectified Flow Models For One-Step Image Translation** <br>
*Shengqian Li, Ming Gao, Yi Liu, Zuzeng Lin, Feng Wang, Feng Dai.* <br>
**Base I2I Translation**, University of Chinese Academy of Sciences, Beijing, China & Institute of Computing Technology, Chinese Academy of Sciences, Beijing, China & CreateAI, Beijing, China & Beihang University, Beijing, China & Tianjin University, Tianjin, China <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2511.20307)] <br>

**Video4Edit: Viewing Image Editing as a Degenerate Temporal Process** <br>
*Xiaofan Li, Yanpeng Sun, Chenming Wu, Fan Duan, YuAn Wang, Weihao Bo, Yumeng Zhang, Dingkang Liang.* <br>
**Image Editing**, Baidu Inc <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2511.18131)] <br>

**Transfer the Style, Not the Semantics: Mitigating Semantic Leakage in Image-Guided Stylization** <br>
*Haojun Tang, Qiwei Lin, Tongda Xu, Wenda Zhao, Yian Zhao, Yu Zhang, Lida Huang, Yan Wang.* <br>
**Image Style Transfer**, Tsinghua University & Dalian University of Technology & Beijing Institute of Radio Measurement & Peking University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2511.06365)]
[[Project](https://xinr-tang.github.io/SuRe-homepage/)] <br>

**Personalized Image Editing in Text-to-Image Diffusion Models via Collaborative Direct Preference Optimization** <br>
*Connor Dunlop, Matthew Zheng, Kavana Venkatesh, Pinar Yanardag.* <br>
**Image Editing**, Virginia Tech, Blacksburg, VA <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2511.05616)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/f503d55f1b711673591c88e943c59695-Abstract-Conference.html)]
[[Project](http://personalized-editing.github.io)] <br>

**Fractional Diffusion Bridge Models** <br>
*Gabriel Nobis, Maximilian Springenberg, Arina Belova, Rembert Daems, Christoph Knochenhauer, Manfred Opper, Tolga Birdal, Wojciech Samek.* <br>
**Base I2I Translation** <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2511.01795)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/a66caa1703fe34705a4368c3014c1966-Abstract-Conference.html)] <br>

**Understanding the Implicit User Intention via Reasoning with Large Language Model for Image Editing** <br>
*Yijia Wang, Yiqing Shen, Weiming Chen, Zhihai He.* <br>
**Image Editing**, Southern University of Science and Technology, Shenzhen, China & Johns Hopkins University, Baltimore, USA & Pengcheng Laboratory, Shenzhen, China <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2510.27335)]
[[Github](https://github.com/Jia-shao/Reasoning-Editing)] <br>

**SplitFlow: Flow Decomposition for Inversion-Free Text-to-Image Editing** <br>
*Sung-Hoon Yoon, Minghan Li, Gaspard Beaudouin, Congcong Wen, Muhammad Rafay Azhar, Mengyu Wang.* <br>
**Image Editing**, École des Ponts, Institut Polytechnique de Paris & Harvard AI and Robotics Lab, Harvard University & New York University Abu Dhabi & Kempner Institute for the Study of Natural and Artificial Intelligence, Harvard University <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2510.25970)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/e124f1547f7ac87e33d348b827d4291b-Abstract-Conference.html)]
[[Github](https://github.com/Harvard-AI-and-Robotics-Lab/SplitFlow)] <br>

**LGCC: Enhancing Flow Matching Based Text-Guided Image Editing with Local Gaussian Coupling and Context Consistency** <br>
*Fangbing Liu, Pengfei Duan, Wen Li, Yi He.* <br>
**Image Editing** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2511.01894)] <br>

**Towards General Modality Translation with Contrastive and Predictive Latent Diffusion Bridge** <br>
*Nimrod Berman, Omkar Joglekar, Eitan Kosman, Dotan Di Castro, Omri Azencot.* <br>
**Base I2I Translation**, Bosch AI Center & Ben-Gurion University of the Negev & Technical University of Munich <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2510.20819)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/d5470483dd38f71f7bd9e68ce1b94145-Abstract-Conference.html)] <br>

**Uniworld-V2: Reinforce Image Editing with Diffusion Negative-aware Finetuning and MLLM Implicit Feedback** <br>
*Zongjian Li, Zheyuan Liu, Qihui Zhang, Bin Lin, Feize Wu, Shenghai Yuan, Zhiyuan Yan, Yang Ye, Wangbo Yu, Yuwei Niu, Shaodong Wang, Xinhua Cheng, Li Yuan.* <br>
**Image Editing** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2510.16888)]
[[Github](https://github.com/PKU-YuanGroup/Uniworld)]
[[Model](https://huggingface.co/collections/chestnutlzj/edit-r1-68dc3ecce74f5d37314d59f4)] <br>

**Diffusion bridge networks simulate clinical-grade PET from MRI for dementia diagnostics: a retrospective cohort study** <br>
*Yitong Li, Ralph Buchert, Benita Schmitz-Koep, Timo Grimmer, Björn Ommer, Dennis M. Hedderich, Igor Yakushev, Christian Wachinger, Alzheimer’s Disease Neuroimaging Initiative, Japanese Alzheimer’s Disease Neuroimaging Initiative.* <br>
**Medical Image Translation**, Lab for AI in Medical Imaging, Institute for Diagnostic and Interventional Radiology, School of Medicine and Health, Technical University of Munich (TUM), Munich, 81675, Germany & Munich Center for Machine Learning (MCML), Munich, Germany & Department of Nuclear Medicine, University Medical Center Hamburg-Eppendorf, Hamburg, 20246, Germany & Department of Neuroradiology, TUM University Hospital, School of Medicine and Health, Munich, 81675, Germany & Department of Neurology, TUM University Hospital, School of Medicine and Health, Munich, 81675, Germany & CompVis, Ludwig-Maximilians-University Munich (LMU), Munich, 80539, Germany & Department of Nuclear Medicine, TUM University Hospital, School of Medicine and Health, Munich, 81675, Germany <br>
The Lancet Medical Imaging & Theranostics 2026 (online). [[PDF](https://arxiv.org/abs/2510.15556)]
[[Journal](https://doi.org/10.1016/j.lanmit.2026.100021)]
[[Github](https://github.com/Yiiitong/SiM2P)] <br>

**Healthy Counterfactual Generation with Denoising Diffusion Bridge Models** <br>
*Ana Lawry Aguila, Marina Crespo Aguirre, Peirong Liu, Juan Eugenio Iglesias.* <br>
**Medical Image Translation**, Athinoula A. Martinos Center for Biomedical ImagingMassachusetts General Hospital and Harvard Medical School, Boston, USA & ETH Zurich, Zurich, Switzerland & Computer Science & Artificial Intelligence LabMassachusetts Institute of Technology, Boston, USA & Hawkes Institute, University College London, London, UK <br>
ISBI 2026. [[PDF](https://arxiv.org/abs/2510.13684)]
[[Proceedings](https://doi.org/10.1109/ISBI61048.2026.11515608)] <br>

**InstructUDrag: Joint Text Instructions and Object Dragging for Interactive Image Editing** <br>
*Haoran Yu, Yi Shi.* <br>
**Image Editing** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2510.08181)] <br>

**Once Is Enough: Lightweight DiT-Based Video Virtual Try-On via One-Time Garment Appearance Injection** <br>
*Yanjie Pan, Qingdong He, Lidong Wang, Bo Peng, Mingmin Chi.* <br>
**Virtual Try-On** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2510.07654)] <br>

**StyleKeeper: Prevent Content Leakage using Negative Visual Query Guidance** <br>
*Jaeseok Jeong, Junho Kim, Gayoung Lee, Yunjey Choi, Youngjung Uh.* <br>
**Image Style Transfer**, Yonsei University & NAVER AI Lab <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2510.06827)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Jeong_StyleKeeper_Prevent_Content_Leakage_using_Negative_Visual_Query_Guidance_ICCV_2025_paper.html)]
[[Github](https://github.com/naver-ai/StyleKeeper)] <br>

**Efficient High-Resolution Image Editing with Hallucination-Aware Loss and Adaptive Tiling** <br>
*Young D. Kwon, Abhinav Mehrotra, Malcolm Chadwick, Alberto Gil Ramos, Sourav Bhattacharya.* <br>
**Image Editing**, Samsung AI Center-Cambridge <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2510.06295)] <br>

**Contrastive-SDE: Guiding Stochastic Differential Equations with Contrastive Learning for Unpaired Image-to-Image Translation** <br>
*Venkata Narendra Kotyada, Revanth Eranki, Nagesh Bhattu Sristy.* <br>
**Base I2I Translation**, Department of Computer Science & Engineering & National Institute of Technology & Andhra Pradesh <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2510.03821)] <br>

**DiT-VTON: Diffusion Transformer Framework for Unified Multi-Category Virtual Try-On and Virtual Try-All with Integrated Image Editing** <br>
*Qi Li, Shuwen Qiu, Julien Han, Xingzi Xu, Mehmet Saygin Seyfioglu, Kee Kiat Koo, Karim Bouyarmane.* <br>
**Virtual Try-On**, Amazon & University of California, Los Angeles (UCLA) & Duke University <br>
CVPR 2025 Workshops (AI4CC). [[PDF](https://arxiv.org/abs/2510.04797)]
[[Project](https://dit-vton.github.io/DiT-VTON/)] <br>

**Editable Noise Map Inversion: Encoding Target-image into Noise For High-Fidelity Image Manipulation** <br>
*Mingyu Kang, Yong Suk Choi.* <br>
**Image Editing**, Department of Artificial Intelligence, University of Hanyang, Seoul, Korea & Department of Computer Science, University of Hanyang, Seoul, Korea <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2509.25776)] <br>

**ART-VITON: Measurement-Guided Latent Diffusion for Artifact-Free Virtual Try-On** <br>
*Junseo Park, Hyeryung Jang.* <br>
**Virtual Try-On**, Department of Computer Science & Artificial Intelligence, Dongguk University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2509.25749)] <br>

**ThermalGen: Style-Disentangled Flow-Based Generative Models for RGB-to-Thermal Image Translation** <br>
*Jiuhong Xiao, Roshan Nayak, Ning Zhang, Daniel Tortei, Giuseppe Loianno.* <br>
**Infrared Image Translation**, New York University & Technology Innovation Institute & University of California, Berkeley <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2509.24878)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/2f9e10c28c4052570ef9e39cc4dd69b9-Abstract-Conference.html)]
[[Project](http://xjh19971.github.io/ThermalGen)] <br>

**FlashEdit: Decoupling Speed, Structure, and Semantics for Precise Image Editing** <br>
*Junyi Wu, Zhiteng Li, Haotong Qin, Yulun Zhang, Xiaokang Yang.* <br>
**Image Editing**, Shanghai Jiao Tong University ETH Zürich <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2509.22244)]
[[Github](https://github.com/JunyiWuCode/FlashEdit)] <br>

**Comparative Analysis of GAN and Diffusion for MRI-to-CT translation** <br>
*Emily Honey, Anders Helbo, Jens Petersen.* <br>
**Medical Image Translation**, Department of Computer Science, University of Copenhagen, Copenhagen, Denmark & Department of Oncology, Rigshospitalet, Copenhagen, Denmark <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2509.22049)] <br>

**TDEdit: A Unified Diffusion Framework for Text-Drag Guided Image Manipulation** <br>
*Qihang Wang, Yaxiong Wang, Lechao Cheng, Zhun Zhong.* <br>
**Image Editing**, Hefei University of Technology <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2509.21905)] <br>

**FreeInsert: Personalized Object Insertion with Geometric and Style Control** <br>
*Yuhong Zhang, Han Wang, Yiwen Wang, Rong Xie, Li Song.* <br>
**Image Editing**, Shanghai Jiao Tong University, Shanghai, China <br>
ACMMM 2025. [[PDF](https://arxiv.org/abs/2509.20756)]
[[Proceedings](https://doi.org/10.1145/3746027.3755603)] <br>

**Clothing agnostic Pre-inpainting Virtual Try-ON** <br>
*Sehyun Kim, Hye Jun Lee, Jiwoo Lee, Taemin Lee.* <br>
**Virtual Try-On**, Department of Artificial Intelligence and Software, Kangwon National University, Korea & Department of Electronic and AI System Engineering, Kangwon National University, Korea <br>
Electronics 2025. [[PDF](https://arxiv.org/abs/2509.17654)]
[[Github](https://github.com/DevChoco/CAP-VTON)]
[[Journal](https://doi.org/10.3390/electronics14234710)] <br>

**AutoEdit: Automatic Hyperparameter Tuning for Image Editing** <br>
*Chau Pham, Quan Dao, Mahesh Bhosale, Yunjie Tian, Dimitris Metaxas, DAVID DOERMANN.* <br>
**Image Editing**, University at Buffalo & Rutgers University <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2509.15031)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/092c2d45005ea2db40fc24c470663416-Abstract-Conference.html)]
[[Github](https://github.com/chaupham1709/AutoEdit.git)] <br>

**DEFT-VTON: Efficient Virtual Try-On with Consistent Generalised H-Transform** <br>
*Xingzi Xu, Qi Li, Shuwen Qiu, Julien Han, Karim Bouyarmane.* <br>
**Virtual Try-On**, Amazon & University of California, Los Angeles (UCLA) & Duke University <br>
CVPR 2025 Workshops. [[PDF](https://arxiv.org/abs/2509.13506)]
[[Project](https://deft-vton.github.io/)] <br>

**Beyond Sliders: Mastering the Art of Diffusion-based Image Manipulation** <br>
*Yufei Tang, Daiheng Gao, Pingyu Wu, Wenbo Zhou, Bang Zhang, Weiming Zhang.* <br>
**Image Editing**, FUYAO University Of Science And Technology & University of Science and Technology of China & Anhui Province Key Laboratory of Digital Security & Alibaba TongYi Lab <br>
ICME 2025. [[PDF](https://arxiv.org/abs/2509.11213)]
[[Proceedings](https://doi.org/10.1109/icme59968.2025.11208968)] <br>

**LADB: Latent Aligned Diffusion Bridges for Semi-Supervised Domain Translation** <br>
*Xuqin Wang, Tao Wu, Yanfeng Zhang, Lu Liu, Dong Wang, Mingwei Sun, Yongliang Wang, Niclas Zeller, Daniel Cremers.* <br>
**Base I2I Translation**, Huawei Technologies & Technical University of Munich & Karlsruhe University of Applied Sciences <br>
DAGM GCPR 2025. [[PDF](https://arxiv.org/abs/2509.08628)] <br>

**Neural Scene Designer: Self-Styled Semantic Image Manipulation** <br>
*Jianman Lin, Tianshui Chen, Chunmei Qing, Zhijing Yang, Shuangping Huang, Yuheng Ren, Liang Lin.* <br>
**Image Editing** <br>
IEEE Transactions on Image Processing 2025. [[PDF](https://arxiv.org/abs/2509.01405)]
[[Journal](https://doi.org/10.1109/tip.2025.3614000)] <br>

**FastFit: Accelerating Multi-Reference Virtual Try-On via Cacheable Diffusion Models** <br>
*Zheng Chong, Yanwei Lei, Shiyue Zhang, Zhuandi He, Zhen Wang, Xujie Zhang, Xiao Dong, Yiling Wu, Dongmei Jiang, Xiaodan Liang.* <br>
**Virtual Try-On**, Sun Yat-sen University & LavieAI & Pengcheng Laboratory <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.20586)]
[[Github](https://github.com/Zheng-Chong/FastFit)] <br>

**USO: Unified Style and Subject-Driven Generation via Disentangled and Reward Learning** <br>
*Shaojin Wu, Mengqi Huang, Yufeng Cheng, Wenxu Wu, Jiahe Tian, Yiming Luo, Fei Ding, Qian He.* <br>
**Image Style Transfer**, ByteDance <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.18966)]
[[Github](https://github.com/bytedance/USO)]
[[Project](https://bytedance.github.io/USO/)] <br>

**SpotEdit: Evaluating Visually-Guided Image Editing Methods** <br>
*Sara Ghazanfari, Wei-An Lin, Haitong Tian, Ersin Yumer.* <br>
**Dataset / Evaluation**, New York University, US & Adobe Inc <br>
NeurIPS 2025 GenProCC Workshop (non-archival). [[PDF](https://arxiv.org/abs/2508.18159)]
[[Github](https://github.com/SaraGhazanfari/SpotEdit)]
[[Workshop](https://genprocc.github.io/#posters)] <br>

**JCo-MVTON: Jointly Controllable Multi-Modal Diffusion Transformer for Mask-Free Virtual Try-on** <br>
*Aowen Wang, Wei Li, Hao Luo, Mengxing Ao, Chenyu Zhu, Xinyang Li, Fan Wang.* <br>
**Virtual Try-On** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.17614)]
[[Github](https://github.com/damo-cv/JCo-MVTON)] <br>

**PosBridge: Multi-View Positional Embedding Transplant for Identity-Aware Image Editing** <br>
*Peilin Xiong, Junwen Chen, Honghui Yuan, Keiji Yanai.* <br>
**Image Editing**, Department of Informatics The University of Electro-Communications Tokyo, Japan <br>
BMVC 2025. [[PDF](https://arxiv.org/abs/2508.17302)]
[[Proceedings](https://bmvc2025.bmva.org/proceedings/348/)] <br>

**Styleclone: Face Stylization with Diffusion Based Data Augmentation** <br>
*Neeraj Matiyali, Siddharth Srivastava, Gaurav Sharma.* <br>
**Image Style Transfer** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.17045)] <br>

**Leveraging Diffusion Models for Stylization using Multiple Style Images** <br>
*Dan Ruta, Abdelaziz Djelouah, Raphael Ortiz, Christopher Schroers.* <br>
**Image Style Transfer**, DisneyResearch|Studios <br>
ICCV 2025 Workshops. [[PDF](https://arxiv.org/abs/2508.12784)]
[[Proceedings](https://doi.org/10.1109/iccvw69036.2025.00048)] <br>

**Single-Reference Text-to-Image Manipulation with Dual Contrastive Denoising Score** <br>
*Syed Muhmmad Israr, Feng Zhao.* <br>
**Image Editing** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.12718)] <br>

**DualFit: A Two-Stage Virtual Try-On via Warping and Synthesis** <br>
*Minh Tran, Johnmark Clements, Annie Prasanna, Tri Nguyen, Ngan Le.* <br>
**Virtual Try-On**, University of Arkansas & Coupang, Inc <br>
ICCV 2025 Workshops (Retail Vision). [[PDF](https://arxiv.org/abs/2508.12131)] <br>

**SPG: Style-Prompting Guidance for Style-Specific Content Creation** <br>
*Qian Liang, Zichong Chen, Yang Zhou, Hui Huang.* <br>
**Image Style Transfer** <br>
Computer Graphics Forum 2025 (Pacific Graphics). [[PDF](https://arxiv.org/abs/2508.11476)]
[[Journal](https://doi.org/10.1111/cgf.70251)]
[[Github](https://github.com/Rumbling281441/SPG)] <br>

**MangaDiT: Reference-Guided Line Art Colorization with Hierarchical Attention in Diffusion Transformers** <br>
*Qianru Qiu, Jiafeng Mao, Kento Masui, Xueting Wang.* <br>
**Image Colorization** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.09709)] <br>

**MuGa-VTON: Multi-Garment Virtual Try-On via Diffusion Transformers with Prompt Customization** <br>
*Ankan Deria, Dwarikanath Mahapatra, Behzad Bozorgtabar, Mohna Chakraborty, Snehashis Chakraborty, Sudipta Roy.* <br>
**Virtual Try-On** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.08488)] <br>

**Exploring Multimodal Diffusion Transformers for Enhanced Prompt-based Image Editing** <br>
*Joonghyuk Shin, Alchan Hwang, Yujin Kim, Daneul Kim, Jaesik Park.* <br>
**Image Editing**, Seoul National University <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2508.07519)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Shin_Exploring_Multimodal_Diffusion_Transformers_for_Enhanced_Prompt-based_Image_Editing_ICCV_2025_paper.html)] <br>

**InstantEdit: Text-Guided Few-Step Image Editing with Piecewise Rectified Flow** <br>
*Yiming Gong, Zhen Zhu, Minjia Zhang.* <br>
**Image Editing**, University of Illinois at Urbana-Champaign <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2508.06033)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Gong_InstantEdit_Text-Guided_Few-Step_Image_Editing_with_Piecewise_Rectified_Flow_ICCV_2025_paper.html)]
[[Github](https://github.com/Supercomputing-System-AI-Lab/InstantEdit)] <br>

**Voost: A Unified and Scalable Diffusion Transformer for Bidirectional Virtual Try-On and Try-Off** <br>
*Seungyong Lee, Jeong-gi Kwak.* <br>
**Virtual Try-On**, NXN Labs & University of British Columbia <br>
SIGGRAPH Asia 2025. [[PDF](https://arxiv.org/abs/2508.04825)]
[[Project](https://nxnai.github.io/Voost/)] <br>

**LORE: Latent Optimization for Precise Semantic Control in Rectified Flow-based Image Editing** <br>
*Liangyang Ouyang, Jiafeng Mao.* <br>
**Image Editing** <br>
arXiv 2025 (accepted at WACV 2027). [[PDF](https://arxiv.org/abs/2508.03144)]
[[Github](https://github.com/oyly16/LORE)]
[[Conference](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers)] <br>

**DreamVVT: Mastering Realistic Video Virtual Try-On in the Wild via a Stage-Wise Diffusion Transformer Framework** <br>
*Tongchun Zuo, Zaiyu Huang, Shuliang Ning, Ente Lin, Chao Liang, Zerong Zheng, Jianwen Jiang, Yuan Zhang, Mingyuan Gao, Xin Dong.* <br>
**Virtual Try-On**, ByteDance Intelligent Creation & Shenzhen International Graduate School, Tsinghua <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.02807)]
[[Project](https://virtu-lab.github.io/)] <br>

**Optimal Transport for Rectified Flow Image Editing: Unifying Inversion-Based and Direct Methods** <br>
*Marian Lupascu, Mihai-Sorin Stupariu.* <br>
**Image Editing**, University of Bucharest <br>
WACV 2026. [[PDF](https://arxiv.org/abs/2508.02363)]
[[Proceedings](https://openaccess.thecvf.com/content/WACV2026/html/Lupascu_Optimal_Transport_for_Rectified_Flow_Image_Editing_Unifying_Inversion-Based_and_WACV_2026_paper.html)]
[[Github](https://github.com/marianlupascu/OT-RF)] <br>

**Qwen-Image Technical Report** <br>
*Chenfei Wu, Jiahao Li, Jingren Zhou, Junyang Lin, Kaiyuan Gao, Kun Yan, Sheng-ming Yin, Shuai Bai, Xiao Xu, Yilei Chen, Yuxiang Chen, Zecheng Tang, Zekai Zhang, Zhengyi Wang, An Yang, Bowen Yu, Chen Cheng, Dayiheng Liu, Deqing Li, Hang Zhang, Hao Meng, Hu Wei, Jingyuan Ni, Kai Chen, Kuan Cao, Liang Peng, Lin Qu, Minggang Wu, Peng Wang, Shuting Yu, Tingkun Wen, Wensen Feng, Xiaoxiao Xu, Yi Wang, Yichang Zhang, Yongqiang Zhu, Yujia Wu, Yuxuan Cai, Zenan Liu.* <br>
**Image Editing**, Qwen Team, Alibaba Group <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.02324)]
[[Github](https://github.com/QwenLM/Qwen-Image)]
[[Model](https://huggingface.co/Qwen/Qwen-Image)] <br>

**Subject or Style: Adaptive and Training-Free Mixture of LoRAs** <br>
*Jia-Chen Zhang, Yu-Jie Xiong.* <br>
**Image Style Transfer**, School of Electronic and Electrical Engineering & Shanghai University of Engineering Science <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.02165)] <br>

**StyDeco: Unsupervised Style Transfer with Distilling Priors and Semantic Decoupling** <br>
*Yuanlin Yang, Quanjian Song, Zhexian Gao, Ge Wang, Shanshan Li, Xiaoyan Zhang.* <br>
**Image Style Transfer** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2508.01215)]
[[Github](https://github.com/QuanjianSong/StyDeco)] <br>

**Training-free Geometric Image Editing on Diffusion Models** <br>
*Hanshen Zhu, Zhen Zhu, Kaile Zhang, Yiming Gong, Yuliang Liu, Xiang Bai.* <br>
**Image Editing**, Huazhong University of Science and Technology & University of Illinois at Urbana-Champaign <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2507.23300)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Zhu_Training-free_Geometric_Image_Editing_on_Diffusion_Models_ICCV_2025_paper.html)]
[[Github](https://github.com/CIawevy/FreeFine)] <br>

**AnimeColor: Reference-based Animation Colorization with Diffusion Transformers** <br>
*Yuhong Zhang, Liyao Wang, Han Wang, Danni Wu, Zuzeng Lin, Feng Wang, Li Song.* <br>
**Image Colorization**, Shanghai Jiao Tong University, Shanghai, China & Tianjin University, Tianjin, China & Communication University of China, Beijing, China & CreateAI, Beijing, China <br>
ACMMM 2025. [[PDF](https://arxiv.org/abs/2507.20158)]
[[Github](https://github.com/IamCreateAI/AnimeColor)]
[[Proceedings](https://doi.org/10.1145/3746027.3755524)] <br>

**RealDeal: Enhancing Realism and Details in Brain Image Generation via Image-to-Image Diffusion Models** <br>
*Shen Zhu, Yinzhu Jin, Tyler Spears, Ifrah Zawar, P. Thomas Fletcher.* <br>
**Medical Image Translation**, University of Virginia, Charlottesville, VA, USA <br>
MICCAI 2025 DGM4MICCAI Workshop. [[PDF](https://arxiv.org/abs/2507.18830)]
[[Proceedings](https://doi.org/10.1007/978-3-032-05472-2_15)] <br>

**OmniVTON: Training-Free Universal Virtual Try-On** <br>
*Zhaotong Yang, Yuhui Li, Shengfeng He, Xinzhe Li, Yangyang Xu, Junyu Dong, Yong Du.* <br>
**Virtual Try-On**, Ocean University of China & Singapore Management University, Harbin Institute of Technology (Shenzhen) <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2507.15037)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Yang_OmniVTON_Training-Free_Universal_Virtual_Try-On_ICCV_2025_paper.html)]
[[Github](https://github.com/Jerome-Young/OmniVTON)] <br>

**Human-Guided Shading Artifact Suppression in CBCT-to-MDCT Translation via Schrödinger Bridge with Conditional Diffusion** <br>
*Sung Ho Kang, Hyun-Cheol Park.* <br>
**Medical Image Translation**, National Institute for Mathematical Sciences, Yuseong-gu, Daejeon 34047, Republic of Korea & Department of Computer Engineering, Korea National University of TransportationChungju-si, Chungcheongbuk-do 27469, Republic of Korea <br>
IEEE Transactions on Radiation and Plasma Medical Sciences 2026. [[PDF](https://arxiv.org/abs/2507.11025)]
[[Journal](https://doi.org/10.1109/TRPMS.2026.3663178)] <br>

**When Schrodinger Bridge Meets Real-World Image Dehazing with Unpaired Training** <br>
*Yunwei Lan, Zhigao Cui, Xin Luo, Chang Liu, Nian Wang, Menglin Zhang, Yanzhao Su, Dong Liu.* <br>
**Image Restoration**, Rocket Force University of Engineering, Xi’an 710025, China & MOE Key Laboratory of Brain-Inspired Intelligent Perception and CognitionUniversity of Science and Technology of China, Hefei 230093, China <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2507.09524)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Lan_When_Schrodinger_Bridge_Meets_Real-World_Image_Dehazing_with_Unpaired_Training_ICCV_2025_paper.html)]
[[Github](https://github.com/ywxjm/DehazeSB)] <br>

**Neural-Driven Image Editing** <br>
*Pengfei Zhou, Jie Xia, Xiaopeng Peng, Wangbo Zhao, Zilong Ye, Zekai Li, Suorong Yang, Jiadong Pan, Yuanxiang Chen, Ziqiao Wang, Kai Wang, Qian Zheng, Xiaojun Chang, Gang Pan, Shurong Dong, Kaipeng Zhang, Yang You.* <br>
**Image Editing**, ZJU & NUS & Hangzhou RongNao & NJU & USTC & Shanghai AI Lab & RIT & SII <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2507.05397)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/9138f908b3cfe807ee3288dbfd1156d3-Abstract-Conference.html)]
[[Project](https://loongx1.github.io)] <br>

**QR-LoRA: Efficient and Disentangled Fine-tuning via QR Decomposition for Customized Generation** <br>
*Jiahui Yang, Yongjia Ma, Donglin Di, Jianxun Cui, Hao Li, Wei Chen, Yan Xie, Xun Yang, Wangmeng Zuo.* <br>
**Image Style Transfer**, Harbin Institute of Technology & Li Auto & University of Science and Technology of China <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2507.04599)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Yang_QR-LoRA_Efficient_and_Disentangled_Fine-tuning_via_QR_Decomposition_for_Customized_ICCV_2025_paper.html)]
[[Project](https://luna-ai-lab.github.io/QR-LoRA/)] <br>

**S$^2$Edit: Text-Guided Image Editing with Precise Semantic and Spatial Control** <br>
*Xudong Liu, Zikun Chen, Ruowei Jiang, Ziyi Wu, Kejia Yin, Han Zhao, Parham Aarabi, Igor Gilitschenski.* <br>
**Image Editing**, Department of Computer Science, University of Toronto & ModiFace Inc & Department of Computer Science, University of Illinois Urbana-Champaign <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2507.04584)] <br>

**Domain Generalizable Portrait Style Transfer** <br>
*Xinbo Wang, Wenju Xu, Qing Zhang, Wei-Shi Zheng.* <br>
**Image Style Transfer**, Sun Yat-sen University & Amazon <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2507.04243)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Domain_Generalizable_Portrait_Style_Transfer_ICCV_2025_paper.html)]
[[Github](https://github.com/wangxb29/DGPST)] <br>

**System-Embedded Diffusion Bridge Models** <br>
*Bartlomiej Sobieski, Matthew Tivnan, Yuang Wang, Siyeop yoon, Pengfei Jin, Dufan Wu, Quanzheng Li, Przemyslaw Biecek.* <br>
**Base I2I Translation**, Harvard University & Massachusetts General Hospital & University of Warsaw & Warsaw University of Technology <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2506.23726)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/18b0b4c788c8f2cf6c2943b989ad18c8-Abstract-Conference.html)] <br>

**DiffFit: Disentangled Garment Warping and Texture Refinement for Virtual Try-On** <br>
*Xiang Xu.* <br>
**Virtual Try-On**, China Jiliang University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.23295)] <br>

**Video Virtual Try-on with Conditional Diffusion Transformer Inpainter** <br>
*Cheng Zou, Senlin Cheng, Bolei Xu, Dandan Zheng, Xiaobo Li, Jingdong Chen, Ming Yang.* <br>
**Virtual Try-On**, Ant Group <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.21270)] <br>

**Improving Diffusion-Based Image Editing Faithfulness via Guidance and Scheduling** <br>
*Hansam Cho, Seoung Bum Kim.* <br>
**Image Editing**, Korea University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.21045)] <br>

**ThermalDiffusion: Visual-to-Thermal Image-to-Image Translation for Autonomous Navigation** <br>
*Shruti Bansal, Wenshan Wang, Yifei Liu, Parv Maheshwari.* <br>
**Infrared Image Translation**, Carnegie Mellon University <br>
ICRA 2025 Workshops (TIRO). [[PDF](https://arxiv.org/abs/2506.20969)] <br>

**Style Transfer: A Decade Survey** <br>
*Tianshan Zhang, Hao Tang.* <br>
**Survey**, Dalian Jiaotong University & Peking University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.19278)] <br>

**GANs vs. Diffusion Models for virtual staining with the HER2match dataset** <br>
*Pascal Klöckner, José Teixeira, Diana Montezuma, Jaime S. Cardoso, Hugo M. Horlings, Sara P. Oliveira.* <br>
**Virtual Staining**, The Netherlands Cancer Institute, Amsterdam, The Netherlands & Faculty of Engineering, University of Porto, Porto, Portugal & IMP Diagnostics, Porto, Portugal <br>
MICCAI Workshops (DGM4MICCAI) 2025. [[PDF](https://arxiv.org/abs/2506.18484)]
[[Proceedings](https://doi.org/10.1007/978-3-032-05472-2_12)] <br>

**CPAM: Context-Preserving Adaptive Manipulation for Zero-Shot Real Image Editing** <br>
*Dinh-Khoi Vo, Thanh-Toan Do, Tam V. Nguyen, Minh-Triet Tran, Trung-Nghia Le.* <br>
**Image Editing**, University of Science, VNU-HCM & Monash University & University of Dayton <br>
IEEE Transactions on Multimedia 2026. [[PDF](https://arxiv.org/abs/2506.18438)]
[[Journal](https://doi.org/10.1109/TMM.2026.3724743)]
[[Project](https://vdkhoi20.github.io/CPAM)] <br>

**FLUX.1 Kontext: Flow Matching for In-Context Image Generation and Editing in Latent Space** <br>
*Black Forest Labs, Stephen Batifol, Andreas Blattmann, Frederic Boesel, Saksham Consul, Cyril Diagne, Tim Dockhorn, Jack English, Zion English, Patrick Esser, Sumith Kulal, Kyle Lacey, Yam Levi, Cheng Li, Dominik Lorenz, Jonas Müller, Dustin Podell, Robin Rombach, Harry Saini, Axel Sauer, Luke Smith.* <br>
**Image Editing** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.15742)] <br>

**AttentionDrag: Exploiting Latent Correlation Knowledge in Pre-trained Diffusion Models for Image Editing** <br>
*Biao Yang, Muqi Huang, Yuhui Zhang, Yun Xiong, Kun Zhou, Xi Chen, Shiyang Zhou, Huishuai Bao, Chuan Li, Feng Shi, Hualei Liu.* <br>
**Image Editing**, Shanghai Key Laboratory of Data Science, School of Computer Science, Fudan University & Rajax Network Technology (ele.me), Alibaba Group <br>
IJCAI 2025. [[PDF](https://arxiv.org/abs/2506.13301)]
[[Proceedings](https://doi.org/10.24963/ijcai.2025/244)] <br>

**Only-Style: Stylistic Consistency in Image Generation without Content Leakage** <br>
*Tilemachos Aravanis, Panagiotis Filntisis, Petros Maragos, George Retsinas.* <br>
**Image Style Transfer**, School of Electrical & Computer Engineering, National Technical University of Athens, Greece & Robotics Institute, Athena Research Center, & Maroussi, Greece & HERON - Center of Excellence in Robotics, Athens, Greece <br>
ICCV 2025 Workshops. [[PDF](https://arxiv.org/abs/2506.09916)]
[[Project](https://tilemahosaravanis.github.io/Only-Style-PP/)]
[[Proceedings](https://doi.org/10.1109/iccvw69036.2025.00723)] <br>

**Training-Free Diffusion Framework for Stylized Image Generation with Identity Preservation** <br>
*Mohammad Ali Rezaei, Helia Hajikazem, Saeed Khanehgir, Mahdi Javanmardi.* <br>
**Image Style Transfer**, Computer Vision Group, Part AI Research Center, Tehran, Iran & Department of Computer Engineering, Amirkabir University of Technology, Tehran, Iran <br>
ICCV 2025 Workshops. [[PDF](https://arxiv.org/abs/2506.06802)]
[[Proceedings](https://doi.org/10.1109/iccvw69036.2025.00633)] <br>

**ChronoTailor: Harnessing Attention Guidance for Fine-Grained Video Virtual Try-On** <br>
*Jinjuan Wang, Wenzhang Sun, Ming Li, Yun Zheng, Fanyao Li, Zhulin Tao, Donglin Di, Hao Li, Wei Chen, Xianglin Huang.* <br>
**Virtual Try-On**, Communication University of China & Li Auto <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.05858)] <br>

**SeedEdit 3.0: Fast and High-Quality Generative Image Editing** <br>
*Peng Wang, Yichun Shi, Xiaochen Lian, Zhonghua Zhai, Xin Xia, Xuefeng Xiao, Weilin Huang, Jianchao Yang.* <br>
**Image Editing** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.05083)] <br>

**Image Editing As Programs with Diffusion Models** <br>
*Yujia Hu, Songhua Liu, Zhenxiong Tan, Xingyi Yang, Xinchao Wang.* <br>
**Image Editing**, National University of Singapore <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2506.04158)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/1aa1fde3661b23ba9b043082069fd144-Abstract-Conference.html)]
[[Github](https://github.com/YujiaHu1109/IEAP)] <br>

**SSIMBaD: Sigma Scaling with SSIM-Guided Balanced Diffusion for AnimeFace Colorization** <br>
*Junpyo Seo, HanbinKoo, jieun yook, Byung-Ro Moon.* <br>
**Image Colorization**, Department of Computer Science & Seoul National University <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2506.04283)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/b6e928d867dc272be2ba2d25ecb9e1ab-Abstract-Conference.html)]
[[Github](https://github.com/Giventicket/SSIMBaD-Sigma-Scaling-with-SSIM-Guided-Balanced-Diffusion-for-AnimeFace-Colorization)] <br>

**ByteMorph: Benchmarking Instruction-Guided Image Editing with Non-Rigid Motions** <br>
*Di Chang, Mingdeng Cao, Yichun Shi, Bo Liu, Shengqu Cai, Shijie Zhou, Weilin Huang, Gordon Wetzstein, Mohammad Soleymani, Peng Wang.* <br>
**Dataset / Evaluation**, ByteDance Seed & University of Southern California & University of Tokyo & University of California Berkeley & Stanford University & University of California Los Angeles <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.03107)]
[[Project](https://boese0601.github.io/bytemorph)]
[[Dataset](https://huggingface.co/datasets/ByteDance-Seed/BM-6M)]
[[Dataset](https://huggingface.co/datasets/ByteDance-Seed/BM-Bench)]
[[Github](https://github.com/ByteDance-Seed/BM-code)]
[[Demo](https://huggingface.co/spaces/Boese0601/ByteMorph-Demo)] <br>

**DCI: Dual-Conditional Inversion for Boosting Diffusion-Based Image Editing** <br>
*Zixiang Li, Haoyu Wang, Wei Wang, Chuangchuang Tan, Yunchao Wei, Yao Zhao.* <br>
**Image Editing**, Institute of Information Science, Beijing Jiaotong University & Visual Intelligence +X International Cooperation Joint Laboratory of MOE <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2506.02560)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/00da4ead8d212a0bd5818a83bf380c9e-Abstract-Conference.html)] <br>

**IMAGHarmony: Controllable Image Editing with Consistent Object Quantity and Layout** <br>
*Fei Shen, Yutong Gao, Jian Yu, Xiaoyu Du, Jinhui Tang.* <br>
**Image Editing**, NExT++ Research Centre, National University of Singapore, Singapore & Nanjing University of Science and Technology, Nanjing, China & Nanjing Forestry University, Nanjing, China <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.01949)]
[[Github](https://github.com/muzishen/IMAGHarmony)] <br>

**DS-VTON: An Enhanced Dual-Scale Coarse-to-Fine Framework for Virtual Try-On** <br>
*Xianbing Sun, Yan Hong, Jiahui Zhan, Jun Lan, Huijia Zhu, Weiqiang Wang, Liqing Zhang, Jianfu Zhang.* <br>
**Virtual Try-On**, Shanghai Jiao Tong University & Ant Group <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.00908)]
[[Project](https://fu61.github.io/ds-vton.github.io/)] <br>

**MR2US-Pro: Prostate MR to Ultrasound Image Translation and Registration Based on Diffusion Models** <br>
*Xudong Ma, Nantheera Anantrasirichai, Stefanos Bolomytis, Alin Achim.* <br>
**Medical Image Translation**, Visual Information Laboratory, University of Bristol, Bristol, UK & Southmead Hospital, North Bristol NHS Trust, UK <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.00591)] <br>

**Cora: Correspondence-aware image editing using few step diffusion** <br>
*Amirhossein Alimohammadi, Aryan Mikaeili, Sauradip Nag, Negar Hassanpour, Andrea Tagliasacchi, Ali Mahdavi-Amiri.* <br>
**Image Editing**, Simon Fraser University, Canada & Huawei, Canada & University of Toronto, Canada & Google DeepMind, Canada <br>
SIGGRAPH 2025. [[PDF](https://arxiv.org/abs/2505.23907)]
[[Project](https://cora-edit.github.io/)]
[[Github](https://github.com/alimohammadiamirhossein/cora)] <br>

**Training Free Stylized Abstraction** <br>
*Aimon Rahman, Kartik Narayan, Vishal M. Patel.* <br>
**Image Style Transfer**, Johns Hopkins University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.22663)]
[[Project](https://kartik-3004.github.io/TF-SA/)] <br>

**MagicTryOn: Harnessing Diffusion Transformer for Garment-Preserving Video Virtual Try-on** <br>
*Guangyuan Li, Siming Zheng, Hao Zhang, Jinwei Chen, Junsheng Luan, Binkai Ou, Lei Zhao, Bo Li, Peng-Tao Jiang.* <br>
**Virtual Try-On**, College of Computer Science and Technology, Zhejiang University & vivo Mobile Communication Co., Ltd & Innovation Research & Development, BoardWare Information System Limited <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.21325)]
[[Project](https://vivocameraresearch.github.io/magictryon)] <br>

**InstGenIE: Generative Image Editing Made Efficient with Mask-aware Caching and Scheduling** <br>
*Xiaoxiao Jiang, Suyi Li, Lingyun Yang, Tianyu Feng, Zhipeng Di, Weiyi Lu, Guoxuan Zhu, Xiu Lin, Kan Liu, Yinghao Yu, Tao Lan, Guodong Yang, Lin Qu, Liping Zhang, Wei Wang.* <br>
**Image Editing**, The Hong Kong University of Science and Technology & Alibaba Group <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.20600)] <br>

**Training-free Stylized Text-to-Image Generation with Fast Inference** <br>
*Xin Ma, Yaohui Wang, Xinyuan Chen, Tien-Tsin Wong, Cunjian Chen.* <br>
**Image Style Transfer**, Monash University & Shanghai AI Laboratory <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.19063)]
[[Project](https://maxin-cn.github.io/omnipainter_project)] <br>

**OmniConsistency: Learning Style-Agnostic Consistency from Paired Stylization Data** <br>
*Yiren Song, Cheng Liu, Mike Zheng Shou.* <br>
**Image Style Transfer**, Show Lab, National University of Singapore <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2505.18445)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/e4cd50120b6d7e8daff1749d6bbaa889-Abstract-Conference.html)]
[[Github](https://github.com/showlab/OmniConsistency)] <br>

**R-Genie: Reasoning-Guided Generative Image Editing** <br>
*Dong Zhang, Lingfeng He, Rui Yan, Fei Shen, Jinhui Tang.* <br>
**Image Editing**, Nanjing University of Science and Technology & The Hong Kong University of Science and Technology <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.17768)]
[[Project](https://dongzhang89.github.io/RGenie.github.io/)] <br>

**CDST: Color Disentangled Style Transfer for Universal Style Reference Customization** <br>
*Shiwen Zhang, Zhuowei Chen, Lang Chen, Yanze Wu.* <br>
**Image Style Transfer**, ByteDance <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2506.13770)] <br>

**Pursuing Temporal-Consistent Video Virtual Try-On via Dynamic Pose Interaction** <br>
*Dong Li, Wenqi Zhong, Wei Yu, Yingwei Pan, Dingwen Zhang, Ting Yao, Junwei Han, Tao Mei.* <br>
**Virtual Try-On**, HiDream.ai & Northwestern Polytechnical University <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2505.16980)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Li_Pursuing_Temporal-Consistent_Video_Virtual_Try-On_via_Dynamic_Pose_Interaction_CVPR_2025_paper.html)] <br>

**Incorporating Visual Correspondence into Diffusion Model for Virtual Try-On** <br>
*Siqi Wan, Jingwen Chen, Yingwei Pan, Ting Yao, Tao Mei.* <br>
**Virtual Try-On**, University of Science and Technology of China & HiDream.ai <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2505.16977)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/697200c9d1710c2799720b660abd11bb-Abstract-Conference.html)]
[[Github](https://github.com/HiDream-ai/SPM-Diff)] <br>

**Style Transfer with Diffusion Models for Synthetic-to-Real Domain Adaptation** <br>
*Estelle Chigot, Dennis G. Wilson, Meriem Ghrib, Thomas Oberlin.* <br>
**Image Style Transfer**, ISAE-Supaero, University of Toulouse, France & Airbus, France <br>
Computer Vision and Image Understanding 2025. [[PDF](https://arxiv.org/abs/2505.16360)]
[[Github](https://github.com/echigot/cactif)] <br>

**Image-to-Image Translation with Diffusion Transformers and CLIP-Based Image Conditioning** <br>
*Qiang Zhu, Kuan Lu, Menghao Huo, Yuxiao Li.* <br>
**Base I2I Translation**, University of Houston & Santa Clara University & Cornell University & Northeastern University <br>
CVIDL 2025. [[PDF](https://arxiv.org/abs/2505.16001)] <br>

**Leveraging the Powerful Attention of a Pre-trained Diffusion Model for Exemplar-based Image Colorization** <br>
*Satoshi Kosugi.* <br>
**Image Colorization**, Institute of Science Tokyo <br>
IEEE Transactions on Circuits and Systems for Video Technology 2025. [[PDF](https://arxiv.org/abs/2505.15812)]
[[Journal](https://doi.org/10.1109/TCSVT.2025.3573401)]
[[Github](https://github.com/satoshi-kosugi/powerful-attention)] <br>

**Emerging Properties in Unified Multimodal Pretraining** <br>
*Chaorui Deng, Deyao Zhu, Kunchang Li, Chenhui Gou, Feng Li, Zeyu Wang, Shu Zhong, Weihao Yu, Xiaonan Nie, Ziang Song, Guang Shi, Haoqi Fan.* <br>
**Image Editing**, ByteDance <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.14683)]
[[Project](https://bagel-ai.org/)]
[[Github](https://github.com/bytedance-seed/BAGEL)] <br>

**OmniStyle: Filtering High Quality Style Transfer Data at Scale** <br>
*Ye Wang, Ruiqi Liu, Jiang Lin, Fei Liu, Zili Yi, Yilin Wang, Rui Ma.* <br>
**Image Style Transfer**, Jilin University & Nanjing University & ByteDance & Adobe <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2505.14028)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_OmniStyle_Filtering_High_Quality_Style_Transfer_Data_at_Scale_CVPR_2025_paper.html)]
[[Project](https://wangyephd.github.io/projects/OmniStyle/cvpr25_omnistyle.html)]
[[Github](https://github.com/StyleX-Research/OmniStyle)]
[[Dataset](https://huggingface.co/datasets/StyleXX/OmniStyle-150k)] <br>

**DragLoRA: Online Optimization of LoRA Adapters for Drag-based Image Editing in Diffusion Model** <br>
*Siwei Xia, Li Sun, Tiantian Sun, Qingli Li.* <br>
**Image Editing**, Shanghai Key Laboratory of Multidimensional Information Processing & Key Laboratory of Advanced Theory and Application in Statistics and Data Science, East China Normal University, Shanghai, China <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2505.12427)]
[[Github](https://github.com/Sylvie-X/DragLoRA)] <br>

**Don't Forget your Inverse DDIM for Image Editing** <br>
*Guillermo Gomez-Trenado, Pablo Mesejo, Oscar Cordón, Stéphane Lathuilière.* <br>
**Image Editing**, University of Granada and DaSCI Research Institute, Granada 18014, Spain & Panacea Cooperative Research, Ponferrada 24402, Spain & Inria at University Grenoble Alpes, Montbonnot-Saint-Martin, 38330, France <br>
IEEE Computational Intelligence Magazine 2025. [[PDF](https://arxiv.org/abs/2505.09571)]
[[Journal](https://doi.org/10.1109/MCI.2025.3563859)]
[[Project](https://guillermogotre.github.io/sage/)] <br>

**IntrinsicEdit: Precise generative image manipulation in intrinsic space** <br>
*Linjie Lyu, Valentin Deschaintre, Yannick Hold-Geoffroy, Miloš Hašan, Jae Shin Yoon, Thomas Leimkühler, Christian Theobalt, Iliyan Georgiev.* <br>
**Image Editing**, Max-Planck-Institute for Informatics, Saarland Informatics Campus, Saarbrücken, Germany & Adobe Research, London, UK & Adobe Research, Quebec, Canada & Adobe Research, San Jose, USA <br>
SIGGRAPH 2025. [[PDF](https://arxiv.org/abs/2505.08889)] <br>

**Instance-aware Image Colorization with Controllable Textual Descriptions and Segmentation Masks** <br>
*Yanru An, Ling Gui, Chunlei Cai, Tianxiao Ye, JIangchao Yao, Guangtao Zhai, Qiang Hu, Xiaoyun Zhang.* <br>
**Image Colorization**, organization=Shanghai Jiao Tong University, city=Shanghai, postcode=200240, country=China & organization=Bilibili Inc, city=Shanghai, country=China <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.08705)] <br>

**MDE-Edit: Masked Dual-Editing for Multi-Object Image Editing via Diffusion Models** <br>
*Hongyang Zhu, Haipeng Liu, Bo Fu, Yang Wang.* <br>
**Image Editing**, School of Computer Science and Information Engineering, Hefei University of Technology, Hefei, China & School of computer and artificial intelligence, Liaoning Normal University, Dalian, China <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2505.05101)] <br>

**Multi-turn Consistent Image Editing** <br>
*Zijun Zhou, Yingying Deng, Xiangyu He, Weiming Dong, Fan Tang.* <br>
**Image Editing**, Institute of Automation, Chinese Academy of Sciences, Beijing, China & Institute of Computing Technology, Chinese Academy of Sciences, Beijing, China <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2505.04320)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Zhou_Multi-turn_Consistent_Image_Editing_ICCV_2025_paper.html)] <br>

**Enabling Instructional Image Editing with In-Context Generation in Large Scale Diffusion Transformer** <br>
*Zechuan Zhang, Ji Xie, Yu Lu, Zongxin Yang, Yi Yang.* <br>
**Image Editing**, ReLER, CCAI, Zhejiang University & DBMI, HMS, Harvard University <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2504.20690)]
[[Conference](https://neurips.cc/virtual/2025/loc/san-diego/poster/119860)]
[[Project](https://river-zhang.github.io/ICEdit-gh-pages/)]
[[Github](https://github.com/River-Zhang/ICEdit)] <br>

**REED-VAE: RE-Encode Decode Training for Iterative Image Editing with Diffusion Models** <br>
*Gal Almog, Ariel Shamir, Ohad Fried.* <br>
**Image Editing**, Reichman University <br>
Computer Graphics Forum 2025 (Eurographics). [[PDF](https://arxiv.org/abs/2504.18989)]
[[Journal](https://doi.org/10.1111/cgf.70020)]
[[Github](https://github.com/galmog/REED-VAE)]
[[Project](https://reed-vae.github.io/)] <br>

**Step1X-Edit: A Practical Framework for General Image Editing** <br>
*Shiyu Liu, Yucheng Han, Peng Xing, Fukun Yin, Rui Wang, Wei Cheng, Jiaqi Liao, Yingming Wang, Honghao Fu, Chunrui Han, Guopeng Li, Yuang Peng, Quan Sun, Jingwei Wu, Yan Cai, Zheng Ge, Ranchen Ming, Lei Xia, Xianfang Zeng, Yibo Zhu, Binxing Jiao, Xiangyu Zhang, Gang Yu, Daxin Jiang.* <br>
**Image Editing**, StepFun <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.17761)]
[[Github](https://github.com/stepfun-ai/Step1X-Edit)] <br>

**Structure-Preserving Zero-Shot Image Editing via Stage-Wise Latent Injection in Diffusion Models** <br>
*Dasol Jeong, Donggoo Kang, Jiwon Park, Hyebean Lee, Joonki Paik.* <br>
**Image Editing**, Department of Image and & Department of Artificial IntelligenceChung-Ang University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.15723)] <br>

**Diffusion Bridge Models for 3D Medical Image Translation** <br>
*Shaorong Zhang, Tamoghna Chattopadhyay, Sophia I. Thomopoulos, Jose-Luis Ambite, Paul M. Thompson, Greg Ver Steeg.* <br>
**Medical Image Translation**, University of California Riverside, CA, United States & Imaging Genetics Center, Mark and Mary Stevens Neuroimaging and Informatics Institute, Keck School of Medicine, University of Southern California, Marina del Rey, CA, United States & Information Sciences Institute, University of Southern California, Marina del Rey, CA, United States <br>
EMBC 2025. [[PDF](https://arxiv.org/abs/2504.15267)]
[[Proceedings](https://doi.org/10.1109/embc58623.2025.11252839)] <br>

**Fashion-RAG: Multimodal Fashion Image Editing via Retrieval-Augmented Generation** <br>
*Fulvio Sanguigni, Davide Morelli, Marcella Cornia, Rita Cucchiara.* <br>
**Image Editing**, University of Modena and Reggio Emilia, Italy & University of Pisa, Italy <br>
IJCNN 2025. [[PDF](https://arxiv.org/abs/2504.14011)]
[[Proceedings](https://doi.org/10.1109/ijcnn64981.2025.11229186)] <br>

**Early Timestep Zero-Shot Candidate Selection for Instruction-Guided Image Editing** <br>
*Joowon Kim, Ziseok Lee, Donghyeon Cho, Sanghyun Jo, Yeonsung Jung, Kyungsu Kim, Eunho Yang.* <br>
**Image Editing**, KAIST & Seoul National University & OGQ <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2504.13490)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_Early_Timestep_Zero-Shot_Candidate_Selection_for_Instruction-Guided_Image_Editing_ICCV_2025_paper.html)]
[[Github](https://github.com/Joow0n-Kim/ELECT)] <br>

**MGT: Extending Virtual Try-Off to Multi-Garment Scenarios** <br>
*Riza Velioglu, Petra Bevandic, Robin Chan, Barbara Hammer.* <br>
**Virtual Try-On**, Bielefeld University <br>
ICCV 2025 Workshops. [[PDF](https://arxiv.org/abs/2504.13078)]
[[Project](https://rizavelioglu.github.io/tryoffdiff/)] <br>

**Image Editing with Diffusion Models: A Survey** <br>
*Jia Wang, Jie Hu, Xiaoqi Ma, Hanghang Ma, Xiaoming Wei, Enhua Wu.* <br>
**Survey** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.13226)] <br>

**ICAS: IP Adapter and ControlNet-based Attention Structure for Multi-Subject Style Transfer Optimization** <br>
*Fuwei Liu.* <br>
**Image Style Transfer** <br>
IEEE Access 2025. [[PDF](https://arxiv.org/abs/2504.13224)]
[[Journal](https://doi.org/10.1109/access.2025.3600621)] <br>

**SPIE: Semantic and Structural Post-Training of Image Editing Diffusion Models with AI feedback** <br>
*Elior Benarous, Yilun Du, Heng Yang.* <br>
**Image Editing** <br>
ICCV 2025 Workshops. [[PDF](https://arxiv.org/abs/2504.12833)]
[[Proceedings](https://doi.org/10.1109/iccvw69036.2025.00669)] <br>

**Cobra: Efficient Line Art COlorization with BRoAder References** <br>
*Junhao Zhuang, Lingen Li, Xuan Ju, Zhaoyang Zhang, Chun Yuan, Ying Shan.* <br>
**Image Colorization**, Tsinghua University, China & The Chinese University of Hong Kong, China & Tencent ARC Lab, China <br>
SIGGRAPH 2025. [[PDF](https://arxiv.org/abs/2504.12240)]
[[Project](https://zhuang2002.github.io/Cobra/)]
[[Proceedings](https://doi.org/10.1145/3721238.3730660)] <br>

**SAR-to-RGB Translation with Latent Diffusion for Earth Observation** <br>
*Kaan Aydin, Joelle Hanna, Damian Borth.* <br>
**SAR Image Translation**, University of St. Gallen <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.11154)] <br>

**SPICE: A Synergistic, Precise, Iterative, and Customizable Image Editing Workflow** <br>
*Kenan Tang, Yanhong Li, Yao Qin.* <br>
**Image Editing**, University of California, Santa Barbara & Allen Institute for AI <br>
NeurIPS 2025 Creative AI Track. [[PDF](https://arxiv.org/abs/2504.09697)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/4051771acaf5ba90abe0539e1dc2821e-Abstract-Creative_AI_Track.html)]
[[Github](https://github.com/kenantang/spice)] <br>

**Facilitating Medical Imaging Translation via Dynamic Frequency Balance and Modality-Centered Knowledge Guidance** <br>
*Dawei Zhou, Jiahua Xu, Yizhong Zhao, Nannan Wang, Cheng Lu, Zaiyi Liu, Lei Hu.* <br>
**Medical Image Translation**, City University of Macau & Xidian University & Communication University of China & Guangdong Provincial People’s Hospital <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.09441)] <br>

**Routing to the Right Expertise: A Trustworthy Judge for Instruction-based Image Editing** <br>
*Chenxi Sun, Hongzhi Zhang, Qi Wang, Fuzheng Zhang.* <br>
**Image Editing**, Kuaishou Technology <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.07424)]
[[Github](https://github.com/Cyyyyyrus/JURE.git)] <br>

**ColorizeDiffusion v2: Enhancing Reference-based Sketch Colorization Through Separating Utilities** <br>
*Dingkun Yan, Xinrui Wang, Yusuke Iwasawa, Yutaka Matsuo, Suguru Saito, Jiaxian Guo.* <br>
**Image Colorization**, Institute of Science Tokyo, School of Computing, Japan & University of Tokyo, Japan <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.06895)]
[[Github](https://github.com/tellurion-kanata/colorizeDiffusion)] <br>

**Tuning-Free Image Editing with Fidelity and Editability via Unified Latent Diffusion Model** <br>
*Qi Mao, Lan Chen, Yuchao Gu, Mike Zheng Shou, Ming-Hsuan Yang.* <br>
**Image Editing**, Communication University of China & National University of Singapore & University of California, Merced & Yonsei University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2504.05594)]
[[Github](https://github.com/CUC-MIPG/UnifyEdit)] <br>

**Multimodal Diffusion Bridge with Attention-Based SAR Fusion for Satellite Image Cloud Removal** <br>
*Yuyang Hu, Suhas Lohit, Ulugbek S. Kamilov, Tim K. Marks.* <br>
**SAR Image Translation**, Washington University in St. Louis & Mitsubishi Electric Research Laboratories <br>
IEEE Transactions on Geoscience and Remote Sensing 2025. [[PDF](https://arxiv.org/abs/2504.03607)]
[[Journal](https://doi.org/10.1109/tgrs.2025.3604654)] <br>

**Concept Lancet: Image Editing with Compositional Representation Transplant** <br>
*Jinqi Luo, Tianjiao Ding, Kwan Ho Ryan Chan, Hancheng Min, Chris Callison-Burch, Rene Vidal.* <br>
**Image Editing**, University of Pennsylvania <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2504.02828)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Luo_Concept_Lancet_Image_Editing_with_Compositional_Representation_Transplant_CVPR_2025_paper.html)]
[[Project](https://peterljq.github.io/project/colan)] <br>

**Diffusion Model-Based Size Variable Virtual Try-On Technology and Evaluation Method** <br>
*Shufang Zhang, Hang Qian, Minxue Ni, Yaxuan Li, Wenxin Ding, Jun Liu.* <br>
**Virtual Try-On** <br>
Computers & Graphics 2025. [[PDF](https://arxiv.org/abs/2504.00562)]
[[Journal](https://doi.org/10.1016/j.cag.2025.104448)] <br>

**Deterministic Medical Image Translation via High-fidelity Brownian Bridges** <br>
*Qisheng He, Nicholas Summerfield, Peiyong Wang, Carri Glide-Hurst, Ming Dong.* <br>
**Medical Image Translation**, Department of Computer Science, Wayne State University, MI, USA & Department of Human Oncology, University of Wisconsin-Madison, WI, USA & Department of Medical Physics, University of Wisconsin-Madison, WI, USA <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.22531)] <br>

**LOCATEdit: Graph Laplacian Optimized Cross Attention for Localized Text-Guided Image Editing** <br>
*Achint Soni, Meet Soni, Sirisha Rambhatla.* <br>
**Image Editing**, University of Waterloo & Stony Brook University <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2503.21541)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Soni_LOCATEdit_Graph_Laplacian_Optimized_Cross_Attention_for_Localized_Text-Guided_Image_ICCV_2025_paper.html)]
[[Github](https://github.com/LOCATEdit/LOCATEdit/)] <br>

**ITA-MDT: Image-Timestep-Adaptive Masked Diffusion Transformer Framework for Image-Based Virtual Try-On** <br>
*Ji Woo Hong, Tri Ton, Trung X. Pham, Gwanhyeong Koo, Sunjae Yoon, Chang D. Yoo.* <br>
**Virtual Try-On**, Korea Advanced Institute of Science and Technology (KAIST), South Korea <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.20418)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Hong_ITA-MDT_Image-Timestep-Adaptive_Masked_Diffusion_Transformer_Framework_for_Image-Based_Virtual_Try-On_CVPR_2025_paper.html)]
[[Project](https://jiwoohong93.github.io/ita-mdt/)] <br>

**FireEdit: Fine-grained Instruction-based Image Editing via Region-aware Vision Language Model** <br>
*Jun Zhou, Jiahao Li, Zunnan Xu, Hanhui Li, Yiji Cheng, Fa-Ting Hong, Qin Lin, Qinglin Lu, Xiaodan Liang.* <br>
**Image Editing**, Shenzhen Campus of Sun Yat-sen University & Hunyuan, Tencent & Tsinghua University & HKUST <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.19839)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_FireEdit_Fine-grained_Instruction-based_Image_Editing_via_Region-aware_Vision_Language_Model_CVPR_2025_paper.html)]
[[Project](https://zjgans.github.io/fireedit.github.io)] <br>

**FDS: Frequency-Aware Denoising Score for Text-Guided Latent Diffusion Image Editing** <br>
*Yufan Ren, Zicong Jiang, Tong Zhang, Søren Forchhammer, Sabine Süsstrunk.* <br>
**Image Editing**, School of Computer and Communication Sciences, EPFL & Department of Electrical and Photonics Engineering, DTU & Department of Electrical Engineering, Chalmers University of Technology <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.19191)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Ren_FDS_Frequency-Aware_Denoising_Score_for_Text-Guided_Latent_Diffusion_Image_Editing_CVPR_2025_paper.html)]
[[Project](https://ivrl.github.io/fds-webpage/)] <br>

**Instruct-CLIP: Improving Instruction-Guided Image Editing with Automated Data Refinement Using Contrastive Learning** <br>
*Sherry X. Chen, Misha Sra, Pradeep Sen.* <br>
**Image Editing**, University of California, Santa Barbara <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.18406)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_Instruct-CLIP_Improving_Instruction-Guided_Image_Editing_with_Automated_Data_Refinement_Using_CVPR_2025_paper.html)]
[[Github](https://github.com/SherryXTChen/Instruct-CLIP.git)] <br>

**Guidance Free Image Editing via Explicit Conditioning** <br>
*Mehdi Noroozi, Alberto Gil Ramos, Luca Morreale, Ruchika Chavhan, Malcolm Chadwick, Abhinav Mehrotra, Sourav Bhattacharya.* <br>
**Image Editing**, Samsung AI Cambridge <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.17593)] <br>

**Follow-Your-Color: Multi-Instance Sketch Colorization** <br>
*Yinhan Zhang, Yue Ma, Bingyuan Wang, Qifeng Chen, Zeyu Wang.* <br>
**Image Colorization**, The Hong Kong University of Science and Technology (Guangzhou) & The Hong Kong University of Science and Technology <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.16948)]
[[Project](https://yinhan-zhang.github.io/color)] <br>

**DCEdit: Dual-Level Controlled Image Editing via Precisely Localized Semantics** <br>
*Yihan Hu, Jianing Peng, Yiheng Lin, Ting Liu, Xiaochao Qu, Luoqi Liu, Yao Zhao, Yunchao Wei.* <br>
**Image Editing**, Beijing Jiaotong University & Meitu & Pengcheng Laboratory <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.16795)] <br>

**FreeFlux: Understanding and Exploiting Layer-Specific Roles in RoPE-Based MMDiT for Versatile Image Editing** <br>
*Tianyi Wei, Yifan Zhou, Dongdong Chen, Xingang Pan.* <br>
**Image Editing**, S-Lab, Nanyang Technological University Microsoft GenAI <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2503.16153)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Wei_FreeFlux_Understanding_and_Exploiting_Layer-Specific_Roles_in_RoPE-Based_MMDiT_for_ICCV_2025_paper.html)]
[[Project](https://wtybest.github.io/projects/FreeFlux/)] <br>

**Shining Yourself: High-Fidelity Ornaments Virtual Try-on with Diffusion Model** <br>
*Yingmao Miao, Zhanpeng Huang, Rui Han, Zibin Wang, Chenhao Lin, Chao Shen.* <br>
**Virtual Try-On**, Xi’an Jiaotong University, SenseTime Research <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.16065)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Miao_Shining_Yourself_High-Fidelity_Ornaments_Virtual_Try-on_with_Diffusion_Model_CVPR_2025_paper.html)] <br>

**TF-TI2I: Training-Free Text-and-Image-to-Image Generation via Multi-Modal Implicit-Context Learning In Text-to-Image Models** <br>
*Teng-Fang Hsiao, Bo-Kai Ruan, Yi-Lun Wu, Tzu-Ling Lin, Hong-Han Shuai.* <br>
**Image Editing**, National Yang Ming Chiao Tung University <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2503.15283)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Hsiao_TF-TI2I_Training-Free_Text-and-Image-to-Image_Generation_via_Multi-Modal_Implicit-Context_Learning_In_Text-to-Image_ICCV_2025_paper.html)]
[[Project](https://bluedyee.github.io/TF-TI2I_page/)] <br>

**Language-based Image Colorization: A Benchmark and Beyond** <br>
*Yifan Li, Shuai Yang, Jiaying Liu.* <br>
**Image Colorization** <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.14974)]
[[Github](https://github.com/lyf1212/Color-Turbo)] <br>

**Free-Lunch Color-Texture Disentanglement for Stylized Image Generation** <br>
*Jiang Qin, Alexandra Gomez-Villa, Senmao Li, Shiqi Yang, Yaxing Wang, Kai Wang, Joost van de Weijer.* <br>
**Image Style Transfer**, Harbin Institute of Technology, China & Computer Vision Center, Spain & Universitat Autònoma de Barcelona, Spain & VCIP, CS, Nankai University, China & Program of Computer Science, City University of Hong Kong (Dongguan), China & City University of Hong Kong, HK SAR, China <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2503.14275)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/c376f801570bee349ec1f18f1dd0bcc8-Abstract-Conference.html)]
[[Project](https://deepffff.github.io/sadis.github.io/)] <br>

**BlobCtrl: Taming Controllable Blob for Element-level Image Editing** <br>
*Yaowei Li, Lingen Li, Zhaoyang Zhang, Xiaoyu Li, Guangzhi Wang, Hongxiang Li, Xiaodong Cun, Ying Shan, Yuexian Zou.* <br>
**Image Editing**, SECE, Peking University, China & The Chinese University of Hong Kong, Hongkong, China & ARC Lab, Tencent, China & The Hong Kong University of Science and Technology, Hongkong, China & GVC Lab, Great Bay University, China <br>
SIGGRAPH Asia 2025. [[PDF](https://arxiv.org/abs/2503.13434)]
[[Project](https://liyaowei-stu.github.io/project/BlobCtrl/)] <br>

**V-Stylist: Video Stylization via Collaboration and Reflection of MLLM Agents** <br>
*Zhengrong Yue, Shaobin Zhuang, Kunchang Li, Yanbo Ding, Yali Wang.* <br>
**Video Style Transfer**, Shanghai Jiao Tong University Shanghai AI Laboratory & Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences & University of Chinese Academy of Sciences <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.12077)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Yue_V-Stylist_Video_Stylization_via_Collaboration_and_Reflection_of_MLLM_Agents_CVPR_2025_paper.html)] <br>

**LUSD: Localized Update Score Distillation for Text-Guided Image Editing** <br>
*Worameth Chinchuthakun, Tossaporn Saengja, Nontawat Tritrong, Pitchaporn Rewatbowornwong, Pramook Khungurn, Supasorn Suwajanakorn.* <br>
**Image Editing**, VISTEC & Siam Commercial Bank & Faculty of Medicine Siriraj Hospital & Pixiv <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2503.11054)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Chinchuthakun_LUSD_Localized_Update_Score_Distillation_for_Text-Guided_Image_Editing_ICCV_2025_paper.html)]
[[Github](https://github.com/sincostanx/LUSD)] <br>

**MoEdit: On Learning Quantity Perception for Multi-object Image Editing** <br>
*Yanfeng Li, Kahou Chan, Yue Sun, Chantong Lam, Tong Tong, Zitong Yu, Keren Fu, Xiaohong Liu, Tao Tan.* <br>
**Image Editing**, Macao Polytechnic University & Fuzhou University & Great Bay University & Sichuan University & Shanghai Jiao Tong University <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.10112)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Li_MoEdit_On_Learning_Quantity_Perception_for_Multi-object_Image_Editing_CVPR_2025_paper.html)]
[[Github](https://github.com/Tear-kitty/MoEdit)] <br>

**MF-VITON: High-Fidelity Mask-Free Virtual Try-On with Minimal Input** <br>
*Zhenchen Wan, Yanwu xu, Dongting Hu, Weilun Cheng, Tianxi Chen, Zhaoqing Wang, Feng Liu, Tongliang Liu, Mingming Gong.* <br>
**Virtual Try-On**, University of Melbourne, Melbourne, Australia & The University of Sydney, Sydney, Australia & Mohamed bin Zayed University of Artificial Intelligence, Abu Dhabi, UAE <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.08650)]
[[Project](https://zhenchenwan.github.io/MF-VITON/)] <br>

**U-StyDiT: Ultra-high Quality Artistic Style Transfer Using Diffusion Transformers** <br>
*Zhanjie Zhang, Ao Ma, Ke Cao, Jing Wang, Shanyuan Liu, Yuhang Ma, Bo Cheng, Dawei Leng, Yuhui Yin.* <br>
**Image Style Transfer**, College of Computer Science and Technology, Zhejiang University & AI Research <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.08157)] <br>

**Balanced Image Stylization with Style Matching Score** <br>
*Yuxin Jiang, Liming Jiang, Shuai Yang, Jia-Wei Liu, Ivor W. Tsang, Mike Zheng Shou.* <br>
**Image Style Transfer**, Show Lab, National University of Singapore & Agency for Science, Technology and Research (A*STAR) & Nanyang Technological University & Wangxuan Institute of Computer Technology, Peking University <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2503.07601)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Balanced_Image_Stylization_with_Style_Matching_Score_ICCV_2025_paper.html)]
[[Github](https://github.com/showlab/SMS)]
[[Project](https://yuxinn-j.github.io/projects/SMS.html)] <br>

**LBM: Latent Bridge Matching for Fast Image-to-Image Translation** <br>
*Clément Chadebec, Onur Tasar, Sanjeev Sreetharan, Benjamin Aubin.* <br>
**Base I2I Translation**, Jasper Research <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2503.07535)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Chadebec_LBM_Latent_Bridge_Matching_for_Fast_Image-to-Image_Translation_ICCV_2025_paper.html)]
[[Github](https://github.com/gojasper/LBM)] <br>

**Inversion-Free Video Style Transfer with Trajectory Reset Attention Control and Content-Style Bridging** <br>
*Jiang Lin, Zili Yi.* <br>
**Video Style Transfer**, Nanjing University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.07363)] <br>

**Energy-Guided Optimization for Personalized Image Editing with Pretrained Text-to-Image Diffusion Models** <br>
*Rui Jiang, Xinghe Fu, Guangcong Zheng, Teng Li, Taiping Yao, Xi Li.* <br>
**Image Editing** <br>
AAAI 2025. [[PDF](https://arxiv.org/abs/2503.04215)]
[[Proceedings](https://ojs.aaai.org/index.php/AAAI/article/view/32424)] <br>

**Diffusion-based Virtual Staining from Polarimetric Mueller Matrix Imaging** <br>
*Xiaoyu Zheng, Jing Wen, Jiaxin Zhuang, Yao Du, Jing Cong, Limei Guo, Lin Luo, Chao He, Hao Chen.* <br>
**Virtual Staining**, The Hong Kong University of Science and Technology, Hong Kong SAR, China & Peking University, China & Beijing Institute of Collaborative Innovation, China & Peking University Health Science Center, China & University of Oxford, United Kingdom <br>
MICCAI 2025. [[PDF](https://arxiv.org/abs/2503.01352)]
[[Proceedings](https://papers.miccai.org/miccai-2025/0239-Paper3549.html)] <br>

**Tight Inversion: Image-Conditioned Inversion for Real Image Editing** <br>
*Edo Kadosh, Nir Goren, Or Patashnik, Daniel Garibi, Daniel Cohen-Or.* <br>
**Image Editing** <br>
ICCV 2025 Workshops. [[PDF](https://arxiv.org/abs/2502.20376)]
[[Project](https://tight-inversion.github.io)]
[[Proceedings](https://doi.org/10.1109/iccvw69036.2025.00727)] <br>

**Image Referenced Sketch Colorization Based on Animation Creation Workflow** <br>
*Dingkun Yan, Xinrui Wang, Zhuoru Li, Suguru Saito, Yusuke Iwasawa, Yutaka Matsuo, Jiaxian Guo.* <br>
**Image Colorization**, Institute of Science Tokyo & The University of Tokyo & Project HAT <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2502.19937)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Yan_Image_Referenced_Sketch_Colorization_Based_on_Animation_Creation_Workflow_CVPR_2025_paper.html)]
[[Github](https://github.com/tellurion-kanata/colorizeDiffusion)] <br>

**K-LoRA: Unlocking Training-Free Fusion of Any Subject and Style LoRAs** <br>
*Ziheng Ouyang, Zhen Li, Qibin Hou.* <br>
**Image Style Transfer** <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2502.18461)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Ouyang_K-LoRA_Unlocking_Training-Free_Fusion_of_Any_Subject_and_Style_LoRAs_CVPR_2025_paper.html)]
[[Project](https://k-lora.github.io/K-LoRA.io/)] <br>

**Bidirectional Diffusion Bridge Models** <br>
*Duc Kieu, Kien Do, Toan Nguyen, Dang Nguyen, Thin Nguyen.* <br>
**Base I2I Translation**, Applied Artificial Intelligence Institute (A2I2), Deakin University, Australia <br>
KDD 2025. [[PDF](https://arxiv.org/abs/2502.09655)]
[[Github](https://github.com/kvmduc/BDBM)]
[[Proceedings](https://doi.org/10.1145/3711896.3736858)] <br>

**PartEdit: Fine-Grained Image Editing using Pre-Trained Diffusion Models** <br>
*Aleksandar Cvejic, Abdelrahman Eldesokey, Peter Wonka.* <br>
**Image Editing**, King Abdullah University of Science and Technology (KAUST), Thuwal, Saudi Arabia <br>
SIGGRAPH 2025. [[PDF](https://arxiv.org/abs/2502.04050)]
[[Project](https://gorluxor.github.io/part-edit/)] <br>

**MFP-VTON: Enhancing Mask-Free Person-to-Person Virtual Try-On via Diffusion Transformer** <br>
*Le Shen, Yanting Kang, Rong Huang, Zhijie Wang.* <br>
**Virtual Try-On**, Donghua University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2502.01626)] <br>

**Consistent Video Colorization via Palette Guidance** <br>
*Han Wang, Yuang Zhang, Yuhong Zhang, Lingxiao Lu, Li Song.* <br>
**Image Colorization**, Shanghai Jiao Tong University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2501.19331)] <br>

**ITVTON: Virtual Try-On Diffusion Transformer Based on Integrated Image and Text** <br>
*Haifeng Ni, Ming Xu.* <br>
**Virtual Try-On**, School of Software Engineering, East China Normal University, Shanghai, China <br>
PRCV 2025. [[PDF](https://arxiv.org/abs/2501.16757)]
[[Proceedings](https://doi.org/10.1007/978-981-95-5679-3_32)] <br>

**Fully Guided Neural Schrödinger bridge for Brain MR image synthesis** <br>
*Hanyeol Yang, Sunggyu Kim, Mi Kyung Kim, Yongseon Yoo, Yu-Mi Kim, Min-Ho Shin, Insung Chung, Sang Baek Koh, Hyeon Chang Kim, Jong-Min Lee.* <br>
**Medical Image Translation**, Hanyang University, Department of Artificial Intelligence, & Wangsimni-ro, Seongdong-gu, Seoul, 04763, Seoul, Republic of Korea & Hanyang University, Department of Biomedical Engineering, & Wangsimni-ro, Seongdong-gu, Seoul, 04763, Seoul, Republic of Korea & Hanyang University College of Medicine, Department of Preventive Medicine, & Wangsimni-ro, Seongdong-gu, Seoul, 04763, Seoul, Republic of Korea & Chonnam National University Medical School, Department of Preventive Medicine, 160, Baekseo-ro, Dong-gu, Gwangju, 61469, Gwangju, Republic of Korea & Keimyung University School of Medicine, Department of Occupational and Environmental Medicine, & Dalgubeoldaero, Dalseo-gu, Daegu, 42601, Daegu, Republic of Korea & Yonsei Wonju College of Medicine, Department of Preventive Medicine and Institute of Occupational Medicine, & Ilsan-Dong, Wonju, 220-701, Wonju, Republic of Korea & Yonsei University College of Medicine, Department of Preventive Medicine, 50-1, Yonsei-Ro, Seodaemun-gu, Seoul, 03722, Seoul, Republic of Korea <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2501.14171)] <br>

**LLM-guided Instance-level Image Manipulation with Diffusion U-Net Cross-Attention Maps** <br>
*Andrey Palaev, Adil Khan, Syed M. Ahsan Kazmi.* <br>
**Image Editing**, AIDecisions, SW20 ODS, London, UK & School of Computer Science, University of Hull, HU6 7RX, Hull, UK & Department of Computer Science, University of the West of England, BS16 1QY, Bristol, UK <br>
BMVC 2024. [[PDF](https://arxiv.org/abs/2501.14046)]
[[Proceedings](https://bmvc2024.org/proceedings/457/)]
[[Github](https://github.com/Palandr123/DiffusionU-NetLLM)] <br>

**CatV2TON: Taming Diffusion Transformers for Vision-Based Virtual Try-On with Temporal Concatenation** <br>
*Zheng Chong, Wenqing Zhang, Shiyue Zhang, Jun Zheng, Xiao Dong, Haoxiang Li, Yiling Wu, Dongmei Jiang, Xiaodan Liang.* <br>
**Virtual Try-On**, Sun Yat-sen University & National University of Singapore & Pixocial Technology & Pengcheng Laboratory <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2501.11325)]
[[Github](https://github.com/Zheng-Chong/CatV2TON)] <br>

**VanGogh: A Unified Multimodal Diffusion-based Framework for Video Colorization** <br>
*Zixun Fang, Zhiheng Liu, Kai Zhu, Yu Liu, Ka Leong Cheng, Wei Zhai, Yang Cao, Zheng-Jun Zha.* <br>
**Image Colorization**, USTC & HKU & Independent Researcher & HKUST <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2501.09499)]
[[Project](https://becauseimbatman0.github.io/VanGogh)] <br>

**MangaNinja: Line Art Colorization with Precise Reference Following** <br>
*Zhiheng Liu, Ka Leong Cheng, Xi Chen, Jie Xiao, Hao Ouyang, Kai Zhu, Yu Liu, Yujun Shen, Qifeng Chen, Ping Luo.* <br>
**Image Colorization**, HKU & HKUST & Tongyi Lab,Ant Group <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2501.08332)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_MangaNinja_Line_Art_Colorization_with_Precise_Reference_Following_CVPR_2025_paper.html)]
[[Project](https://johanan528.github.io/MangaNinjia/)] <br>

**FramePainter: Endowing Interactive Image Editing with Video Diffusion Priors** <br>
*Yabo Zhang, Xinpeng Zhou, Yihan Zeng, Hang Xu, Hui Li, Wangmeng Zuo.* <br>
**Image Editing**, Harbin Institute of Technology & Huawei Noah’s Ark Lab <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2501.08225)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_FramePainter_Endowing_Interactive_Image_Editing_with_Video_Diffusion_Priors_ICCV_2025_paper.html)]
[[Github](https://github.com/YBYBZhang/FramePainter)] <br>

**HYB-VITON: A Hybrid Approach to Virtual Try-On Combining Explicit and Implicit Warping** <br>
*Kosuke Takemoto, Takafumi Koshinaka.* <br>
**Virtual Try-On** <br>
ICASSP 2025. [[PDF](https://arxiv.org/abs/2501.03910)] <br>

**MC-VTON: Minimal Control Virtual Try-On Diffusion Transformer** <br>
*Junsheng Luan, Guangyuan Li, Lei Zhao, Wei Xing.* <br>
**Virtual Try-On**, Zhejiang University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2501.03630)] <br>

**Textualize Visual Prompt for Image Editing via Diffusion Bridge** <br>
*Pengcheng Xu, Qingnan Fan, Fei Kou, Shuai Qin, Hong Gu, Ruoyu Zhao, Charles Ling, Boyu Wang.* <br>
**Image Editing** <br>
AAAI 2025. [[PDF](https://arxiv.org/abs/2501.03495)] <br>

**CAMILA: Context-Aware Masking for Image Editing with Language Alignment** <br>
*Hyunseung Kim, Chiho Choi, Srikanth Malla, Sai Padmanabhan, Saurabh Bagchi, Joon Hee Choi.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/1df27e31a0c0b916797a49198cb28d6a-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/1df27e31a0c0b916797a49198cb28d6a-Abstract-Conference.html)] <br>

**PairEdit: Learning Semantic Variations for Exemplar-based Image Editing** <br>
*Haoguang Lu, Jiacheng Chen, Zhenguo Yang, Aurele Gnanha, Fu Lee Wang, Qing Li, Xudong Mao.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/2df1817654de9744db00c951dd7727be-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/2df1817654de9744db00c951dd7727be-Abstract-Conference.html)]
[[Github](https://github.com/xudonmao/PairEdit)] <br>

**Counterfactual Image Editing with Disentangled Causal Latent Space** <br>
*Yushu Pan, Elias Bareinboim.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/54e1419b1cbca8ada96a87c96567e954-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/54e1419b1cbca8ada96a87c96567e954-Abstract-Conference.html)] <br>

**CamEdit: Continuous Camera Parameter Control for Photorealistic Image Editing** <br>
*Xinran Qin, Zhixin Wang, Fan Li, Haoyu Chen, Renjing Pei, Wenbo Li, Xiaochun Cao.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/a60567166d738f4c43e563fdf8a2afe4-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/a60567166d738f4c43e563fdf8a2afe4-Abstract-Conference.html)] <br>

**FSI-Edit: Frequency and Stochasticity Injection for Flexible Diffusion-Based Image Editing** <br>
*Kaixiang Yang, Xin Li, Yuxi Li, Qiang Li, Zhiwei Wang.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/c0d7b7a75dc49664bfc6ac9cb935792d-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/c0d7b7a75dc49664bfc6ac9cb935792d-Abstract-Conference.html)] <br>

**Enhancing Consistency of Flow-Based Image Editing through Kalman Control** <br>
*Haozhe Chi, Zhicheng Sun, Yang Jin, Yi Ma, Jing Wang, Yadong Mu.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/d01db5cd2555ba11f75da0454d57b903-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/d01db5cd2555ba11f75da0454d57b903-Abstract-Conference.html)] <br>

**CREA: A Collaborative Multi-Agent Framework for Creative Image Editing and Generation** <br>
*Kavana Venkatesh, Connor Dunlop, Pinar Yanardag.* <br>
**Image Editing** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/fa41e9d5dfcc97cd9eed99f001aa28e5-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/fa41e9d5dfcc97cd9eed99f001aa28e5-Abstract-Conference.html)] <br>

**Exploring the Design Space of Diffusion Bridge Models** <br>
*Shaorong Zhang, Yuanbin Cheng, Greg Ver Steeg.* <br>
**Base I2I Translation** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/44cb9aa2897a288f7e6d9dd66659d523-Paper-Conference.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/44cb9aa2897a288f7e6d9dd66659d523-Abstract-Conference.html)] <br>

**ImgEdit: A Unified Image Editing Dataset and Benchmark** <br>
*Yang Ye, Xianyi He, Zongjian Li, lin bin, Shenghai Yuan, Zhiyuan Yan, Bohan Hou, Li Yuan.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/bec783f119b969772c35243b1c801090-Paper-Datasets_and_Benchmarks_Track.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/bec783f119b969772c35243b1c801090-Abstract-Datasets_and_Benchmarks_Track.html)] <br>

**KRIS-Bench: Benchmarking Next-Level Intelligent Image Editing Models** <br>
*Yongliang Wu, Zonghui Li, Xinting Hu, Xinyu Ye, Xianfang Zeng, Gang Yu, Wenbo Zhu, Bernt Schiele, Ming-Hsuan Yang, Xu Yang.* <br>
**Dataset / Evaluation** <br>
NeurIPS 2025. [[PDF](https://papers.neurips.cc/paper_files/paper/2025/file/e619b285582fb12f4c3de3a507b8b99c-Paper-Datasets_and_Benchmarks_Track.pdf)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/e619b285582fb12f4c3de3a507b8b99c-Abstract-Datasets_and_Benchmarks_Track.html)] <br>

**HSI: A Holistic Style Injector for Arbitrary Style Transfer** <br>
*Shuhao Zhang, Hui Kang, Yang Liu, Fang Mei, Hongjuan Li.* <br>
**Image Style Transfer** <br>
CVPR 2025. [[PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhang_HSI_A_Holistic_Style_Injector_for_Arbitrary_Style_Transfer_CVPR_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Zhang_HSI_A_Holistic_Style_Injector_for_Arbitrary_Style_Transfer_CVPR_2025_paper.html)] <br>

**Multitwine: Multi-Object Compositing with Text and Layout Control** <br>
*Gemma Canet Tarrés, Zhe Lin, Zhifei Zhang, He Zhang, Andrew Gilbert, John Collomosse, Soo Ye Kim.* <br>
**Image Editing** <br>
CVPR 2025. [[PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Tarres_Multitwine_Multi-Object_Compositing_with_Text_and_Layout_Control_CVPR_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Tarres_Multitwine_Multi-Object_Compositing_with_Text_and_Layout_Control_CVPR_2025_paper.html)] <br>

**Finding Local Diffusion Schrodinger Bridge using Kolmogorov-Arnold Network** <br>
*Xingyu Qiu, Mengying Yang, Xinghua Ma, Fanding Li, Dong Liang, Gongning Luo, Wei Wang, Kuanquan Wang, Shuo Li.* <br>
**Base I2I Translation** <br>
CVPR 2025. [[PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Qiu_Finding_Local_Diffusion_Schrodinger_Bridge_using_Kolmogorov-Arnold_Network_CVPR_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Qiu_Finding_Local_Diffusion_Schrodinger_Bridge_using_Kolmogorov-Arnold_Network_CVPR_2025_paper.html)]
[[Github](https://github.com/PerceptionComputingLab/LDSB)] <br>

**Wasserstein Style Distribution Analysis and Transform for Stylized Image Generation** <br>
*Xi Yu, Xiang Gu, Zhihao Shi, Jian Sun.* <br>
**Image Style Transfer** <br>
ICCV 2025. [[PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Yu_Wasserstein_Style_Distribution_Analysis_and_Transform_for_Stylized_Image_Generation_ICCV_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Yu_Wasserstein_Style_Distribution_Analysis_and_Transform_for_Stylized_Image_Generation_ICCV_2025_paper.html)] <br>

**Co-Painter: Fine-Grained Controllable Image Stylization via Implicit Decoupling and Adaptive Injection** <br>
*Bowen Fu, Wei Wei, Jiaqi Tang, Jiangtao Nie, Yanyu Ye, Xiaogang Xu, Ying-Cong Chen, Lei Zhang.* <br>
**Image Style Transfer** <br>
ICCV 2025. [[PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Fu_Co-Painter_Fine-Grained_Controllable_Image_Stylization_via_Implicit_Decoupling_and_Adaptive_ICCV_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Fu_Co-Painter_Fine-Grained_Controllable_Image_Stylization_via_Implicit_Decoupling_and_Adaptive_ICCV_2025_paper.html)] <br>

**Frequency-Guided Diffusion for Training-Free Text-Driven Image Translation** <br>
*Zheng Gao, Jifei Song, Zhensong Zhang, Jiankang Deng, Ioannis Patras.* <br>
**Image Editing** <br>
ICCV 2025. [[PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Gao_Frequency-Guided_Diffusion_for_Training-Free_Text-Driven_Image_Translation_ICCV_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Gao_Frequency-Guided_Diffusion_for_Training-Free_Text-Driven_Image_Translation_ICCV_2025_paper.html)] <br>

**CreatiLayout: Siamese Multimodal Diffusion Transformer for Creative Layout-to-Image Generation** <br>
*Hui Zhang, Dexiang Hong, Yitong Wang, Jie Shao, Xinglong Wu, Zuxuan Wu, Yu-Gang Jiang.* <br>
**Layout-to-Image Generation** <br>
ICCV 2025. [[PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhang_CreatiLayout_Siamese_Multimodal_Diffusion_Transformer_for_Creative_Layout-to-Image_Generation_ICCV_2025_paper.pdf)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_CreatiLayout_Siamese_Multimodal_Diffusion_Transformer_for_Creative_Layout-to-Image_Generation_ICCV_2025_paper.html)] <br>

**OmniEdit: Building Image Editing Generalist Models Through Specialist Supervision** <br>
*Cong Wei, Zheyang Xiong, Weiming Ren, Xeron Du, Ge Zhang, Wenhu Chen.* <br>
**Image Editing** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/0113ef4642264adc2e6924a3cbbdf532-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0113ef4642264adc2e6924a3cbbdf532-Abstract-Conference.html)] <br>

**PostEdit: Posterior Sampling for Efficient Zero-Shot Image Editing** <br>
*Feng Tian, Yixuan Li, Yichao Yan, Shanyan Guan, Yanhao Ge, Xiaokang Yang.* <br>
**Image Editing** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/0252a434b18962c94910c07cd9a7fecc-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0252a434b18962c94910c07cd9a7fecc-Abstract-Conference.html)] <br>

**CLIPDrag: Combining Text-based and Drag-based Instructions for Image Editing** <br>
*Ziqi Jiang, Zhen Wang, Long Chen.* <br>
**Image Editing** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/10162500bd9745ac0d4dc321b726e49e-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/10162500bd9745ac0d4dc321b726e49e-Abstract-Conference.html)] <br>

**PixWizard: Versatile Image-to-Image Visual Assistant with Open-Language Instructions** <br>
*Weifeng Lin, Xinyu Wei, Renrui Zhang, Le Zhuo, Shitian Zhao, Siyuan Huang, Junlin Xie, Gao Peng, Hongsheng Li.* <br>
**Image Editing** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/6075d47368ddf560e92efd53264b5405-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6075d47368ddf560e92efd53264b5405-Abstract-Conference.html)] <br>

**Multi-Reward as Condition for Instruction-based Image Editing** <br>
*Xin Gu, Ming Li, Libo Zhang, Fan Chen, Longyin Wen, Tiejian Luo, Sijie Zhu.* <br>
**Image Editing** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/cc82fe357440ce3f43e1939f4f795478-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/cc82fe357440ce3f43e1939f4f795478-Abstract-Conference.html)]
[[Github](https://github.com/bytedance/Multi-Reward-Editing)] <br>

**HQ-Edit: A High-Quality Dataset for Instruction-based Image Editing** <br>
*MUDE HUI, Siwei Yang, Bingchen Zhao, Yichun Shi, Heng Wang, Peng Wang, Cihang Xie, Yuyin Zhou.* <br>
**Dataset / Evaluation** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/b639c526a942618f1dba2b7a5fa0bac0-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b639c526a942618f1dba2b7a5fa0bac0-Abstract-Conference.html)] <br>

**$\text{I}^2\text{AM}$: Interpreting Image-to-Image Latent Diffusion Models via Bi-Attribution Maps** <br>
*Junseo Park, Hyeryung Jang.* <br>
**Dataset / Evaluation** <br>
ICLR 2025. [[PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/c4a59e985de8b134328f41a47bc7dfac-Paper-Conference.pdf)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c4a59e985de8b134328f41a47bc7dfac-Abstract-Conference.html)] <br>

**AniDoc: Animation Creation Made Easier** <br>
*Yihao Meng, Hao Ouyang, Hanlin Wang, Qiuyu Wang, Wen Wang, Ka Leong Cheng, Zhiheng Liu, Yujun Shen, Huamin Qu.* <br>
**Image Colorization**, HKUST & Ant Group & NJU & ZJU & HKU <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2412.14173)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Meng_AniDoc_Animation_Creation_Made_Easier_CVPR_2025_paper.html)]
[[Project](https://yihao-meng.github.io/AniDoc_demo)] <br>

**FlowEdit: Inversion-Free Text-Based Editing Using Pre-Trained Flow Models** <br>
*Vladimir Kulikov, Matan Kleiner, Inbar Huberman-Spiegelglas, Tomer Michaeli.* <br>
**Image Editing** <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2412.08629)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Kulikov_FlowEdit_Inversion-Free_Text-Based_Editing_Using_Pre-Trained_Flow_Models_ICCV_2025_paper.html)]
[[Project](https://matankleiner.github.io/flowedit/)] <br>

**StyleStudio: Text-Driven Style Transfer with Selective Control of Style Elements** <br>
*Mingkun Lei, Xue Song, Beier Zhu, Hao Wang, Chi Zhang.* <br>
**Image Style Transfer**, AGI Lab, Westlake University & Fudan University & Nanyang Technological University & The Hong Kong University of Science and Technology (Guangzhou) <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2412.08503)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Lei_StyleStudio_Text-Driven_Style_Transfer_with_Selective_Control_of_Style_Elements_CVPR_2025_paper.html)]
[[Project](https://stylestudio-official.github.io/)] <br>

**StyleMaster: Stylize Your Video with Artistic Generation and Translation** <br>
*Zixuan Ye, Huijuan Huang, Xintao Wang, Pengfei Wan, Di Zhang, Wenhan Luo.* <br>
**Video Style Transfer**, Hong Kong University of Science and Technology & KuaiShou Technology <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2412.07744)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Ye_StyleMaster_Stylize_Your_Video_with_Artistic_Generation_and_Translation_CVPR_2025_paper.html)]
[[Project](https://zixuan-ye.github.io/stylemaster)] <br>

**UnZipLoRA: Separating Content and Style from a Single Image** <br>
*Chang Liu, Viraj Shah, Aiyu Cui, Svetlana Lazebnik.* <br>
**Image Style Transfer** <br>
ICCV 2025. [[PDF](https://arxiv.org/abs/2412.04465)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Liu_UnZipLoRA_Separating_Content_and_Style_from_a_Single_Image_ICCV_2025_paper.html)]
[[Project](https://unziplora.github.io)] <br>

**CSGO: Content-Style Composition in Text-to-Image Generation** <br>
*Peng Xing, Haofan Wang, Yanpeng Sun, wangqixun, Baixu, Hao Ai, Jen-Yuan Huang, Zechao Li.* <br>
**Image Style Transfer** <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2408.16766)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/9144c7c014bf4c30e88f650bef8f68dd-Abstract-Conference.html)]
[[Project](https://csgo-gen.github.io/)] <br>

**RB-Modulation: Training-Free Stylization using Reference-Based Modulation** <br>
*Litu Rout, Yujia Chen, Nataniel Ruiz, Abhishek Kumar, Constantine Caramanis, Sanjay Shakkottai, Wen-Sheng Chu.* <br>
**Image Style Transfer** <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2405.17401)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8f3705d6354fcecf48515cc43aa16023-Abstract-Conference.html)] <br>

**Looking Backward: Streaming Video-to-Video Translation with Feature Banks** <br>
*Feng Liang, Akio Kodaira, Chenfeng Xu, Masayoshi Tomizuka, Kurt Keutzer, Diana Marculescu.* <br>
**Video Style Transfer**, UT Austin & UC Berkeley <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2405.15757)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7280f65ed571b7b28321f2c7cf4c60c8-Abstract-Conference.html)]
[[Project](https://jeff-liangf.github.io/projects/streamv2v)] <br>

**Semantix: An Energy-guided Sampler for Semantic Style Transfer** <br>
*Huiang He, Minghui Hu, Chuanxia Zheng, Chaoyue Wang, Tat-Jen Cham.* <br>
**Image Style Transfer**, South China University of Technology <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2503.22344)]
[[Project](https://huiang-he.github.io/semantix/)]
[[Github](https://github.com/Huiang-He/Semantix-Styler)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4cf53c9fa86318d37bbeadac59c1a34d-Abstract-Conference.html)] <br>

**Contrastive Learning Guided Latent Diffusion Model for Image-to-Image Translation** <br>
*Qi Si, Bo Wang, Zhao Zhang, Mingbo Zhao, Xiaojie Jin, Mingliang Xu, Meng Wang.* <br>
**Image Editing**, Hefei University of Technology <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.20484)] <br>

**Unpaired Object-Level SAR-to-Optical Image Translation for Aircraft with Keypoints-Guided Diffusion Models** <br>
*Ruixi You, Hecheng Jia, Feng Xu.* <br>
**SAR Image Translation**, Fudan University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.19798)] <br>

**Color Conditional Generation with Sliced Wasserstein Guidance** <br>
*Alexander Lobashev, Maria Larchenko, Dmitry Guskov.* <br>
**Image Style Transfer**, Skolkovo Institute of Science and Technology <br>
NeurIPS 2025. [[PDF](https://arxiv.org/abs/2503.19034)]
[[Github](https://github.com/alobashev/sw-guidance/)]
[[Proceedings](https://papers.neurips.cc/paper_files/paper/2025/hash/f093c712465ae554e7a14a23b04afbca-Abstract-Conference.html)] <br>

**DiffV2IR: Visible-to-Infrared Diffusion Model via Vision-Language Understanding** <br>
*Lingyan Ran, Lidong Wang, Guangcong Wang, Peng Wang, Yanning Zhang.* <br>
**Infrared Image Translation**, Northwestern Polytechnical University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.19012)]
[[Project](https://diffv2ir.github.io)]
[[Github](https://github.com/LidongWang-26/DiffV2IR)] <br>

**Single-Step Bidirectional Unpaired Image Translation Using Implicit Bridge Consistency Distillation** <br>
*Suhyeon Lee, Kwanyoung Kim, Jong Chul Ye.* <br>
**Base I2I Translation**, KAIST & Samsung Research <br>
arXiv 2025; accepted at WACV 2027. [[PDF](https://arxiv.org/abs/2503.15056)]
[[Project](https://hyn2028.github.io/project_page/IBCD/index.html)] <br>

**ConsisLoRA: Enhancing Content and Style Consistency for LoRA-based Style Transfer** <br>
*Bolin Chen, Baoquan Zhao, Haoran Xie, Yi Cai, Qing Li, Xudong Mao.* <br>
**Image Style Transfer**, Sun Yat-sen University & Lingnan University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.10614)]
[[Project](https://consislora.github.io)]
[[Github](https://github.com/000linlin/ConsisLoRA)] <br>

**CM-Diff: A Single Generative Network for Bidirectional Cross-Modality Translation Diffusion Model Between Infrared and Visible Images** <br>
*Bin Hu, Chenqiang Gao, Shurui Liu, Junjie Guo, Fang Chen, Fangcen Liu.* <br>
**Infrared Image Translation**, Chongqing University of Posts and Telecommunications <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.09514)] <br>

**DyArtbank: Diverse Artistic Style Transfer via Pre-trained Stable Diffusion and Dynamic Style Prompt Artbank** <br>
*Zhanjie Zhang, Quanwei Zhang, Guangyuan Li, Junsheng Luan, Mengyuan Yang, Yun Wang, Lei Zhao.* <br>
**Image Style Transfer**, Zhejiang University & City University of Hong Kong <br>
Knowledge-Based Systems 2025. [[PDF](https://arxiv.org/abs/2503.08392)]
[[PDF(official)](https://www.sciencedirect.com/science/article/pii/S0950705125000073)]
[[Github](https://github.com/Jamie-Cheung/DyArtbank)] <br>

**AttenST: A Training-Free Attention-Driven Style Transfer Framework with Pre-Trained Diffusion Models** <br>
*Bo Huang, Wenlun Xu, Qizhuo Han, Haodong Jing, Ying Li.* <br>
**Image Style Transfer**, Northwestern Polytechnical University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2503.07307)] <br>

**SCSA: A Plug-and-Play Semantic Continuous-Sparse Attention for Arbitrary Semantic Style Transfer** <br>
*Chunnan Shang, Zhizhong Wang, Hongwei Wang, Xiangming Meng.* <br>
**Image Style Transfer**, Zhejiang University <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2503.04119)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Shang_SCSA_A_Plug-and-Play_Semantic_Continuous-Sparse_Attention_for_Arbitrary_Semantic_Style_CVPR_2025_paper.html)] <br>

**DiffuseFIST: A Fast Image-guided Style Transfer Method for Adapting Large-scale Diffusion Models** <br>
*Miaomiao Da, Qianyu Zhou, Ran Yi, Lizhuang Ma.* <br>
**Image Style Transfer**, Shanghai Jiao Tong University <br>
ICASSP 2025. [[PDF](https://ieeexplore.ieee.org/abstract/document/10889203)] <br>

**Unsupervised Image-to-Image Style Transfer via Dual-Condition Diffusion Models** <br>
*Anfei Fan, Jun Yang, Wei Li, Chiyu Zhang.* <br>
**Image Style Transfer**, Sichuan Normal University <br>
ICASSP 2025. [[PDF](https://ieeexplore.ieee.org/document/10889157)] <br>

**CAPAST: Content Affinity Preserved Arbitrary Style Transfer** <br>
*Xinyuan Zheng, Xiaojie Li, Canghong Shi, Jia He, Zhan Ao Huang, Xian Zhang.* <br>
**Image Style Transfer**, Chengdu University of Information Technology <br>
ICASSP 2025. [[PDF](https://ieeexplore.ieee.org/abstract/document/10890339)] <br>

**Low-Rank Transformer Adaptation for Arbitrary Style Transfer** <br>
*Wenjie Xu, Meichen Liu, Bihan Wen.* <br>
**Image Style Transfer**, Nanyang Technological University <br>
ICASSP 2025. [[PDF](https://ieeexplore.ieee.org/abstract/document/10887739)] <br>

**Dual-Modality Guided Artistic Style Transfer with Pre-trained Diffusion Models** <br>
*Jiaxiong Liu, Xiaolong Xiong, Jun Zhou.* <br>
**Image Style Transfer**, Southwest University <br>
ICASSP 2025. [[PDF](https://ieeexplore.ieee.org/abstract/document/10888654)]
[[Github](https://github.com/BBABM/DMG)] <br>

**SSDM: Generated image interaction method based on spatial sparsity for diffusion models** <br>
*Zhuochao Yang, Jingjing Liu, Haozhe Zhu, Jianhua Zhang, Wanquan Liu.* <br>
**Image Editing**, Shanghai University & Fudan University <br>
Neurocomputing 2025. [[PDF](https://www.sciencedirect.com/science/article/abs/pii/S0925231225004771)] <br>

**Attention Distillation: A Unified Approach to Visual Characteristics Transfer** <br>
*Yang Zhou, Xu Gao, Zichong Chen, Hui Huang.* <br>
**Image Style Transfer**, Shenzhen University <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2502.20235)]
[[Github](https://github.com/xugao97/AttentionDistillation)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_Attention_Distillation_A_Unified_Approach_to_Visual_Characteristics_Transfer_CVPR_2025_paper.html)] <br>

**ArtEditor: Learning Customized Instructional Image Editor from Few-Shot Examples** <br>
*Shijie Huang, Yiren Song, Yuxuan Zhang, Hailong Guo, Xueyin Wang, Jiaming Liu.* <br>
**Image Editing**, National University of Singapore & Tiamat & The Chinese University of Hong Kong & Beijing University of Posts and Telecommunications & Alibaba Group & Independent Researcher <br>
ICCV 2025. [[Preprint (PhotoDoodle)](https://arxiv.org/abs/2502.14397v1)]
[[Github](https://github.com/showlab/PhotoDoodle)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025/html/Huang_ArtEditor_Learning_Customized_Instructional_Image_Editor_from_Few-Shot_Examples_ICCV_2025_paper.html)] <br>

**SigStyle: Signature Style Transfer via Personalized Text-to-Image Models** <br>
*Ye Wang, Tongyuan Bai, Xuping Xie, Zili Yi, Yilin Wang, Rui Ma.* <br>
**Image Style Transfer**, Jilin University & Nanjing University & Adobe <br>
AAAI 2025. [[PDF](https://arxiv.org/abs/2502.13997)]
[[Github](https://github.com/wangyePHD/SigStyle)]
[[Project](https://wangyephd.github.io/projects/SigStyle/sigstyle.html)]
[[Proceedings](https://ojs.aaai.org/index.php/AAAI/article/view/32868)] <br>

**Generator Inversion across Paradigms and Modalities: A Unified Pre-image Perspective** <br>
*Yinan Chen, Jiangning Zhang, Yali Bi, Yuxiang Zeng, Teng Hu, Zhucun Xue, Yong Liu, Ying Tai.* <br>
**Image Inversion / Survey**, Zhejiang University & University of Science and Technology of China & University of Auckland & Shanghai Jiao Tong University & Nanjing University <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2502.11974)]
[[Github](https://github.com/RyanChenYN/ImageInversion)] <br>

**Less is More: Masking Elements in Image Condition Features Avoids Content Leakages in Style Transfer Diffusion Models** <br>
*Lin Zhu, Xinbing Wang, Chenghu Zhou, Qinying Gu, Nanyang Ye.* <br>
**Image Style Transfer**,  Shanghai Jiao Tong University & Chinese Academy of Sciences & Shanghai AI Laboratory <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2502.07466)]
[[Github](https://github.com/linllll/maskst)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a547d86953a4e36aa8a1390e6f4708e2-Abstract-Conference.html)] <br>

**UniDB: A Unified Diffusion Bridge Framework via Stochastic Optimal Control** <br>
*Kaizhen Zhu, Mokai Pan, Yuexin Ma, Yanwei Fu, Jingyi Yu, Jingya Wang, Ye Shi.* <br>
**Base I2I Translation**, ShanghaiTech University & Fudan University <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2502.05749)]
[[Github](https://github.com/UniDB-SOC/UniDB/)]
[[Proceedings](https://proceedings.mlr.press/v267/zhu25o.html)] <br>

**Inverse Bridge Matching Distillation** <br>
*Nikita Gushchin, David Li, Daniil Selikhanovych, Evgeny Burnaev, Dmitry Baranchuk, Alexander Korotin.* <br>
**Base I2I Translation**, Skolkovo Institute of Science and Technology & Yandex Research & HSE University & Artificial Intelligence Research Institute <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2502.01362)]
[[Github](https://github.com/ngushchin/IBMD)]
[[Proceedings](https://proceedings.mlr.press/v267/gushchin25b.html)] <br>

**Style transfer as data augmentation: evaluating unpaired image-to-image translation models in mammography** <br>
*Emir Ahmed, Spencer A. Thomas, Ciaran Bench.* <br>
**Medical Image Translation**, National Physical Laboratory <br>
EMBC 2025. [[PDF](https://arxiv.org/abs/2502.02475)]
[[PDF(old)](https://arxiv.org/abs/2501.17570)]
[[Proceedings](https://doi.org/10.1109/embc58623.2025.11253212)] <br>

**Training-Free Style and Content Transfer by Leveraging U-Net Skip Connections in Stable Diffusion** <br>
*Ludovica Schaerf, Andrea Alfarano, Fabrizio Silvestri, Leonardo Impett.* <br>
**Image Style Transfer**, Max Planck Society University of Zurich Zurich <br>
arXiv 2025 (CVEU Workshop poster at CVPR 2025). [[PDF](https://arxiv.org/abs/2501.14524)]
[[Presentation record](https://ludovicaschaerf.github.io/portfolio/publications/)] <br>

**Generating Realistic Forehead-Creases for User Verification via Conditioned Piecewise Polynomial Curves** <br>
*Abhishek Tandon, Geetanjali Sharma, Gaurav Jaswal, Aditya Nigam, Raghavendra Ramachandra.* <br>
**Base I2I Translation**, Indian Institute of Technology Mandi <br>
WACV Workshops 2025. [[PDF](https://arxiv.org/abs/2501.13889)]
[[Proceedings](https://doi.org/10.1109/WACVW65960.2025.00155)] <br>

**AMM-Diff: Adaptive Multi-Modality Diffusion Network for Missing Modality Imputation** <br>
*Aghiles Kebaili, Jérôme Lapuyade-Lahorgue, Pierre Vera, Su Ruan.* <br>
**Medical Image Translation**, University of Rouen-Normandy & CLCC Henri Becquerel <br>
ISBI 2025. [[PDF](https://arxiv.org/abs/2501.12840)]
[[Proceedings](https://doi.org/10.1109/isbi60581.2025.10980985)] <br>

**StyleSSP: Sampling StartPoint Enhancement for Training-free Diffusion-based Method for Style Transfer** <br>
*Ruojun Xu, Weijie Xi, Xiaodi Wang, Yongbo Mao, Zach Cheng.* <br>
**Image Style Transfer**, Zhejiang University & Dcar <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2501.11319)]
[[Github](https://github.com/bytedance/StyleSSP)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Xu_StyleSSP_Sampling_StartPoint_Enhancement_for_Training-free_Diffusion-based_Method_for_Style_CVPR_2025_paper.html)] <br>

**Origin Identification for Text-Guided Image-to-Image Diffusion Models** <br>
*Wenhao Wang, Yifan Sun, Zongxin Yang, Zhentao Tan, Zhengdong Hu, Yi Yang.* <br>
**Base I2I Translation**, University of Technology Sydney & Baidu Inc & Zhejiang University <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2501.02376)]
[[Project](https://id2icml.github.io)] <br>

**Conditional Consistency Guided Image Translation and Enhancement** <br>
*Amil Bhagat, Milind Jain, A. V. Subramanyam.* <br>
**Base I2I Translation**, Indraprastha Institute of Information Technology <br>
arXiv 2025. [[PDF](https://arxiv.org/abs/2501.01223)]
[[Github](https://github.com/amilbhagat/Conditional-Consistency-Models)] <br>

**Conditional Balance: Improving Multi-Conditioning Trade-Offs in Image Generation** <br>
*Nadav Z. Cohen, Oron Nir, Ariel Shamir.* <br>
**Image Style Transfer**, Reichman University & Microsoft Corporation <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2412.19853)]
[[Project](https://nadavc220.github.io/conditional-balance.github.io/)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Cohen_Conditional_Balance_Improving_Multi-Conditioning_Trade-Offs_in_Image_Generation_CVPR_2025_paper.html)] <br>

**Diffusion-Based Conditional Image Editing through Optimized Inference with Guidance** <br>
*Hyunsoo Lee, Minsoo Kang, Bohyung Han.* <br>
**Base I2I Translation**, ECE & Seoul National University <br>
WACV 2025. [[PDF](https://arxiv.org/abs/2412.15798)] <br>

**Efficient Fine-Tuning and Concept Suppression for Pruned Diffusion Models** <br>
*Reza Shirkavand, Peiran Yu, Shangqian Gao, Gowthami Somepalli, Tom Goldstein, Heng Huang.* <br>
**Image Style Transfer**, University of Maryland & Florida State University <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2412.15341)]
[[Github](https://github.com/rezashkv/diffusion_pruning)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Shirkavand_Efficient_Fine-Tuning_and_Concept_Suppression_for_Pruned_Diffusion_Models_CVPR_2025_paper.html)] <br>

**LineArt: A Knowledge-guided Training-free High-quality Appearance Transfer for Design Drawing with Diffusion Model** <br>
*Xi Wang, Hongzhen Li, Heng Fang, Yichen Peng, Haoran Xie, Xi Yang, Chuntao Li.* <br>
**Image Style Transfer**, KTH Royal Institute of Technology & Tokyo Institute of Technology & Japan Advanced Institute of Science and Technology (JAIST) <br>
CVPR 2025. [[PDF](https://arxiv.org/abs/2412.11519)]
[[Project](https://meaoxixi.github.io/LineArt/)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_LineArt_A_Knowledge-guided_Training-free_High-quality_Appearance_Transfer_for_Design_Drawing_CVPR_2025_paper.html)] <br>

**Tuning Timestep-Distilled Diffusion Model Using Pairwise Sample Optimization** <br>
*Zichen Miao, Zhengyuan Yang, Kevin Lin, Ze Wang, Zicheng Liu, Lijuan Wang, Qiang Qiu.* <br>
**Image Style Transfer**, Purdue University & Microsoft & AMD <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2410.03190)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/243697ace81f57daef8737ff2c5cffd3-Abstract-Conference.html)] <br>

**Prompt-Softbox-Prompt: A Free-Text Embedding Control for Image Editing** <br>
*Yitong Yang, Yinglin Wang, Jing Wang, Tian Zhang.* <br>
**Image Editing**, Shanghai University of Finance and Economics <br>
ACMMM 2025. [[PDF](https://arxiv.org/pdf/2408.13623)]
[[Github](https://github.com/huggingface/diffusers)]
[[Github](https://github.com/yangyt46/PSP)] <br>

**Diffusion Bridge Implicit Models** <br>
*Kaiwen Zheng, Guande He, Jianfei Chen, Fan Bao, Jun Zhu.* <br>
**Base I2I Translation**,  Tsinghua University & Shengshu Technology <br>
ICLR 2025. [[PDF](https://arxiv.org/abs/2405.15885)]
[[Github](https://github.com/thu-ml/DiffusionBridge)]
[[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/cb8a878dc5afad501474efa554926771-Abstract-Conference.html)] <br>

**GeoDiffuser: Geometry-Based Image Editing with Diffusion Models** <br>
*Rahul Sajnani, Jeroen Vanbaar, Jie Min, Kapil Katyal, Srinath Sridhar.* <br>
**Image Editing**, Brown University & Amazon Robotics <br>
WACV 2025. [[PDF](https://arxiv.org/abs/2404.14403)] <br>

**Dequantization and Color Transfer with Diffusion Models** <br>
*Vaibhav Vavilala, David Forsyth.* <br>
WACV 2025. [[PDF](https://arxiv.org/abs/2307.02698)] <br>

**StyO: Stylize Your Face in Only One-shot** <br>
*Bonan Li, Zicheng Zhang, Xuecheng Nie, Congying Han, Yinhan Hu, Tiande Guo.* <br>
AAAI 2025. [[PDF](https://arxiv.org/abs/2303.03231)]
[[Github](https://github.com/JiauZhang/StyO)] <br>

**Textual and Visual Prompt Fusion for Image Editing via Step-Wise Alignment** <br>
*Zhanbo Feng, Zenan Ling, Xinyu Lu, Ci Gong, Feng Zhou, Wugedele Bao, Jie Li, Fan Yang, Robert C. Qiu.* <br>
ICASSP 2025. [[PDF](https://arxiv.org/abs/2308.15854)]
[[Proceedings](https://doi.org/10.1109/icassp49660.2025.10889818)] <br>

**Diffusion-Based Visual Art Creation: A Survey and New Perspectives** <br>
*Bingyuan Wang, Qifeng Chen, Zeyu Wang.* <br>
**Survey**, The Hong Kong University of Science and Technology (Guangzhou), No. 1, Duxue Road, Dongchong Town, Nansha District., Guangzhou, Guangdong, China & The Hong Kong University of Science and Technology, Clear Water Bay, Kowloon, Hong Kong SAR, China <br>
ACM Computing Surveys 2025. [[PDF](https://arxiv.org/abs/2408.12128)]
[[Journal](https://doi.org/10.1145/3728459)] <br>

**PixelShuffler: A Simple Image Translation Through Pixel Rearrangement** <br>
*Omar Zamzam.* <br>
**Image Style Transfer**, University of Southern California <br>
ICIP 2025. [[PDF](https://arxiv.org/abs/2410.03021)]
[[Github](https://github.com/OmarSZamzam/PixelShuffler)]
[[Proceedings](https://doi.org/10.1109/icip55913.2025.11084515)] <br>

**StyleRWKV: High-Quality and High-Efficiency Style Transfer with RWKV-like Architecture** <br>
*Miaomiao Dai, Qianyu Zhou, Lizhuang Ma.* <br>
**Image Style Transfer**, Shanghai Jiao Tong University <br>
ICME 2025. [[PDF](https://arxiv.org/abs/2412.19535)]
[[Proceedings](https://doi.org/10.1109/icme59968.2025.11210137)] <br>

**Single Trajectory Distillation for Accelerating Image and Video Style Transfer** <br>
*Sijie Xu, Runqi Wang, Wei Zhu, Dejia Song, Nemo Chen, Xu Tang, Yao Hu.* <br>
**Image Style Transfer**, Xiaohongshu & ShanghaiTech University<br>
ACMMM 2025. [[PDF](https://arxiv.org/abs/2412.18945)]
[[Project](https://single-trajectory-distillation.github.io/)]
[[Proceedings](https://doi.org/10.1145/3746027.3754900)] <br>

**Training-free Color-Style Disentanglement for Constrained Text-to-Image Synthesis** <br>
*Aishwarya Agarwal, Srikrishna Karanam, Balaji Vasan Srinivasan.* <br>
**Image Style Transfer**, Adobe <br>
CVPR 2025 Workshops. [[PDF](https://arxiv.org/abs/2409.02429)]
[[Proceedings](https://doi.org/10.1109/cvprw67362.2025.00620)] <br>

**AdvI2I: Adversarial Image Attack on Image-to-Image Diffusion models** <br>
*Yaopei Zeng, Yuanpu Cao, Bochuan Cao, Yurui Chang, Jinghui Chen, Lu Lin.* <br>
**Base I2I Translation**, Pennsylvania State University <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2410.21471)]
[[Github](https://github.com/Spinozaaa/AdvI2I)]<br>
[[Proceedings](https://proceedings.mlr.press/v267/zeng25a.html)] <br>

**Conditional Image Synthesis with Diffusion Models: A Survey** <br>
*Zheyuan Zhan, Defang Chen, Jian-Ping Mei, Zhenghe Zhao, Jiawei Chen, Chun Chen, Siwei Lyu, Can Wang.* <br>
**Survey**, State Key Laboratory of Blockchain and Data Security, Zhejiang University & College of Computer Science, Zhejiang University & University at Buffalo, State University of New York & College of Computer Science, Zhejiang University of Technology & Hangzhou High-Tech Zone (Binjiang) Institute of Blockchain and Data Security <br>
Transactions on Machine Learning Research 2025. [[PDF](https://arxiv.org/abs/2409.19365)]
[[Github](https://github.com/zju-pi/Awesome-Conditional-Diffusion-Models)]
[[Journal](https://openreview.net/forum?id=ewwNKwh6SK)] <br>

**Unpaired Multi-Domain Histopathology Virtual Staining using Dual Path Prompted Inversion** <br>
*Bing Xiong, Yue Peng, RanRan Zhang, Fuqiang Chen, JiaYe He, Wenjian Qin.* <br>
**Virtual Staining**, Shenzhen Institutes of Advanced Technology <br>
AAAI 2025. [[PDF](https://arxiv.org/abs/2412.11106v1)]
[[Github](https://github.com/bairdxiong/StainPromptInversion)]
[[Proceedings](https://ojs.aaai.org/index.php/AAAI/article/view/32949)] <br>

**Multiple Noises in Diffusion Model for Semi-Supervised Multi-Domain Translation** <br>
*Tsiry Mayet, Simon Bernard, Romain Hérault, Clément Chatelain.* <br>
Transactions on Machine Learning Research 2025. [[PDF](https://arxiv.org/abs/2309.14394)]
[[Journal](https://openreview.net/forum?id=vYdT26kDYM)] <br>

[Browse all papers →](papers/2025.md)

## 2024

**One-Step Image Translation with Text-to-Image Models** <br>
*Gaurav Parmar, Taesung Park, Srinivasa Narasimhan, Jun-Yan Zhu.* <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2403.12036)]
[[Github](https://github.com/GaParmar/img2img-turbo)] <br>

**Towards Efficient Exemplar Based Image Editing with Multimodal VLMs** <br>
*Avadhoot Jadhav, Ashutosh Srivastava, Abhinav Java, Silky Singh, Tarun Ram Menta, Surgan Jandial, Balaji Krishnamurthy.* <br>
**Image Editing**, Adobe MDSR & Indian Institute of Technology, Bombay & Indian Institute of Technology, Roorkee & Microsoft Research & Stanford University & Carnegie Mellon University <br>
ECCV 2024 Workshops (AI4VA). [[PDF](https://arxiv.org/abs/2506.20155)] <br>

**EasyRef: Omni-Generalized Group Image Reference for Diffusion Models via Multimodal LLM** <br>
*Zhuofan Zong, Dongzhi Jiang, Bingqi Ma, Guanglu Song, Hao Shao, Dazhong Shen, Yu Liu, Hongsheng Li.* <br>
**Image Style Transfer**, CUHK MMLab SenseTime Research Shanghai AI Laboratory <br>
ICML 2025. [[PDF](https://arxiv.org/abs/2412.09618)]
[[Proceedings](https://proceedings.mlr.press/v267/zong25a.html)]
[[Project](https://easyref-gen.github.io/)] <br>

**UniVST: A Unified Framework for Training-free Localized Video Style Transfer** <br>
*Quanjian Song, Mingbao Lin, Wengyi Zhan, Shuicheng Yan, Liujuan Cao, Rongrong Ji.* <br>
**Video Style Transfer** <br>
TPAMI 2026. [[PDF](https://arxiv.org/abs/2410.20084)]
[[Github](https://github.com/QuanjianSong/UniVST)]
[[Project](https://quanjiansong.github.io/projects/UniVST)] <br>

**Latent Space Disentanglement in Diffusion Transformers Enables Zero-shot Fine-grained Semantic Editing** <br>
*Zitao Shuai, Chenwei Wu, Zhengxu Tang, Bowen Song, Liyue Shen.* <br>
**Image Editing**, University of Michigan <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2408.13335)] <br>

**Live2Diff: Live Stream Translation via Uni-directional Attention in Video Diffusion Models** <br>
*Zhening Xing, Gereon Fox, Yanhong Zeng, Xingang Pan, Mohamed Elgharib, Christian Theobalt, Kai Chen.* <br>
**Video Style Transfer**, Shanghai Artificial Intelligence Laboratory & Saarland Informatics Campus, Max Planck Institute for Informatics & S-Lab, Nanyang Technological University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2407.08701)]
[[Project](https://live2diff.github.io/)] <br>

**StyleShot: A Snapshot on Any Style** <br>
*Junyao Gao, Yanchen Liu, Yanan Sun, Yinhao Tang, Yanhong Zeng, Kai Chen, Cairong Zhao.* <br>
**Image Style Transfer**, Tongji University & Shanghai AI Laboratory <br>
TPAMI 2026. [[PDF](https://arxiv.org/abs/2407.01414)]
[[Project](https://styleshot.github.io/)] <br>

**ArtWeaver: Advanced Dynamic Style Integration via Diffusion Model** <br>
*Chengming Xu, Kai Hu, Qilin Wang, Donghao Luo, Jiangning Zhang, Xiaobin Hu, Yanwei Fu, Chengjie Wang.* <br>
**Image Style Transfer**, Youtu Lab, Tencent & Carnegie Mellon University & Fudan University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2405.15287)] <br>

**Customizing Text-to-Image Models with a Single Image Pair** <br>
*Maxwell Jones, Sheng-Yu Wang, Nupur Kumari, David Bau, Jun-Yan Zhu.* <br>
**Image Style Transfer**, Carnegie Mellon University & Northeastern University <br>
SIGGRAPH Asia 2024. [[PDF](https://arxiv.org/abs/2405.01536)]
[[Proceedings](https://doi.org/10.1145/3680528.3687642)]
[[Project](https://paircustomization.github.io/)] <br>

**StyleBooth: Image Style Editing with Multimodal Instruction** <br>
*Zhen Han, Chaojie Mao, Zeyinzi Jiang, Yulin Pan, Jingfeng Zhang.* <br>
**Image Style Transfer**, Tongyi Lab, Alibaba Group <br>
ICCV Workshops (HiGen) 2025. [[PDF](https://arxiv.org/abs/2404.12154)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2025W/HiGen/html/Han_StyleBooth_Image_Style_Editing_with_Multimodal_Instruction_ICCVW_2025_paper.html)]
[[Project](https://ali-vilab.github.io/stylebooth-page/)] <br>

**Break-for-Make: Modular Low-Rank Adaptations for Composable Content-Style Customization** <br>
*Yu Xu, Fan Tang, Juan Cao, Yuxin Zhang, Oliver Deussen, Weiming Dong, Jintao Li, Tong-Yee Lee.* <br>
**Image Style Transfer**, Institute of Computing Technology, Chinese Academy of Sciences & University of Chinese Academy of Sciences & Institute of Automation, Chinese Academy of Sciences & University of Konstanz & National Cheng-Kung University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2403.19456)] <br>

**Implicit Style-Content Separation using B-LoRA** <br>
*Yarden Frenkel, Yael Vinker, Ariel Shamir, Daniel Cohen-Or.* <br>
**Image Style Transfer**, Tel Aviv University & Reichman University <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2403.14572)]
[[Project](https://b-lora.github.io/B-LoRA/)] <br>

**AnyV2V: A Tuning-Free Framework For Any Video-to-Video Editing Tasks** <br>
*Max Ku, Cong Wei, Weiming Ren, Harry Yang, Wenhu Chen.* <br>
**Video Style Transfer**, University of Waterloo & Harmony.AI <br>
TMLR 2024. [[PDF](https://arxiv.org/abs/2403.14468)]
[[Github](https://github.com/TIGER-AI-Lab/AnyV2V)] <br>

**FRESCO: Spatial-Temporal Correspondence for Zero-Shot Video Translation** <br>
*Shuai Yang, Yifan Zhou, Ziwei Liu, Chen Change Loy.* <br>
**Video Style Transfer**, Wangxuan Institute of Computer Technology, Peking University & S-Lab, Nanyang Technological University <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2403.12962)]
[[Github](https://github.com/williamyang1991/FRESCO)] <br>

**Diffusion Model-Based Image Editing: A Survey** <br>
*Yi Huang, Jiancheng Huang, Yifan Liu, Mingfu Yan, Jiaxi Lv, Jianzhuang Liu, Wei Xiong, He Zhang, Liangliang Cao, Shifeng Chen.* <br>
**Survey** <br>
TPAMI 2025. [[PDF](https://arxiv.org/abs/2402.17525)]
[[Github](https://github.com/SiatMMLab/Awesome-Diffusion-Model-Based-Image-Editing-Methods)] <br>

**Visual Style Prompting with Swapping Self-Attention** <br>
*Jaeseok Jeong, Junho Kim, Yunjey Choi, Gayoung Lee, Youngjung Uh.* <br>
**Image Style Transfer**, Yonsei University & NAVER AI Lab <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2402.12974)]
[[Project](https://curryjung.github.io/VisualStylePrompt/)] <br>

**Diffutoon: High-Resolution Editable Toon Shading via Diffusion Models** <br>
*Zhongjie Duan, Chengyu Wang, Cen Chen, Weining Qian, Jun Huang.* <br>
**Video Style Transfer**, East China Normal University, Shanghai, China & Alibaba Group, Hangzhou, China <br>
IJCAI 2024. [[PDF](https://arxiv.org/abs/2401.16224)]
[[Project](https://ecnu-cilab.github.io/DiffutoonProjectPage/)]
[[Proceedings](https://www.ijcai.org/proceedings/2024/846)] <br>

**d-Sketch: Improving Visual Fidelity of Sketch-to-Image Translation with Pretrained Latent Diffusion Models without Retraining** <br>
*Prasun Roy, Saumik Bhattacharya, Subhankar Ghosh, Umapada Pal, Michael Blumenstein.* <br>
**Sketch-to-Image Translation**, University of Technology Sydney <br>
ICPR 2024. [[PDF](https://arxiv.org/abs/2502.14007)]
[[Github](https://github.com/prasunroy/dsketch)]<br>

**SHMT: Self-supervised Hierarchical Makeup Transfer via Latent Diffusion Models** <br>
*Zhaoyang Sun, Shengwu Xiong, Yaxiong Chen, Fei Du, Weihua Chen, Fan Wang, Yi Rong.* <br>
**Image Style Transfer**, Wuhan University of Technology & Alibaba & Hupan Laboratory & Shanghai AI Laboratory <br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2412.11058)]
[[Github](https://github.com/Snowfallingplum/SHMT)] <br>

**Learning Artistic Signatures: Symmetry Discovery and Style Transfer** <br>
*Emma Finn, T. Anderson Keller, Emmanouil Theodosis, Demba E. Ba.* <br>
**Image Style Transfer**, Harvard University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2412.04441)] <br>

**Structure-Aware Stylized Image Synthesis for Robust Medical Image Segmentation** <br>
*Jie Bao, Zhixin Zhou, Wen Jung Li, Rui Luo.* <br>
**Medical Image Translation**, Huaiyin Institute of Technology & Alpha Benito Research & City University of Hong Kong <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2412.04296)]
[[Github](https://github.com/luo-lorry/Stylized-Medical-Segmentation)] <br>

**Latent Schrodinger Bridge: Prompting Latent Diffusion for Fast Unpaired Image-to-Image Translation** <br>
*Jeongsol Kim, Beomsu Kim, Jong Chul Ye.* <br>
**Base I2I Translation**, KAIST <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2411.14863)] <br>

**C-DiffSET: Leveraging Latent Diffusion for SAR-to-EO Image Translation with Confidence-Guided Reliable Object Generation** <br>
*Jeonghyeok Do, Jaehyup Lee, Munchurl Kim.* <br>
**SAR Image Translation**, KAIST & KNU <br>
TCSVT 2026. [[PDF](https://arxiv.org/abs/2411.10788)]
[[Project](https://kaist-viclab.github.io/C-DiffSET_site)]
[[Github](https://github.com/KAIST-VICLab/C-DiffSET)] <br>

**Towards Multi-View Consistent Style Transfer with One-Step Diffusion via Vision Conditioning** <br>
*Yushen Zuo, Jun Xiao, Kin-Chung Chan, Rongkang Dong, Cuixin Yang, Zongqi He, Hao Xie, Kin-Man Lam.* <br>
**Image Style Transfer**, The Hong Kong Polytechnic University <br>
ECCV 2024 Workshops. [[PDF](https://arxiv.org/abs/2411.10130)]
[[Github](https://github.com/YushenZuo/OSDiffST)] <br>

**Diff-TST: Diffusion model for one-shot text-image style transfer** <br>
*Sizhe Pang, Xinyuan Chen, Yangchen Xie, Hongjian Zhan, Bing Yin, Yue Lu.* <br>
**Image Style Transfer**, East China Normal University & Shanghai AI Lab <br>
Expert Systems with Applications 2025. [[PDF](https://www.sciencedirect.com/science/article/pii/S0957417424026149)] <br>

**Multi-layer Feature Fusion based Image Style Transfer with Arbitrary Text Condition** <br>
*Yue Yua, Jingshuo Xing, Nengli Li.* <br>
**Image Style Transfer**, Beijing Institute of Technology <br>
Signal Processing: Image Communication 2025. [[PDF](https://www.sciencedirect.com/science/article/pii/S0923596524001449)] <br>

**DiT4Edit: Diffusion Transformer for Image Editing** <br>
*Kunyu Feng, Yue Ma, Bingyuan Wang, Chenyang Qi, Haozhe Chen, Qifeng Chen, Zeyu Wang.* <br>
**Image Editing**, PKU & HKUST <br>
AAAI 2025. [[PDF](https://arxiv.org/pdf/2411.03286)]
[[Github](https://github.com/fkyyyy/DiT4Edit)] <br>

**Beyond Color and Lines: Zero-Shot Style-Specific Image Variations with Coordinated Semantics** <br>
*Jinghao Hu, Yuhe Zhang, GuoHua Geng, Liuyuxin Yang, JiaRui Yan, Jingtao Cheng, YaDong Zhang, Kang Li.* <br>
**Image Style Transfer**, Northwest University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2410.18537)] <br>

**StyleAdapter: A Unified Stylized Image Generation Model** <br>
*Zhouxia Wang, Xintao Wang, Liangbin Xie, Zhongang Qi, Ying Shan, Wenping Wang, Ping Luo.* <br>
**Image Style Transfer**, The University of Hong Kong & Tencent PCG <br>
IJCV 2024. [[PDF1](https://link.springer.com/article/10.1007/s11263-024-02253-x)]
[[PDF2](https://openreview.net/pdf?id=NaxbdRi8Rv)] <br>
[[PDF](https://arxiv.org/abs/2309.01770)] <br>

**FashionR2R: Texture-preserving Rendered-to-Real Image Translation with Diffusion Models** <br>
*Rui Hu, Qian He, Gaofeng He, Jiedong Zhuang, Huang Chen, Huafeng Liu, Huamin Wang.* <br>
**Else Papers**, Zhejiang University & Style3D Research <br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2410.14429)]
[[Project](https://rickhh.github.io/FashionR2R/)]
[[Github](https://github.com/Style3D/FashionR2R)] <br>

**HiCo: Hierarchical Controllable Diffusion Model for Layout-to-image Generation** <br>
*Bo Cheng, Yuhang Ma, Liebucha Wu, Shanyuan Liu, Ao Ma, Xiaoyu Wu, Dawei Leng, Yuhui Yin.* <br>
**Layout2Image**, 360 AI Research <br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2410.14324)]
[[Github](https://github.com/360CVGroup/HiCo_T2I)] <br>

**Harnessing the Latent Diffusion Model for Training-Free Image Style Transfer** <br>
*Kento Masui, Mayu Otani, Masahiro Nomura, Hideki Nakayama.* <br>
**Image Style Transfer**, CyberAgent <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2410.01366)] <br>

**EBDM: Exemplar-guided Image Translation with Brownian-bridge Diffusion Models** <br>
*Eungbean Lee, Somi Jeong, Kwanghoon Sohn.* <br>
**Base I2I Translation**, Yonsei University & NAVER LABS & KIST <br>
ECCV 2024, [[PDF](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/02096.pdf)]
[[Github](https://github.com/eungbean/ebdm)] <br>

**A Training-Free Latent Diffusion Style Transfer Method** <br>
*Zhengtao Xiang, Xing Wan, Libo Xu, Xin Yu, Yuhan Mao.* <br>
**Image Style Transfer**, Hubei University of Automotive Technology <br>
Information 2024. [[PDF](https://www.mdpi.com/2078-2489/15/10/588/pdf?version=1727347041)] <br>

**Cross-conditioned Diffusion Model for Medical Image to Image Translation** <br>
*Zhaohu Xing, Sicheng Yang, Sixiang Chen, Tian Ye, Yijun Yang, Jing Qin, Lei Zhu.* <br>
**Medical Image Translation**, HKUST <br>
miccai 2024. [[PDF](https://arxiv.org/abs/2409.08500)] <br>

**MagicStyle: Portrait Stylization Based on Reference Image** <br>
*Zhaoli Deng, Kaibin Zhou, Fanyi Wang, Zhenpeng Mi.* <br>
**Image Style Transfer**, Honor & Tongji University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2409.08156)] <br>

**Diffusion-Based Image-to-Image Translation by Noise Correction via Prompt Interpolation** <br>
*Junsung Lee, Minsoo Kang, Bohyung Han.* <br>
**Base I2I Translation**, ECE & Seoul National University <br>
ECCV 2024, [[PDF](https://arxiv.org/abs/2409.08077)]
[[Github](https://github.com/jslee525/PIC)] <br>

**TCDiff: Triple Condition Diffusion Model with 3D Constraints for Stylizing Synthetic Faces** <br>
*Bernardo Biesseck, Pedro Vidal, Luiz Coelho, Roger Granada, David Menotti.* <br>
**Face style**, Federal University of Parana <br>
SIBGRAPI 2024. [[PDF](https://arxiv.org/abs/2409.03600)]
[[Github](https://github.com/BOVIFOCR/tcdiff)]
[[Proceedings](https://doi.org/10.1109/sibgrapi62404.2024.10716345)] <br>

**StyleTokenizer: Defining Image Style by a Single Instance for Controlling Diffusion Models** <br>
*Wen Li, Muyuan Fang, Cheng Zou, Biao Gong, Ruobing Zheng, Meng Wang, Jingdong Chen, Ming Yang.* <br>
**Image Style Transfer**, Ant Group <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2409.02543)]
[[Github](https://github.com/alipay/style-tokenizer)] <br>

**Seed-to-Seed: Unpaired Image Translation in Diffusion Seed Space** <br>
*Or Greenberg, Eran Kishon, Dani Lischinski.* <br>
**Base I2I Translation**, The Hebrew University of Jerusalem & GM R&D <br>
BMVC 2025. [[PDF](https://arxiv.org/abs/2409.00654)]
[[Proceedings](https://bmvc2025.bmva.org/proceedings/154/)] <br>

**JieHua Paintings Style Feature Extracting Model using Stable Diffusion with ControlNet** <br>
*Yujia Gu, Haofeng Li, Xinyu Fang, Zihan Peng, Yinan Peng.* <br>
**Image Style Transfer**, California State University et al. <br>
ICCSMT 2024. [[PDF](https://arxiv.org/abs/2408.11744)]
[[Proceedings](https://doi.org/10.1145/3708036.3708097)] <br>

**FAGStyle: Feature Augmentation on Geodesic Surface for Zero-shot Text-guided Diffusion Image Style Transfer** <br>
*Yuexing Han, Liheng Ruan, Bing Wang.* <br>
**Image Style Transfer**, Shanghai University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2408.10533)]
[[Github](https://github.com/P2i42/FAGStyle)] <br>

**SurgicaL-CD: Generating Surgical Images via Unpaired Image Translation with Latent Consistency Diffusion Models** <br>
*Danush Kumar Venkatesh, Dominik Rivoir, Micha Pfeiffer, Stefanie Speidel.* <br>
**Medical Image Translation**, NCT/UCC Dresden et al. <br>
ECCV 2024 Workshops (Synthetic Data for Computer Vision). [[PDF](https://arxiv.org/abs/2408.09822)]
[[Proceedings](https://doi.org/10.1007/978-3-031-91907-7_13)]
[[Github](https://gitlab.com/nct_tso_public/gan2diffusion)] <br>

**Conditional Brownian Bridge Diffusion Model for VHR SAR to Optical Image Translation** <br>
*Seon-Hoon Kim, Dae-won Chung.* <br>
**SAR Image Translation**, Korea National University of Science and Technology et al. <br>
IEEE Geoscience and Remote Sensing Letters 2025. [[PDF](https://arxiv.org/abs/2408.07947)]
[[Journal](https://doi.org/10.1109/LGRS.2025.3562401)]
[[Github](https://github.com/egshkim/ConditionalBBDM-for-VHR-SAR-to-Optical)] <br>

**D2Styler: Advancing Arbitrary Style Transfer with Discrete Diffusion Methods** <br>
*Onkar Susladkar, Gayatri Deshmukh, Sparsh Mittal, Parth Shastri.* <br>
**Image Style Transfer**, Indian Institute of Technology et al. <br>
ICPR 2024. [[PDF](https://arxiv.org/abs/2408.03558)]
[[Proceedings](https://doi.org/10.1007/978-3-031-78172-8_5)]
[[Github](https://github.com/onkarsus13/d2styler)] <br>

**Smoothed Energy Guidance: Guiding Diffusion Models with Reduced Energy Curvature of Attention** <br>
*Susung Hong.* <br>
**Else Papers**, Korea University<br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2408.00760)]
[[Github](https://github.com/susunghong/seg-sdxl)] <br>

**TurboEdit: Text-Based Image Editing Using Few-Step Diffusion Models** <br>
*Gilad Deutch, Rinon Gal, Daniel Garibi, Or Patashnik, Daniel Cohen-Or.* <br>
**Image Editing**, Tel-Aviv University & NVIDIA <br>
SIGGRAPH Asia 2024 Conference Papers. [[PDF](https://arxiv.org/abs/2408.00735)]
[[Github](https://github.com/GiilDe/turbo-edit)]
[[Project](https://turboedit-paper.github.io/)] <br>

**Z*: Zero-shot Style Transfer via Attention Reweighting** <br>
*Yingying Deng, Xiangyu He, Fan Tang, Weiming Dong.* <br>
**Image Style Transfer**, Chinese Academy of Sciences <br>
CVPR 2024. [[PDF](https://openaccess.thecvf.com/content/CVPR2024/papers/Deng_Z_Zero-shot_Style_Transfer_via_Attention_Reweighting_CVPR_2024_paper.pdf)]
[[PDF(old)](https://arxiv.org/abs/2311.16491)]
[[Github](https://github.com/HolmesShuan/Zero-shot-Style-Transfer-via-Attention-Rearrangement)] <br>

**A Diffusion Model Translator for Efficient Image-to-Image Translation** <br>
*Mengfei Xia, Yu Zhou, Ran Yi, Yong-Jin Liu, Wenping Wang.* <br>
**Base I2I Translation**, Tsinghua University & Shanghai Jiao Tong University & Texas A&M University <br>
TPAMI 2024. [[PDF](https://ieeexplore.ieee.org/abstract/document/10614866)]
[[Github](https://github.com/THU-LYJ-Lab/dmt)] <br>
[[PDF](https://arxiv.org/abs/2502.00307)] <br>

**InstantStyle-Plus: Style Transfer with Content-Preserving in Text-to-Image Generation** <br>
*Haofan Wang, Peng Xing, Renyuan Huang, Hao Ai, Qixun Wang, Xu Bai.* <br>
**Image Style Transfer**, InstantX Team <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2407.00788)]
[[Project](https://instantstyle-plus.github.io/)]
[[Github](https://github.com/instantx-research/instantstyle-plus)] <br>

**SAR to Optical Image Translation with Color Supervised Diffusion Model** <br>
*Xinyu Bai, Feng Xu.* <br>
**SAR Image Translation**, Fudan University <br>
IGARSS 2024. [[PDF](https://arxiv.org/abs/2407.16921)]
[[Proceedings](https://doi.org/10.1109/igarss53475.2024.10640647)] <br>

**A Survey of Text Style Transfer: Applications and Ethical Implications** <br>
*Sourabrata Mukherjee, Mateusz Lango, Zdenek Kasner, Ondrej Dušek.* <br>
**Else Papers**, Charles University <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2407.16737)] <br>

**SMooDi: Stylized Motion Diffusion Model** <br>
*Lei Zhong, Yiming Xie, Varun Jampani, Deqing Sun, Huaizu Jiang.* <br>
**Motion Transfer**, Northeastern University & Stability AI & Google Research <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2407.12783)]
[[Github](https://github.com/neu-vi/SMooDi)]
[[Project](https://neu-vi.github.io/SMooDi/)] <br>

**PID: Physics-Informed Diffusion Model for Infrared Image Generation** <br>
*Fangyuan Mao, Jilin Mei, Shun Lu, Fuyang Liu, Liang Chen, Fangzhou Zhao, Yu Hu.* <br>
**Infrared Image Translation**, Chinese Academy of Sciences <br>
Pattern Recognition 2026. [[PDF](https://arxiv.org/abs/2407.09299)]
[[Github](https://github.com/fangyuanmao/pid)] <br>

**AirSketch: Generative Motion to Sketch** <br>
*Hui Xian Grace Lim, Xuanming Cui, Yogesh S Rawat, Ser-Nam Lim.* <br>
**Else Papers**, University of Central Florida <br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2407.08906)]
[[Github](https://github.com/hxgr4ce/AirSketch)] <br>

**VisioBlend: Sketch and Stroke-Guided Denoising Diffusion Probabilistic Model for Realistic Image Generation** <br>
*Harshkumar Devmurari, Gautham Kuckian, Prajjwal Vishwakarma, Krunali Vartak.* <br>
**Sketch-to-Image Translation**, Vidyavardhini’s College of Engineering and Technology <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2407.05209)] <br>

**Slice-Consistent 3D Volumetric Brain CT-to-MRI Translation with 2D Brownian Bridge Diffusion Model** <br>
*Kyobin Choo, Youngjun Jun, Mijin Yun, Seong Jae Hwang.* <br>
**Medical Image Translation**, Yonsei University <br>
MICCAI 2024. [[PDF](https://arxiv.org/abs/2407.05059)]
[[Github](https://github.com/MICV-yonsei/CT2MRI)] <br>

**Every Pixel Has its Moments: Ultra-High-Resolution Unpaired Image-to-Image Translation via Dense Normalization** <br>
*Ming-Yang Ho, Che-Ming Wu, Min-Sheng Wu, Yufeng Jane Tseng.* <br>
**Base I2I Translation**, National Taiwan University & Amazon Web Services & aetherAI <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2407.04245)]
[[Project](https://kaminyou.com/Dense-Normalization/)]
[[Github](https://github.com/Kaminyou/Dense-Normalization)] <br>

**Frequency-Controlled Diffusion Model for Versatile Text-Guided Image-to-Image Translation** <br>
*Xiang Gao, Zhengbo Xu, Junhan Zhao, Jiaying Liu.* <br>
**Base I2I Translation**, Peking University <br>
AAAI 2024. [[PDF](https://arxiv.org/abs/2407.03006)]
[[Github](https://github.com/xianggao1102/fcdiffusion)]
[[Project](https://xianggao1102.github.io/FCDiffusion/)] <br>

**MUMU: Bootstrapping Multimodal Image Generation from Text-to-Image Data** <br>
*William Berman, Alexander Peysakhovich.* <br>
**Else Papers**, Residence Sutter Hill Ventures <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2406.18790)] <br>

**Regularized Distribution Matching Distillation for One-step Unpaired Image-to-Image Translation** <br>
*Denis Rakitin, Ivan Shchekotov, Dmitry Vetrov.* <br>
**Base I2I Translation**, HSE University <br>
ICML 2024 workshop. [[PDF](https://arxiv.org/abs/2406.14762)] <br>

**AnyTrans: Translate AnyText in the Image with Large Scale Models** <br>
*Zhipeng Qian, Pei Zhang, Baosong Yang, Kai Fan, Yiwei Ma, Derek F. Wong, Xiaoshuai Sun, Rongrong Ji.* <br>
**Else Papers**, Xiamen University & Alibaba Group Inc <br>
EMNLP 2024. [[PDF](https://arxiv.org/abs/2406.11432)]
[[Github](https://github.com/qzp2018/AnyTrans)] <br>

**Rethinking Score Distillation as a Bridge Between Image Distributions** <br>
*David McAllister, Songwei Ge, Jia-Bin Huang, David W. Jacobs, Alexei A. Efros, Aleksander Holynski, Angjoo Kanazawa.* <br>
**Else Papers**, UC Berkeley & University of Maryland <br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2406.09417)]
[[Project](https://sds-bridge.github.io/)]
[[Github](https://github.com/davidmcall/SDS-Bridge)] <br>

**PASTA: Pathology-Aware MRI to PET Cross-Modal Translation with Diffusion Models** <br>
*Yitong Li, Igor Yakushev, Dennis M. Hedderich, Christian Wachinger.* <br>
**Medical Image Translation**, Technical University of Munich & MCML <br>
MICCAI 2024. [[PDF](https://arxiv.org/abs/2405.16942)]
[[Github](https://github.com/ai-med/pasta)] <br>

**Fast-DDPM: Fast Denoising Diffusion Probabilistic Models for Medical Image-to-Image Generation** <br>
*Hongxu Jiang, Muhammad Imran, Linhai Ma, Teng Zhang, Yuyin Zhou, Muxuan Liang, Kuang Gong, Wei Shao.* <br>
**Medical Image Translation**, University of Florida & University of California <br>
IEEE JBHI 2025. [[PDF](https://arxiv.org/abs/2405.14802)]
[[Github](https://github.com/mirthai/fast-ddpm)] <br>

**Self-Consistent Recursive Diffusion Bridge for Medical Image Translation** <br>
*Jose-Luis Poza-Lujan, Pedro Uribe-Chavert, Juan-Luis Posadas-Yagüe.* <br>
**Medical Image Translation**, Bilkent University & University of Illinois Urbana-Champaign <br>
Medical Image Analysis 2025. [[PDF](http://arxiv.org/abs/2405.06789v1)]
[[PDF(old)](https://arxiv.org/abs/2405.06789)]
[[Github](https://github.com/icon-lab/SelfRDB)] <br>

**F2FLDM: Latent Diffusion Models with Histopathology Pre-Trained Embeddings for Unpaired Frozen Section to FFPE Translation** <br>
*Man M. Ho, Shikha Dubey, Yosep Chong, Beatrice Knudsen, Tolga Tasdizen.* <br>
**Medical Image Translation**, University of Utah & The Catholic University of Korea College of Medicine <br>
WACV 2025. [[PDF](https://arxiv.org/abs/2404.12650)]
[[Proceedings](https://openaccess.thecvf.com/content/WACV2025/html/Ho_F2FLDM_Latent_Diffusion_Models_with_Histopathology_Pre-Trained_Embeddings_for_Unpaired_WACV_2025_paper.html)]
[[Github](https://github.com/minhmanho/f2f_ldm)]
[[Project](https://minhmanho.github.io/f2f_ldm/)] <br>

**Towards Highly Realistic Artistic Style Transfer via Stable Diffusion with Step-aware and Layer-aware Prompt** <br>
*Zhanjie Zhang, Quanwei Zhang, Huaizhong Lin, Wei Xing, Juncheng Mo, Shuaicheng Huang, Jinheng Xie, Guangyuan Li, Junsheng Luan, Lei Zhao, Dalong Zhang, Lixia Chen.* <br>
**Image Style Transfer**, Zhejiang University <br>
IJCAI 2024. [[PDF](https://arxiv.org/abs/2404.11474)]
[[Github](https://github.com/jamie-cheung/lsast)] <br>

**Multisensor Diffusion-Driven Optical Image Translation for Large-Scale Applications** <br>
*Joao Gabriel Vinholi, Marco Chini, Anis Amziane, Renato Machado, Danilo Silva, Patrick Matgen.* <br>
**Base I2I Translation**, Luxembourg Institute of Science and Technology <br>
IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing 2025. [[PDF](https://arxiv.org/abs/2404.11243)]
[[Journal](https://doi.org/10.1109/JSTARS.2024.3506032)] <br>

**MultiColor: Image Colorization by Learning from Multiple Color Spaces** <br>
*Xiangcheng Du, Zhao Zhou, Xingjiao Wu, Yanlong Wang, Zhuoyao Wang, Yingbin Zheng, Cheng Jin.* <br>
**Image Colorization**, Fudan University <br>
ACMMM 2024. [[PDF](https://openreview.net/pdf?id=Zo4P2F7xLY)] <br>

**Tackling Structural Hallucination in Image Translation with Local Diffusion** <br>
*Seunghoi Kim, Chen Jin, Tom Diethe, Matteo Figini, Henry F. J. Tregidgo, Asher Mullokandov, Philip Teare, Daniel C. Alexander.* <br>
**Base I2I Translation**, University College London <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2404.05980)]
[[Github](https://github.com/edshkim98/LocalDiffusion-Hallucination)] <br>

**Automatic Controllable Colorization via Imagination** <br>
*Xiaoyan Cong, Yue Wu, Qifeng Chen, Chenyang Lei.* <br>
**Image Colorization**, CAIR, HKISI-CAS et al. <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2404.05661)]
[[Project](https://xy-cong.github.io/imagine-colorization/)]
[[Github](https://github.com/xy-cong/imagine-colorization)] <br>

**InstantStyle: Free Lunch towards Style-Preserving in Text-to-Image Generation** <br>
*Haofan Wang, Matteo Spinelli, Qixun Wang, Xu Bai, Zekui Qin, Anthony Chen.* <br>
**Image Style Transfer**, InstantX Team <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2404.02733)]
[[Project](https://instantstyle.github.io)]
[[Github](https://github.com/instantX-research/InstantStyle)]
[[Github](https://github.com/InstantStyle/InstantStyle)] <br>

**DEADiff: An Efficient Stylization Diffusion Model with Disentangled Representations** <br>
*Tianhao Qi, Shancheng Fang, Yanze Wu, Hongtao Xie, Jiawei Liu, Lang Chen, Qian He, Yongdong Zhang.* <br>
**Image Style Transfer**, University of Science and Technology of China & ByteDance <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2403.06951)]
[[PDF2](https://openaccess.thecvf.com/content/CVPR2024/papers/Qi_DEADiff_An_Efficient_Stylization_Diffusion_Model_with_Disentangled_Representations_CVPR_2024_paper.pdf)]
[[Project](https://tianhao-qi.github.io/DEADiff/)]
[[Github](https://github.com/bytedance/DEADiff)] <br>

**One-Shot Structure-Aware Stylized Image Synthesis** <br>
*Hansam Cho, Jonghyun Lee, Seunggyu Chang, Yonghyun Jeong.* <br>
**Image Style Transfer**, Korea University & NAVER Cloud <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2402.17275v1)]
[[Github](https://github.com/hansam95/osasis)] <br>

**UnlearnCanvas: Stylized Image Dataset for Enhanced Machine Unlearning Evaluation in Diffusion Models** <br>
*Yihua Zhang, Yimeng Zhang, Yuguang Yao, Jinghan Jia, Jiancheng Liu, Xiaoming Liu, Sijia Liu.* <br>
**Image Style Transfer**, Michigan State University & IBM Research & Cisco Research <br>
NeurIPS 2024. [[PDF](https://arxiv.org/abs/2402.11846)]
[[Github](https://github.com/OPTML-Group/UnlearnCanvas)] <br>

**Control Color: Multimodal Diffusion-based Interactive Image Colorization** <br>
*Zhexin Liang, Zhaochen Li, Shangchen Zhou, Chongyi Li, Chen Change Loy.* <br>
**Image Colorization**, Nanyang Technological University <br>
IJCV 2025. [[PDF](https://arxiv.org/abs/2402.10855)]
[[Github](https://github.com/ZhexinLiang/Control-Color)]
[[Project](https://zhexinliang.github.io/Control_Color/)] <br>

**Diffusion Model Compression for Image-to-Image Translation** <br>
(Task-Oriented Diffusion Model Compression) <br>
*Geonung Kim, Beomsu Kim, Eunhyeok Park, Sunghyun Cho.* <br>
**Else Papers**, POSTECH <br>
ACCV 2024. [[PDF](https://arxiv.org/abs/2401.17547)]
[[Project](https://kimgeonung.github.io/id-compression/)]
[[Github](https://github.com/KIMGEONUNG/ID-compression)] <br>

**Image Translation as Diffusion Visual Programmers** <br>
*Cheng Han, James C. Liang, Qifan Wang, Majid Rabbani, Sohail Dianat, Raghuveer Rao, Ying Nian Wu, Dongfang Liu.* <br>
**Base I2I Translation**, Rochester Institute of Technology & Meta AI <br>
ICLR 2024. [[PDF](https://arxiv.org/abs/2401.09742)] <br>

**HiCAST: Highly Customized Arbitrary Style Transfer with Adapter Enhanced Diffusion Models** <br>
*Hanzhang Wang, Haoran Wang, Jinze Yang, Zhongrui Yu, Zeke Xie, Lei Tian, Xinyan Xiao, Junjun Jiang, Xianming Liu, Mingming Sun.* <br>
**Image Style Transfer**, Harbin Institute of Technology & Baidu <br>
arXiv 2024. [[PDF](https://arxiv.org/abs/2401.05870)]
[[Github](https://github.com/wd1511/HiCAST)] <br>

**Adaptive latent diffusion model for 3d medical image to image translation: Multi-modal magnetic resonance imaging study** <br>
*Jonghun Kim, Hyunjin Park.* <br>
**Medical Image Translation**, Sungkyunkwan University <br>
WACV 2024. [[Paper](https://openaccess.thecvf.com/content/WACV2024/papers/Kim_Adaptive_Latent_Diffusion_Model_for_3D_Medical_Image_to_Image_WACV_2024_paper.pdf)]
[[Github](https://github.com/jongdory/aldm)] <br>

**Artfusion: A Diffusion Model-Based Style Synthesis Framework for Portraits** <br>
*Hyemin Yang, Heekyung Yang, Kyungha Min.* <br>
**Image Style Transfer**, Sangmyung University <br>
Electronics 2024. [[Paper](https://www.mdpi.com/2079-9292/13/3/509)] <br>

**MirrorDiffusion: Stabilizing Diffusion Process in Zero-shot Image Translation by Prompts Redescription and Beyond** <br>
*Yupei Lin, Xiaoyu Xian, Yukai Shi, Liang Lin.* <br>
**Base I2I Translation**, Guangdong University of Technology & CRRC Academy & Sun Yat-sen University <br>
IEEE Signal Processing Letters(SPL) 2024. [[PDF](https://arxiv.org/abs/2401.03221)]
[[Project](https://mirrordiffusion.github.io)]
[[Github](https://github.com/MirrorDiffusion/MirrorDiffusion)] <br>

**Style Injection in Diffusion: A Training-free Approach for Adapting Large-scale Diffusion Models for Style Transfer** <br>
*Jiwoo Chung, Sangeek Hyun, Jae-Pil Heo.* <br>
**Image Style Transfer**, Sungkyunkwan University <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2312.09008)]
[[Github](https://github.com/jiwoogit/StyleID)]
[[Project](https://jiwoogit.github.io/StyleID_site)] <br>

**ZipLoRA: Any Subject in Any Style by Effectively Merging LoRAs** <br>
*Viraj Shah, Nataniel Ruiz, Forrester Cole, Erika Lu, Svetlana Lazebnik, Yuanzhen Li, Varun Jampani.* <br>
**Image Style Transfer**, Google Research & UIUC <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2311.13600)]
[[Project](https://ziplora.github.io)]
[[Github](https://github.com/mkshing/ziplora-pytorch)] <br>

**Cross-Image Attention for Zero-Shot Appearance Transfer** <br>
*Yuval Alaluf, Daniel Garibi, Or Patashnik, Hadar Averbuch-Elor, Daniel Cohen-Or.* <br>
**Image Style Transfer**, Tel Aviv University <br>
SIGGRAPH 2024. [[PDF](https://arxiv.org/abs/2311.03335)]
[[Project](https://garibida.github.io/cross-image-attention/)]
[[Github](https://github.com/garibida/cross-image-attention)] <br>

**DreamStyler: Paint by Style Inversion with Text-to-Image Diffusion Models** <br>
*Namhyuk Ahn, Junsoo Lee, Chunggi Lee, Kunhee Kim, Daesik Kim, Seung-Hun Nam, Kibeom Hong.* <br>
AAAI 2024. [[PDF](https://arxiv.org/abs/2309.06933)]
[[Project](https://nmhkahn.github.io/dreamstyler/)]
[[Github](https://github.com/nmhkahn/dreamstyler)] <br>

**SSMG: Spatial-Semantic Map Guided Diffusion Model for Free-form Layout-to-Image Generation** <br>
*Chengyou Jia, Minnan Luo, Zhuohang Dang, Guang Dai, Xiaojun Chang, Mengmeng Wang, Jingdong Wang.* <br>
AAAI 2024. [[PDF](https://arxiv.org/abs/2308.10156)] <br>

**MeDM: Mediating Image Diffusion Models for Video-to-Video Translation with Temporal Correspondence Guidance** <br>
*Ernie Chu, Tzuhsuan Huang, Shuo-Yen Lin, Jun-Cheng Chen.* <br>
AAAI 2024. [[PDF](https://arxiv.org/abs/2308.10079)]
[[Project](https://medm2023.github.io/)]
[[Github](https://github.com/jwliao1209/diffqrcode)] <br>

**Unpaired Image-to-Image Translation via Neural Schrödinger Bridge** <br>
*Beomsu Kim, Gihyun Kwon, Kwanyoung Kim, Jong Chul Ye.* <br>
ICLR 2024. [[PDF](https://arxiv.org/abs/2305.15086)]
[[Github](https://github.com/cyclomon/UNSB)] <br>

**PAIR-Diffusion: A Comprehensive Multimodal Object-Level Image Editor** <br>
*Vidit Goel, Elia Peruzzo, Yifan Jiang, Dejia Xu, Xingqian Xu, Nicu Sebe, Trevor Darrell, Zhangyang Wang, Humphrey Shi.* <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2303.17546)]
[[Github](https://github.com/Picsart-AI-Research/PAIR-Diffusion)]
[[Project](https://vidit98.github.io/publication/conference-paper/pair_diff.html)] <br>

**Training-free Content Injection using h-space in Diffusion Models** <br>
*Jaeseok Jeong, Mingi Kwon, Youngjung Uh.* <br>
WACV 2024. [[PDF](https://arxiv.org/abs/2303.15403)]
[[Project](https://curryjung.github.io/DiffStyle/)]
[[Github](https://github.com/curryjung/DiffStyle_official)]
[[Project](https://curryjung.github.io/InjectFusion/)]
[[Proceedings](https://doi.org/10.1109/wacv57701.2024.00507)] <br>

**MedPrompt: Cross-Modal Prompting for Multi-Task Medical Image Translation** <br>
*Xuhang Chen, Shenghong Luo, Chi-Man Pun, Shuqiang Wang.* <br>
**Medical Image Translation**, Shenzhen Institutes of Advanced Technology & University of Macau <br>
PRCV 2024. [[PDF](https://arxiv.org/abs/2310.02663)]
[[Proceedings](https://doi.org/10.1007/978-981-97-8496-7_5)] <br>

**EPEdit: Redefining Image Editing with Generative AI and User-Centric Design** <br>
*Hoang-Phuc Nguyen, Dinh-Khoi Vo, Trong-Le Do, Hai-Dang Nguyen, Tan-Cong Nguyen, Vinh-Tiep Nguyen, Tam V. Nguyen, Khanh-Duy Le, Minh-Triet Tran, Trung-Nghia Le.* <br>
**Image Editing**, University of Science, VNU-HCM, Ho Chi Minh City, Vietnam & Vietnam National University, Ho Chi Minh City, Vietnam & University of Information Technology, VNU-HCM, Vietnam & University of Dayton, Dayton, Ohio, United States <br>
SOICT 2024 (proceedings published in 2025). [[PDF](https://arxiv.org/abs/2606.24057)]
[[Proceedings](https://doi.org/10.1007/978-981-96-4288-5_22)] <br>

**Personalized Face Inpainting with Diffusion Models by Parallel Visual Attention** <br>
*Jianjin Xu, Saman Motamed, Praneetha Vaddamanu, Chen Henry Wu, Christian Haene, Jean-Charles Bazin, Fernando de la Torre.* <br>
**Image Editing**, Carnegie Mellon University <br>
WACV 2024. [[PDF](https://arxiv.org/abs/2312.03556)]
[[Proceedings](https://doi.org/10.1109/wacv57701.2024.00535)] <br>

**Cartoondiff: Training-free Cartoon Image Generation with Diffusion Transformer Models** <br>
*Feihong He, Gang Li, Lingyu Si, Leilei Yan, Shimeng Hou, Hongwei Dong, Fanzhang Li.* <br>
ICASSP 2024. [[PDF](https://arxiv.org/abs/2309.08251)]
[[Project](https://cartoondiff.github.io)]
[[Github](https://github.com/CartoonDiff/CartoonDiff)]
[[Proceedings](https://doi.org/10.1109/icassp48485.2024.10447821)] <br>

**Illumination and Shadows in Head Rotation: experiments with Denoising Diffusion Models** <br>
*Andrea Asperti, Gabriele Colasuonno, Antonio Guerra.* <br>
Electronics 2024. [[PDF](https://arxiv.org/abs/2308.06057)]
[[Github](https://github.com/asperti/head-rotation)]
[[Journal](https://doi.org/10.3390/electronics13153091)] <br>

**Latent Diffusion Counterfactual Explanations** <br>
*Simon Schrodi, Karim Farid, Max Argus, Thomas Brox.* <br>
**Base I2I Translation**, University of Freiburg <br>
DAGM GCPR 2024. [[PDF](https://arxiv.org/abs/2310.06668)]
[[Github](https://github.com/lmb-freiburg/ldce)]
[[Proceedings](https://doi.org/10.1007/978-3-031-85181-0_19)] <br>

**PAI-Diffusion: Constructing and Serving a Family of Open Chinese Diffusion Models for Text-to-image Synthesis on the Cloud** <br>
*Chengyu Wang, Zhongjie Duan, Bingyan Liu, Xinyi Zou, Cen Chen, Kui Jia, Jun Huang.* <br>
ACL 2024 System Demonstrations. [[PDF](https://arxiv.org/abs/2309.05534)]
[[Proceedings](https://aclanthology.org/2024.acl-demos.1/)] <br>

[Browse all papers →](papers/2024.md)

## 2023

**Zero-shot Image-to-Image Translation** <br>
*Gaurav Parmar, Krishna Kumar Singh, Richard Zhang, Yijun Li, Jingwan Lu, Jun-Yan Zhu.* <br>
SIGGRAPH 2023. [[PDF](https://arxiv.org/abs/2302.03027)]
[[Project](https://pix2pixzero.github.io/)]
[[Github](https://github.com/pix2pixzero/pix2pix-zero)] <br>

**Adding Conditional Control to Text-to-Image Diffusion Models** <br>
*Lvmin Zhang, Anyi Rao, Maneesh Agrawala.* <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2302.05543)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2023/html/Zhang_Adding_Conditional_Control_to_Text-to-Image_Diffusion_Models_ICCV_2023_paper.html)] <br>

**MasaCtrl: Tuning-Free Mutual Self-Attention Control for Consistent Image Synthesis and Editing** <br>
*Mingdeng Cao, Xintao Wang, Zhongang Qi, Ying Shan, Xiaohu Qie, Yinqiang Zheng.* <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2304.08465)]
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2023/html/Cao_MasaCtrl_Tuning-Free_Mutual_Self-Attention_Control_for_Consistent_Image_Synthesis_and_ICCV_2023_paper.html)]
[[Github](https://github.com/TencentARC/MasaCtrl)] <br>

**Prompt-to-Prompt Image Editing with Cross Attention Control** <br>
*Amir Hertz, Ron Mokady, Jay Tenenbaum, Kfir Aberman, Yael Pritch, Daniel Cohen-Or.* <br>
ICLR 2023. [[PDF](https://arxiv.org/abs/2208.01626)] <br>

**DiffEdit: Diffusion-based semantic image editing with mask guidance** <br>
*Guillaume Couairon, Jakob Verbeek, Holger Schwenk, Matthieu Cord.* <br>
ICLR 2023. [[PDF](https://arxiv.org/abs/2210.11427)] <br>

**Null-text Inversion for Editing Real Images using Guided Diffusion Models** <br>
*Ron Mokady, Amir Hertz, Kfir Aberman, Yael Pritch, Daniel Cohen-Or.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2211.09794)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2023/html/Mokady_NULL-Text_Inversion_for_Editing_Real_Images_Using_Guided_Diffusion_Models_CVPR_2023_paper.html)] <br>

**Imagic: Text-Based Real Image Editing with Diffusion Models** <br>
*Bahjat Kawar, Shiran Zada, Oran Lang, Omer Tov, Huiwen Chang, Tali Dekel, Inbar Mosseri, Michal Irani.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2210.09276)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2023/html/Kawar_Imagic_Text-Based_Real_Image_Editing_With_Diffusion_Models_CVPR_2023_paper.html)] <br>

**Paint by Example: Exemplar-based Image Editing with Diffusion Models** <br>
*Binxin Yang, Shuyang Gu, Bo Zhang, Ting Zhang, Xuejin Chen, Xiaoyan Sun, Dong Chen, Fang Wen.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2211.13227)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2023/html/Yang_Paint_by_Example_Exemplar-Based_Image_Editing_With_Diffusion_Models_CVPR_2023_paper.html)] <br>

**Conditional diffusion for SAR to optical image translation** <br>
*Xinyu Bai, Xinyang Pu, Feng Xu.* <br>
**SAR Image Translation**, Fudan University <br>
IEEE Geoscience and Remote Sensing Letters 2023 [[PDF](https://ieeexplore.ieee.org/document/10330015)]
[[Github](https://github.com/Coordi777/Conditional-Diffusion-for-SAR-to-Optical-Image-Translation)] <br>

**Diffusion Cocktail: Mixing Domain-Specific Diffusion Models for Diversified Image Generations** <br>
*Haoming Liu, Yuanhe Guo, Shengjie Wang, Hongyi Wen.* <br>
**Image Style Transfer**, NYU Shanghai <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2312.08873)]
[[Project](https://maps-research.github.io/Ditail/)]
[[Github](https://github.com/MAPS-research/Ditail)] <br>

**Diffusing Colors: Image Colorization with Text Guided Diffusion** <br>
*Nir Zabari, Aharon Azulay, Alexey Gorkor, Tavi Halperin, Ohad Fried.* <br>
**Image Colorization**, Lightricks <br>
SIGGRAPH Asia 2023. [[PDF](https://arxiv.org/abs/2312.04145)]
[[Project](https://aharonazulay.github.io/project_page_colorization/)] <br>

**Open-DDVM: A Reproduction and Extension of Diffusion Model for Optical Flow Estimation** <br>
*Qiaole Dong, Bo Zhao, Yanwei Fu.* <br>
**Else Papers**, Fudan University <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2312.01746)]
[[Github](https://github.com/dqiaole/flowdiffusion_pytorch)] <br>

**S2ST: Image-to-Image Translation in the Seed Space of Latent Diffusion** <br>
*Or Greenberg, Eran Kishon, Dani Lischinski.* <br>
**Base I2I Translation**, GM R&D & Hebrew University <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2312.00116)] <br>

**CycleNet: Rethinking Cycle Consistency in Text-Guided Diffusion for Image Manipulation** <br>
*Sihan Xu, Ziqiao Ma, Yidong Huang, Honglak Lee, Joyce Chai.* <br>
**Image Manipulation**, University of Michigan & LG AI Research <br>
NeurIPS 2023. [[PDF](https://arxiv.org/abs/2310.13165)]
[[Github](https://github.com/sled-group/cyclenet)]
[[Project](https://cyclenetweb.github.io/)] <br>

**Steered Diffusion: A Generalized Framework for Plug-and-Play Conditional Image Synthesis** <br>
*Nithin Gopalakrishnan Nair, Anoop Cherian, Suhas Lohit, Ye Wang, Toshiaki Koike-Akino, Vishal M. Patel, Tim K. Marks.* <br>
**Base I2I Translation**, Johns Hopkins University <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2310.00224)]
[[Github](https://github.com/merlresearch/SteeredDiffusion)] <br>

**Denoising Diffusion Bridge Models** <br>
*Linqi Zhou, Aaron Lou, Samar Khanna, Stefano Ermon.* <br>
**Base I2I Translation**, Stanford University <br>
ICLR 2024. [[PDF](https://arxiv.org/abs/2309.16948)]
[[Github-1](https://github.com/alexzhou907/DDBM)]
[[Github-2](https://github.com/galaxygliese/Latent-DDBM)] <br>

**Create Your World: Lifelong Text-to-Image Diffusion** <br>
*Gan Sun, Wenqi Liang, Jiahua Dong, Jun Li, Zhengming Ding, Yang Cong.* <br>
IEEE TPAMI 2024. [[PDF](https://arxiv.org/abs/2309.04430)] <br>

**Phasic Content Fusing Diffusion Model with Directional Distribution Consistency for Few-Shot Model Adaption** <br>
*Teng Hu, Jiangning Zhang, Liang Liu, Ran Yi, Siqi Kou, Haokun Zhu, Xu Chen, Yabiao Wang, Chengjie Wang, Lizhuang Ma.* <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2309.03729)]
[[Github](https://github.com/sjtuplayer/few-shot-diffusion)] <br>

**Latent Painter** <br>
*Shih-Chieh Su.* <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2308.16490)] <br>

**ParaGuide: Guided Diffusion Paraphrasers for Plug-and-Play Textual Style Transfer** <br>
*Zachary Horvitz, Ajay Patel, Chris Callison-Burch, Zhou Yu and Kathleen McKeown.* <br>
AAAI 2024. [[PDF](https://arxiv.org/abs/2308.15459)]
[[Proceedings](https://ojs.aaai.org/index.php/AAAI/article/view/29780)]
[[Github](https://github.com/zacharyhorvitz/ParaGuide)] <br>

**Pixel-Aware Stable Diffusion for Realistic Image Super-resolution and Personalized Stylization** <br>
*Tao Yang, Peiran Ren, Xuansong Xie, Lei Zhang.* <br>
ECCV 2024. [[PDF](https://arxiv.org/abs/2308.14469)]
[[Github](https://github.com/yangxy/PASD)] <br>

**DiffI2I: Efficient Diffusion Model for Image-to-Image Translation** <br>
*Bin Xia, Yulun Zhang, Shiyin Wang, Yitong Wang, Xinglong Wu, Yapeng Tian, Wenming Yang, Radu Timotfe, Luc Van Gool.* <br>
IEEE TPAMI 2025. [[PDF](http://arxiv.org/abs/2308.13767v1)] <br>

**Diffusion-based Image Translation with Label Guidance for Domain Adaptive Semantic Segmentation** <br>
*Duo Peng, Ping Hu, Qiuhong Ke, Jun Liu.* <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2308.12350)]
[[Github](https://github.com/xXCoffeeColaXc/DiffusionBasedImageTranlationWithGradientGuidance)] <br>

**StyleDiffusion: Controllable Disentangled Style Transfer via Diffusion Models** <br>
*Zhizhong Wang, Lei Zhao, Wei Xing.* <br>
**Image Style Transfer**, Zhejiang University <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2308.07863)]
[[Github](https://github.com/rafaelheid-it/StyleDiffusion)] <br>

**Inversion-by-Inversion: Exemplar-based Sketch-to-Photo Synthesis via Stochastic Differential Equations without Training** <br>
*Ximing Xing, Chuang Wang, Haitao Zhou, Zhihao Hu, Chongxuan Li, Dong Xu, Qian Yu.* <br>
**Sketch-to-Image Translation**, Beihang University & Renmin University of China & The University of Hong Kong <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2308.07665)]
[[Project](https://ximinng.github.io/inversion-by-inversion-project/)]
[[Github](https://github.com/ximinng/inversion-by-inversion)] <br>

**Taming the Power of Diffusion Models for High-Quality Virtual Try-On with Appearance Flow** <br>
*Junhong Gou, Siyu Sun, Jianfu Zhang, Jianlou Si, Chen Qian, Liqing Zhang.* <br>
**Virtual Try-On**, Shanghai Jiao Tong University & SenseTime Research<br>
ACMMM 2023. [[PDF](https://arxiv.org/abs/2308.06101)]
[[Github](https://github.com/bcmi/DCI-VTON-Virtual-Try-On)] <br>

**Photorealistic and Identity-Preserving Image-Based Emotion Manipulation with Latent Diffusion Models** <br>
*Ioannis Pikoulis, Panagiotis P. Filntisis, Petros Maragos.* <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2308.03183)]
[[Github](https://github.com/giannispikoulis/dsml-thesis)] <br>

**SDDM: Score-Decomposed Diffusion Models on Manifolds for Unpaired Image-to-Image Translation** <br>
*Shikun Sun, Longhui Wei, Junliang Xing, Jia Jia, Qi Tian.* <br>
ICML 2023. [[PDF](https://arxiv.org/abs/2308.02154)] <br>

**Interpolating between Images with Diffusion Models** <br>
*Clinton J. Wang, Polina Golland.* <br>
ICML 2023 Workshops. [[PDF](https://arxiv.org/abs/2307.12560)]
[[Project](https://clintonjwang.github.io/interpolation)]
[[Github](https://github.com/clintonjwang/ControlNet)] <br>

**TF-ICON: Diffusion-Based Training-Free Cross-Domain Image Composition** <br>
*Shilin Lu, Yanzhu Liu, Adams Wai-Kin Kong.* <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2307.12493)]
[[Github](https://github.com/Shilin-LU/TF-ICON)] <br>

**DiffuseGAE: Controllable and High-fidelity Image Manipulation from Disentangled Representation** <br>
*Yipeng Leng, Qiangjuan Huang, Zhiyuan Wang, Yangyang Liu, Haoyu Zhang.* <br>
ACM Multimedia Asia 2023. [[PDF](https://arxiv.org/abs/2307.05899)]
[[Github](https://github.com/ecai2023/DiffuseGAE)]
[[Proceedings](https://doi.org/10.1145/3595916.3626402)] <br>

**DIFF-NST: Diffusion Interleaving For deFormable Neural Style Transfer** <br>
*Dan Ruta, Gemma Canet Tarrés, Andrew Gilbert, Eli Shechtman, Nicholas Kolkin, John Collomosse.* <br>
ECCV 2024 (VISART Workshop). [[PDF](https://arxiv.org/abs/2307.04157)] <br>

**DragonDiffusion: Enabling Drag-style Manipulation on Diffusion Models** <br>
*Chong Mou, Xintao Wang, Jiechong Song, Ying Shan, Jian Zhang.* <br>
ICLR 2024. [[PDF](https://arxiv.org/abs/2307.02421)]
[[Project](https://mc-e.github.io/project/DragonDiffusion/)]
[[Github-1](https://github.com/MC-E/DragonDiffusion)]
[[Github-2](https://github.com/stroopwafl/dragon_diffusion)] <br>

**DragDiffusion: Harnessing Diffusion Models for Interactive Point-based Image Editing** <br>
*Yujun Shi, Chuhui Xue, Jun Hao Liew, Jiachun Pan, Hanshu Yan, Wenqing Zhang, Vincent Y. F. Tan, Song Bai.* <br>
CVPR 2024. [[PDF](https://arxiv.org/abs/2306.14435)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2024/html/Shi_DragDiffusion_Harnessing_Diffusion_Models_for_Interactive_Point-based_Image_Editing_CVPR_2024_paper.html)]
[[Github-1](https://github.com/Yujun-Shi/DragDiffusion)]
[[Github-2](https://github.com/JiauZhang/DragDiffusion)] <br>

**ArtFusion: Controllable Arbitrary Style Transfer using Dual Conditional Latent Diffusion Models** <br>
*Dar-Yen Chen.* <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2306.09330)]
[[Github](https://github.com/ChenDarYen/ArtFusion)] <br>

**Improving Diffusion-based Image Translation using Asymmetric Gradient Guidance** <br>
*Gihyun Kwon, Jong Chul Ye.* <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2306.04396)]
[[Github](https://github.com/submissionanon18/agg)] <br>

**Interpretable Style Transfer for Text-to-Speech with ControlVAE and Diffusion Bridge** <br>
*Wenhao Guan, Tao Li, Yishuang Li, Hukai Huang, Qingyang Hong, Lin Li.* <br>
Interspeech 2023. [[PDF](https://arxiv.org/abs/2306.04301)]
[[Proceedings](https://doi.org/10.21437/Interspeech.2023-1151)] <br>

**Fine-grained Text Style Transfer with Diffusion-Based Language Models** <br>
*Yiwei Lyu, Tiange Luo, Jiacheng Shi, Todd C. Hollon, Honglak Lee.* <br>
ACL Workshops (RepL4NLP) 2023. [[PDF](https://arxiv.org/abs/2305.19512)]
[[Proceedings](https://aclanthology.org/2023.repl4nlp-1.6/)]
[[Github](https://github.com/lvyiwei1/diffuseq_styleptb)] <br>

**Real-World Image Variation by Aligning Diffusion Inversion Chain** <br>
*Yuechen Zhang, Jinbo Xing, Eric Lo, Jiaya Jia* <br>
NeurIPS 2023. [[PDF](https://arxiv.org/abs/2305.18729)]
[[Project](https://rival-diff.github.io)]
[[Github](https://github.com/JulianJuaner/RIVAL)]
[[Github](https://github.com/dvlab-research/RIVAL/)] <br>

**Photoswap: Personalized Subject Swapping in Images** <br>
*Jing Gu, Yilin Wang, Nanxuan Zhao, Tsu-Jui Fu, Wei Xiong, Qing Liu, Zhifei Zhang, He Zhang, Jianming Zhang, HyunJoon Jung, Xin Eric Wang.* <br>
NeurIPS 2023. [[PDF](https://arxiv.org/abs/2305.18286)]
[[Project](https://photoswap.github.io/)]
[[Github](https://github.com/eric-ai-lab/photoswap)] <br>

**Diversify Your Vision Datasets with Automatic Diffusion-Based Augmentation** <br>
*Lisa Dunlap, Alyssa Umino, Han Zhang, Jiezhi Yang, Joseph E. Gonzalez, Trevor Darrell.* <br>
NeurIPS 2023. [[PDF](https://arxiv.org/abs/2305.16289)]
[[Github](https://github.com/lisadunlap/ALIA)] <br>

**ProSpect: Prompt Spectrum for Attribute-Aware Personalization of Diffusion Models** <br>
*Yuxin Zhang, Weiming Dong, Fan Tang, Nisha Huang, Haibin Huang, Chongyang Ma, Tong-Yee Lee, Oliver Deussen, Changsheng Xu.* <br>
ACM TOG 2023. [[PDF](https://arxiv.org/abs/2305.16225)]
[[Github](https://github.com/zyxElsa/ProSpect)] <br>

**SAR-to-Optical Image Translation via Thermodynamics-inspired Network** <br>
*Mingjin Zhang, Jiamin Xu, Chengyu He, Wenteng Shang, Yunsong Li, Xinbo Gao.* <br>
**SAR Image Translation**, Xidian University <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2305.13839)] <br>

**Null-text Guidance in Diffusion Models is Secretly a Cartoon-style Creator** <br>
*Jing Zhao, Heliang Zheng, Chaoyue Wang, Long Lan, Wanrong Huang, Wenjing Yang.* <br>
ACMMM 2023. [[PDF](https://arxiv.org/abs/2305.06710)]
[[Project](https://nulltextforcartoon.github.io/)]
[[Github](https://github.com/NullTextforCartoon/NullTextforCartoon)] <br>

**ReGeneration Learning of Diffusion Models with Rich Prompts for Zero-Shot Image Translation** <br>
*Yupei Lin, Sen Zhang, Xiaojun Yang, Xiao Wang, Yukai Shi.* <br>
arXiv 2023. [[PDF](http://arxiv.org/abs/2305.04651v1)]
[[Project](https://yupeilin2388.github.io/publication/ReDiffuser)] <br>

**Hierarchical Diffusion Autoencoders and Disentangled Image Manipulation** <br>
*Zeyu Lu, Chengyue Wu, Xinyuan Chen, Yaohui Wang, Yu Qiao, Xihui Liu.* <br>
WACV 2023. [[PDF](https://arxiv.org/abs/2304.11829)]
[[Github](https://github.com/whlzy/Hierarchical-Diffusion-Autoencoders)] <br>

**Reference-based Image Composition with Sketch via Structure-aware Diffusion Model** <br>
*Kangyeol Kim, Sunghyun Park, Junsoo Lee, Jaegul Choo.* <br>
**Sketch-to-Image Translation**, KAIST & Letsur Inc. & Naver Webtoon <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2304.09748)]
[[Github](https://github.com/kangyeolk/paint-by-sketch)] <br>

**Face Animation with an Attribute-Guided Diffusion Model** <br>
*Bohan Zeng, Xuhui Liu, Sicheng Gao, Boyu Liu, Hong Li, Jianzhuang Liu, Baochang Zhang.* <br>
CVPR 2023 Workshops. [[PDF](http://arxiv.org/abs/2304.03199v1)] [[PDF(old)](https://arxiv.org/abs/2304.03199)]
[[Github](https://github.com/zengbohan0217/fadm)]
[[Proceedings](https://doi.org/10.1109/cvprw59228.2023.00070)] <br>

**StyleDiffusion: Prompt-Embedding Inversion for Text-Based Editing** <br>
*Senmao Li, Joost van de Weijer, Taihang Hu, Fahad Shahbaz Khan, Qibin Hou, Yaxing Wang, Jian Yang.* <br>
Computational Visual Media 2026. [[PDF](https://arxiv.org/abs/2303.15649)]
[[Github](https://github.com/sen-mao/StyleDiffusion)] <br>

**Diffusion-based Target Sampler for Unsupervised Domain Adaptation** <br>
*Yulong Zhang, Shuhao Chen, Yu Zhang, Jiangang Lu.* <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2303.12724)] <br>

**Zero-Shot Contrastive Loss for Text-Guided Diffusion Image Style Transfer** <br>
*Serin Yang, Hyunmin Hwang, Jong Chul Ye.* <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2303.08622)]
[[Github](https://github.com/ouhenio/text-guided-diffusion-style-transfer)] <br>

**DiffFashion: Reference-based Fashion Design with Structure-aware Transfer by Diffusion Models** <br>
*Shidong Cao, Wenhao Chai, Shengyu Hao, Yanting Zhang, Hangyue Chen, Gaoang Wang.* <br>
IEEE TMM 2024. [[PDF](https://arxiv.org/abs/2302.06826)]
[[Github](https://github.com/Rem105-210/DiffFashion)] <br>

**I$^2$SB: Image-to-Image Schrödinger Bridge** <br>
*Guan-Horng Liu, Arash Vahdat, De-An Huang, Evangelos A. Theodorou, Weili Nie, Anima Anandkumar.* <br>
ICML 2023. [[PDF](https://arxiv.org/abs/2302.05872)]
[[Proceedings](https://proceedings.mlr.press/v202/liu23ai.html)]
[[Project](https://i2sb.github.io/)]
[[Github](https://github.com/NVlabs/I2SB)] <br>

**Zero-shot-Learning Cross-Modality Data Translation Through Mutual Information Guided Stochastic Diffusion** <br>
*Zihao Wang, Yingyu Yang, Maxime Sermesant, Hervé Delingette, Ona Wu.* <br>
arXiv 2023. [[PDF](https://arxiv.org/abs/2301.13743)] <br>

**ControlStyle: Text-Driven Stylized Image Generation Using Diffusion Priors** <br>
*Jingwen Chen, Yingwei Pan, Ting Yao, Tao Mei.* <br>
ACMMM 2023. [[PDF](https://arxiv.org/abs/2311.05463)]
[[Github](https://github.com/winnechan/ControlStyle)] <br>

**General Image-to-Image Translation with One-Shot Image Guidance** <br>
*Bin Cheng, Zuhao Liu, Yunbo Peng, Yue Lin.* <br>
ICCV 2023. [[PDF](https://openaccess.thecvf.com/content/ICCV2023/papers/Cheng_General_Image-to-Image_Translation_with_One-Shot_Image_Guidance_ICCV_2023_paper.pdf)]
[[PDF(old)](https://arxiv.org/abs/2307.14352)]
[[Github](https://github.com/crystalneuro/visual-concept-translator)] <br>

**MultiDiffusion: Fusing Diffusion Paths for Controlled Image Generation** <br>
*Omer Bar-Tal, Lior Yariv, Yaron Lipman, Tali Dekel.* <br>
ICML 2023. [[PDF](https://openreview.net/pdf?id=D4ajVWmgLB)]
[[Proceedings](https://proceedings.mlr.press/v202/bar-tal23a.html)]
[[Github](https://github.com/omerbt/MultiDiffusion)] <br>

**InfoDiffusion: Representation Learning Using Information Maximizing Diffusion Models** <br>
*Yingheng Wang, Yair Schiff, Aaron Gokaslan, Weishen Pan, Fei Wang, Christopher De Sa, Volodymyr Kuleshov.* <br>
ICML 2023. [[PDF](https://arxiv.org/abs/2306.08757)]
[[Github](https://github.com/gregversteeg/InfoDiffusionSimple)] <br>

**TryOnDiffusion: A Tale of Two UNets** <br>
*Luyang Zhu, Dawei Yang, Tyler Zhu, Fitsum Reda, William Chan, Chitwan Saharia, Mohammad Norouzi, Ira Kemelmacher-Shlizerman.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2306.08276)]
[[Github](https://github.com/fashn-AI/tryondiffusion)]
[[Project](https://tryondiffusion.github.io/)] <br>

**DiffusionRig: Learning Personalized Priors for Facial Appearance Editing** <br>
*Zheng Ding, Xuaner Zhang, Zhihao Xia, Lars Jebe, Zhuowen Tu, Xiuming Zhang.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2304.06711)]
[[Project](https://diffusionrig.github.io/)]
[[Github](https://github.com/adobe-research/diffusion-rig)] <br>

**InstructPix2Pix: Learning to Follow Image Editing Instructions** <br>
*Tim Brooks, Aleksander Holynski, Alexei A. Efros.*   <br>
CVPR 2023. [[PDF](https://openaccess.thecvf.com/content/CVPR2023/papers/Brooks_InstructPix2Pix_Learning_To_Follow_Image_Editing_Instructions_CVPR_2023_paper.pdf)]
[[GitHub](https://github.com/timothybrooks/instruct-pix2pix)] <br>

**EDICT: Exact Diffusion Inversion via Coupled Transformations** <br>
*Bram Wallace, Akash Gokul, Nikhil Naik.* <br>
CVPR 2023. [[PDF](https://openaccess.thecvf.com/content/CVPR2023/papers/Wallace_EDICT_Exact_Diffusion_Inversion_via_Coupled_Transformations_CVPR_2023_paper.pdf)]
[[Github](https://github.com/salesforce/edict)] <br>

**High-Fidelity Guided Image Synthesis with Latent Diffusion Models** <br>
*Jaskirat Singh, Stephen Gould, Liang Zheng.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2211.17084)]
[[Github](https://1jsingh.github.io/gradop)] <br>

**Inversion-Based Style Transfer with Diffusion Models** <br>
*Yuxin Zhang, Nisha Huang, Fan Tang, Haibin Huang, Chongyang Ma, Weiming Dong, Changsheng Xu.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2211.13203)]
[[Github](https://github.com/zyxElsa/InST)] <br>

**Plug-and-Play Diffusion Features for Text-Driven Image-to-Image Translation** <br>
*Narek Tumanyan, Michal Geyer, Shai Bagon, Tali Dekel.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2211.12572)]
[[Github](https://github.com/MichalGeyer/plug-and-play)] <br>

**Person Image Synthesis via Denoising Diffusion Model** <br>
*Ankan Kumar Bhunia, Salman Khan, Hisham Cholakkal, Rao Muhammad Anwer, Jorma Laaksonen, Mubarak Shah, Fahad Shahbaz Khan.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2211.12500)]
[[Github](https://github.com/ankanbhunia/PIDM)] <br>

**Diffusion-based Image Translation using Disentangled Style and Content Representation** <br>
*Gihyun Kwon, Jong Chul Ye.* <br>
ICLR 2023. [[PDF](https://arxiv.org/abs/2209.15264)]
[[Project](https://pnp-diffusion.github.io)]
[[Github](https://github.com/anon294384/DiffuseIT)] <br>

**Dual Diffusion Implicit Bridges for Image-to-Image Translation** <br>
*Xuan Su, Jiaming Song, Chenlin Meng, Stefano Ermon.* <br>
ICLR 2023. [[PDF](https://arxiv.org/abs/2203.08382)]
[[Github](https://github.com/suxuann/ddib)] <br>

**Restoring Vision in Adverse Weather Conditions with Patch-Based Denoising Diffusion Models** <br>
*Ozan Özdenizci, Robert Legenstein.* <br>
TPAMI 2023. [[PDF](https://arxiv.org/abs/2207.14626)]
[[Github](https://github.com/IGITUGraz/WeatherDiffusion)] <br>

**Discrete Contrastive Diffusion for Cross-Modal Music and Image Generation** <br>
*Ye Zhu, Yu Wu, Kyle Olszewski, Jian Ren, Sergey Tulyakov, Yan Yan.* <br>
ICLR 2023. [[PDF](https://arxiv.org/abs/2206.07771)]
[[Github](https://github.com/L-YeZhu/CDCD)] <br>

**Delta Denoising Score** <br>
*Amir Hertz, Kfir Aberman, Daniel Cohen-Or.* <br>
**Image Editing**, Google Research & Tel Aviv University <br>
ICCV 2023. [[PDF](https://arxiv.org/abs/2304.07090)] [[Proceedings](https://openaccess.thecvf.com/content/ICCV2023/html/Hertz_Delta_Denoising_Score_ICCV_2023_paper.html)] [[Project](https://delta-denoising-score.github.io/)] <br>

**ResShift: Efficient Diffusion Model for Image Super-resolution by Residual Shifting** <br>
*Zongsheng Yue, Jianyi Wang, Chen Change Loy.* <br>
**Image Super-Resolution**, Nanyang Technological University <br>
NeurIPS 2023. [[PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/2ac2eac5098dba08208807b65c5851cc-Paper-Conference.pdf)] [[Proceedings](https://proceedings.neurips.cc/paper_files/paper/2023/hash/2ac2eac5098dba08208807b65c5851cc-Abstract-Conference.html)] [[Extended journal version (IEEE TPAMI 2025)](https://doi.org/10.1109/TPAMI.2024.3461721)] [[GitHub](https://github.com/zsyOAOA/ResShift)] <br>

[Browse all papers →](papers/2023.md)

## 2022

**SDEdit: Guided Image Synthesis and Editing with Stochastic Differential Equations** <br>
*Chenlin Meng, Yutong He, Yang Song, Jiaming Song, Jiajun Wu, Jun-Yan Zhu, Stefano Ermon.* <br>
ICLR 2022. [[PDF](https://arxiv.org/abs/2108.01073)] <br>

**Blended Diffusion for Text-driven Editing of Natural Images** <br>
*Omri Avrahami, Dani Lischinski, Ohad Fried.* <br>
CVPR 2022. [[PDF](https://arxiv.org/abs/2111.14818)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2022/html/Avrahami_Blended_Diffusion_for_Text-Driven_Editing_of_Natural_Images_CVPR_2022_paper.html)] <br>

**RePaint: Inpainting using Denoising Diffusion Probabilistic Models** <br>
*Andreas Lugmayr, Martin Danelljan, Andres Romero, Fisher Yu, Radu Timofte, Luc Van Gool.* <br>
CVPR 2022. [[PDF](https://arxiv.org/abs/2201.09865)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2022/html/Lugmayr_RePaint_Inpainting_Using_Denoising_Diffusion_Probabilistic_Models_CVPR_2022_paper.html)] <br>

**DiffFace: Diffusion-based Face Swapping with Facial Guidance** <br>
*Kihong Kim, Yunho Kim, Seokju Cho, Junyoung Seo, Jisu Nam, Kychul Lee, Seungryong Kim, KwangHee Lee.* <br>
Pattern Recognition 2025. [[PDF](https://arxiv.org/abs/2212.13344)]
[[Project](https://hxngiee.github.io/DiffFace/)]
[[Github](https://github.com/hxngiee/DiffFace)] <br>

**HS-Diffusion: Semantic-Mixing Diffusion for Head Swapping** <br>
*Qinghe Wang, Lijie Liu, Miao Hua, Qian He, Pengfei Zhu, Bing Cao, Qinghua Hu.* <br>
arXiv 2022. [[PDF](https://arxiv.org/abs/2212.06458)]
[[Github](https://github.com/qinghew/HS-Diffusion)] <br>

**DiffStyler: Controllable Dual Diffusion for Text-Driven Image Stylization** <br>
*Nisha Huang, Yuxin Zhang, Fan Tang, Chongyang Ma, Haibin Huang, Yong Zhang Weiming Dong, Changsheng Xu.* <br>
IEEE TNNLS 2025. [[PDF](https://arxiv.org/abs/2211.10682)]
[[Github](https://github.com/haha-lisa/Diffstyler.git)] <br>

**DiffGAR: Model-Agnostic Restoration from Generative Artifacts Using Image-to-Image Diffusion Models** <br>
*Yueqin Yin, Lianghua Huang, Yu Liu, Kaiqi Huang.* <br>
CSAI 2022. [[PDF](https://arxiv.org/abs/2210.08573)] <br>

**A Latent Space of Stochastic Diffusion Models for Zero-Shot Image Editing and Guidance** <br>
*Chen Henry Wu, Fernando De la Torre.* <br>
ICCV 2023. [[PDF](https://openaccess.thecvf.com/content/ICCV2023/papers/Wu_A_Latent_Space_of_Stochastic_Diffusion_Models_for_Zero-Shot_Image_ICCV_2023_paper.pdf)]
[[Original preprint](https://arxiv.org/abs/2210.05559)] (original title: Unifying Diffusion Models' Latent Space, with Applications to CycleDiffusion and Guidance)
[[Proceedings](https://openaccess.thecvf.com/content/ICCV2023/html/Wu_A_Latent_Space_of_Stochastic_Diffusion_Models_for_Zero-Shot_Image_ICCV_2023_paper.html)]
[[Github-1](https://github.com/ChenWu98/cycle-diffusion)]
[[Github-2](https://github.com/ChenWu98/unified-generative-zoo)] <br>

**Anatomically constrained CT image translation for heterogeneous blood vessel segmentation** <br>
*Giammarco La Barbera, Haithem Boussaid, Francesco Maso, Sabine Sarnacki, Laurence Rouet, Pietro Gori, Isabelle Bloch.* <br>
BMVC 2022. [[PDF](https://arxiv.org/abs/2210.01713)] <br>

**Draw Your Art Dream: Diverse Digital Art Synthesis with Multimodal Guided Diffusion** <br>
*Nisha Huang, Fan Tang, Weiming Dong, Changsheng Xu.* <br>
ACMMM 2022. [[PDF](https://arxiv.org/abs/2209.13360)]
[[Github](https://github.com/haha-lisa/mgad-multimodal-guided-artwork-diffusion)] <br>

**MIDMs: Matching Interleaved Diffusion Models for Exemplar-based Image Translation** <br>
*Junyoung Seo, Gyuseong Lee, Seokju Cho, Jiyoung Lee, Seungryong Kim.* <br>
AAAI 2023. [[PDF](https://arxiv.org/abs/2209.11047)]
[[Project](https://ku-cvlab.github.io/MIDMs/)]
[[Github](https://github.com/KU-CVLAB/MIDMs/)] <br>

**Non-Uniform Diffusion Models** <br>
*Georgios Batzolis, Jan Stanczuk, Carola-Bibiane Schönlieb, Christian Etmann.* <br>
arXiv 2022. [[PDF](https://arxiv.org/abs/2207.09786)] <br>

**Unsupervised Medical Image Translation with Adversarial Diffusion Models** <br>
*Muzaffer Özbey, Salman UH Dar, Hasan A Bedel, Onat Dalmaz, Şaban Özturk, Alper Güngör, Tolga Çukur.* <br>
IEEE TMI 2023. [[PDF](https://arxiv.org/abs/2207.08208)]
[[Github](https://github.com/icon-lab/syndiff)] <br>

**EGSDE: Unpaired Image-to-Image Translation via Energy-Guided Stochastic Differential Equations** <br>
*Min Zhao, Fan Bao, Chongxuan Li, Jun Zhu.* <br>
NeurIPS 2022. [[PDF](https://arxiv.org/abs/2207.06635)]
[[Github](https://github.com/ML-GSAI/EGSDE)] <br>

**Pretraining is All You Need for Image-to-Image Translation** <br>
*Tengfei Wang, Ting Zhang, Bo Zhang, Hao Ouyang, Dong Chen, Qifeng Chen, Fang Wen.* <br>
arXiv 2022. [[PDF](https://arxiv.org/abs/2205.12952)]
[[Project](https://tengfei-wang.github.io/PITI/index.html)]
[[Github](https://github.com/PITI-Synthesis/PITI)] <br>

**BBDM: Image-to-image Translation with Brownian Bridge Diffusion Models** <br>
*Bo Li, Kaitao Xue, Bin Liu, Yu-Kun Lai.* <br>
CVPR 2023. [[PDF](https://arxiv.org/abs/2205.07680)]
[[Github](https://github.com/xuekt98/BBDM)] <br>

**The Swiss Army Knife for Image-to-Image Translation: Multi-Task Diffusion Models** <br>
*Julia Wolleb, Robin Sandkühler, Florentin Bieder, Philippe C. Cattin.* <br>
arXiv 2022. [[PDF](https://arxiv.org/abs/2204.02641)] <br>

**Denoising Diffusion Restoration Models** <br>
*Bahjat Kawar, Michael Elad, Stefano Ermon, Jiaming Song.* <br>
NeurIPS 2022. [[PDF](https://arxiv.org/abs/2201.11793)]
[[Github](https://github.com/bahjat-kawar/ddrm)]
[[Project](https://ddrm-ml.github.io/)] <br>

**DiffusionCLIP: Text-Guided Diffusion Models for Robust Image Manipulation** <br>
*Gwanghyun Kim, Taesung Kwon, Jong Chul Ye.* <br>
**Else Papers**, KAIST <br>
CVPR 2022. [[PDF](https://arxiv.org/abs/2110.02711)]
[[Github](https://github.com/gwang-kim/DiffusionCLIP)]
[[Github](https://github.com/gwang-kim/DiffusionCLIP.git)] <br>

**DiffSketching: Sketch Control Image Synthesis with Diffusion Models** <br>
*Qiang Wang, Di Kong, Fengyin Lin, Yonggang Qi.* <br>
**Sketch-to-Image Translation**, Beijing University of Posts and Telecommunications <br>
BMVC 2022. [[PDF](https://arxiv.org/abs/2305.18812)]
[[Github](https://github.com/XDUWQ/DiffSketching)]
[[Proceedings](https://bmvc2022.mpi-inf.mpg.de/0067.pdf)] <br>

[Browse all papers →](papers/2022.md)

## 2021 and earlier

### 2021

**DiffuseMorph: Unsupervised Deformable Image Registration Using Diffusion Model** <br>
*Boah Kim, Inhwa Han, Jong Chul Ye.* <br>
**Medical Image Translation**, KAIST <br>
ECCV 2022. [[PDF](https://arxiv.org/abs/2112.05149)]
[[Github](https://github.com/DiffuseMorph/DiffuseMorph)] <br>

**Diffusion Autoencoders: Toward a Meaningful and Decodable Representation** <br>
*Konpat Preechakul, Nattanat Chatthee, Suttisak Wizadwongsa, Supasorn Suwajanakorn* <br>
**Base I2I Translation**, VISTEC <br>
CVPR 2022. [[PDF](https://arxiv.org/abs/2111.15640)]
[[Proceedings](https://openaccess.thecvf.com/content/CVPR2022/html/Preechakul_Diffusion_Autoencoders_Toward_a_Meaningful_and_Decodable_Representation_CVPR_2022_paper.html)]
[[Project](https://diff-ae.github.io/)]
[[Github](https://github.com/phizaz/diffae)] <br>

**Conditional Image Generation with Score-Based Diffusion Models** <br>
*Georgios Batzolis, Jan Stanczuk, Carola-Bibiane Schönlieb, Christian Etmann.* <br>
**Base I2I Translation**, University of Cambridge <br>
arXiv 2021. [[PDF](https://arxiv.org/abs/2111.13606)]
[[Github](https://github.com/GBATZOLIS/conditional_score_diffusion)] <br>

**Palette: Image-to-Image Diffusion Models** <br>
*Chitwan Saharia, William Chan, Huiwen Chang, Chris A. Lee, Jonathan Ho, Tim Salimans, David J. Fleet, Mohammad Norouzi.* <br>
**Base I2I Translation**, Google Research <br>
SIGGRAPH 2022. [[PDF](https://arxiv.org/abs/2111.05826)]
[[Github](https://github.com/Janspiry/Palette-Image-to-Image-Diffusion-Models)]
[[Project](https://diffusion-palette.github.io)] <br>

**ILVR: Conditioning Method for Denoising Diffusion Probabilistic Models** <br>
*Jooyoung Choi, Sungwon Kim, Yonghyun Jeong, Youngjune Gwon, Sungroh Yoon.* <br>
**Base I2I Translation**, Seoul National University & Samsung <br>
ICCV 2021 (Oral). [[PDF](https://arxiv.org/abs/2108.02938)]
[[Github](https://github.com/jychoi118/ilvr_adm)] <br>

**UNIT-DDPM: UNpaired Image Translation with Denoising Diffusion Probabilistic Models** <br>
*Hiroshi Sasaki, Chris G. Willcocks, Toby P. Breckon.* <br>
**Base I2I Translation**, Durham University <br>
arXiv 2021. [[PDF](https://arxiv.org/abs/2104.05358)]
[[Github](https://github.com/konkuad/UNIT-DDPM-Unofficial)] <br>

[Browse all papers →](papers/before-2021.md)

<details>
<summary>Downloads and catalog maintenance</summary>

Run `python download.py` to download paper PDFs. To update the list, edit [the selection](catalog/selected.md) or [the full catalog](catalog/full.md), then run `python3 scripts/build_pages.py`.

</details>
