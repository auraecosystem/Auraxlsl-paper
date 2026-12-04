```latex
% Required packages
\usepackage{hyperref}
\usepackage{booktabs}
\usepackage{longtable}
\usepackage{array}

\subsection{Computational Resources and CO$_2$ Emissions}

\label{sec:carbon-emissions}

The environmental impact of the computational experiments
conducted within the Large Multimodal Local Model (LMLM)
research project was assessed using the Machine Learning
CO$_2$ Impact methodology introduced by
Lacoste et al.~\cite{lacoste2019quantifying}.

The assessment covers the computational workloads associated
with model development, training, fine-tuning, inference,
benchmarking, evaluation, and model conversion, where
applicable.

Experiments were executed using [cloud provider or local
computing infrastructure] in [compute region or geographical
location]. The hardware configuration consisted of
[hardware manufacturer and model], with [number of
accelerators] accelerator(s), [number of CPUs] CPU cores,
and [available memory] GB of system memory.

The cumulative computational runtime was [total hours]
hours. The hardware had a reported thermal design power
(TDP) of [TDP] W per device. Where available, energy
consumption was measured directly and amounted to
[energy consumption] kWh.

The regional electricity carbon intensity was estimated
at [carbon intensity] kgCO$_2$eq/kWh. Based on the
hardware configuration, computational duration, energy
consumption, and regional electricity carbon intensity,
the operational emissions were estimated at
[total emissions] kgCO$_2$eq.

The cloud provider reported [offset percentage]\% of
the emissions as offset or covered by its environmental
program. Provider-reported offsets are documented separately
from gross operational emissions.

The estimates were obtained using the
\href{https://mlco2.github.io/impact#compute}
{Machine Learning CO$_2$ Impact Calculator}
\cite{lacoste2019quantifying}.

For reproducibility, the computational configuration,
runtime, energy measurements, carbon-intensity assumptions,
and estimation methodology are recorded for each
experimental run.

\subsubsection{Experimental Workload Breakdown}

The computational workloads are categorized as follows:

\begin{longtable}{p{0.24\textwidth}p{0.31\textwidth}p{0.35\textwidth}}
\toprule
\textbf{Workload} &
\textbf{Computational Activity} &
\textbf{Recorded Measurements} \\
\midrule
Pretraining &
Initial model training &
Runtime, hardware, energy, carbon emissions \\
Fine-tuning &
Model adaptation and optimization &
Runtime, accelerator utilization, energy \\
Inference &
Model execution and generation &
Requests, tokens, latency, energy \\
Evaluation &
Benchmarking and validation &
Benchmark duration, hardware, energy \\
Data processing &
Dataset preparation and transformation &
CPU/GPU runtime, energy consumption \\
Model conversion &
ONNX and other model-format conversion &
Conversion duration, hardware, energy \\
\bottomrule
\end{longtable}

\subsubsection{Carbon Emissions Calculation}

The operational carbon emissions are calculated using:

\[
C_{\mathrm{operational}} = E \times I
\]

where:

\begin{itemize}
    \item $C_{\mathrm{operational}}$ is operational
    carbon emissions in kgCO$_2$eq.
    \item $E$ is electrical energy consumption in kWh.
    \item $I$ is regional electricity carbon intensity
    in kgCO$_2$eq/kWh.
\end{itemize}

When direct energy measurements are unavailable,
energy consumption may be approximated using:

\[
E = \frac{P \times T}{1000}
\]

where $P$ is estimated average electrical power in watts
and $T$ is execution time in hours.

For multiple devices:

\[
E_{\mathrm{total}} =
\sum_{i=1}^{n}
\frac{P_i \times T_i}{1000}
\]

This approximation must use estimated average power,
not automatically assume that hardware TDP equals
actual power consumption.

Where data-centre overhead is included, the calculation
can be extended using Power Usage Effectiveness:

\[
C_{\mathrm{facility}} =
E \times I \times \mathrm{PUE}
\]

The PUE-adjusted result must be reported separately from
the calculator's unadjusted result to avoid double-counting
facility overhead.

\subsubsection{Carbon Offset Accounting}

Provider-reported offsets are recorded separately:

\[
C_{\mathrm{offset}} =
C_{\mathrm{gross}} \times \frac{O}{100}
\]

where $O$ is the reported offset percentage.

The remaining emissions after the reported offset are:

\[
C_{\mathrm{remaining}} =
C_{\mathrm{gross}} - C_{\mathrm{offset}}
\]

These figures represent accounting estimates and do not,
by themselves, establish the physical removal of greenhouse
gases from the atmosphere.

\subsubsection{Reproducibility and Reporting}

All experimental runs should retain their hardware
configuration, execution duration, energy measurements,
compute location, carbon-intensity source, and calculation
method. Missing measurements must be explicitly identified
rather than replaced with unsupported assumptions.
```

**Important:** This section distinguishes measured energy from estimated energy and gross emissions from offset accounting. That distinction is necessary for defensible research reporting.
