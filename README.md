# BB84 Quantum Key Distribution with Eavesdropper Detection

Quantum Computing Virtual Internship project (Intermediate level, Handbook Project 14).

Simulates the BB84 protocol with Qiskit and Qiskit Aer: one single-qubit circuit per key bit (one shot each),
basis sifting, an intercept-resend eavesdropper (mid-circuit measure, reset and conditional X), QBER estimation
against the 11% abort threshold, a noisy-channel study, and a one-time-pad demo.

## Run it

Google Colab: upload `BB84_QKD_Eavesdropper_Detection.ipynb` and choose Runtime > Run all.

Locally (Python 3.10+):

```
pip install qiskit qiskit-aer matplotlib numpy pylatexenc jupyter
jupyter notebook BB84_QKD_Eavesdropper_Detection.ipynb
```

The full run takes about two minutes. All randomness is seeded (`SEED = 2026`), so results are reproducible.
It writes `results.json` and the plots in `figures/`.

Tested with Qiskit 2.6.3 and Qiskit Aer 0.18.4.

## Files

- `BB84_QKD_Eavesdropper_Detection.ipynb`: code, explanations and executed outputs
- `BB84_QKD_Project_Presentation.pptx`: project presentation
- `results.json`: numbers produced by the notebook
- `figures/`: circuit diagrams and result plots

## References

- Bennett and Brassard, Quantum cryptography: public key distribution and coin tossing (1984)
- Shor and Preskill, Simple proof of security of the BB84 quantum key distribution protocol (2000)
- Qiskit Textbook, Quantum Key Distribution notebook; Qiskit and Qiskit Aer documentation
