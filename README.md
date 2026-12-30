# awesome-quantum

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

Curated quantum computing resources — SDKs, simulators, error correction, optimization and annealing, applications, HPC integration, post-quantum cryptography, cloud services and learning material, with an engineering (CAE/HPC) angle. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Index

- [SDKs & programming frameworks](#sdks--programming-frameworks)
- [Simulators & tensor networks](#simulators--tensor-networks)
- [Error correction, mitigation & fault tolerance](#error-correction-mitigation--fault-tolerance)
- [Optimization & quantum annealing](#optimization--quantum-annealing)
- [Chemistry, materials & machine learning](#chemistry-materials--machine-learning)
- [Quantum for engineering, CAE & HPC](#quantum-for-engineering-cae--hpc)
- [Post-quantum cryptography](#post-quantum-cryptography)
- [Cloud quantum services](#cloud-quantum-services)
- [Learning resources](#learning-resources)
- [Japanese learning resources](#japanese-learning-resources)
- [Related lists](#related-lists)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## SDKs & programming frameworks

General-purpose toolkits for building, transpiling and running quantum circuits on simulators and real hardware.

### Qiskit
IBM-led open-source SDK (Python/Rust/C) for circuits, operators and primitives; the most widely used quantum SDK. IBM Quantum hardware is accessed via qiskit-ibm-runtime.

- https://www.ibm.com/quantum/qiskit
- https://github.com/Qiskit/qiskit ![](https://shvyac.github.io/b/Qiskit/qiskit.svg)
- https://github.com/Qiskit/qiskit-ibm-runtime ![](https://shvyac.github.io/b/Qiskit/qiskit-ibm-runtime.svg)

### Cirq
Google Quantum AI's Python framework for NISQ circuits, with fine-grained control over gates, moments and device constraints.

- https://quantumai.google/cirq
- https://github.com/quantumlib/Cirq ![](https://shvyac.github.io/b/quantumlib/Cirq.svg)

### PennyLane / Catalyst
Xanadu's differentiable quantum programming platform (QML, chemistry, optimization) with JAX/PyTorch integration; Catalyst adds JIT compilation of hybrid programs (MLIR/QIR).

- https://pennylane.ai/
- https://github.com/PennyLaneAI/pennylane ![](https://shvyac.github.io/b/PennyLaneAI/pennylane.svg)
- https://github.com/PennyLaneAI/catalyst ![](https://shvyac.github.io/b/PennyLaneAI/catalyst.svg)

### CUDA-Q
NVIDIA's C++/Python programming model for hybrid quantum-classical workflows, running on GPU simulators, multi-GPU clusters and many QPU backends.

- https://developer.nvidia.com/cuda-q
- https://github.com/NVIDIA/cuda-quantum ![](https://shvyac.github.io/b/NVIDIA/cuda-quantum.svg)

### Microsoft Quantum Development Kit (QDK)
Q# language, resource estimator, OpenQASM support and Quantum Katas tutorials in one repository (successor of the archived microsoft/Quantum samples).

- https://learn.microsoft.com/azure/quantum/
- https://github.com/microsoft/qdk ![](https://shvyac.github.io/b/microsoft/qdk.svg)

### Amazon Braket SDK
Python SDK for Amazon Braket — run circuits and analog Hamiltonian simulations on multiple vendors' QPUs and managed simulators.

- https://github.com/amazon-braket/amazon-braket-sdk-python ![](https://shvyac.github.io/b/amazon-braket/amazon-braket-sdk-python.svg)

### TKET
Quantinuum's retargetable quantum compiler (C++ core, pytket Python API) with circuit optimisation passes and many hardware backends.

- https://docs.quantinuum.com/tket/
- https://github.com/Quantinuum/tket ![](https://shvyac.github.io/b/Quantinuum/tket.svg)

### pyQuil / Yao.jl / Tequila / qBraid
Rigetti's Quil-based Python library (pyQuil); extensible Julia framework for quantum algorithm design (Yao.jl); high-level abstraction for variational algorithms (Tequila); platform-agnostic runtime and transpiler between SDKs (qBraid).

- https://github.com/rigetti/pyquil ![](https://shvyac.github.io/b/rigetti/pyquil.svg)
- https://github.com/QuantumBFS/Yao.jl ![](https://shvyac.github.io/b/QuantumBFS/Yao.jl.svg)
- https://github.com/tequilahub/tequila ![](https://shvyac.github.io/b/tequilahub/tequila.svg)
- https://github.com/qBraid/qBraid ![](https://shvyac.github.io/b/qBraid/qBraid.svg)

### Qrisp / Guppy / OpenQASM
High-level Python framework for quantum algorithms with typed quantum variables, automatic uncomputation, block encodings and QSVT (Qrisp, an Eclipse Foundation project); Quantinuum's Pythonic quantum-classical programming language with real-time control flow, compiled via HUGR (Guppy); the OpenQASM 3 language specification and reference parser used by most SDKs (OpenQASM).

- https://github.com/eclipse-qrisp/Qrisp ![](https://shvyac.github.io/b/eclipse-qrisp/Qrisp.svg)
- https://github.com/Quantinuum/guppylang ![](https://shvyac.github.io/b/Quantinuum/guppylang.svg)
- https://openqasm.com/
- https://github.com/openqasm/openqasm ![](https://shvyac.github.io/b/openqasm/openqasm.svg)

### MQT Core (Munich Quantum Toolkit)
Backbone of TU Munich's open-source toolkit: C++20/Python libraries with an MLIR-based compiler collection, decision diagrams, QIR execution and QDMI device access for HPC integration.

- https://github.com/munich-quantum-toolkit/core ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/munich-quantum-toolkit/core.svg)

---

## Simulators & tensor networks

Classical simulation of quantum circuits and many-body systems — state-vector, density-matrix, stabilizer and tensor-network methods, many GPU/HPC-accelerated.

### Qiskit Aer
High-performance circuit simulator with realistic noise models, GPU and MPI support.

- https://github.com/Qiskit/qiskit-aer ![](https://shvyac.github.io/b/Qiskit/qiskit-aer.svg)

### NVIDIA cuQuantum
GPU libraries for state-vector (cuStateVec), tensor-network (cuTensorNet) and density-matrix simulation; used as a backend by Qiskit Aer, Cirq/qsim, PennyLane and CUDA-Q.

- https://developer.nvidia.com/cuquantum-sdk
- https://github.com/NVIDIA/cuQuantum ![](https://shvyac.github.io/b/NVIDIA/cuQuantum.svg)

### Qulacs
Fast C++/Python variational circuit simulator developed in Japan (Osaka University / QunaSys origin).

- https://github.com/qulacs/qulacs ![](https://shvyac.github.io/b/qulacs/qulacs.svg)

### qsim / QuEST
Google's optimized state-vector simulator integrated with Cirq (qsim); multithreaded, distributed and GPU-accelerated simulator from Oxford (QuEST).

- https://github.com/quantumlib/qsim ![](https://shvyac.github.io/b/quantumlib/qsim.svg)
- https://github.com/QuEST-Kit/QuEST ![](https://shvyac.github.io/b/QuEST-Kit/QuEST.svg)

### QuTiP
Quantum Toolbox in Python — open quantum systems, master equations, quantum optics and pulse-level dynamics.

- https://qutip.org/
- https://github.com/qutip/qutip ![](https://shvyac.github.io/b/qutip/qutip.svg)

### quimb / ITensors.jl
Tensor-network libraries for quantum information, circuit simulation and many-body physics (DMRG, MPS, PEPS) in Python (quimb) and Julia (ITensors.jl).

- https://github.com/jcmgray/quimb ![](https://shvyac.github.io/b/jcmgray/quimb.svg)
- https://github.com/ITensor/ITensors.jl ![](https://shvyac.github.io/b/ITensor/ITensors.jl.svg)

### PPVM (QuEra)
Rust/Python circuit-simulation framework for building digital twins of quantum processors — hardware noise, atom loss and classical decoding, with GPU acceleration developed together with NVIDIA.

- https://github.com/QuEraComputing/ppvm ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/QuEraComputing/ppvm.svg)

---

## Error correction, mitigation & fault tolerance

Tools for quantum error correction (QEC) research, error mitigation on today's noisy hardware, and resource estimation for fault-tolerant algorithms.

### Stim / PyMatching
Very fast stabilizer-circuit simulator and sampler for QEC experiments (Stim); minimum-weight perfect matching decoder for surface codes and other QEC codes (PyMatching).

- https://github.com/quantumlib/Stim ![](https://shvyac.github.io/b/quantumlib/Stim.svg)
- https://github.com/oscarhiggott/PyMatching ![](https://shvyac.github.io/b/oscarhiggott/PyMatching.svg)

### Mitiq
Unitary Foundation's toolkit for error mitigation (zero-noise extrapolation, probabilistic error cancellation, etc.) across most quantum SDKs and hardware.

- https://mitiq.readthedocs.io/
- https://github.com/unitaryfoundation/mitiq ![](https://shvyac.github.io/b/unitaryfoundation/mitiq.svg)

### Qualtran
Google's library for expressing and analysing fault-tolerant quantum algorithms, including qubit and T-gate resource estimation.

- https://github.com/quantumlib/Qualtran ![](https://shvyac.github.io/b/quantumlib/Qualtran.svg)

### CUDA-Q QEC / Tesseract decoder
NVIDIA's Python/C++ library for building and simulating quantum codes and decoding them on CPU or GPU (CUDA-Q QEC); Google Quantum AI's search-based (A*) decoder for surface, color and other QEC codes, in C++ and Python (Tesseract).

- https://github.com/NVIDIA/cudaq-qec ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/NVIDIA/cudaq-qec.svg)
- https://github.com/quantumlib/tesseract-decoder ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/quantumlib/tesseract-decoder.svg)

---

## Optimization & quantum annealing

QUBO / Ising formulations, quantum annealers and quantum-inspired solvers for combinatorial optimization (scheduling, routing, design optimization).

### D-Wave Ocean SDK
Python tools for formulating problems (BQM/CQM, dimod) and solving them on D-Wave quantum annealers, hybrid solvers or classical samplers. Since 9.5 (Sept 2026) it also bundles dwave-gate with QCDL, a Python-embedded language for gate-model circuits run on the Leap-hosted dual-rail simulator.

- https://docs.dwavequantum.com/
- https://github.com/dwavesystems/dwave-ocean-sdk ![](https://shvyac.github.io/b/dwavesystems/dwave-ocean-sdk.svg)

### OpenJij / PyQUBO
Japanese open-source Ising/QUBO framework with simulated and simulated-quantum annealing (OpenJij, by Jij); DSL for building QUBOs from mathematical expressions (PyQUBO, by Recruit).

- https://github.com/Jij-Inc/OpenJij ![](https://shvyac.github.io/b/Jij-Inc/OpenJij.svg)
- https://github.com/recruit-communications/pyqubo ![](https://shvyac.github.io/b/recruit-communications/pyqubo.svg)

### Simulated Bifurcation
CPU/GPU (PyTorch) implementation of the Simulated Bifurcation algorithm — a quantum-inspired Ising/QUBO solver originally proposed by Toshiba.

- https://github.com/bqth29/simulated-bifurcation-algorithm ![](https://shvyac.github.io/b/bqth29/simulated-bifurcation-algorithm.svg)

---

## Chemistry, materials & machine learning

Application libraries for electronic-structure problems, quantum machine learning and sample-based methods.

### OpenFermion / Qiskit Nature
Compile and analyse quantum algorithms for electronic structure and fermionic systems (OpenFermion); Qiskit framework for chemistry, physics and other natural-science problems (Qiskit Nature).

- https://github.com/quantumlib/OpenFermion ![](https://shvyac.github.io/b/quantumlib/OpenFermion.svg)
- https://github.com/qiskit-community/qiskit-nature ![](https://shvyac.github.io/b/qiskit-community/qiskit-nature.svg)

### Qiskit SQD
Sample-based Quantum Diagonalization — classically post-processes noisy quantum samples (often on HPC) to estimate eigenvalues for chemistry problems. The repository was renamed from qiskit-addon-sqd to qiskit-sqd.

- https://github.com/Qiskit/qiskit-sqd ![](https://shvyac.github.io/b/Qiskit/qiskit-sqd.svg)

### Qiskit Machine Learning
Quantum kernels, quantum neural networks and PyTorch integration for QML experiments on simulators and hardware. Now maintained by the UKRI-STFC Hartree Centre (repository moved to stfc/qiskit-machine-learning).

- https://github.com/stfc/qiskit-machine-learning ![](https://shvyac.github.io/b/stfc/qiskit-machine-learning.svg)

### OpenQARP (Fujitsu)
Open Quantum Application Research Package — Fujitsu's framework of reusable, composable blocks (state preparation, unitary synthesis, phase estimation, etc.) for quantum chemistry and simulation research, open-sourced in September 2026; Fujitsu reports roughly 70% less application code.

- https://github.com/OpenQARP/openqarp ![](https://shvyac.github.io/b/OpenQARP/openqarp.svg)

---

## Quantum for engineering, CAE & HPC

Integrating quantum processors with HPC centres and exploring quantum algorithms for engineering simulation (CFD, PDEs).

### QRMI / Slurm SPANK plugins
Vendor-agnostic Quantum Resource Management Interface for on-prem or cloud QPUs (QRMI, Rust/Python/C) and Slurm plugins to schedule quantum resources as part of HPC jobs.

- https://github.com/qiskit-community/qrmi ![](https://shvyac.github.io/b/qiskit-community/qrmi.svg)
- https://github.com/qiskit-community/spank-plugins ![](https://shvyac.github.io/b/qiskit-community/spank-plugins.svg)

### OQTOPUS
Open Quantum Toolchain for OPerators & USers — open-source software architecture for operating cloud quantum computers, developed in Japan (Osaka University and partners).

- https://github.com/oqtopus-team/oqtopus-cloud ![](https://shvyac.github.io/b/oqtopus-team/oqtopus-cloud.svg)

### Quantum CFD research
EU Horizon project QCFD (quantum algorithms for computational fluid dynamics) and TUHH's research page on quantum CFD.

- https://cordis.europa.eu/project/id/101080085 — EU CORDIS: QCFD project
- https://www.tuhh.de/fds/research/current/qcfd — TUHH QCFD

---

## Post-quantum cryptography

Preparing classical systems for quantum-capable adversaries.

### liboqs (Open Quantum Safe)
C library of quantum-resistant KEMs and signatures (including the NIST ML-KEM / ML-DSA standards) for prototyping and integration into TLS/SSH.

- https://openquantumsafe.org/
- https://github.com/open-quantum-safe/liboqs ![](https://shvyac.github.io/b/open-quantum-safe/liboqs.svg)

### NIST PQC
NIST's post-quantum cryptography standardization project (FIPS 203/204/205).

- https://csrc.nist.gov/projects/post-quantum-cryptography

---

## Cloud quantum services

Managed access to real quantum hardware.

### Cloud platforms
Major cloud entry points for running jobs on QPUs.

- https://quantum.cloud.ibm.com/ — IBM Quantum Platform
- https://aws.amazon.com/braket/ — Amazon Braket (multi-vendor QPUs)
- https://azure.microsoft.com/solutions/quantum-computing — Azure Quantum
- https://quantumai.google/ — Google Quantum AI
- https://www.dwavequantum.com/solutions-and-products/cloud-platform/ — D-Wave Leap (annealing & hybrid solvers)

---

## Learning resources

Courses, textbooks and interactive tutorials.

### Courses & tutorials
Free, official learning paths.

- https://quantum.cloud.ibm.com/learning — IBM Quantum Learning (Qiskit courses)
- https://pennylane.ai/codebook — PennyLane Codebook
- https://github.com/microsoft/qdk/tree/main/katas — Microsoft Quantum Katas (in the QDK repository)
- https://quantum.country/ — Quantum Country (spaced-repetition essays by Matuschak & Nielsen)
- https://qosf.org/ — Quantum Open Source Foundation (mentorship, project lists)

---

## Japanese learning resources

Free Japanese-language quantum materials for students at Japanese universities and colleges (日本語の教材).

### Quantum Academy of Science and Technology (量子技術高等教育拠点)
University-level hub run by NII with the University of Tokyo, Nagoya, Kyushu and Keio universities — online lectures, an open materials database (CC BY-SA) and a standard curriculum, undergraduate to graduate level (Q-LEAP program).

- https://qacademy.jp/
- https://www.nii.ac.jp/news/upload/nii_newsrelease_20230612.pdf — NII press release on the open materials database

### UTokyo Quantum Education for Future Technologies (QEd)
University of Tokyo lecture series with videos and slides on quantum hardware platforms: photonic quantum computing and communication, trapped ions, optical lattice clocks, cold-atom quantum simulation, electrons on helium and NMR.

- https://ch.u-tokyo.ac.jp/series/?id=DAPjNC3oaALB — UTokyo Channel
- https://ocw.u-tokyo.ac.jp/lecture_files/11447/1/notes/ja/QEd_introduction.pdf — introduction slides

### Quantum Native Dojo
QunaSys's free self-study course from quantum-computing basics to NISQ algorithms and error correction, as Jupyter notebooks runnable on Google Colab (undergraduate math background). Also published as a book by Kodansha.

- https://dojo.qulacs.org/ja/latest/
- https://github.com/qulacs/quantum-native-dojo ![](https://shvyac.github.io/b/qulacs/quantum-native-dojo.svg)

### Quantum Tokyo
Japanese Qiskit community — Japanese translations of IBM Quantum Learning courses (e.g. Basics of Quantum Information), Qiskit getting-started guides and Qiskit Global Summer School materials.

- https://quantum-tokyo.github.io/introduction/intro.html
- https://github.com/quantum-tokyo/introduction ![](https://shvyac.github.io/b/quantum-tokyo/introduction.svg)

### Annealing & optimization tutorials
Japanese tutorials on Ising models, QUBO/HUBO, combinatorial optimization and quantum annealing.

- https://tutorial.openjij.org/ja/intro.html — OpenJij Book (Jij)
- https://amplify.fixstars.com/ja/demo — Fixstars Amplify online demos & tutorials (free registration)

### Quantum mechanics foundations
Background physics in Japanese.

- https://eman-physics.net/quantum/contents.html — EMAN's Quantum Mechanics (undergraduate physics, personal site)
- https://ocw.kyoto-u.ac.jp/ — Kyoto University OCW (lecture videos and notes, CC BY-NC-SA)

---

## Related lists

- https://github.com/desireevl/awesome-quantum-computing ![](https://shvyac.github.io/b/desireevl/awesome-quantum-computing.svg) — quantum computing learning & developing resources
- https://github.com/qosf/awesome-quantum-software ![](https://shvyac.github.io/b/qosf/awesome-quantum-software.svg) — open-source quantum software projects
- https://github.com/krishnakumarsekar/awesome-quantum-machine-learning ![](https://shvyac.github.io/b/krishnakumarsekar/awesome-quantum-machine-learning.svg) — quantum machine learning basics, algorithms and materials
- https://github.com/artix41/awesome-quantum-ml ![](https://shvyac.github.io/b/artix41/awesome-quantum-ml.svg) — quantum machine learning papers
- https://github.com/veorq/awesome-post-quantum ![](https://shvyac.github.io/b/veorq/awesome-post-quantum.svg) — post-quantum cryptography
- https://github.com/francois-marie/awesome-quantum-computing-experiments ![](https://shvyac.github.io/b/francois-marie/awesome-quantum-computing-experiments.svg) — database of notable quantum experiments (QEC focus)
- https://github.com/poig/Qc_book_list ![](https://shvyac.github.io/b/poig/Qc_book_list.svg) — books for self-studying quantum computing
- https://github.com/shvyac/awesome-hpc ![](https://shvyac.github.io/b/shvyac/awesome-hpc.svg) — HPC tools (schedulers, MPI, GPU)
- https://github.com/shvyac/awesome-open-source-solvers ![](https://shvyac.github.io/b/shvyac/awesome-open-source-solvers.svg) — open-source FEM/CFD/scientific solvers
- https://awesome.re/ — Awesome manifesto

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
