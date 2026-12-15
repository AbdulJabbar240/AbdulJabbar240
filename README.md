Abdul Jabbar
===========

<h3>🏠 <a href="https://www.monash.edu/engineering/abduljabbar">Home Page</a></h3>

<h3><em>Affiliations</em></h3>

<table>
  <tr>
    <td align="center" valign="top" width="195">
      <a href="https://www.monash.edu/"><img src="./monash-university.jpg" height="68" alt="Monash University logo"><br>Monash University</a><br>
      <sub>PhD · Melbourne, Australia</sub>
    </td>
    <td align="center" valign="top" width="270">
      <a href="https://www.monash.edu/bspl"><img src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1fa7a.svg" height="68" alt="Stethoscope"><br>Biomedical Signal Processing Lab</a><br>
      <sub>PhD research group · Australia</sub>
    </td>
    <td align="center" valign="top" width="195">
      <a href="https://www.uetpeshawar.edu.pk/"><img src="./uet-peshawar.png" height="68" alt="UET Peshawar crest"><br>UET Peshawar</a><br>
      <sub>BEng and master’s · Pakistan</sub>
    </td>
  </tr>
</table>

---

🛠️ Technology Stack
-------------------

<p>
  <a href="https://www.python.org/" title="Python"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" alt="Python" width="34" height="34"></a> &nbsp;
  <a href="https://pytorch.org/" title="PyTorch"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="34" height="34"></a> &nbsp;
  <a href="https://huggingface.co/docs/transformers" title="Hugging Face Transformers"><img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" alt="Hugging Face Transformers" width="34" height="34"></a> &nbsp;
  <a href="https://numpy.org/" title="NumPy"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/numpy/numpy-original.svg" alt="NumPy" width="34" height="34"></a> &nbsp;
  <a href="https://scipy.org/" title="SciPy"><img src="https://scipy.org/images/logo.svg" alt="SciPy" width="34" height="34"></a> &nbsp;
  <a href="https://pandas.pydata.org/" title="pandas"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/pandas/pandas-original.svg" alt="pandas" width="34" height="34"></a> &nbsp;
  <a href="https://scikit-learn.org/stable/" title="scikit-learn"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn" width="34" height="34"></a> &nbsp;
  <a href="https://www.mathworks.com/products/matlab.html" title="MATLAB"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/matlab/matlab-original.svg" alt="MATLAB" width="34" height="34"></a> &nbsp;
  <a href="https://matplotlib.org/" title="Matplotlib"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/matplotlib/matplotlib-original.svg" alt="Matplotlib" width="34" height="34"></a> &nbsp;
  <a href="https://jupyter.org/" title="Jupyter"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/jupyter/jupyter-original.svg" alt="Jupyter" width="34" height="34"></a> &nbsp;
  <a href="https://git-scm.com/" title="Git"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/git/git-original.svg" alt="Git" width="34" height="34"></a>
</p>

🎯 Research Focus Areas
-----------------------

<div align="center">
<table>
  <thead>
    <tr><th>Biomedical Signals</th><th>Machine Learning</th></tr>
  </thead>
  <tbody>
    <tr><td align="center">🩺 Heart sounds (PCG)</td><td align="center">🎧 Audio transformers</td></tr>
    <tr><td align="center">📈 Single-lead ECG</td><td align="center">🧠 ECG foundation models</td></tr>
    <tr><td align="center">📋 Clinical symptoms</td><td align="center">🔗 Multimodal learning</td></tr>
    <tr><td align="center">🫀 CHD subtypes</td><td align="center">🏷️ Multilabel classification</td></tr>
    <tr><td align="center">🎙️ Signal quality</td><td align="center">🔍 Explainability and uncertainty</td></tr>
  </tbody>
</table>
</div>

---

💻 Research Code
----------------

**15 December 2026** · [Detecting simulated motion in cardiac MR slices](https://github.com/AbdulJabbar240/pediatric-cmr-slice-review)

**7 December 2026** · [How polarity reversal affects pediatric single-lead ECG rhythm classification](https://github.com/AbdulJabbar240/pediatric-ecg-polarity)

**30 November 2026** · [Heart sound murmur detection under noise](https://github.com/AbdulJabbar240/pcg-noise-benchmark)

A reproducible PyTorch benchmark on heart sounds from 200 CirCor participants. Compare two waveform CNNs with a spectral baseline and see how added noise changes sensitivity and specificity. [Experiment report](https://github.com/AbdulJabbar240/pcg-noise-benchmark/blob/main/REPORT.md)

---

🔬 Current PhD Work
-------------------

I'm a PhD researcher in Electrical and Computer Systems Engineering at Monash University in Melbourne. I study how heart sounds, single-lead ECGs and clinical symptoms can help screen children for congenital heart disease (CHD), particularly in places where echocardiography is hard to access. I expect to complete my PhD in mid-2027.

* **Recognising more than one heart defect.** I'm testing whether an audio transformer can identify atrial and ventricular septal defects, patent ductus arteriosus and tetralogy of Fallot from heart sounds. When a child has two diagnoses, I evaluate whether the model recognises each one.
* **Adapting ECG foundation models for children.** I'm exploring how well pretrained models transfer to pediatric single-lead ECGs and whether age helps explain differences in their predictions.
* **Understanding when a prediction is reliable.** I study how background noise, a poor recording or a missing signal changes a model's prediction, and whether signal quality and model uncertainty can flag those cases.

📚 Selected Research
--------------------

* **Combining heart sounds, ECGs and symptoms.** My colleagues and I developed MMMuLNet and evaluated it on 751 children in Bangladesh. Combining all three inputs gave 94.5% accuracy in ten-fold patient-wise cross-validation. [IEEE Journal of Biomedical and Health Informatics, 2026](https://doi.org/10.1109/JBHI.2026.3720447)
* **Screening with a digital stethoscope.** We tested how performance changed across recording sites on the chest, on noisy recordings and on two external heart sound datasets. [Scientific Reports, 2026](https://doi.org/10.1038/s41598-026-52029-1)
* **Learning from heart sounds.** We combined features learned by a neural network with handcrafted acoustic features to detect pediatric CHD from phonocardiograms (PCGs). [Computers in Biology and Medicine, 2025](https://doi.org/10.1016/j.compbiomed.2025.110993)
* **Explaining a prediction with examples.** I presented our work on comparing a child's recording with representative heart sound patterns to show which part of the signal informed a prediction. [Computing in Cardiology, 2026, conference abstract](https://cinc.org/2026/Program/accepted/279.html)

[Monash profile](https://www.monash.edu/engineering/abduljabbar) · [Google Scholar](https://scholar.google.com/citations?user=CSDLelkAAAAJ) · [LinkedIn](https://www.linkedin.com/in/abdul-jabbar-0b628a251/)
