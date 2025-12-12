# IBM-Quantum-Computing

Bell State Quantum Circuit — Qiskit Project

This project demonstrates how to create, simulate, and (optionally) run a Bell State quantum circuit using Qiskit, Aer, and IBM Quantum Runtime.
It walks through:

Installing dependencies

Building a Bell state circuit

Visualizing the statevector and Bloch spheres

Running simulations locally with Aer

Executing the circuit on real IBM Quantum hardware (if available)

📦 Project Structure
.
├── Bell State Notebook / Script
├── README.md
└── requirements.txt (optional)

🔧 Dependencies

This project uses:

qiskit==1.2.0

qiskit-aer==0.15.1

qiskit-ibm-runtime==0.23.0

pylatexenc

matplotlib

Install them (once) using:

pip install qiskit==1.2.0
pip install qiskit-aer==0.15.1
pip install qiskit-ibm-runtime==0.23.0
pip install pylatexenc
pip install matplotlib

🚀 How the Project Works
1. Imports

The necessary Qiskit modules are loaded, including tools for quantum circuits, statevectors, visualization, and Aer simulators. IBM Runtime interfaces are also included for cloud and hardware execution.

2. Creating the Bell State Circuit

A 2-qubit circuit is constructed:

|0⟩ --H---■---
           |
|0⟩ -------X---


The circuit includes measurement and can be visualized using bell.draw("mpl").

3. Statevector Visualization

Before measurement, the Bloch sphere representation of the entangled qubits is plotted using:

plot_bloch_multivector(state)


This shows the quantum superposition of the Bell state.

4. Local Simulation (Aer)

The Bell state circuit is executed locally using:

backend = Aer.get_backend("aer_simulator")
result = backend.run(bell, shots=1024).result()


Results typically resemble:

{'00': ~50%, '11': ~50%}


A histogram is displayed with plot_histogram.

5. IBM Quantum Runtime (Optional)

If you have internet access and an IBM Quantum account, you can run the circuit on:

Real quantum hardware

IBM cloud simulators

5A — Authentication

Run once:

QiskitRuntimeService.save_account(
    channel="ibm_quantum",
    token="YOUR_API_KEY"
)


Then initialize:

service = QiskitRuntimeService()

5B — Picking a Backend

The least busy real device is selected automatically:

backend = service.least_busy(simulator=False, operational=True)

5C — Running the Circuit

Using the Runtime Sampler:

sampler = SamplerV2(service=service, backend=backend.name)
job = sampler.run([bell])


Results will vary depending on hardware noise.

🧪 Expected Results
Local Aer Simulator
00 ≈ 50%
11 ≈ 50%

Real IBM Quantum Hardware

Probabilities may deviate due to:

Decoherence

Gate errors

Readout noise

But you should still observe clear Bell state correlations.

⚠️ Common Issues
❌ “Failed to resolve 'auth.quantum-computing.ibm.com'”

This occurs when:

Running in an environment without internet access

DNS resolution is blocked (e.g., Google Colab/Kaggle)

In this case, IBM backend execution won’t work.
Local Aer simulation will still run perfectly.

📚 References

Qiskit Documentation: https://qiskit.org/documentation

IBM Quantum Platform: https://quantum.ibm.com

✔️ License

MIT License
