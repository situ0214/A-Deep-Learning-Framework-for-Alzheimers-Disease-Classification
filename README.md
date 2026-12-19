# Cross-Dataset Generalization of CNNs for MRI-Based Cognitive Impairment Classification: A Reciprocal OASIS-1 and OASIS-2 Study
A reciprocal cross-dataset deep learning study investigating the generalization of CNN-based cognitive impairment classification using structural MRI from the OASIS-1 and OASIS-2 datasets. The project evaluates model performance across cohorts through participant-level validation.
<h2>Introduction</h2>
<p align="center">
  <img src="Figures/Workflow.png" width="100%">
</p>

<p align="justify">
This project investigates the cross-dataset generalization of Convolutional Neural Networks (CNNs) for cognitive impairment classification using structural brain MRI. The study uses two publicly available neuroimaging datasets, OASIS-1 and OASIS-2, to examine how effectively a model trained on one dataset performs when evaluated on another.
</p>

<p align="justify">
The primary objective is to assess whether a CNN can learn meaningful MRI patterns associated with cognitive impairment and retain its classification performance across different datasets. To investigate this, two reciprocal experiments are conducted: training on OASIS-1 and evaluating on OASIS-2, followed by training on OASIS-2 and evaluating on OASIS-1.
</p>

<p align="justify">
Participants are classified into two categories using their Clinical Dementia Rating (CDR): cognitively normal (CDR = 0) and CDR-positive cognitive impairment (CDR ≥ 0.5). MRI volumes are processed into selected two-dimensional sagittal slices, which are used as inputs to a CNN-based classification model.
</p>

<p align="justify">
Rather than focusing only on performance within a single dataset, this study places particular emphasis on cross-dataset evaluation. It aims to examine the challenges of applying deep learning models across different neuroimaging cohorts and understand their ability to generalize beyond the data used for training.
</p>

<p align="justify">
The project is an exploratory study of MRI-based cognitive impairment classification and cross-dataset model generalization, rather than a clinical diagnostic system for Alzheimer's disease.
</p>
<h2>Neuroimaging Data Sources</h2>

<p align="justify">
This study uses two publicly available structural MRI datasets from the Open Access Series of Imaging Studies (OASIS): OASIS-1 and OASIS-2. Both datasets provide brain MRI scans along with associated demographic and clinical information, making them suitable for investigating MRI-based cognitive impairment classification.
</p>

<p align="justify">
<strong>OASIS-1:</strong> The first dataset provides cross-sectional structural MRI data from 235 participants selected for this study. Based on their Clinical Dementia Rating (CDR), 135 participants were classified as cognitively normal (CDR = 0), while 100 were classified as CDR-positive (CDR ≥ 0.5).
</p>

<p align="justify">
<strong>OASIS-2:</strong> The second dataset provides longitudinal MRI and clinical information. For this study, baseline MRI scans from 150 participants were selected. Among these, 85 participants had a CDR score of 0, while 65 had a CDR score of 0.5 or above.
</p>

<p align="justify">
Both datasets were processed using a consistent preprocessing pipeline to obtain two-dimensional sagittal MRI slices. The resulting datasets contain 10 selected slices per participant, providing 2,350 images from OASIS-1 and 1,500 images from OASIS-2. These processed images form the basis of the subsequent training and evaluation experiments.
</p>
<p align="center">
  <img src="Figures/Screenshot 2026-12-20 012451.png" width="100%">
</p>

<h2>Experimental Design and Model Configuration</h2>

<p align="justify">
The study follows a reciprocal cross-dataset evaluation strategy consisting of two independent experiments. Each experiment uses one dataset for model training and internal validation, while the other dataset is reserved for cross-dataset evaluation. This setup allows the model's ability to generalize across different neuroimaging cohorts to be examined in both directions.
</p>

<h3>1. Reciprocal Experimental Design</h3>

<p align="justify">
<strong>Experiment 1: OASIS-1 → OASIS-2</strong><br>
The OASIS-1 dataset is used for model development, with participants divided into training and internal validation subsets using an 80:20 split. The trained model is subsequently evaluated on the OASIS-2 dataset to examine its performance on an independent target cohort.
</p>

<p align="justify">
<strong>Experiment 2: OASIS-2 → OASIS-1</strong><br>
The experimental procedure is reversed, with OASIS-2 serving as the training and internal validation dataset, while OASIS-1 is used for cross-dataset evaluation.
</p>

<p align="justify">
Both experiments use separate CNN models initialized independently from scratch. No weights are transferred between the experiments, and the target dataset is not used during model training.
</p>

<h3>2. CNN Architecture</h3>

<p align="justify">
A custom Convolutional Neural Network (CNN) is developed to perform binary classification using the preprocessed two-dimensional MRI slices. The architecture consists of three convolutional blocks, each followed by a ReLU activation function and max-pooling operation. Adaptive average pooling is then applied, followed by fully connected layers and dropout for classification.
</p>

