# LDPC Performance Simulation in AWGN channel using coder of IEEE 802.11ax

This project was developed as part of my undergraduate research in the field of digital communications and error-correcting codes. It focuses on the simulation and performance analysis of **QC-LDPC codes used in the IEEE 802.11ax (Wi-Fi 6) standard** under an AWGN channel.

The implementation evaluates and compares multiple LDPC decoding algorithms, generating statistically reliable Bit Error Rate (BER) and Frame Error Rate (FER) curves as a function of the signal-to-noise ratio (SNR).

The project is built upon the LDPC framework available at:
https://github.com/YairMZ/LDPC

---

## Objectives

The main goal of this work is to analyze and compare the performance of different LDPC decoding algorithms under realistic channel conditions, highlighting their trade-offs in terms of complexity and error-correction capability.

Additionally, the simulation provides a reproducible experimental environment for studying modern wireless communication systems.

---

## Implemented System Model

The simulation considers a digital communication system with the following components:

- **Channel encoding:** IEEE 802.11ax QC-LDPC encoder  
- **Modulation:** Binary Phase Shift Keying (BPSK)  
- **Channel model:** Additive White Gaussian Noise (AWGN)  
- **Soft and hard decoding strategies**

---

## Decoding Algorithms

The following decoding techniques are implemented and compared:

- Hard-Decision Iterative Decoding (custom implementation optimized with Numba)
- Min-Sum (MS)
- Normalized Min-Sum (NMS)
- Belief Propagation / Sum-Product Algorithm (SPA)

Each algorithm is evaluated in terms of BER and FER performance.

---

## Performance Metrics

The simulation evaluates:

- **Bit Error Rate (BER)**  
- **Frame Error Rate (FER)**  
- **Theoretical BPSK BER reference curve**

These metrics are computed across multiple SNR values (Eb/N0) to provide statistically meaningful results.

---

## Simulation Features

- Reproducible Monte Carlo simulation (fixed random seed)
- Adaptive stopping criteria based on frame error count
- Efficient decoding implementation using **Numba JIT acceleration**
- Automatic generation of structured output data in CSV format
- Comparison between uncoded and LDPC-coded transmission

---

## Output

The program generates a file:
resultados_ldpc.csv



### Content of the CSV file:

- SNR (dB)
- Theoretical BER (BPSK)
- BER for each decoding algorithm:
  - Uncoded
  - Hard Decision
  - Min-Sum
  - Normalized Min-Sum
  - SPA
- FER for each decoding algorithm

This format allows direct plotting of performance curves in Python, MATLAB, or Excel.

---

## Technologies Used

- Python
- NumPy
- SciPy
- Numba
- tqdm
- CSV module
- LDPC library (IEEE 802.11 implementation)

---

## Credits

This project is based on the LDPC implementation available at:

https://github.com/YairMZ/LDPC

The original framework provided the foundation for implementing and extending the decoding and performance evaluation tools used in this research.

---

## Academic Context

This work is part of an undergraduate research project in LDPC codes applied in CVQKD.
