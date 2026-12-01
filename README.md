# Outlier-Associated Neurons in Dermatological Vision Transformers: Activation Editing, Continual Learning, and Parameter Reset

**Haikun Guo<sup>1</sup>, Lei Zhang<sup>1,2</sup>, Xujiong Ye<sup>2</sup>**

<sup>1</sup> NABLAI Research Lab  
<sup>2</sup> University of Exeter, United Kingdom

**[Full Paper (PDF)](./Guo_et_al_2026_Outlier_Associated_Neurons.pdf)**

## Abstract

Continual adaptation of dermatological vision models requires accommodating emerging diagnostic categories while retaining previously learned capabilities. Although high-norm patch-token outliers in Vision Transformers (ViTs) have been associated with sparse multilayer perceptron (MLP) neurons, whether this computation provides a useful signal for neuron-level intervention during continual learning remains unclear. We study three complementary settings in OpenCLIP, DINOv2, and MONET on International Skin Imaging Collaboration (ISIC) 2019 dermoscopic images. First, we employ Patch-to-Register Activation Editing (PRAE), a Test-Time Registers (TTR)-inspired intervention that redirects selected MLP activations from ordinary patch tokens to an appended register token. In the frozen-backbone mechanistic study, PRAE suppressed all fixed Native pre-intervention detector-layer original-outlier positions across the three tested backbones, substantially exceeding matched random-neuron interventions while changing final class-token (CLS)-derived representations. Second, across five paired random seeds per backbone, PRAE-edited representations improved DINOv2’s continual classification performance relative to both Native continual and Native Fresh classifiers, with mean Macro-F1 gains of 0.8191 and 1.8121 percentage points, respectively. OpenCLIP and MONET showed comparator-dependent responses, with positive Fresh-relative but negative direct Native-continual mean differences. Third, in one paired full-backbone run, outlier-guided neuron reset improved MONET’s continual classification performance across all six evaluated stages and yielded a positive mean stage-level Macro-F1 difference for OpenCLIP, while DINOv2 showed smaller, mixed effects with a slightly negative mean difference. Outlier-associated computation identified reset candidates whose within-layer contribution-based utility characteristics and selected identities differed markedly from deterministic lowest-utility selections, and reset neuron slots with observable follow-up subsequently exhibited measurable utility and activation during optimization. These findings identify outlier-associated computation as a complementary signal for targeted neuron-level intervention and demonstrate its potential to support improved continual classification performance through activation editing and parameter reset.

## Research Highlights

- **Patch-to-Register Activation Editing (PRAE):** Targeted intervention on outlier-associated MLP neurons without modifying pretrained backbone weights.
- **Fixed-Backbone Continual Learning:** Evaluation of PRAE-edited representations across five paired random seeds using OpenCLIP, DINOv2, and MONET.
- **Dynamic Outlier-Guided Neuron Reset:** Investigation of selective parameter reset during full-backbone continual adaptation and its relationship to contribution-based neuron utility.

## Keywords

Continual Learning · Vision Transformers · Medical AI · Dermatology · Activation Editing · Neuron Reset · Test-Time Adaptation

## Code Availability

Research code is not publicly available at this stage.

## Contact

Haikun Guo — [guohelios@gmail.com](mailto:guohelios@gmail.com)

## Manuscript Notice

This repository hosts the author manuscript for research dissemination. The manuscript has not yet been accepted for publication.
