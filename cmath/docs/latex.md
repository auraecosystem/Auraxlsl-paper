Below is an LMLM-specific version of the section. It is structured for reproducible reporting of model training, fine-tuning, inference, evaluation, and other experiments.

I have kept the actual emissions, hardware, runtime, and offset figures as explicit placeholders. They must come from your experiment logs and compute-provider data; they should not be estimated by inventing values.

## **1. Revised LaTeX section for LMLM**

```ltx
\usepackage{hyperref}

\subsection{CO$_2$ Emissions Related to LMLM Experiments}

The computational experiments conducted as part of the
Large Multimodal Local Model (LMLM) research project included
[model training / fine-tuning / inference / evaluation / other
experimental workloads].

The experiments were executed using [cloud provider or local
computing environment], in [region or geographical location].
The computational infrastructure consisted of [hardware type
and model], with [number of CPUs/GPUs/accelerators] and a
reported thermal design power (TDP) of [TDP] W per device.

A cumulative total of [hours used] hours of computation was
performed across the experimental workloads. Where available,
the measured or estimated energy consumption was [energy]
kWh. The carbon intensity of the electricity used was
[carbon intensity] kgCO$_2$eq/kWh.

Based on these parameters, the estimated operational carbon
emissions associated with the experiments were
[emissions] kgCO$_2$eq. Of this amount, [offset percentage]\%
was reported as offset or accounted for through the cloud
provider's environmental program.

The estimates were obtained using the
\href{https://mlco2.github.io/impact#compute}
{Machine Learning CO$_2$ Impact Calculator}
\cite{lacoste2019quantifying}. The calculation considers
the computing hardware, execution duration, cloud provider,
compute region, and regional electricity carbon intensity.

For reproducibility, the experimental compute configuration
and measurement assumptions are documented alongside the
corresponding experiment logs.

% Optional: additional independently purchased carbon offsets
% [amount] kgCO$_2$eq were purchased through
% \href{[offset provider URL]}{[Offset Provider]}.

% Optional: local hardware measurements
% Energy consumption was measured using [measurement tool].
% GPU/CPU utilization and execution duration were recorded
% during each experimental run.
```

## 2. BibTeX reference

```ltx
@article{lacoste2019quantifying,
  title   = {Quantifying the Carbon Emissions of Machine Learning},
  author  = {Lacoste, Alexandre and
             Luccioni, Alexandra and
             Schmidt, Victor and
             Dandres, Thomas},
  journal = {arXiv preprint arXiv:1910.09700},
  year    = {2019},
  url     = {https://arxiv.org/abs/1910.09700}
}
```

The corrected reference identifies the four authors as Alexandre Lacoste, Alexandra Luccioni, Victor Schmidt, and Thomas Dandres.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arxiv.org+1



## **3. Recommended LMLM experiment reporting structure**

For a more rigorous research report, separate the workloads instead of combining everything into one compute figure.

| Experiment category | What to record                              |
| ------------------- | ------------------------------------------- |
| Pretraining         | GPU/CPU time, energy, model configuration   |
| Fine-tuning         | Accelerator type, runtime, energy           |
| Inference           | Requests, tokens, runtime, energy           |
| Evaluation          | Benchmark execution time and energy         |
| Data processing     | CPU/GPU time and storage-related compute    |
| Model conversion    | ONNX or other conversion runtime and energy |

**Important methodological distinction:** TDP is a hardware power rating, not a measurement of actual electricity consumption. Where possible, use measured energy consumption. Also, the ML CO₂ Impact Calculator explicitly notes that its estimates do not include data-centre PUE by default.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://mlco2.github.io\&sz=32)

mlco2.github.io+1



## **4. Data needed to calculate actual LMLM emissions**

**LMLM compute configuration**

Provide the available values. Unknown fields can remain blank.

Execution environment

Cloud computing

Local hardware

Hybrid (cloud and local)

Cloud provider

Compute region



Hardware

Total compute hours

Hardware TDP (watts)

Measured energy (kWh), if available

Carbon intensity (kgCO₂eq/kWh)

Prepare LMLM carbon report

**My recommendation:** Make carbon accounting part of the LMLM experiment metadata. Record compute duration, hardware utilization, energy consumption, geographical region, and carbon intensity for each run. That gives LMLM a reproducible environmental-impact record rather than a single unverifiable emissions estimate.