<p align="justify">
The network receives grayscale MRI images with an input resolution of 224 × 224 pixels and produces two output classes corresponding to cognitively normal and CDR-positive cognitive impairment.
</p>

<h3>3. Training Configuration</h3>

<p align="justify">
Both models are trained using the same configuration to maintain consistency across the experiments. The Cross-Entropy Loss function is used as the classification objective, while the Adam optimizer is employed for weight optimization.
</p>

<ul>
<li><strong>Input resolution:</strong> 224 × 224 pixels</li>
<li><strong>Input channels:</strong> 1 (grayscale)</li>
<li><strong>Number of classes:</strong> 2</li>
<li><strong>Optimizer:</strong> Adam</li>
<li><strong>Learning rate:</strong> 0.001</li>
<li><strong>Batch size:</strong> 16</li>
<li><strong>Training epochs:</strong> 20</li>
<li><strong>Loss function:</strong> Cross-Entropy Loss</li>
<li><strong>Dropout:</strong> 0.4</li>
<li><strong>Classification threshold:</strong> 0.5</li>
</ul>

<h3>4. Participant-Level Evaluation</h3>

<p align="justify">
Since each participant is represented by 10 MRI slices, predictions are aggregated at the participant level rather than treating individual slices as independent observations. The model generates a class probability for each slice, and the probabilities of all 10 slices are averaged to obtain a single participant-level prediction. A classification threshold of 0.5 is then applied to determine the predicted class.
</p>

<p align="justify">
This evaluation procedure is followed for both internal validation and cross-dataset testing. Model performance is assessed using accuracy, precision, recall, F1-score and the area under the Receiver Operating Characteristic curve (ROC-AUC).
</p>
<h2>Experimental Results</h2>

<p align="justify">
The following table presents the participant-level performance of the two reciprocal experiments, covering internal validation and cross-dataset evaluation. All performance metrics are reported using accuracy, precision, recall, F1-score and ROC-AUC.
</p>

<p align="center"><strong>Table 1. Participant-level performance across reciprocal experiments.</strong></p>

<table>
<thead>
<tr>
<th align="left">Experiment</th>
<th align="left">Evaluation</th>
<th align="right">N</th>
<th align="right">Accuracy</th>
<th align="right">Precision</th>
<th align="right">Recall</th>
<th align="right">F1-score</th>
<th align="right">ROC-AUC</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2">OASIS-1 → OASIS-2</td>
<td>Internal</td>
<td align="right">47</td>
<td align="right">0.6170</td>
<td align="right">0.5417</td>
<td align="right">0.6500</td>
<td align="right">0.5909</td>
<td align="right">0.7000</td>
</tr>
<tr>
<td>Cross-dataset</td>
<td align="right">150</td>
<td align="right">0.6933</td>
<td align="right">0.7568</td>
<td align="right">0.4308</td>
<td align="right">0.5490</td>
<td align="right">0.7350</td>
</tr>
<tr>
<td rowspan="2">OASIS-2 → OASIS-1</td>
<td>Internal</td>
<td align="right">30</td>
<td align="right">0.6000</td>
<td align="right">0.5333</td>
<td align="right">0.6154</td>
<td align="right">0.5714</td>
<td align="right">0.6697</td>
</tr>
<tr>
<td>Cross-dataset</td>
<td align="right">235</td>
<td align="right">0.6468</td>
<td align="right">0.5977</td>
<td align="right">0.5200</td>
<td align="right">0.5562</td>
<td align="right">0.6667</td>
</tr>
</tbody>
</table>
<p align="center">
  <img src="Figures/03_roc_curves.png" width="49%">
  <img src="Figures/05_confusion_matrices.png" width="49%">
</p>



<p align="justify">
<strong>Note:</strong> N denotes the number of participants evaluated. All metrics are calculated at the participant level by averaging the predicted probabilities across 10 MRI slices per participant. A classification threshold of 0.5 is used.
</p>

## Conclusion

- The study investigated the cross-dataset generalization of CNN-based cognitive impairment classification using structural MRI from OASIS-1 and OASIS-2.

- Two reciprocal experiments were conducted to evaluate model performance across different neuroimaging datasets.

- The OASIS-1 → OASIS-2 experiment achieved **69.33% accuracy** and an **ROC-AUC of 0.7350**, while the reverse experiment achieved **64.68% accuracy** and an **ROC-AUC of 0.6667**.

- The results demonstrate that CNN models can identify patterns associated with CDR-based cognitive impairment categories across different datasets, although performance varies with the direction of evaluation.

- The experiments highlight the challenges of cross-dataset generalization, where differences in MRI data and participant characteristics can influence classification performance.

- The relatively low recall values indicate that further improvements are needed, particularly in identifying CDR-positive participants.

- Overall, the study provides a foundation for exploring the generalization of deep learning models in neuroimaging and emphasizes the importance of cross-dataset evaluation.

- The developed models are intended for research purposes and are not designed for clinical diagnosis of Alzheimer's disease.
